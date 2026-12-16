---
name: intercom-to-chatbase
description: Intercom and Fin vendor skill for switch-to-chatbase. Use when switch-to-chatbase names Intercom or Fin as the old tool.
---

# Intercom to Chatbase

The vendor skill for Intercom, read by switch-to-chatbase. A switch reads Intercom through Intercom's own command-line tool, the Fin CLI, which you install and the user signs in on their machine. It is the npm package `@intercom/cli`, and its two commands, `intercom` and `fin`, are the same program. The CLI is the only way a switch reaches Intercom, even when the assistant has an Intercom connector or MCP.

You write each read yourself, from the docs below.

## The docs

Write every command from these, not from memory:

- `intercom --help` lists the commands, and `--help` on a command gives its flags. Read a command's help before its first use.
- `intercom agent-guide` prints how the CLI's output, errors and exit codes work for an assistant.
- Intercom's API reference gives each endpoint's parameters, paging and fields: `https://developers.intercom.com/docs/references/rest-api/api.intercom.io/`. When a tool here opens web pages, read an endpoint's page when its answer differs from what this skill gives.
- The CLI's guide for assistants is `https://fin.ai/getting-started.md`.

The paths, commands and field names below come from version 2.18 of the API and version 0.18.0 of the CLI. Where the docs give a command another shape, go by the docs. The rules of this skill hold either way.

## Rules for every read

- Intercom is **read-only**. A switch runs the reads this skill names, each a `GET` through `intercom api` or a CLI command named `list`, `get` or `search`. Beside them it runs `--help`, `--version`, `agent-guide`, `me`, `auth status` and `auth doctor`, and no other command.
- `intercom api` prints a list's items one per line. With `--json` it prints the whole answer, which is where `total_count` and `pages` are.
- A plain `intercom api <path>` sends a `GET`. Query parameters go in `-f` fields, always together with `-X GET`, because without it the CLI sends a `POST`.
- When `auth doctor` proposes a fix, pass it on to the user. It changes the workspace, so it is theirs to run.
- Print only the fields a kind's section names. `--jq` takes a field path and nothing more, such as `.app.name`. For any other filter, pipe the answer into `jq`, or into `node`, which is there because the CLI runs on it. An email address and a header's value stay out of the conversation, except the contact and ticket emails the Helpdesk branch carries in its calls.
- A switch reads the workspace's setup. Contacts, companies, tickets, conversations, tags, macros and teammates are read only by the Helpdesk branch, under "Helpdesk kinds" below.
- The Helpdesk branch reads tickets and conversations with `POST /tickets/search` and `POST /conversations/search`, which give the counts and tell the two apart. These two searches are the only `POST`s a switch sends, and each is a read. A search's body goes in as JSON on standard input: `intercom api /tickets/search -X POST --input -`.
- Lists are paged. Read every page, unless a section asks for one page. `--paginate` follows the pages of a list that has them.
- When Intercom's rate limit is reached, the CLI waits and tries again. Exit code 3 means it gave up: wait a minute and run the read again.
- A read that answers `fetch failed` never reached Intercom. Run it again, up to five times, a few seconds apart.

## The access token

The token is the user's to handle, from copying it to signing in. The CLI keeps it in the system's keychain, and no command you write holds it. Your part is to watch `intercom auth status`.

- The token stays out of the conversation. Never ask the user to paste it, run `intercom auth login`, read the clipboard, print `INTERCOM_TOKEN` or open the CLI's config folder.
- `--verbose` and `--dry-run` print the whole request the CLI sends, so no command carries them.
- A token that was pasted into the conversation anyway is no longer safe. Have the user regenerate it in Intercom and sign in again.

## Connect

A switch from Intercom needs a tool that runs commands on the user's machine, and Node.js 20.6 or later. With either missing, say so and end the switch.

Do every step here yourself except the sign-in.

