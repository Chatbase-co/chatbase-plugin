---
name: zendesk-to-chatbase
description: Moves a support team from Zendesk to Chatbase. Brings the help center, and on request the tags, contacts, macros and tickets.
disable-model-invocation: true
---

# Zendesk to Chatbase

The vendor skill for Zendesk, read by switch-to-chatbase. A switch reads Zendesk through Zendesk's REST API with `curl`, signed in by an OAuth access token that only reads. The token and the client secret behind it live in two curl config files on the user's machine, which the user never has to touch, and every read passes the token's file with `-K`. This is the only way a switch reaches Zendesk, even when the assistant has a Zendesk connector or MCP.

Load `switch-to-chatbase` now and run it, with this skill as the vendor skill for Zendesk. Its step 1 is done, because this skill is already loaded.

## The docs

Write every read from these, not from memory:

- Sign-in and OAuth: `https://developer.zendesk.com/api-reference/introduction/security-and-auth/`, `https://developer.zendesk.com/api-reference/ticketing/oauth/grant_type_tokens/` and `https://support.zendesk.com/hc/en-us/articles/4408845965210`.
- Paging and rate limits: `https://developer.zendesk.com/api-reference/introduction/pagination/` and `https://developer.zendesk.com/api-reference/introduction/rate-limits/`.
- Help center: `https://developer.zendesk.com/api-reference/help_center/help-center-api/articles/`.
- Tickets: `https://developer.zendesk.com/api-reference/ticketing/ticket-management/incremental_exports/`, `https://developer.zendesk.com/api-reference/ticketing/tickets/tickets/` and `https://developer.zendesk.com/api-reference/ticketing/tickets/ticket_comments/`.
- Users, organizations, tags and macros: `https://developer.zendesk.com/api-reference/ticketing/users/users/`, `https://developer.zendesk.com/api-reference/ticketing/organizations/organizations/`, `https://developer.zendesk.com/api-reference/ticketing/ticket-management/tags/`, `https://developer.zendesk.com/api-reference/ticketing/business-rules/macros/` and `https://developer.zendesk.com/documentation/ticketing/reference-guides/actions-reference/`.
- Via types and placeholders: `https://developer.zendesk.com/documentation/ticketing/reference-guides/via-types/` and `https://support.zendesk.com/hc/en-us/articles/4408886858138`.

The paths and field names below come from version 2 of Zendesk's API, the paths under `/api/v2`, as its docs stood on December 16, 2026. Where the docs differ, the docs win. When a tool here opens web pages, read an endpoint's page when its answer differs from what this skill gives. The rules of this skill hold either way.

## Rules for every read

- Zendesk is **read-only**. A switch sends the `GET`s this skill names and no other request, apart from the one `POST` to `/oauth/tokens` that mints its own access token. Nothing in Zendesk is written, changed or deleted.
- Every read is `curl -sS -g -K ~/.chatbase-switch/zendesk.curl "https://<subdomain>.zendesk.com<path>"`, piped into `jq` or `node` so that only the fields a kind's section names are printed. `-g` is there because Zendesk's paging parameters hold square brackets.
- To see a read's status, end the command with `-w '%{stderr}%{http_code} %header{retry-after}\n'`. The body still goes to `jq`.
- Lists are paged. Send `page[size]=100`, then read the address in `links.next` for as long as `meta.has_more` is true. Read every page, unless a section asks for one. The exports under `/api/v2/incremental` page their own way, given in their sections.
- An email address stays out of the conversation, except the contact and ticket emails the Helpdesk branch carries in its calls.
- A switch reads the account's setup. Tags, organizations, users, macros, teammates and tickets are read only by the Helpdesk branch, under "Helpdesk kinds" below.
- `429` means a rate limit is reached. Wait the seconds `Retry-After` gives, or a minute when the status line shows none, and run the read again. The account's limit is 200 to 2,500 requests a minute by plan, and the exports under `/api/v2/incremental` take 10 a minute.
- `401` means the access token is missing, expired or revoked. Run the mint line of "Connect" once and the read again. A second `401` sends the switch back to step 3 of "Connect".
- `403` means the token may not read that kind. The kind gets one `leave` line, reason "the token may not read it", and the switch carries on. The exports under `/api/v2/incremental` are for admins only, so on them a `403` also means that the user who made the OAuth client is not an admin.

