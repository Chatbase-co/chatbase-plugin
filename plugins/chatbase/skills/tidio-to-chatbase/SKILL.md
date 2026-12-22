---
name: tidio-to-chatbase
description: Moves a support team from Tidio to Chatbase. Brings the Help Center and Lyro's guidance and data sources, and on request the tags, contacts and tickets.
disable-model-invocation: true
---

# Tidio to Chatbase

The vendor skill for Tidio and its AI agent, Lyro. A switch reads Tidio through Tidio's REST APIs with `curl`: the OpenAPI at `https://api.tidio.com` and, for the text of tickets, the Analytics API at `https://taa.data.tidio.com`. The key pair is the user's, kept in a curl config file on their machine. `curl` with that file is the only way a switch reaches Tidio, even when the assistant has a Tidio connector or MCP.

Load `switch-to-chatbase` now and run it, with this skill as the vendor skill for Tidio. Its step 1 is done, because this skill is already loaded.

## The docs

Write every read from these, not from memory. When a tool here opens web pages, read an endpoint's page before its first use. Each page also comes as Markdown with `.md` after its address, and `https://developers.tidio.com/llms.txt` lists them all.

- Keys, the version header, limits, paging and errors of the OpenAPI: `https://developers.tidio.com/docs/openapi-authorization`, `openapi-versioning`, `openapi-rate-limiting`, `openapi-pagination` and `openapi-errors` under the same address.
- Each OpenAPI endpoint: `https://developers.tidio.com/reference/` plus `get_project`, `get_help-center-sites`, `get_help-center-sites-siteid-articles`, `get_help-center-articles-articleid`, `get_lyro-data-sources`, `get_lyro-guidances`, `get_lyro-audiences`, `get_lyro-tone-of-voice`, `get_lyro-guidance-settings`, `get_lyro-handoff`, `get_lyro-handoff-messages`, `get_lyro-handoff-excluded-audiences`, `get_lyro-handoff-actions`, `get_tickets-tags`, `get_contacts`, `get_contacts-contactid-messages`, `get_operators` and `get_tickets`.
- The Analytics API: `https://developers.tidio.com/docs/enable-analytics-api`, `data-availability`, `query-syntax`, `pagination`, `rate-limiting` and `errors` under `/docs/`, and `get_ticket-details`, `get_ticket-message-details` and `get_agent-details` under `/reference/`.

The paths and field names below come from version 1 of the Tidio OpenAPI and from the Analytics API as documented on December 16, 2026. Where the docs differ, the docs win. The rules of this skill hold either way.

## Rules for every read

- Tidio is **read-only**. A switch runs the reads this skill names, each a `GET`, and no other. Tidio has no read-only key: the same key pair can write and delete. So no command carries `-X`, `-d`, `--data`, `--json`, `-F` or `-T`.
- An OpenAPI read has this shape: `curl -sS -K ~/.chatbase-switch/tidio.curl -H 'Accept: application/json; version=1' -w '%{stderr}%{http_code} %header{retry-after}\n' 'https://api.tidio.com/<path>' | jq '<filter>'`. Tidio refuses a read without that `Accept` header with `406`. The `-w` part prints the status and the wait time beside the answer, not into it.
- An Analytics read has the same shape without the `Accept` header, against `https://taa.data.tidio.com`. Its filters are PostgREST's, `?column=operator.value`. Every Analytics read sends a numeric `limit` of 500 at most, a `select` with the columns it prints and an `order`, because a read without a limit times out after 25 seconds with `408`.
- Print only the fields a kind's section names, through `jq`, or `node` where `jq` is missing. A failed OpenAPI read answers `{"errors":[{"code":...,"message":...}]}`: have the filter print `errors` when it is there. An email address stays out of the conversation, except the contact and ticket emails the Helpdesk branch carries in its calls.
- OpenAPI lists are paged by cursor. The next page is the same read with `cursor=` and the `meta.cursor` of the answer, until `meta.cursor` is `null`. Read every page. `/lyro/guidances`, `/lyro/audiences`, `/tickets/tags` and the other settings reads are not paged.
- Tags, contacts, operators, tickets and chats are read only by the Helpdesk branch, under "Helpdesk kinds" below. Departments, contact property definitions, ticket custom fields, viewed pages and products are never read.
- `401`: Tidio turned the key pair down. Go back to step 2 of "Connect".
- `403`, code `api_access_disabled`: API access is off for the project, or the plan lacks that endpoint, as with the Help Center. The kind gets one `leave` line, reason "Tidio refused the read", and the switch carries on.
- `429`, code `too_many_requests`: the per-minute limit, 300 requests on a paid plan and 60 on Free. Wait the seconds `Retry-After` gives and run the read again. Run reads five at a time on a paid plan and one at a time on Free.
- `429`, code `plan_rate_limit_exceeded`: the Free plan's 2,000 requests per 30 days are spent, and `Retry-After` may be days. Do not wait. Reading stops there. What was read keeps its lines, and every kind not read yet gets one `leave` line, reason "Tidio's Free plan request limit reached". The plan says when the limit renews, and that the user asks to continue the switch then, or after upgrading Tidio.
- An Analytics `429` or `408`: wait a few seconds and run the read again, a `408` with a smaller `limit`.