1. **Install.** `intercom --version`. When the command is not found, run `npm install -g @intercom/cli` yourself and say in one line that you did.
2. **Look for a sign-in.** `intercom auth status --json` reads what the CLI has stored and calls nothing. Exit code 0 means the CLI is signed in, so go to step 5.
3. **Start the wait.** When the tool that runs commands can run one in the background and bring you back when it ends, start this one in the background now: `n=0; until intercom auth status >/dev/null 2>&1 || [ $n -ge 360 ]; do sleep 5; n=$((n+1)); done; intercom auth status --json`. It ends the moment the CLI is signed in, or after 30 minutes. It has to run in the background, because your turn ends on the sign-in message while it runs.
4. **Hand the sign-in to the user.** Open the Developer Hub for them when a command here can: `open` on a Mac, `xdg-open` on Linux or `start` on Windows, followed by `https://app.intercom.com/a/apps/_/developer-hub`. Then end the turn with this message, every part of it, in the user's language. It is the whole of your answer, written out in full even when the app also shows a summary box or a button.

    > Sign in to Intercom, and I carry on by myself. Both steps are yours, because the access token must not pass through me.
    >
    > 1. In the Developer Hub page I opened, open an app on the workspace you are leaving, or click New app. Under Configure > Authentication, check that the app may read admins, articles, content, content snippets and data connectors, and has "Read and write AI content", Intercom's only permission for the list of synced websites. Then copy the access token, all of it: one line of about 60 characters that starts with `dG9r`. A shorter value is the app's ID, its client ID or secret, or a cut-off view of the token.
    > 2. Run this line: `pbpaste | intercom auth login --with-token`
    >
    > I am watching for the sign-in and go on as soon as it lands. You do not need to reply.

    The line in step 2 sends the clipboard to the CLI, and the message shows the one for a Mac. Put the line for the user's system in its place: `Get-Clipboard | intercom auth login --with-token` in PowerShell, or `wl-paste | intercom auth login --with-token` on Linux, with `xclip -selection clipboard -o` in place of `wl-paste` where that is what the machine has. Where the assistant's prompt box runs a line as a command, as a line that starts with `!` does in Claude Code, give the line in that form, such as `! pbpaste | intercom auth login --with-token`, and say that they type it into the message box. Anywhere else, say that they run it in their own terminal. Give the line as it is: the pipe keeps the token off the screen and out of the shell's history.

    With no wait running, the message's last line asks them to say when they have signed in.

    When the wait brings you back signed in, or the user says they have signed in, go on with step 5. When the wait ends with the CLI still not signed in, say so in one line and wait for the user.

    When the user's sign-in answers "Unauthorized", Intercom turned down what the clipboard held. Say that and no more, since it is all you have seen. Ask them to copy the access token again and to run the line straight away, before they copy anything else. They can check what they copied themselves: `pbpaste | wc -c` on a Mac prints about 60 for a token.
5. **Check.** `intercom auth doctor --json` runs Intercom's own read-only checks. Print each check's `name` and `status`, and the `detail` and `fix` of any that is not `ok`.
    - `Credential` or `API access (/me)` is not `ok`: Intercom turned the token down. Say so and go back to step 3.
    - `Fin routes` reads `feature_not_enabled`: the workspace has not let the CLI read Fin's settings yet. Fin's guidance and procedures each get one `leave` line, reason "CLI access to Fin's settings is off", and the plan passes on the command in `fix` for the user to run themselves.
    - `missing_scope`: the app lacks a permission. The kind gets its `leave` line as a refused read does, below.
    - `Messenger settings`: not part of a switch, whatever its status.

Done when `auth doctor` shows `Credential` and `API access (/me)` as `ok`.

The `workspace_name` in the `auth status` answer is the workspace's name. Keep it for the plan, which names the workspace the switch reads.