## The credential

Zendesk no longer lets an account create an API token, and every API token stops working on April 30, 2027. So a switch signs in with an OAuth access token, minted by the client credentials grant from an OAuth client the user makes for it. The token acts as the admin who made the client, and its `read` scope lets it send `GET`s only.

- `~/.chatbase-switch/zendesk-client.curl` holds the client's secret. The box line of "Connect" writes it, from what the user types into a box on their own screen.
- `~/.chatbase-switch/zendesk.curl` holds the access token. The mint line writes it, straight from Zendesk's answer, and prints nothing of it.
- On Windows the files are `$HOME\.chatbase-switch\zendesk-client.curl` and `$HOME\.chatbase-switch\zendesk.curl`, used with `curl.exe`.
- The secret and the token never enter the conversation. Never ask the user to paste either one into a message, and never print one.
- Never open, print, copy or edit either file. To see whether one changed, read its time of last change and nothing more.
- No command carries `-v`, `--verbose`, `--trace`, `--trace-ascii`, `-i` or a `--config` that points anywhere else.
- A secret or token that was pasted into the conversation anyway is no longer safe. Have the user delete the OAuth client in Zendesk and make a new one.
- An access token lasts two days at most. The secret mints the next one, so the user signs in once.
- The report's Next list tells the user to delete both files and to delete the OAuth client `switch_chatbase` in Zendesk once the switch is done.

## Connect

A switch from Zendesk needs a tool that runs commands on the user's machine, with `curl` and either `jq` or `node`. With any missing, say so and end the switch.

The user makes the OAuth client and types its secret into a box. Do everything else here yourself, and give the user no command to run.

1. **Ask for the subdomain.** It is the first part of the account's address, `<subdomain>.zendesk.com`, and no secret. Ask for it once if the user has not given it, and keep it for the plan, which names the account the switch reads.
2. **Look for a sign-in.** `[ -s ~/.chatbase-switch/zendesk.curl ]`, then the check of step 5. With `200`, go to step 5. With `401` while `zendesk-client.curl` is there, run the mint line and the check again.
3. **Hand the OAuth client to the user.** End the turn with this message, every part of it, in the user's language. It is the whole of your answer, written out in full even when the app also shows a summary box or a button.

    > Zendesk needs one thing from you: an OAuth client that lets me read. It takes a minute, and you need to be an admin.
    >
    > 1. Open `https://<subdomain>.zendesk.com/admin/apps-integrations/apis/zendesk-api/oauth_clients`. If that does not open the list of OAuth clients, go to Admin Center > Apps and integrations > APIs > OAuth clients.
    > 2. Click Add OAuth client. Name it Chatbase switch and give it the identifier `switch_chatbase`.
    > 3. Set Client kind to **Confidential**. Zendesk starts on Public, and a Public client cannot sign in this way.
    > 4. Under Scopes choose `read` and nothing else, then click Save.
    > 5. Zendesk now shows the client's secret, in full only this once. Copy all of it, then tell me it is copied.
    >
    > I then open a small box on your screen for you to paste it into. Do not paste it here.

    Wait for the user's answer. Start no command that waits in the background: the user may have a question first.

    When the user gave the client another identifier, use that identifier in the box line in place of `switch_chatbase`. It is no secret.
