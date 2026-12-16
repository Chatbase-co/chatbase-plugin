---
name: help-scout-to-chatbase
description: Moves a support team from Help Scout to Chatbase. Brings the Docs articles, and on request the tags, customers, saved replies and conversations.
disable-model-invocation: true
---

# Help Scout to Chatbase

The vendor skill for Help Scout, and the way a switch from Help Scout starts. A switch reads Help Scout through Help Scout's own MCP connector at `https://mcp.helpscout.net/mcp`, which the user adds to the assistant and signs in to in their browser. For a new connection it is read-only. That connector is the only way a switch reaches Help Scout, even when the assistant has another Help Scout connector, an API key or an app for it.

Load `switch-to-chatbase` now and run it, with this skill as the vendor skill for Help Scout. Its step 1 is done, because this skill is already loaded.

## The docs

Make every read from these, not from memory:

- The connector's guide: `https://docs.helpscout.com/article/1779-connect-your-ai-agent-with-help-scout-to-search-conversations-and-pull-reports`. It gives the address, who may connect, the sign-in and what the connector reads.
- The tool list itself, since Help Scout publishes none. A switch calls these tools and no other: `health`, `docs_list_sites`, `docs_list_collections`, `docs_list_articles` (takes `collectionId`, `status`, `pageSize`), `docs_get_article` (takes `articleId`), `list_inboxes`, `list_tags`, `list_organizations`, `list_customers`, `list_saved_replies`, `get_saved_reply`, `list_users`, `list_conversations` (takes `status`, `mailbox_id`, `sortField`, `sortOrder`, `query`) and `list_threads`. Read a tool's description and its arguments before its first use. When the tool list names a read another way, the tool list wins.
- The Inbox API reference, for the fields of conversations, threads, customers, organizations, tags, saved replies and users: `https://developer.helpscout.com/mailbox-api/`.
- The Docs API reference, for the fields of sites, collections and articles: `https://developer.helpscout.com/docs-api/`.
- Saved reply variables: `https://docs.helpscout.com/article/468-work-with-variables`.
- Scout's setup, which a switch cannot read: `https://docs.helpscout.com/article/1795-set-up-scout` and `https://docs.helpscout.com/article/1799-manage-scout-sources`.

The field names below come from the Inbox API's v3 and v2 pages and from version 1 of the Docs API, as they stood on December 16, 2026. The connector's guide gives no field names, so a tool's own answer wins where it names a field another way, and where the docs differ from this skill the docs win. The rules of this skill hold either way.

## Rules for every read

- Help Scout is **read-only**: a switch calls the tools named under "The docs" and no other. The connector holds more, among them reports, workflows, teams, folders and summaries, and on a few accounts from its beta tools that write. All of those stay uncalled.
- The tools for tags, organizations, customers, saved replies, users, conversations and threads belong to the Helpdesk branch, under "Helpdesk kinds" below.
- A tool's answer enters the conversation whole. Carry into the manifest and into the Chatbase calls only the fields a kind's section names, and repeat nothing else of it: no customer's name, email or message in your own words, in the plan or in the report. An email address stays out of what you write, except the customer and conversation emails the Helpdesk branch carries in its calls.
- Where a tool takes an argument that narrows its answer, such as a status, a date or a list of fields, use it, so that less enters the conversation.
- Lists are paged. Read every page. The Inbox API pages its v3 lists by a `cursor`, taken from `_links.next` until an answer has none, with no total count. Its v2 lists and the Docs API page by a `page` number, and give the number of pages as `page.totalPages` or `pages`. The connector's guide says nothing of paging, so read each tool's description for its paging arguments and go by them.
- When a tool answers that a rate limit is reached, wait as long as its answer says, or one minute when it says nothing, and make the read again.
- The connector acts as the user who signed in. It sees the inboxes that user may open and no other, so the plan says that the switch read what this user can see.
- A tool that answers with an authorization error in the middle of a switch has lost its sign-in. Say so and have the user connect again, as under "Connect". Then carry on from the line that failed.
- When Help Scout refuses a read, the switch carries on. The kind gets one `leave` line, reason "this Help Scout user may not read it", unless its section below says what to do instead.

## Connect

The sign-in is the user's, on Help Scout's own page in their browser, and the assistant keeps the session. The one secret a switch meets is the Docs API key, which the user types into the field on that page and nowhere else. A key that was pasted into the conversation is no longer safe: have the user make a new one in Help Scout and connect again.

A switch from Help Scout needs an assistant that can add a remote MCP connector. Help Scout offers the connector on its Standard, Plus and Pro plans, to Users and Administrators with API access. A Light User cannot connect.