When Intercom refuses a read, the CLI prints Intercom's reason, and the switch carries on. The kind gets one `leave` line, reason "the token may not read it", unless its section below says what to do instead. "Not authorized", or exit code 5, means the app lacks the permission for that kind, so the line also names the permission to turn on. Once the user has turned it on, and signed in again if Intercom gave them a new token, run the read again and show the plan again.

## Kinds and their fates

Each section names its read as an API path, for `intercom api`, or as a CLI command.

### Help center articles

`/articles` lists every article. Print each one's `id`, `title`, `state` and `help_center_audience`, whether its `audience_ids` holds an id, and where an item has them its `default_locale` and the language codes under `translated_content`, which are its keys that hold an object. Then `/articles/{id}` for each published article, up to five at a time, printing its `title` and `body_markdown`.

- Published and limited to some customers, which is a `help_center_audience` other than `everyone` or an `audience_ids` that holds an id: `leave`, reason "limited audience". A source in Chatbase answers every visitor.
- Published, for everyone: `move`, as one text source.
- Draft: `leave`, reason "draft".
- Each language under `translated_content` other than `default_locale`: `leave`, reason "translation".

The body arrives as Markdown in `body_markdown` and moves **verbatim**: every word, in its order. Images and videos stay out, with their count noted on the article's line. A heading's anchor, such as `{#h_1a2b3c}`, is no word of the article and stays out too.

An article with no `body_markdown` has its body as HTML in `body`. Print that instead, and turn it into Markdown by the same rule. Headings keep their level, so an `<h2>` is `##`. Lists, tables, links, code blocks, bold and italic stay what they are. Decode HTML entities.

### Snippets and internal articles

`/content_snippets` and `/internal_articles` list them. Fin may answer customers from the ones whose `ai_chatbot_availability` is true. Print each one's `id`, `title` and `ai_chatbot_availability`, whether its `audience_ids` holds an id, and whether its `body_markdown` or `body` holds text, not the text itself. Then `/content_snippets/{id}` or `/internal_articles/{id}` for the ones that move, up to five at a time, printing each one's `title` and body as for an article.

- Fin may use it and `audience_ids` holds an id: `leave`, reason "limited audience".
- Fin may use it for everyone and it holds text: `move`. It moves as an article does, as one text source with its body formatted by the same rule.
- Fin may use it and it holds no text: `leave`, reason "empty".
- The ones Fin may not use: one `leave` line with their count, reason "not used by Fin".

Name the internal articles apart in the plan. They were written for teammates, and they move because Fin answers customers from them.

### Synced websites

`/ai/content_import_sources` lists the websites Fin syncs as a source. Print each one's `url` and `status`.

- Status `active`: `move`. Each becomes one Chatbase website source, which Chatbase crawls again from the same address. A crawl stays under its address and may find more or fewer pages than Intercom held.
- Any other status: `leave`, reason "switched off in Intercom".

Size them with one read of `/content/search`, with the query parameters `content_types=external_content`, `fin_service_state=on` and `per_page=1`, first page only. Its `total_count` is how many website pages Fin may answer from, for all websites together. Always send `fin_service_state`, because without it the search lists every page twice. The count goes on the websites' row of the plan and beside the crawl counts in the report.

That count is all a switch reads of the pages. The full list, `/ai/external_pages`, sends every page with its whole text, about 1 GB for 8,000 pages, and Intercom has no lighter list that gives a page's address or its website.

If Intercom refuses the read of the websites, the `leave` line also says that the user may give the address of each website Fin uses as a source. Each address given gets a `move` line.

### Fin's guidance

`intercom fin guidance list --json` lists the entries by `id`, `name` and `category`, with no title and no state. `intercom fin guidance get <id> --json` returns one, whose `content` is a YAML document with `state`, `title`, `category`, `audiences`, `target_channels` and `prompt`. Get every entry. Use the text of the ones whose `state` is `live`, and of any other only its title.

One line per entry, named by its title, with the first fate that fits.