4. **Take the secret and mint the token.** When the user says the secret is copied, run the box line yourself, with a time limit of ten minutes. It opens a box with a hidden field on the user's screen and writes what they paste there into the client's file. Tell them in one line that the box is open, and that it may sit behind another window.

    On a Mac:

    `mkdir -p ~/.chatbase-switch && (umask 077; s=$(osascript -e 'text returned of (display dialog "Paste the secret of the Zendesk OAuth client switch_chatbase" default answer "" with hidden answer with title "Chatbase switch" giving up after 540)' 2>/dev/null); case "$s" in ""|*[[:space:]]*) echo "no secret entered";; *) if [ ${#s} -ge 20 ]; then printf 'data = "grant_type=client_credentials"\ndata = "scope=read"\ndata = "expires_in=172800"\ndata-urlencode = "client_id=%s"\ndata-urlencode = "client_secret=%s"\n' "switch_chatbase" "$s" > ~/.chatbase-switch/zendesk-client.curl && echo written; else echo "too short for a secret: ${#s} characters"; fi;; esac)`

    It prints `written`, `no secret entered` or the count of characters, and never the secret. On Linux, `s=$(zenity --password --title="Chatbase switch" 2>/dev/null || kdialog --password "Paste the secret of the Zendesk OAuth client")` fills `s` in its place. In PowerShell, `Get-Credential -UserName switch_chatbase -Message "Paste the secret of the Zendesk OAuth client as the password"` opens the box, its `GetNetworkCredential().Password` is the secret, and `Set-Content` writes the same five lines.

    Where no box can open, as on a machine reached over SSH, the line takes the secret from the clipboard: `$(pbpaste)`, `$(wl-paste)`, `$(xclip -selection clipboard -o)` or `(Get-Clipboard)` in place of the box. Run it yourself, as soon as the user says the secret is copied.

    - `no secret entered`: the box was closed or left empty. Ask whether to open it again.
    - `too short for a secret`: something else was pasted, often the identifier. Say so, with the count, and open the box again when the user has copied the secret.

    Then run the mint line, and the check of step 5 only when the mint line printed nothing:

    `(umask 077; curl -sS -K ~/.chatbase-switch/zendesk-client.curl "https://<subdomain>.zendesk.com/oauth/tokens" | jq -r 'if .access_token then "header = \"Authorization: Bearer \(.access_token)\"" else "\(.error) \(.error_description)\n" | halt_error end' > ~/.chatbase-switch/zendesk.curl)`

    It asks Zendesk for an access token and writes the token's file. It prints nothing when it works, and Zendesk's error when it does not. With `node` in place of `jq`, write the same filter, which prints the `header` line and nothing else.

    When the mint line prints an error, stop there and tell the user what Zendesk said and the one thing to change. All of it is on the client they already made, so never ask for a second client with the same identifier.

    - `unauthorized_client`: the client's kind is Public. The user opens the client, sets Client kind to Confidential and saves. Then run the mint line again. The secret in the file still holds.
    - `invalid_client`: Zendesk turned down the identifier or the secret, and does not say which. Ask what the Identifier column of the OAuth clients list shows for the client. When it is not what the file was written with, run the box line again with that identifier. When it matches, the secret is wrong: the user makes a new secret on that client, or deletes the client and adds it again, and you open the box again.
    - `invalid_scope`: the client's Scopes do not hold `read`. The user adds it and says so.

    Run the mint line again only after something changed. When the user says "try again" and names no change, read the time of last change of `zendesk-client.curl`. When it is older than the last try, say that the file still holds what Zendesk turned down, and ask what they changed in Zendesk.
5. **Check.** `curl -sS -g -K ~/.chatbase-switch/zendesk.curl -o /dev/null -w '%{http_code}' "https://<subdomain>.zendesk.com/api/v2/groups?page[size]=1"` prints `200` when Zendesk takes the token. Then `/api/v2/users/me`, printing `.user.role` and nothing else. `/api/v2/users/me` answers `200` to anyone, with the role `end-user`, so it proves nothing by itself.
    - The first read prints `401`: Zendesk turned the token down. Run the mint line once more, and go back to step 3 when it prints `401` again.
    - The role is not `admin`: the ticket export is closed to this token. Say so, and that an admin has to make the OAuth client, and go back to step 3.