1. **Look for the connector.** It is there when the tool list holds Help Scout's tools, under the name the connector was added with, and their descriptions name Help Scout's conversations, customers and inboxes. When it is there, go to step 3.
2. **Hand the connection to the user.** With no such tools, end the turn with this message, every part of it, in the user's language.

    > Connect Help Scout, then type `/help-scout-to-chatbase` again. The sign-in is yours, on Help Scout's own page, and nothing of it passes through me.
    >
    > 1. Add the connector. In Claude Code, run `claude mcp add --transport http help-scout https://mcp.helpscout.net/mcp` in your terminal, then type `/mcp`, choose `help-scout` and authenticate. In any other assistant, add a custom connector named Help Scout with the address `https://mcp.helpscout.net/mcp`.
    > 2. Sign in to Help Scout in the browser page that opens. To bring your Docs articles across, paste your Docs API key into the field "Help Scout Docs API Key (optional)" on that page before you approve. The key is in Help Scout under Your Profile > Authentication > API Keys.
    > 3. Approve the access, then type `/help-scout-to-chatbase` here.

    On a Claude Team or Enterprise plan, an Owner adds the connector under Organization settings > Connectors first, and each member then connects it. Say so when the user reports that they cannot add one.

    When the user reports "Could not identify Help Scout user", their Help Scout user is a Light User or lacks the "Access API" permission, which an Administrator sets under Settings > Users. Say that and no more.
3. **Check.** Call `health`, which proves the sign-in. Keep the account or company name it returns for the plan, which names the account the switch reads. When it returns none, read the inbox list and keep the inboxes' names in its place.
    - The check answers with an authorization error: the sign-in did not land. Go back to step 2.
    - The tool list holds no Docs tools, or a Docs read answers that no key is set, which Help Scout marks with the code `DOCS_NOT_LINKED`: the connection has no Docs API key. The articles get one `leave` line, as their section says. Call no other Docs tool in this run: each one gives the same answer.

Done when the health check has returned data.

The report's Next list tells the user to remove the connector from the assistant once the switch is done. Help Scout's guide says that removing it may leave its tokens alive, for up to 30 days, and that the Docs API key is revoked apart, in Help Scout. Pass both on.

## Kinds and their fates

Each section names its reads by what they return. Field names are the Docs API's.

When taking stock ends with no `move` line, the switch ends at the plan: it creates no agent, since an empty one only fills an agent slot. The plan then lists what gives the switch something to move: linking the Docs API key, the addresses of Scout's websites, Scout's guidance pasted in, or the Helpdesk branch.

### Help center articles

Help Scout's help center is Docs: sites hold collections, collections hold categories, and articles sit in a collection.

Read the list of sites, then the list of collections. Carry each collection's `id`, `siteId`, `name` and `visibility`. Then read the list of articles of each `public` collection. Carry each article's `id`, `name`, `status` and `hasDraft`. Then get each `published` article, up to five at a time, and carry its `name` and `text`.

- `status` is `published`, in a collection whose `visibility` is `public`: `move`, as one text source. Its title is `name`.
- `status` is `notpublished`: `leave`, reason "draft".
- The articles of a `private` collection: one `leave` line per collection with its `articleCount`, reason "private collection". Their list stays unread.
- The connection has no Docs API key: one `leave` line for all articles, reason "no Docs API key on the connection". The plan passes on what the user does to bring them: sign in to the connector again and paste the key on the authorization page. In Claude Code that is `/mcp`, then `help-scout`, then the choice to authenticate again. Where the assistant offers no way to sign in again, they remove the connector and add it again.

An article whose `hasDraft` is true moves as it is published. Its unpublished changes stay behind, noted on its line. The Docs API gives one language per article, so there is no translation to leave.

The body arrives as HTML in `text` and moves **verbatim** as Markdown: every word, in its order. Headings keep their level, so an `<h2>` is `##`. Lists, tables, links, code blocks, bold and italic stay what they are. Decode HTML entities. Images and videos stay out, with their count noted on the article's line.

An article in two categories is one article, and gets one line.

### Scout's other knowledge

Scout, Help Scout's AI agent, which was AI Answers before, also answers from Text sources, short entries written under Scout > Manage. No tool of the connector and no page of the API reference reads them.

One `leave` line, "Scout's Text sources", reason "Help Scout gives no read of Scout's sources".

### Synced websites

Scout answers from Website sources too, public pages chosen under Scout > Manage, with the PDF, Word and Excel files those pages link. Nothing reads their list.

One `leave` line, "Scout's Website sources", reason "Help Scout gives no read of Scout's sources". The line also says that the user may give the address of each website Scout uses as a source. Each address given gets a `move` line and becomes one Chatbase website source, which Chatbase crawls from that address. A crawl stays under its address and may find more or fewer pages than Scout held.

### Scout's guidance

Scout's guidance is its roles, each with a Character text, its exclusions, its company information and its style settings, under Scout > Manage > Behavior. Nothing reads them.

