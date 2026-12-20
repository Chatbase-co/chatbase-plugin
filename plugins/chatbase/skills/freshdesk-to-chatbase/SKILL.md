---
name: freshdesk-to-chatbase
description: Moves a support team from Freshdesk to Chatbase. Brings the help center, and on request the tags, contacts, canned responses and tickets.
disable-model-invocation: true
---

# Freshdesk to Chatbase

The vendor skill for Freshdesk. A switch reads Freshdesk through its REST API, version 2, with `curl` and an API key that the user stores in a file on their machine. That is the only way a switch reaches Freshdesk, even when the assistant has a Freshdesk connector or MCP.

Load `switch-to-chatbase` now and run it, with this skill as the vendor skill for Freshdesk. Its step 1 is done, because this skill is already loaded.

## The docs

Write every read from these, not from memory:

- Freshdesk's API reference gives each endpoint's parameters, paging, fields and limits: `https://developers.freshdesk.com/api/`. It is one long page, with a section per resource, and may not fetch whole. Look a section up when a read's answer differs from what this skill gives.
- Where the API key is: `https://support.freshdesk.com/support/solutions/articles/215517-how-to-find-your-api-key`.
- The placeholders of a canned response: `https://support.freshdesk.com/support/solutions/articles/52630-understanding-dynamic-content-and-placeholders`.
- How Freshdesk archives tickets: `https://support.freshdesk.com/support/solutions/articles/212901-ticket-archiving`.
- The Freddy AI Agent, which is set up in AI Agent Studio: `https://support.freshdesk.com/support/solutions/articles/50000011519-set-up-ai-agent` and `https://support.freshdesk.com/support/solutions/articles/50000011712-build-and-curate-knowledge-for-ai-agents`.

The paths and field names below come from version 2 of the API as its reference stood on December 16, 2026. Where the docs give a read another shape, go by the docs. The rules of this skill hold either way.

## Rules for every read

- Freshdesk is **read-only**. A switch runs these reads, each a `GET`, and no other request: `/agents/me`, `/account`, `/settings/helpdesk`, `/solutions/categories`, `/solutions/categories/{id}/folders`, `/solutions/folders/{id}/subfolders`, `/solutions/folders/{id}/articles`, `/solutions/articles/{id}`, `/companies`, `/contacts`, `/canned_response_folders`, `/canned_response_folders/{id}/responses`, `/agents`, `/ticket_fields`, `/tickets`, `/tickets/{id}` and `/tickets/{id}/conversations`.
- Every path follows `https://<subdomain>.freshdesk.com/api/v2`. The API answers on the Freshdesk address only, not on a custom domain.
- Every read is `curl -sS -K ~/.chatbase-switch/freshdesk.curl "<address>"`, with the answer piped into `jq`, or into `node`, so only the fields a kind's section names are printed. On Windows the command is `curl.exe` and the file is `$HOME\.chatbase-switch\freshdesk.curl`.
- An email address stays out of the conversation, except the contact and ticket emails the Helpdesk branch carries in its calls.
- Companies, contacts, canned responses, agents, tickets and tags are read only by the Helpdesk branch, under "Helpdesk kinds" below.
- Lists are paged with `page`, which starts at 1, and `per_page`, which is 30 unless set and 100 at most. Read every page, unless a section asks for one page. The last page is the one that holds fewer items than `per_page`.
- When a read prints no data, run it once more with `-o /dev/null -w '%{http_code} %header{retry-after}'` in place of the pipe, which prints the status and nothing of the answer.
- `429` means the rate limit is reached. The limit is per minute, for the whole account, and set by the plan: 50 calls on a trial, 100 on Growth, 400 on Pro and 700 on Enterprise, with a lower limit of its own for the list of tickets and the list of contacts. Wait the seconds `Retry-After` gives, or 60 with a `curl` too old to print it, and run the read again. An `include` on a read counts as more calls.
- `401` means Freshdesk turned the key down. `403` means the key's agent may not make that read, or the plan lacks the feature. `404` means the subdomain or the id is wrong.
- When Freshdesk refuses a read with `403`, the switch carries on. The kind gets one `leave` line, reason "the key may not read it". Once the user has written the file again with another agent's key, run the read again and show the plan again.

## The API key

Freshdesk gives each agent one personal API key, which acts with that agent's role. It has no read-only key, so a switch is kept to reads by the rules above.