Done when the first read prints `200` and the role reads `admin`.

## Kinds and their fates

Each section names its read as an API path.

When taking stock ends with no `move` line, the switch ends at the plan: it creates no agent, since an empty one only fills an agent slot. The plan then lists what gives the switch something to move: the addresses of the AI agent's websites, its instructions, procedures or actions pasted in, or the Helpdesk branch.

### Help center articles

`/api/v2/help_center/articles` with `include=translations` lists every article. Print each one's `id`, `title`, `draft`, `locale`, `source_locale` and `user_segment_id`, and the `locale` of each of its translations. Then `/api/v2/help_center/articles/{id}` for each article that moves, up to five at a time, printing its `title` and `body`. When the article's `locale` is not its `source_locale`, read `/api/v2/help_center/{source_locale}/articles/{id}` in its place.

One line per article, with the first fate that fits.

- `draft` is true: `leave`, reason "draft".
- `user_segment_id` holds an id: `leave`, reason "restricted to a user segment". Such an article is not open to everyone in Zendesk. The plan gives their count and says that the user may ask for them to move.
- Any other article: `move`, as one text source.
- Each translation whose `locale` is not `source_locale`: `leave`, reason "translation".

The body arrives as HTML in `body` and moves **verbatim** as Markdown: every word, in its order. Headings keep their level, so an `<h2>` is `##`. Lists, tables, links, code blocks, bold and italic stay what they are. Decode HTML entities. Images and videos stay out, with their count noted on the article's line.

A `404` means the account has no help center: "none found". An account with several brands has one help center per brand, each read at that brand's own subdomain. A switch reads the one at the subdomain the user gave, and the plan says so.

### Other knowledge of the AI agent

Zendesk's AI agents may also answer from files and other content added in their own settings. Zendesk's docs show no API read for these. One `leave` line, reason "no API read in Zendesk".

### Synced websites

The websites an AI agent crawls are part of the same settings, with no API read. One `leave` line, reason "no API read in Zendesk". The line also says that the user may give the address of each website the AI agent uses as a source. Each address given gets a `move` line.

### The AI agent's instructions

The instructions and persona of a Zendesk AI agent are set in Admin Center and in the AI agents workspace. Zendesk's docs show no API read and no export for them. One `leave` line, reason "no API read in Zendesk". The line also says that the user may paste the instructions. Pasted instructions get a `move` line and become the instructions of the agent's Chat Bubble.

### The AI agent's procedures

Procedures, flows and use cases have no API read and no export either. One `leave` line, reason "no API read in Zendesk". The line also says that the user may paste a procedure's text. Each one pasted gets a `move` line and becomes a Chatbase Procedure: its title is the name, what starts it is the trigger, and its steps go over in order. A step that calls an action or an API mentions a Custom Action named for what it does. A step that hands the conversation to a teammate or a group mentions the Create ticket Action.

### The AI agent's actions

The actions and API integrations an AI agent calls have no API read. One `leave` line, reason "no API read in Zendesk". The line also says that the user may describe an action: its name, what it is for, its method, its address and its inputs, and never a header's value or a key. Each one described gets a `move` line and becomes a Chatbase Custom Action.

Drafting the Action:

- `whenToUse` is what the user said the action is for. With nothing said, write one sentence from its name and inputs, and note it on the line.
- The address is the part before the `?`, without a sign-in name and password in front of its host. The method is the one given, in capital letters.
- A query parameter becomes a parameter when its value is a `{{...}}` placeholder or holds no secret. Any other stays out.
- Each input becomes an input of type `text`, `number`, `boolean`, `date` or `email`, with a description that says what the value is.
- An input that asks for a Zendesk id, such as a ticket id, has no match in Chatbase. Keep it as an input and note it on the line.

On the line, note what the user enters in Chatbase by hand: a value for each header, each query parameter left out with its value, and the response fields to select once the Action's test has run in the dashboard.