One `leave` line, "Scout's guidance", reason "Help Scout gives no read of Scout's settings". The line also says that the user may paste the Character text of a role and the scenario of an exclusion. Each pasted text gets a `move` line, named by the role or the exclusion. Together the pasted texts become the instructions of the agent's Chat Bubble. An exclusion becomes a rule to hand the conversation to the team.

Help Scout rewrites a role's and an exclusion's text before it saves it, and the rewrite can drop rules the user wrote. So what the user copies from Scout's settings may hold less than they remember. After the pasted texts are in, ask once whether a rule they wrote for Scout is missing from them, and add what they name as one more `move` line.

A `{%...%}` variable in a pasted text has no match in the instructions. Write what it stands for in words, and note it on the line.

Scout's reply length, tone and emoji settings are settings, not rules, and a switch takes none of them.

### Scout's procedures

Help Scout's documentation describes no procedures for Scout. One `leave` line, "Scout's procedures", reason "Scout has none that Help Scout documents".

Workflows are an inbox's own automations for teammates, not steps Scout follows. A switch does not read them and gives them no line.

### Scout's actions

Help Scout's documentation describes no actions or connectors that Scout calls, and nothing reads any. One `leave` line, "Scout's actions", reason "Help Scout gives no read of them".

A switch from Help Scout therefore drafts no Custom Action. When the user pastes guidance that says Scout looks something up in another system, name a Custom Action for it in the Procedure or the instructions that mention it, and list it in the report under what the user sets up by hand. Its address, its inputs and its header values are the user's to enter in the Chatbase dashboard.

### Scout's name

No tool reads the name Scout shows customers. One `leave` line, "Scout's name", reason "Help Scout gives no read of it". The first name of a `system_user` on a thread, such as "AI Agent", is Help Scout's own label and is no display name.

## Helpdesk kinds

Read by the Helpdesk branch, in this order. Each section names the fields to carry. A manifest line holds an id and no name, email or text. Field names are the Inbox API's.

The branch's `source` is `helpscout`, so the manifest file is `switch-helpscout-helpdesk.json` and every imported ticket carries the tag `imported-from-helpscout`.

### Tags

Read the list of tags. Carry each one's `id` and `name`. Every tag is `move`.

### Companies and contacts

Help Scout's companies are organizations, and its contacts are customers.

Read the list of organizations first: carry each one's `id` and `name`, and keep them to look up a customer's organization. An organization is `move` when a `move` customer names it, and otherwise `leave`, reason "no contact that moves".

Then read the list of customers. Carry each one's `id`, `firstName`, `lastName`, `organizationId`, `draft`, and under `_embedded` the `value` of each entry of `emails` and `phones` and the `slug`, `value` and `text` of each entry of `properties`. When the list gives no emails, get the customer.

- `draft` is true: `leave`, reason "draft".
- Any other customer: `move`, as a contact.

The **contact key** is the customer's `id`, since Help Scout gives a customer no external id. Conversations name a customer by that `id`.

A customer becomes `chatbase_import_contacts` input:

- `externalId` is the contact key, as text.
- `name` is `firstName` and `lastName` with a space between, without the one that is empty.
- `email` is the `value` of the first entry of `emails`. A customer with more emails keeps the first, and the line gives the count of the others. A customer with none goes without `email`.
- `phone` is the `value` of the first entry of `phones`.
- `company` is the `name` of the organization its `organizationId` names, and `companyExternalId` is that `organizationId`, as text. With no `organizationId`, both stay out.
- `customAttributes` holds one entry per property, keyed by its `slug`, with its `text` when it has one and its `value` otherwise, without the empty ones.
- Help Scout's customer holds no unsubscribe flag, so `emailRevoked` stays out.

Help Scout lets two customers share an email and Chatbase does not, so the later one fails with that reason.

### Saved replies

Help Scout's macros are saved replies, and each belongs to one inbox. Read the list of inboxes and carry each one's `id` and `name`. Then read the list of saved replies of each inbox and carry each one's `id` and `name`. The list gives a preview only, so get each saved reply and carry its `text`, which is HTML, and its `chatText`, which is plain text.

- `text` or `chatText` holds text: `move`.
- Neither does: `leave`, reason "empty".

The macro's `name` is the saved reply's `name`. A name that two saved replies share gets a space and the inbox's name in round brackets after it. The `body` is `text` as it is, but for its variables and images. With no `text`, the body is `chatText` with each line break as `<br>`.

A variable is written `{%customer.firstName%}` and becomes the Chatbase variable it stands for:

- `customer.firstName` is `{{customer.first_name}}`, `customer.fullName` is `{{customer.name}}` and `customer.email` is `{{customer.email}}`.
- `user.firstName` is `{{human_agent.first_name}}` and `user.fullName` is `{{human_agent.name}}`.
- `conversation.number` is `{{ticket.number}}`.
- A fallback, as in `{%customer.firstName,fallback=there%}`, has no match, so it goes and the line says so.
- Any other variable, such as `customer.lastName`, `user.jobTitle`, `mailbox.name` or `conversation.field[1234]`, is written in words for what it stands for, and noted on the saved reply's line.

An `<img>` points at a file Help Scout hosts, so it stays out, counted on the line.

### Teammates

Read the list of users. Carry each one's `id`, `firstName` and `lastName`, and keep the ids: the conversations' threads are matched against them. Each teammate is one `leave` line, reason "invited in the Chatbase dashboard". The report lists their names, and gives the `id` of one who has no name.

### Tickets and conversations

Help Scout has no tickets apart from its conversations. Every record is a conversation, and one that moves becomes a Chatbase ticket.

Read the list of conversations with every status. The Inbox API lists only `active` ones unless asked, so pass the status argument that asks for `all`, or make one read per status when the tool takes one at a time. Where the tool takes a created-since date, pass the start the user chose in step 11. Sort by creation date, since a list sorted by a date that changes may skip or repeat records while it is paged.

The v3 list gives no total. When the tool gives one, use it as the count for the plan. When it gives none, count while reading, and when the count passes 5,000 ask how far back to read, as step 11 says.

Carry each conversation's `id`, `number`, `status`, `state`, `subject`, `createdAt`, whether it holds a `snooze`, the `tag` of each entry of `tags`, and of `primaryCustomer` the `id`, `first`, `last` and `email`.

Fates, the first that fits:

- `state` is `draft` or `deleted`: `leave`, reason "draft" or "deleted".
- `status` is `spam`: `leave`, reason "spam".
- `primaryCustomer` has no `email`: `leave`, reason "no customer email". Its threads stay unread.
- Any other conversation: its fate is fixed when its threads are read.

Then read the threads of each conversation that may move, up to five at a time. The threads the conversation list can embed are cut short, so read them with the tool that lists a conversation's threads, every page. They come newest first: put them in the order of `createdAt`. Carry each thread's `id`, `type`, `state`, `body`, `createdAt` and of `createdBy` the `id`, `type`, `first` and `last`.

Who wrote a thread is `createdBy.type`:

- `customer` is the customer.
- `system_user` is Scout or another AI system user.
- `user` is a teammate.

Only the v3 answers of the Inbox API say `system_user`. Its v2 answers give `user` for Scout as well, and Help Scout does not say which of the two the connector returns. Read the threads of one conversation first. When no thread in the whole run has `system_user`, a switch cannot tell Scout's replies from a teammate's: every `user` thread counts as a teammate's, and the plan and the report say that Scout's replies, if there are any, were imported as teammates' replies. A `user` whose `id` the user list lacks is noted on the line, since it is a teammate who left or a system user.

A conversation is `move` when a thread that moves and holds text was written by a `user`, or when its `status` is `active` or `pending`, since a customer is still waiting on it. Otherwise it is `leave`, reason "no teammate took part".

A conversation becomes `chatbase_import_tickets` input:

- `externalId` is `conversation-` and its `id`.
- `subject` is `subject`, cut at 500 characters. With none, the first 80 characters of its first message.
- `createdAt` is `createdAt`, which is already an ISO time in UTC.
- `statusCategory`: a conversation that holds a `snooze` is `on_hold`. Otherwise `active` is `on_you`, `pending` is `on_customer` and `closed` is `closed`.
- `customer` is the `email` of `primaryCustomer`, and its `name` from `first` and `last`. `contactExternalId` is the `id` of `primaryCustomer`, as text, when that customer has a `move` line, and absent otherwise.
- `tags` are the `tag` names it carries. Past 19, the rest stay off and the line says so.
- `messages` are its threads in order. A thread becomes one message when its `state` is `published` and its `body` holds text, with the thread's `createdAt`. A thread in any other state, `draft`, `hidden`, `review` or `bounced`, is dropped, and so is one with no text.
- A `lineitem` thread is Help Scout's own record of a change, such as a status or an assignee, and is dropped.
- A message's `role`: a `note` thread is `note`, whoever wrote it. A `forwardparent` or `forwardchild` thread is `note` too, since it was sent to a third party and not to the customer. For every other type, `customer`, `message`, `chat`, `beaconchat` and `phone`, the role comes from `createdBy.type`: `customer` is `customer`, `user` is `agent` and `system_user` is `ai`.
- `authorName` is the `first` and `last` of `createdBy`. With none, "Customer", "Teammate" or "AI", by role.
- `body` is the thread's `body` as plain text: its HTML tags taken out, a `<br>` and the end of a paragraph as a line break, its entities decoded. Attachments stay behind. The connector gives their file names only, and a switch notes their count on the line.

A conversation left with no message is `leave`, reason "empty".