- Any agent's key reads the help center, companies, contacts and the tickets in that agent's ticket scope. The canned responses and the list of agents need an agent with admin privileges. Ask for an administrator's key.
- The key lives in a curl config file, `~/.chatbase-switch/freshdesk.curl`. The box line of "Connect" writes it, from what the user pastes into a box on their own screen. It holds one line, `user = "<key>:X"`: the key is the basic-auth user name and the password is any text.
- Never open, print, copy or edit the file, never ask the user to paste the key into a message, and never read the clipboard.
- No command carries `-v`, `--verbose`, `--trace`, `--trace-ascii` or `-i`, nor a `-K` or `--config` that points at any other file. The examples in Freshdesk's reference carry `-v` and `-u`: leave both out.
- A key that was pasted into the conversation anyway is no longer safe. Have the user reset it in Freshdesk, then open the box again.
- The subdomain is no secret. Ask for it once, when the user has not given it, and keep it for the plan.

## Connect

A switch from Freshdesk needs a tool that runs commands on the user's machine, with `curl` and either `jq` or `node`. With any missing, say so and end the switch.

The user copies the key and pastes it into a box. Do everything else here yourself, and give the user no command to run.

1. **Get the subdomain.** The part before `.freshdesk.com` in the address the team signs in at.
2. **Look for a sign-in.** `curl -sS -o /dev/null -w '%{http_code}' -K ~/.chatbase-switch/freshdesk.curl "https://<subdomain>.freshdesk.com/api/v2/agents/me"`. `200` means the key is there and good, so go to step 5. With no file, `curl` prints no status, ends with an error and sends nothing.
3. **Hand the key to the user.** End the turn with this message, every part of it, in the user's language. It is the whole of your answer, written out in full even when the app also shows a summary box or a button.

    > Give me read access to Freshdesk, and I carry on by myself. The API key must not pass through me, so you copy it and paste it into a box I open.
    >
    > 1. Sign in to Freshdesk as an administrator. Click your profile picture at the top right and choose Profile Settings.
    > 2. On the right, click View API key, complete the captcha, and copy the key. If it says your API key is disabled, go to Admin > Agents, open your own agent, choose Edit Agent, switch on API Key access and save, then come back.
    > 3. Tell me it is copied. I then open a small box on your screen for you to paste it into. Do not paste it here.
4. **Take the key.** When the user says the key is copied, run the box line yourself, with a time limit of ten minutes. It opens a box with a hidden field on the user's screen and writes what they paste there into the file. Tell them in one line that the box is open, and that it may sit behind another window.

    `mkdir -p ~/.chatbase-switch && (umask 077; s=$(osascript -e 'text returned of (display dialog "Paste your Freshdesk API key" default answer "" with hidden answer with title "Chatbase switch" giving up after 540)' 2>/dev/null); case "$s" in ""|*[[:space:]]*) echo "no key entered";; *) if [ ${#s} -ge 15 ]; then printf 'user = "%s:X"\n' "$s" > ~/.chatbase-switch/freshdesk.curl && echo written; else echo "too short for a key: ${#s} characters"; fi;; esac)`

    It prints `written`, `no key entered` or the count of characters, and never the key. On Linux, `s=$(zenity --password --title="Chatbase switch" 2>/dev/null || kdialog --password "Paste your Freshdesk API key")` fills `s` in its place. In PowerShell, `Get-Credential -UserName freshdesk -Message "Paste your Freshdesk API key as the password"` opens the box, its `GetNetworkCredential().Password` is the key, and `Set-Content -Encoding ascii` writes the same line to `$HOME\.chatbase-switch\freshdesk.curl`.

    With `written`, run the check of step 2. `200`: go on with step 5. `401` means Freshdesk turned down what was pasted. Say that and no more, since it is all you have seen, then ask them to copy the key again and open the box again. With `no key entered`, say the box closed empty and open it again when they are ready.
5. **Check.** `/agents/me`, printing `id`, `ticket_scope` and `contact.name`. Then `/account`, printing `account_name` and `account_domain`, and `/agents` with `per_page=1`, printing only its status.
    - `/account` is refused: the plan names the account by its subdomain.
    - `ticket_scope` is not `1`: the agent sees only some of the tickets. Say so in the Helpdesk plan.
    - `/agents` answers `403`: the key's agent has no admin privileges. The canned responses and the teammates each get one `leave` line, reason "the key may not read it", and the plan says that an administrator's key opens both.