### The AI agent's name

No API read gives the AI agent's name. One `leave` line, reason "no API read in Zendesk". The user sets the Chat Bubble's display name in the dashboard.

## Helpdesk kinds

Read by the Helpdesk branch, in this order. Each section names the fields to print. A manifest line holds an id and no name, email or text. Field names come from the API reference, and its page wins where an answer differs from this skill.

### Tags

`/api/v2/tags` lists up to the 20,000 most used tags of the last 60 days, each with a `name` and a `count`. A Zendesk tag has no id, so its `name` is the id on its line. Every tag is `move`. A tag outside that list still moves with the tickets that carry it.

### Companies and contacts

`/api/v2/organizations` first: print each one's `id`, `external_id` and `name`, and keep them to look up a contact's company. An organization is `move` when a `move` contact names it, and otherwise `leave`, reason "no contact that moves". Then `/api/v2/users` with `role=end-user` lists the customers: print `id`, `external_id`, `email`, `name`, `phone`, `organization_id`, `active` and `user_fields`.

- `active` is true: `move`, as a contact.
- `active` is false: `leave`, reason "deleted in Zendesk".

The **contact key** is `external_id`, or the user's own `id` when `external_id` is empty. Keep it beside each user's `id`: tickets name a customer by `id`.

A contact becomes `chatbase_import_contacts` input:

- `externalId` is the contact key. `name`, `email` and `phone` carry over.
- `company` is the `name` of the organization under `organization_id`, and `companyExternalId` its `external_id`, or its `id` when `external_id` is empty.
- `customAttributes` is `user_fields` as it is, without the empty values.
- `emailRevoked` is left out. The user record has no field for it.

### Macros

`/api/v2/macros` lists every macro. Print each one's `id`, `title` and `active`, and of its `actions` the `field` and `value` of the entries whose `field` is `comment_value_html`, `comment_value`, `comment_mode_is_public` or `current_tags`, and the `field` alone of every other entry.

- `active` is false: `leave`, reason "inactive in Zendesk".
- No `comment_value_html` and no `comment_value` that holds text: `leave`, reason "no reply text".
- Any other macro: `move`.

A macro becomes `chatbase_create_macros` input:

- `name` is the `title`.
- `body` is the `comment_value_html` value as it is. With none, it is the `comment_value` text with each line as a `<p>`. A `comment_value` may be a list of two, a channel such as `channel:all` and the text: the text is the second.
- Placeholders are Liquid, in double curly braces. `{{ticket.requester.name}}` is `{{customer.name}}`, `{{ticket.requester.first_name}}` is `{{customer.first_name}}` and `{{ticket.requester.email}}` is `{{customer.email}}`. `{{current_user.name}}` and `{{ticket.assignee.name}}` are `{{human_agent.name}}`, and `{{current_user.first_name}}` and `{{ticket.assignee.first_name}}` are `{{human_agent.first_name}}`. `{{ticket.id}}` is `{{ticket.number}}`.
- Any other placeholder, and any `{% ... %}` logic, has no match. Write what it stands for in words, and note it on the macro's line.
- An `<img>` stays out, counted on the line.
- A macro whose `comment_mode_is_public` is false wrote an internal note. Note it on the line.
- `tags` are the tags of its `current_tags` action, which Zendesk's actions reference gives as one text with a space between tags. Send only the ones whose tag lines read `moved`, five at most, and note the rest on the line.
- The other actions, such as a status or an assignee the macro set, have no match. Name their fields on the line.

### Teammates

`/api/v2/users` with `role[]=agent&role[]=admin` lists them. Print each one's `id` and `name`. Each teammate is one `leave` line, reason "invited in the Chatbase dashboard". The report lists their names, and gives the `id` of one whose `name` is an email address.

### Tickets and conversations

In Zendesk every conversation is a ticket, whatever its channel, so this kind has tickets only.

`/api/v2/tickets/count` first. Its `count.value` is the count the branch compares with 5,000, and it is approximate.