## The key pair

The key pair is a Client ID that starts with `ci_` and a Client Secret that starts with `cs_`. It lives in a curl config file, `~/.chatbase-switch/tidio.curl`, as one `header` line each. The box line of "Connect" writes it, from what the user pastes into two boxes on their own screen. On Windows the file is `$HOME\.chatbase-switch\tidio.curl` and the command is `curl.exe`.

- Neither value enters the conversation. Never ask the user to paste one there, read the clipboard, or open, print, copy or edit the file.
- No command carries `-v`, `--verbose`, `--trace`, `--trace-ascii`, `-i`, or a `-K` or `--config` that points at another file. `-D -` with `-o /dev/null` prints the response's headers only, and is used where this skill says.
- A value that was pasted into the conversation anyway is no longer safe. Have the user disable that key in Tidio and generate a new pair, then open the boxes again.

## Connect

A switch from Tidio needs a tool that runs commands on the user's machine, with `curl` 7.84 or later and `jq` or `node`. With any missing, say so and end the switch.

The user copies the two values and pastes each into a box. Do everything else here yourself, and give the user no command to run.

1. **Look for the file.** `[ -s ~/.chatbase-switch/tidio.curl ] && curl -sS -K ~/.chatbase-switch/tidio.curl -H 'Accept: application/json; version=1' -o /dev/null -w '%{http_code}' https://api.tidio.com/project`. `200` means the key pair works, so go to step 4. No file, or any other code, means the user gives the key pair.
2. **Hand the key pair to the user.** Open the page for them when a command here can: `open` on a Mac, `xdg-open` on Linux or `start` on Windows, followed by `https://www.tidio.com/panel/settings/developer/openApi`. Then end the turn with this message, every part of it, in the user's language. It is the whole of your answer, written out in full even when the app also shows a summary box or a button.

    > Give me read access to Tidio, and I carry on by myself. The keys must not pass through me, so you copy them and paste them into boxes I open.
    >
    > 1. In the Tidio page I opened, go to Developer > Tidio APIs and choose Generate API key. Only the project's owner or an admin sees this section.
    > 2. Keep the page open with the Client ID and the Client Secret on it, and tell me you are there. I then open two small boxes on your screen, one after the other, for you to paste each value into. Do not paste them here.