Done when `/agents/me` has returned `200`.

The `account_name` is the workspace's name. Keep it for the plan, which names the workspace the switch reads.

The report's Next list, in both the migration report and the Helpdesk report, tells the user to delete `~/.chatbase-switch/freshdesk.curl` once the switch is done. It also tells them that resetting the API key in Profile Settings ends the access, and that a reset disconnects every other app that uses the same key.

## Kinds and their fates

Each section names its read as a path under `/api/v2`.

AI Agent Studio, where the Freddy AI Agent is set up, has no documented API. A switch reads none of it. Each of its kinds below gets one `leave` line, reason "AI Agent Studio has no API", and the plan passes on what the user may give by hand, in a message.

When taking stock ends with no `move` line, the switch ends at the plan: it creates no agent, since an empty one only fills an agent slot. The plan then lists what gives the switch something to move: the addresses of the AI Agent's websites, its instructions pasted in, its API actions given in a message, or the Helpdesk branch.

### Help center articles

Freshdesk calls them solution articles, and holds them in categories, then folders, then articles. `/solutions/categories` lists the categories: print each one's `id`. `/solutions/categories/{id}/folders` lists a category's folders: print each one's `id`, `visibility`, `articles_count` and `sub_folders_count`. A folder whose `sub_folders_count` is above 0 has folders of its own under `/solutions/folders/{id}/subfolders`, read the same way, down to the last level. `/solutions/folders/{id}/articles` lists a folder's articles: print each one's `id`, `title` and `status`. Then `/solutions/articles/{id}` for each article that moves, up to five at a time, printing its `title` and `description`.

One line per article, with the first fate that fits.

- `status` is `1`: `leave`, reason "draft".
- Its folder's `visibility` is `3`: `leave`, reason "written for teammates".
- Its folder's `visibility` is `2`, `4`, `6` or `7`: `leave`, reason "shown to some customers only".
- Any other article, which is published (`status` `2`) in a folder for all users (`visibility` `1`) or for bots (`5`): `move`, as one text source. Name the ones from a folder for bots apart in the plan.

`/settings/helpdesk` gives `primary_language` and `supported_languages`. The reads above return the primary language. Each language in `supported_languages` gets one `leave` line, reason "translation", with the language code as its id. A switch reads no translated article.

The body arrives as HTML in `description` and moves **verbatim** as Markdown: every word, in its order. Headings keep their level, so an `<h2>` is `##`. Lists, tables, links, code blocks, bold and italic stay what they are. Decode HTML entities. Images and videos stay out, with their count noted on the article's line.

### Other knowledge of the AI Agent

The AI Agent also answers from files, custom Q&As and connected apps such as Google Drive and SharePoint, under Build > Knowledge in AI Agent Studio. One `leave` line each for files, custom Q&As and apps, reason "AI Agent Studio has no API". The plan says that the user may add a file's text or a Q&A in Chatbase's Data Sources once the agent is there.

### Synced websites

The addresses the AI Agent learns from are under Build > Knowledge in AI Agent Studio, 10 at most per AI Agent. One `leave` line, reason "AI Agent Studio has no API". The plan says that the user may give the address of each website the AI Agent uses. Each address given gets a `move` line and becomes one Chatbase website source, which Chatbase crawls again from the same address. A switch has no count of the pages Freshdesk held.

### The AI Agent's instructions

Its instructions are under Build in AI Agent Studio. One `leave` line, reason "AI Agent Studio has no API". The plan says that the user may paste the instructions in a message. A pasted text gets a `move` line and becomes the old guidance that the Chat Bubble's instructions are drafted from. With none pasted, the manifest has no guidance, so no instructions are drafted or written.

### The AI Agent's workflows

Its workflows are under Build > Workflows in AI Agent Studio. One `leave` line, reason "AI Agent Studio has no API". A switch drafts no Procedure. The plan says that the user builds each one as a Procedure in the Chatbase dashboard.

### The AI Agent's API actions

A workflow calls an outside API through an API action, which holds a name, input variables, an address, headers, sign-in details and a body. One `leave` line, reason "AI Agent Studio has no API". The plan says that the user may give an API action's name, what it is for, its method, its address and its input variables, in a message, and never a header's value or a key. Each one given gets a `move` line and becomes a Chatbase Custom Action.

Drafting the Action:

- `whenToUse` is what the user said it is for. With none, write one sentence from its name and inputs, and note it on the line.
- The address is the one given, without a sign-in name and password in front of its host, and the part before the `?`. The method is the one given, in capital letters.
- Each query parameter given with a placeholder as its value becomes a parameter, with the placeholder written as `{{name}}`.
- Each input variable becomes an input of type `text`, unless the user named another type. Its description says what the value is, written from its name when the user gave none.

On the line, note what the user enters in Chatbase by hand:

- a value for each header and for the sign-in
- each query parameter that holds a fixed value, and its value
- the response fields to select once the Action's test has run in the dashboard. Chatbase fills them from a test call only, and a switch makes none, so the Action stays incomplete until the user selects them.

### The AI Agent's name

Its display name is under Build > Configurations > Agent identity in AI Agent Studio. One line, "the AI Agent's name": `leave`, reason "AI Agent Studio has no API". The plan says that the user may give the name. A name given gets a `move` line and becomes the display name of the agent's Chat Bubble, unless it is Freshworks' own, such as "Freddy" or "Freddy AI Agent".

## Helpdesk kinds

Read by the Helpdesk branch. Each section names the fields to print. A manifest line holds an id and no name, email or text, with the one exception given under Tags. Field names come from the API reference, and its page wins where an answer differs from this skill.

### Tags

The API has no list of tags. A tag is a name in the `tags` of a ticket, so the tags are read last, from the tickets that move, though their lines come first in the manifest file. The tag lines are the distinct names across those tickets, compared without regard to case. A tag has no id in the API, so its line's `id` is its name. Every tag is `move`.

### Companies and contacts

`/companies` first, 100 a page: print each one's `id` and `name`, and keep them to look up a contact's company. A company is `move` when a `move` contact names it in `company_id`, and otherwise `leave`, reason "no contact that moves". Then `/contacts`, 100 a page, which lists every contact that is neither blocked nor deleted: print `id`, `unique_external_id`, `name`, `email`, `phone`, `mobile`, `job_title`, `language`, `time_zone`, `address`, `company_id`, `custom_fields` and the `company_id` of each entry of `other_companies`. Every contact is `move`.

The **contact key** is `unique_external_id`, or the contact's own `id` when `unique_external_id` is empty. Keep it beside each contact's `id`: tickets name a contact by `id`, in `requester_id`.

A contact becomes `chatbase_import_contacts` input:

- `externalId` is the contact key, as text. `name` and `email` carry over. `phone` is `phone`, or `mobile` when `phone` is empty.
- `company` is the `name` of the company in `company_id`, and `companyExternalId` is that `company_id`, as text. The line names any company under `other_companies`.
- `customAttributes` is `custom_fields` as it is, then `job_title`, `language`, `time_zone` and `address` under those names, all without the empty values. A custom field keeps its value where it shares one of those names.
- `emailRevoked` stays out, since the API gives no field for it.

### Macros

Freshdesk calls them canned responses, and keeps them in folders. `/canned_response_folders` lists the folders: print each one's `id`, `personal` and `responses_count`. `/canned_response_folders/{id}/responses` gives a folder's canned responses in full: print each one's `id`, `title` and `content_html`. Both reads need admin privileges.

- In a folder whose `personal` is true: one `leave` line with their count, reason "personal to one teammate". Its responses stay unread.
- It holds text: `move`. The `name` is its `title`.
- It holds none: `leave`, reason "empty".

The `content_html` goes over as it is, but for its placeholders and images. A placeholder is written `{{...}}` and becomes the Chatbase variable it stands for:

- `{{ticket.requester.name}}` is `{{customer.name}}`.
- `{{ticket.requester.firstname}}` is `{{customer.first_name}}`.
- `{{ticket.requester.email}}` is `{{customer.email}}`.
- `{{ticket.agent.name}}` is `{{human_agent.name}}`.
- `{{ticket.id}}` is `{{ticket.number}}`.

Any other placeholder, such as `{{ticket.subject}}`, `{{ticket.url}}`, `{{helpdesk_name}}` or one for a custom field, has no match. Write its sentence again in plain words without it, so that `Thanks, {{helpdesk_name}} Support` becomes `Thanks, our support team`, and note it on the macro's line. A Liquid tag, written `{% ... %}`, has no match either: take it out and say so on the line. An `<img>` stays out, counted on the line, and so does every file under `attachments`.

### Teammates