`/api/v2/incremental/tickets/cursor` with `start_time=<start>` and `exclude_deleted=true` then lists the tickets, 1,000 a page, 10 reads a minute. `<start>` is the Unix time the user chose to read from, or `0` when the branch asked for none. The next page is the same path with `cursor=<after_cursor>` in place of `start_time`, until an answer's `end_of_stream` is true. The export lists the tickets changed since `<start>`, so with a start chosen, a ticket whose `created_at` is earlier gets no line.

Print each ticket's `id`, `created_at`, `status`, `requester_id` and `from_messaging_channel`, and whether its `subject` holds text.

The export leaves out the tickets that only an AI agent handled, whose `support_type` is `ai_agent`. A switch does not ask for them: one `leave` line, with no count, reason "no teammate took part".

A customer's email is the `email` of the user under `requester_id` in the users read above. For a requester that list lacks, `/api/v2/users/show_many` with `ids`, up to 100 ids a read, printing `id`, `email`, `name` and `role`.

Then `/api/v2/tickets/{id}/comments` with `include=users` for each ticket that may move, up to five at a time. Print:

- of every comment, the `id`, `type`, `author_id`, `public`, `plain_body`, `created_at` and `via.channel`
- of every entry under `users`, the `id`, `name` and `role`

When a batch is shaped, `/api/v2/tickets/show_many` with the batch's `ids` gives each ticket's `subject`, `raw_subject` and `tags` again.

A ticket whose requester has no email is `leave`, reason "no customer email", and its comments stay unread. Any other ticket is `move` when a comment that holds text has an author whose `role` is `agent` or `admin`, or when its `status` is `new`, `open`, `pending` or `hold`, since a customer is still waiting on it. Otherwise it is `leave`, reason "no teammate took part", so its fate is fixed when its comments are read.

What the docs let a switch tell apart, and what they do not:

- A comment carries no field that marks it as written by an AI agent. Its author's `role` and its `via.channel` are all a switch has.
- An AI agent that answers email writes its replies as public comments under Zendesk's system user or a user the account chose. When that user is an agent or an admin, the replies read as a teammate's.
- The docs do not say that each message of a messaging or chat conversation comes back as a comment. A ticket whose `from_messaging_channel` is true moves with the comments the read gives, which may hold the transcript as one comment or leave out the AI agent's part. The entries of a `ChatStartedEvent`'s `history` in the ticket audits are not described, so a switch does not read them.
- The plan gives the count of `move` tickets whose `from_messaging_channel` is true, and says this of them.

A ticket becomes `chatbase_import_tickets` input:

- `externalId` is its `id`, prefixed `ticket-`.
- `subject` is `subject`, or `raw_subject` when that is empty. With neither, the first 80 characters of its first message.
- `createdAt` is `created_at`, which is an ISO time already.
- `statusCategory` comes from `status`: `new` is `new`, `open` is `on_you`, `pending` is `on_customer`, `hold` is `on_hold`, and `solved` and `closed` are `closed`. On an account with custom statuses, `status` still holds one of these six, the status's category, so `custom_status_id` stays unread.
- `customer` is the requester's `email` and `name`. `contactExternalId` is the requester's contact key when their `role` is `end-user` and their contact line is `move`, and absent otherwise.
- `tags` are the ticket's `tags`. Past 19, the rest stay off and the line says so.
- `messages` are the comments in order. A comment that holds text becomes one message with its `plain_body`, or its `body` when that is empty, and its `created_at`. A comment with none is dropped.
- A message's `role` comes from its author's `role` under `users`. `end-user` is `customer`. `agent` or `admin` is `agent`, or `note` when `public` is false. A comment whose `via.channel` starts with `answer_bot`, or whose author is no entry under `users`, is `ai`, or `note` when `public` is false.
- `authorName` is the author's `name`. With none, "Customer", "Teammate" or "AI", by role.
- A ticket with no comment that holds text is `leave`, reason "empty".