3. **Take the key pair.** When the user says they are there, run the box line yourself, with a time limit of ten minutes. It opens a box with a hidden field for the Client ID and, once that one closes, a second for the Client Secret, and writes what they paste there into the file. Tell them in one line that the first box is open, that the second follows it, and that a box may sit behind another window.

    `mkdir -p ~/.chatbase-switch && (umask 077; box() { osascript -e "text returned of (display dialog \"$1\" default answer \"\" with hidden answer with title \"Chatbase switch\" giving up after 280)" 2>/dev/null | tr -d '[:space:]'; }; i=$(box "Paste your Tidio Client ID, the value that starts with ci_"); s=$(box "Now paste your Tidio Client Secret, the value that starts with cs_"); case "$i" in ci_?*) :;; "") echo "first box: empty";; *) echo "first box: ${#i} characters, not a Client ID";; esac; case "$s" in cs_?*) :;; "") echo "second box: empty";; ci_*) echo "second box: the Client ID again";; *) echo "second box: ${#s} characters, not a Client Secret";; esac; case "$i|$s" in *\"*) echo "a value holds a quote";; ci_?*\|cs_?*) printf 'header = "X-Tidio-Openapi-Client-Id: %s"\nheader = "X-Tidio-Openapi-Client-Secret: %s"\n' "$i" "$s" > ~/.chatbase-switch/tidio.curl && echo written;; esac)`

    It prints `written`, or what was wrong with a box, and never a value. An empty box was closed, cancelled or left for five minutes. On Linux, `zenity --password --title="Chatbase switch" 2>/dev/null || kdialog --password "$1"` stands in the `box` function where `osascript` does. In PowerShell, `Get-Credential -UserName tidio -Message "Paste your Tidio Client ID as the password"` opens a box, its `GetNetworkCredential().Password` is the value, a second one takes the Client Secret, and `Set-Content -Encoding ascii` writes the same two lines to `$HOME\.chatbase-switch\tidio.curl`.

    With `written`, run the check of step 1. `200`: go on with step 4. `401` means Tidio turned down what was pasted. Say that and no more, since it is all you have seen, then ask them to say when they are ready and open the boxes again. With anything else printed, pass on what it says about the box and open the boxes again when they are ready. With `000` or another code, say so in one line and wait for the user.
4. **Check.** `/project`, printing `project_id` and `status`. Then the same read once more with `-o /dev/null -D -` in place of the pipe, piped into `grep -i '^x-ratelimit'`. An `X-RateLimit-Plan-Remaining` header means the project is on Tidio's Free plan or a free trial: keep its number and the time in `X-RateLimit-Plan-Reset`.

Done when `/project` has returned a `project_id`.

The `project_id` is the workspace's name for the plan, since Tidio's API gives the project no other.

On the Free plan, count the reads the switch needs before the plan: one per list page and one per article that moves, and in the Helpdesk branch one per contact that has an email. When that is more than the requests left, say so in the plan, with how far the switch gets and when the limit renews. The switch reads in the order of the sections below.

The report's Next list ends with two steps for the user: delete `~/.chatbase-switch/tidio.curl`, and disable the key pair in Tidio under Settings > Developer > Tidio APIs.

## Kinds and their fates

Each section names its read as a path on `https://api.tidio.com`.

When taking stock ends with no `move` line, the switch ends at the plan: it creates no agent, since an empty one only fills an agent slot. The plan then lists what gives the switch something to move: Lyro's procedures pasted in, Lyro's actions given in a message, or the Helpdesk branch.

### Help Center articles

`/help-center/sites` lists the project's Help Centers. Print each one's `id`, `name`, `domain` and `status`, and the `language` and `is_primary` of each entry of `languages`. Then `/help-center/sites/{siteId}/articles` for each site, printing each article's `id` and, per entry of `translations`, the `language`, `status`, `visibility`, `title` and `used_by.lyro`. A draft's `title` is null, and its name is in `draft.title`. Then `/help-center/articles/{articleId}` for each article that moves, printing the `title` and `body_html` of the one translation that moves.

One line per translation, with the first fate that fits.

- A language other than the site's primary one: `leave`, reason "translation". An article with no translation in the primary language has its first published one stand in for it.
- `status` is `draft`: `leave`, reason "draft".
- `visibility` is `internal` and `used_by.lyro` is false: `leave`, reason "internal, not used by Lyro".
- The site's `status` is not `published` and `used_by.lyro` is false: `leave`, reason "Help Center not published".
- Any other: `move`, as one text source. A `published_with_changes` translation moves its published version, and its `draft` stays unread.

The body arrives as HTML in `body_html` and moves **verbatim** as Markdown: every word, in its order. Headings keep their level, so an `<h2>` is `##`. Lists, tables, links, code blocks, bold and italic stay what they are. Decode HTML entities. Images and videos stay out, with their count noted on the article's line.

Name the internal articles apart in the plan. They are hidden from visitors, and they move because Lyro answers customers from them.

### Lyro's data sources