- Not live: `leave`, reason "not live in Fin".
- `category` is `spam_detection`: `leave`, reason "steers Fin's spam filter, not its answers".
- `category` is `copilot`: `leave`, reason "written for teammates' Copilot".
- No `chat` in `target_channels`: `leave`, reason "not for chat".
- Any other entry: `move`. Together their `prompt` texts become the instructions of the agent's Chat Bubble. An entry with `audiences` stays a rule for the audiences it names.

A `{{...}}` placeholder in a `prompt` has no match in Chatbase. Write what it stands for in words, and note it on the entry's line.

Fin's tone of voice and answer length are settings no command reads, so a switch takes neither. A guidance entry about tone or length is still carried over as its own rule.

### Fin's procedures

`intercom fin procedures list --json` lists them, and `intercom fin procedures get <id>`, with no output file, prints one as YAML. The list gives no state, so get every one.

- `state` is `live`: `move`. Each becomes a Chatbase Procedure.
- Any other state: `leave`, reason "not live in Fin". Use nothing of it but its name.

Reading the YAML:

- `name` is the name and `trigger_description` the trigger. Work `positive_triggers` into the trigger while it has room.
- `procedure.main` holds the steps. A `run` step stands for the section it names, so put that section's steps in its place.
- A step with `instructions` is an instruction step. A `decide` step, or an `if` with its `then` and `else`, is a branch.
- `targeting` that names channels or audiences goes on the procedure's line, for the report.

Name the Action for each step that needs one:

- `<use action="..." />` calls a data connector: the Custom Action that connector becomes. For a connector with no `move` line, a Custom Action named after it.
- `<escalate ... />` or `end_with_ticket` hands the conversation to a team or a teammate: the Create ticket Action.
- Any other Fin action: a Custom Action named for what it does.

`<read>`, `<write>`, `<tag>`, `<note>`, `<content_lookup>`, a condition written as code and `run_workflow` have no match in Chatbase. Say in the step what each did, in words, and note it on the procedure's line.

### Fin's data connectors

`/data_connectors` lists every connector. Print each one's `id`, `name`, `description`, `state` and `http_method`. Then `/data_connectors/{id}` for each live one, up to five at a time, printing:

- its `name`, `description`, `execution_type`, `http_method` and `data_inputs`
- its `body`, which is JSON, with every text value that holds no `{{...}}` placeholder replaced by `REPLACE_ME`, since some APIs take their key in the body. Of a body that is not JSON, only the names of its placeholders
- the `name` of each entry of `headers`
- whether `token_ids` holds an id
- of its `url`, the part before the `?`, without a sign-in name and password in front of its host
- the name of each query parameter after the `?`, with its value only when the value holds a `{{...}}` placeholder
- its `data_transformation_type`, and of each entry of `response_fields` the `path`, `type` and `redacted`. An `example_value` stays unprinted, since it may hold a customer's data.

Fates:

- `state` is `live` and `execution_type` is `server_side`: `move`. Each becomes a Chatbase Custom Action.
- `state` is `live` and `execution_type` is `client_side`: `leave`, reason "runs in the customer's own app".
- The rest: one `leave` line with their count, reason "not live".

Drafting the Action:

- `whenToUse` is the `description`. With none, write one sentence from the connector's name and inputs, and note it on the connector's line.
- The address is the printed part of `url`, the method is `http_method` in capital letters, and `body` goes over as printed.
- Each query parameter printed with its value becomes a parameter.
- Each entry of `data_inputs` becomes an input. `string` is `text`, `integer` and `decimal` are `number`, and `boolean` is `boolean`. Its description says what the value is, and also that it is optional when `required` is false, and its default when `default_value` holds one. With no description, write one from its name.
- A data input that asks for an Intercom id, such as a conversation id, has no match in Chatbase. Keep it as an input and note it on the connector's line.
- A placeholder that is no `data_inputs` name gets no input, since Intercom filled it and Fin did not. One that names the person's id, email, name or phone follows the Switch Skill's rule for the person's details. Any other one keeps the connector out: `leave`, reason "uses a value Intercom fills".