`/agents` lists them, 100 a page, and needs admin privileges. Print each one's `id`, `type` and `contact.name`, and keep the names by `id` for the tickets. Each teammate is one `leave` line, reason "invited in the Chatbase dashboard". The report lists their names, and gives the `id` of one whose name is an email address.

### Tickets and conversations

Everything a customer sent Freshdesk is a ticket, whatever its channel, and its replies and notes are the ticket's conversations.

`/tickets` lists them, with `updated_since=<start>`, `order_by=updated_at`, `order_type=asc`, `include=requester` and `per_page=100`. `<start>` is the UTC time the user chose to read from, such as `2025-12-16T00:00:00Z`, or `2000-01-01T00:00:00Z` when the branch asked for none. Always send `updated_since`, because without it the list holds only the tickets of the last 30 days. It goes by a ticket's last change, so the list also holds an older ticket that changed since. The list leaves out spam and deleted tickets.

The list has no total, so the count for the plan is what the pages hold. When page 51 holds a ticket, the count is past 5,000: stop there, ask as step 11 says, and start again from the time chosen. The list ends at page 300. When page 300 is full, go on with a new list whose `updated_since` is the last ticket's `updated_at`, and skip the ids already read.

Print each ticket's `id`, `created_at`, `status`, `priority`, `source`, `subject`, `requester_id`, and the `email` and `name` under `requester`.

Then, for each ticket that may move, up to five at a time, `/tickets/{id}`, printing its `description_text` and `tags`, and `/tickets/{id}/conversations`, 100 a page. Print of each conversation its `body_text`, `incoming`, `private`, `user_id` and `created_at`.

- The requester has no email: `leave`, reason "no customer email", and its conversations stay unread.
- Its `description_text` holds no text and it has no conversation that does: `leave`, reason "empty".
- Any other ticket: `move`.

Two more lines, each a `leave` with no count:

- "archived tickets", reason "the API has no list of archived tickets". Freshdesk archives a closed ticket after 120 days with no activity, and the API reads an archived ticket by its id only.
- "live chat conversations", reason "held in Freshchat, a separate product with its own API and key". A chat that became a ticket is in the list above, with `source` `7`.

`/ticket_fields` with `type=default_status`, once, gives the statuses under `choices`: each key is a status number, and its first value is the name agents see. Print the keys and those names.

A ticket becomes `chatbase_import_tickets` input:

- `externalId` is its `id`, prefixed `ticket-`.
- `subject` is `subject`. With none, the first 80 characters of its first message.
- `createdAt` is `created_at`, which is an ISO time already.
- `statusCategory` comes from `status`. `2`, Open, is `on_you`, or `new` when the ticket has no conversation by a teammate, a private note counting as one. `3`, Pending, is `on_customer`. `4`, Resolved, is `resolved`. `5`, Closed, is `closed`. `6`, Waiting on Customer, is `on_customer`. `7`, Waiting on Third Party, is `on_hold`. Any other number goes by its name: `on_customer` when it says the team waits for the customer, `on_you` when it says the ticket is with the team or with the AI Agent, and otherwise `on_hold`. The plan names each status past `7` and what it becomes.
- `customer` is the requester's `email` and `name`. `contactExternalId` is the contact key of the contact whose `id` is `requester_id`, and absent when the list of contacts lacks it.
- `priority` comes from `priority`: `1` is `low`, `2` (Medium) is `normal`, `3` is `high` and `4` is `urgent`. Any other value leaves `priority` out.
- `tags` are the names in `tags`. Past 19, the rest stay off and the line says so.
- `messages` are the `description_text` first, when it holds text, at the ticket's `created_at`, then the conversations in the order of their `created_at`, two of the same second in the API's order. A conversation whose `body_text` holds text becomes one message, and one with none is dropped.
- The first message's `role` is `customer`, under the requester's name. For a ticket whose `source` is `10`, an outbound email, a teammate wrote it: `agent`, under "Teammate".
- A conversation's `role` is the first that fits. `user_id` is the ticket's `requester_id`: `customer`. `private` is true: `note`. `incoming` is true: `customer`. Any other: `agent`.
- The API has no mark for a reply the Freddy AI Agent wrote, so no message gets the role `ai`. Such a reply goes over as `agent`, and the Helpdesk plan says so.
- `authorName` is the requester's name for the requester, and the `contact.name` of the agent whose `id` is `user_id` for an `agent` or a `note`. With none, as for a removed agent or the author of a trial's sample tickets, "Customer" or "Teammate", by role.