`/lyro/data-sources` with `kind=folder` lists the websites, files and imports Lyro learns from. Print each one's `id`, `title`, `type`, `status`, `used_by_lyro` and `source_url`. Then the same path with `kind=qa` lists the question and answer pairs, every page. Have the filter drop each pair whose `parent_id` is a folder of `type` `website`, and print of the rest the `id`, `parent_id`, `title` and `used_by_lyro`, and the `content` of those Lyro uses.

- A pair Lyro uses, with text in `content`: `move`. It moves as an article does, as one text source: `title` is its title and `content` its body, as it is.
- A pair Lyro uses with no text: `leave`, reason "empty".
- The pairs Lyro does not use: one `leave` line with their count, reason "not used by Lyro".
- A pair under a website folder gets no line. It is a page of that website, which Chatbase crawls again.
- A folder of `type` `resource_center` gets no line. It is a Help Center article Lyro uses, and the article moves under "Help Center articles".
- A folder of any other `type` than `website`, such as `pdf_file`, `zendesk_hc` or `external_html`: `leave`, reason "only its question and answer pairs can be read". Its pairs move by the rules above, and the plan names the folder so the user can add the file or site to Chatbase themselves.

### Synced websites

The folders of `type` `website` in the read above.

- `used_by_lyro` is true and `status` is `used`: `move`. Each becomes one Chatbase website source at its `source_url`, which Chatbase crawls again. A crawl stays under its address and may find more or fewer pages than Tidio held.
- `used_by_lyro` is false: `leave`, reason "not used by Lyro".
- Any other `status`: `leave`, reason "not synced in Tidio", with the status.

A switch reads no count of a website's pages.

### Lyro's guidance

`/lyro/guidances` lists every guidance, 100 at most and unpaged. Print each one's `id`, `type`, `name`, `enabled` and `audience_ids`, and the `prompt` of the enabled ones. `/lyro/audiences` gives each audience's `id`, `name` and `type`.

One line per guidance, named by its `name`.

- `enabled` is false: `leave`, reason "switched off in Lyro".
- Any other: `move`. Together their `prompt` texts become the instructions of the agent's Chat Bubble. A guidance whose audiences are all of `type` `custom` stays a rule for the audiences it names.

Four more reads give the settings that apply to every answer. Each gets one `move` line and becomes a sentence of the instructions:

- `/lyro/tone-of-voice`: "Lyro's tone of voice". A `custom_prompt` carries over as it is. A `template` is written in Tidio's words for it: `neutral` is clear, professional and impartial, `friendly` uses contractions and light, positive language, and `formal` is polite and professional, with complete sentences and no contractions.
- `/lyro/guidance-settings`: "Emojis". `use_emojis` says whether the agent may use them.
- `/lyro/handoff`: "Lyro's handoff". The `mode` under `online` and under `offline` says what Lyro does when a visitor asks for a human. `route_to_operator` and `create_ticket` are a hand-off to the team, and `never_route_to_operator` is none. For `custom_action`, `/lyro/handoff/actions` gives the action's `label` and `description`: say in words what it did, and note it on the line. `/lyro/handoff/messages` gives the text Lyro sends in each case. Carry over the ones for the modes in use as the wording of the hand-off.
- `/lyro/handoff/excluded-audiences`: "Audiences Lyro does not answer". With an id in `audience_ids`, the rule is that the agent hands those audiences to the team at once. With none, the line is left out.

Proactive engagement guidances are in no read, so a switch takes none.

### Lyro's procedures

Tidio's API has no read for Lyro's procedures. One `leave` line, reason "Tidio's API has no read for Lyro's procedures". The line also says that the user may paste a procedure's steps from Tidio. Each one pasted gets a `move` line and becomes a Chatbase Procedure: its name is the name, its opening condition the trigger, and its steps the steps. A step that hands over to the team mentions the Create ticket Action, and a step that calls an action mentions a Custom Action named for what it does.

### Lyro's actions

Tidio's API has no read for Lyro's actions or for the Flows that call an API. One `leave` line, reason "Tidio's API has no read for Lyro's actions". The line also says that the user may give an action's name, what it is for, its address, its method and its inputs. Each one given gets a `move` line and becomes a Chatbase Custom Action.

Drafting the Action:

- `whenToUse` is what the user said it is for. With none, write one sentence from its name and inputs, and note it on the line.
- The address is the part before the `?` and the method in capital letters. The body goes over with every text value that holds no `{{...}}` placeholder replaced by `REPLACE_ME`, since some APIs take their key in the body.
- Each query parameter whose value holds a placeholder becomes a parameter, with the placeholder written as `{{name}}`.
- Each input becomes an input, with a description that says what the value is.

On the line, note what the user enters in Chatbase by hand: a value for each header, each query parameter with a fixed value, each body field sent as `REPLACE_ME` with its value, and the response fields to select once the Action's test has run in the dashboard. A header or body value pasted anyway is no longer safe, and stays out of every call.

### Lyro's name

Tidio's API has no read for the name the widget shows for Lyro. One `leave` line, "Lyro's name", reason "Tidio's API has no read for it". The user sets the display name in the Chatbase dashboard.

## Helpdesk kinds

Read by the Helpdesk branch, in this order. `<source>` is `tidio`. Each section names the fields to print. A manifest line holds an id and no name, email or text. Field names come from the API reference, and its page wins where an answer differs from this skill.

### Tags

`/tickets/tags` lists every ticket tag, unpaged. Print each one's `id` and `name`. Every tag is `move`.

### Companies and contacts

Tidio has no companies, so no contact carries one.

`/contacts` lists every contact. Print each one's `id`, `distinct_id`, `first_name`, `last_name`, `email`, `phone`, `language`, `country`, `city`, `email_consent` and `properties`. Every contact is `move`.

The **contact key** is `distinct_id`, or the contact's own `id` when `distinct_id` is empty. Keep it beside each contact's `id`: tickets and chats name a contact by `id`.

A contact becomes `chatbase_import_contacts` input:

- `externalId` is the contact key.
- `name` is `first_name` and `last_name` with a space between, or the one that is there. `email` and `phone` carry over, each left out when empty.
- `customAttributes` holds each entry of `properties` as its `name` and `value`, then `language`, `country` and `city`, without the empty values.
- `emailRevoked` is true when `email_consent` is `unsubscribed`.
- No `company` and no `companyExternalId`.

### Macros

Tidio's API has no read for canned responses. One `leave` line, reason "Tidio's API has no read for canned responses". The report says that the user writes them again as macros in the Chatbase dashboard.

### Teammates

`/operators` lists them. Print each one's `id`, `name` and `active`. Each operator is one `leave` line, reason "invited in the Chatbase dashboard". The report lists their names, marks the ones whose `active` is false, and gives the `id` of one with no `name`. Keep each `id` with its `name` for the chats.

### Tickets and conversations

Tidio holds two kinds: tickets, and the chat each contact has had.

**Tickets.** `/tickets` lists every ticket, without its messages. Print each one's `id`, `subject`, `contact_id`, `contact_email`, `status` and `priority`. Their number is the tickets' count for the plan.

`/tickets/{ticketId}` gives a ticket's messages without their text, so a switch does not read it. The text is in the Analytics API, which is on Tidio's paid plans only and has its own switch in Tidio. Check it once: `https://taa.data.tidio.com/whoami`, printing the status code, and when that is `200`, `/ticket_details?select=ticket_id&order=ticket_id.asc&limit=1`. When `/whoami` is not `200`, or the second read answers `[]` while `/tickets` lists tickets, every ticket is `leave`, reason "Tidio's API gives a ticket's messages without their text". The plan passes on what opens them: on a paid Tidio plan, the owner or an admin switches on Analytics data access under Developer > Tidio APIs, the data arrives the next day at about 10:00 UTC, and the user asks for the tickets again then.

With Analytics answering, three more reads:

- `/ticket_details?select=ticket_id,created_at,tags&order=ticket_id.asc&limit=500`, with `created_at=gte.<start>` when the user chose a date to read from. The next page adds `ticket_id=gt.` and the last `ticket_id` read, until a page holds fewer than 500 rows.
- `/agent_details?select=agent_id,agent_name&order=agent_id.asc&limit=500`, for the names of the operators in the messages.
- Per batch of 25 tickets that may move: `/ticket_message_details?select=ticket_id,ticket_message_id,time_sent,message_type,message_content,actor,agent_id&ticket_id=in.(<ids>)&order=time_sent.asc,ticket_message_id.asc&limit=500`. The next page adds `offset=500`, then `1000` and so on, until a page holds fewer than 500 rows.