On the connector's line, note what the user enters in Chatbase by hand:

- a value for each header
- each query parameter printed without its value, and its value
- each body field printed as `REPLACE_ME`, and its value
- when `token_ids` holds an id, the header that carries the token Intercom keeps for this connector
- the response fields to select once the Action's test has run in the dashboard. Chatbase fills them from a test call only, and a switch makes none, so the Action stays incomplete until the user selects them. With `data_transformation_type` `full_access`, Fin read the whole response, and the user selects every field. With any other value, the user selects the `path` of each field that is not `redacted`. Name the paths.

### Fin's name

Fin has its own entry in `/admins`: the admin whose email starts with `operator+`. Its `name` is the name the workspace gave Fin. Print that `name` and nothing else from the list. The filter may test an email, and it prints none.

One line, "Fin's name":

- The name is Intercom's own, such as "Fin", "Fin AI", "Fin AI Agent" or "Operator": `leave`, reason "Intercom's own name for its agent".
- Any other name: `move`. It becomes the display name of the agent's Chat Bubble.

## Helpdesk kinds

Read by the Helpdesk branch, in this order. Each section names the fields to print. A manifest line holds an id, never a name, an email or text. Field names come from the API reference, and its page wins where an answer differs from this skill.

### Tags

`/tags` lists every tag. Print each one's `id` and `name`. Every tag is `move`.

### Companies and contacts

`/companies` first, paged by `page` at its default size, since it refuses a large `per_page`: print each one's `id`, `company_id` and `name`, and keep them to look up a contact's company. A company is `move` when a `move` contact names it first, and otherwise `leave`, reason "no contact that moves". Then `/contacts` lists every contact, 150 a page with `starting_after`: print `id`, `role`, `external_id`, `email`, `name`, `phone`, `unsubscribed_from_emails`, `custom_attributes` and the ids under `companies`.

- `role` is `user`: `move`, as a contact.
- `role` is `lead`: `leave`, reason "a lead, and Chatbase has no leads list yet". The lead's email stays in the working list, because its tickets use it.

The **contact key** is `external_id`, or the contact's own `id` when `external_id` is empty. Keep it beside each contact's `id`: tickets name a contact by `id`.

A contact becomes `chatbase_import_contacts` input:

- `externalId` is the contact key. `name`, `email` and `phone` carry over, a name with its HTML entities decoded. Intercom lets two users share an email and Chatbase does not, so the later one fails with that reason.
- `company` is the `name` of the first company, and `companyExternalId` its `company_id`, or its `id` when `company_id` is empty. The line names any other company.
- `customAttributes` is `custom_attributes` as it is, without the empty values.
- `emailRevoked` is true when `unsubscribed_from_emails` is true.

### Macros

`/macros` lists every macro, in pages of `per_page` entries with `starting_after`, the macros in `data`. Print each one's `id`, `name` and `body`, which is its text as HTML.

- It holds text: `move`.
- It holds none: `leave`, reason "empty".

The `body` goes over as it is, but for its placeholders and images. A placeholder is a tag, `<attribute key="first_name" default="there"/>`, and becomes the Chatbase variable its `key` stands for. With or without `user.` in front, `first_name` is `{{customer.first_name}}`, `name` is `{{customer.name}}` and `email` is `{{customer.email}}`. `author.first_name` is `{{human_agent.first_name}}` and `author.name` is `{{human_agent.name}}`. The tag's `default` has no match, so it goes and the line says so. Any other key is written in words for what it stands for, and noted on the macro's line. An `<img>` points at an Intercom address that expires, so it stays out with the `intercom-container` element around it, counted on the line.

### Teammates

`/admins` lists them. Print each one's `id` and `name`, leaving out Fin's own entry, the admin whose email starts with `operator+`. Each teammate is one `leave` line, reason "invited in the Chatbase dashboard". The report lists their names, and gives the `id` of one whose `name` is an email address.

### Tickets and conversations

`POST /tickets/search` and `POST /conversations/search` list them. The body is `{"query":{"field":"created_at","operator":">","value":"<start>"},"pagination":{"per_page":150}}`, where `<start>` is the Unix time the user chose to read from, or `0` when the branch asked for none. The results are under `tickets` or `conversations`, and `total_count` is the count for the plan. The next page is the same body with `pages.next.starting_after` as `starting_after` inside `pagination`, until an answer has no `pages.next`.

Every ticket is a conversation too, under the same `id`: its conversation result holds a `ticket` object, which is `null` on every other conversation. Such a record gets one line, as a ticket. The conversations are the results whose `ticket` is `null`.

Print each ticket's `id`, `created_at`, `ticket_state.category`, `category` and the `_default_title_` under `ticket_attributes`, and whether its `_default_description_` holds text. Print each conversation's `id`, `created_at`, `state` and `source.subject`.

Then `/conversations/{id}` with `display_as=plaintext` for each one that may move, a ticket included, up to five at a time. It holds a ticket's thread and tags, which `/tickets/{id}` leaves out. Print:

- the `id` and `email` of each entry under `contacts.contacts`
- the names under `tags.tags`
- of `source`, the `body`, `delivered_as` and the `author`'s `type` and `name`
- of every part under `conversation_parts.conversation_parts`, the `part_type`, `body`, `created_at` and the `author`'s `type` and `name`

A customer's email is the contact's `email` in the `/contacts` list, or the one on the conversation's own contact entry when the list lacks that contact.

A ticket or conversation whose first contact has no email is `leave`, reason "no customer email", and its parts stay unread. Any other ticket is `move`. Any other conversation is `move` when a part that holds text has `author.type` `admin`, and otherwise `leave`, reason "no teammate took part", so its fate is fixed when its parts are read.

A ticket or conversation becomes `chatbase_import_tickets` input:

- `externalId` is its `id`, prefixed `ticket-` or `conversation-`.
- `subject` is the ticket's `_default_title_`, or the conversation's `source.subject` without its HTML tags. With none, the first 80 characters of its first message.
- `createdAt` is `created_at` as an ISO time.
- `statusCategory`, for a ticket: `submitted` is `new`, `in_progress` is `on_you`, `waiting_on_customer` is `on_customer`, `resolved` is `closed`. For a conversation: `open` is `on_you`, `snoozed` is `on_hold`, `closed` is `closed`.
- `customer` is the first contact's `email` and `name`, the name decoded as a contact's is. `contactExternalId` is that contact's contact key when its `role` is `user`, and absent for a lead or a contact the list lacks.
- `tags` are the tag names it carries. Past 19, the rest stay off and the line says so.
- `messages` are the `source`, when its `body` holds text, then the parts in order. A part that holds text becomes one message with the part's `created_at`, and a part with none is dropped. A `channel_and_reply_time_expectation` part is Intercom's own notice and is dropped as well. The `source` message takes the record's `created_at`.
- A message's `role` comes from its `author.type`. `user` or `lead` is `customer`. `admin` is `agent`, or `note` when `part_type` is `note`. `bot` is `ai`, or `note` when `part_type` is `note`. A `source` whose author is `admin` while its `delivered_as` is `customer_initiated` is Fin's greeting, so it is `ai`.
- `authorName` is the author's `name`. With none, "Customer", "Teammate" or "AI", by role.
- A ticket with no message takes its `_default_description_`, read from `/tickets/{id}`, as its one message, at the ticket's `created_at`: `customer` under the customer's name, or `note` under "Teammate" when its `category` is `Back-office`. With no description either, the ticket is `leave`, reason "empty".