Fates, the first that fits:

- No `contact_email`: `leave`, reason "no customer email", and its messages stay unread.
- No row in `ticket_details`: `leave`, reason "not in Tidio's Analytics data". Analytics loads each day the next morning, holds no spam ticket, and leaves out the tickets before the chosen start.
- No message with text: `leave`, reason "empty".
- Any other ticket: `move`.

A ticket becomes `chatbase_import_tickets` input:

- `externalId` is `ticket-` and its `id`.
- `subject` is `subject`. With none, the first 80 characters of its first message.
- `createdAt` is `created_at` from `ticket_details` as a UTC time that ends in `Z`. A time with no zone is UTC, and Chatbase turns down a time that ends in `+00:00`, so write `Z` in its place, here and on every message.
- `statusCategory` comes from `status` in `/tickets`: `open` is `on_you`, `pending` is `on_customer`, `solved` is `closed`.
- `priority` comes from `priority` in `/tickets`: `low`, `normal` and `urgent` carry over. Any other value leaves `priority` out.
- `customer` is `contact_email` and the name of the contact whose `id` is `contact_id`. `contactExternalId` is that contact's contact key, and absent when the contacts list lacks it.
- `tags` are the names in `tags`, a text that holds the ticket's list of tags. Read it as JSON when it parses, and split it at commas when it does not. A value that is a tag's `id` in `/tickets/tags` becomes that tag's `name`. Past 19, the rest stay off and the line says so.
- `messages` are its rows in order, each with `time_sent` as its `createdAt`. A row with no `message_content` is dropped. Content that holds HTML goes over as plain text.
- A message's `role` comes from `actor`. `visitor` is `customer`. `agent` is `agent`. `Lyro AI Agent` is `ai`. `worfklow`, as Tidio spells it, or `workflow` is `ai`. A row whose `message_type` is `internal` is `note`, whatever its actor.
- `authorName` is the customer's name for a `visitor`, the `agent_name` for an `agent_id`, "Lyro" for Lyro and "Workflow" for a workflow. With none, "Customer", "Teammate" or "AI", by role.

**Chats.** Tidio lists no conversations. Its only read is per contact: `/contacts/{contactId}/messages`, every page, for each contact that has an `email`. It costs one read per contact, and the plan says so. Print each message's `author_type`, `author_id`, `message` and `created_at`. The contacts that have an email are the chats' count for the plan and for the branch's question of how far back to read.

One line per contact whose read holds a message, as a chat under the contact's `id`. A contact with no email gets no chat line, since its chat cannot move, and the plan gives their count with the reason "no customer email".

- No message has `author_type` `operator`: `leave`, reason "no teammate took part".
- Its last message is before the date the user chose to read from: `leave`, reason "before the chosen start".
- Any other chat: `move`. Everything the contact wrote and was sent becomes one ticket, because Tidio's API does not say where one conversation ends.

A chat becomes `chatbase_import_tickets` input:

- `externalId` is `chat-` and the contact's `id`.
- `subject` is the first 80 characters of the first message that is kept.
- `createdAt` is that message's `created_at` as a UTC time that ends in `Z`. Tidio ends these times in `+00:00`, which Chatbase turns down, so write `Z` in its place.
- `statusCategory` is `closed`, since Tidio's API gives a chat no status. The plan says that an open chat arrives closed.
- `customer` is the contact's `email` and name, and `contactExternalId` its contact key.
- No `tags`, since Tidio's API gives a chat none.
- `messages` are its messages in order, each with its `created_at`. One with no `message` is dropped. Past 200, keep the newest 200 and note on the line how many older ones stayed behind, since a contact's whole history is one ticket and its latest messages matter most.
- A message's `role` comes from `author_type`: `contact` is `customer`, `operator` is `agent`, and `bot` is `ai`, which covers Lyro and Tidio's Flows alike.
- `authorName` is the customer's name, the `name` of the operator whose `id` is `author_id`, or "Lyro" for a `bot`. With none, "Customer", "Teammate" or "AI", by role.
