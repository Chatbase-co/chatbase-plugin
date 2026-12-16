---
name: ada-to-chatbase
description: Moves a support team from Ada to Chatbase. Brings the AI Agent's knowledge, Persona, Coaching, Playbooks and API tools, and on request what Ada holds of its conversations.
disable-model-invocation: true
---

# Ada to Chatbase

The vendor skill for Ada. Load `switch-to-chatbase` now and run it, with this skill as the vendor skill for Ada. Its step 1 is done, because this skill is already loaded.

A switch reads Ada through Ada's own command-line tool, `adacli`, which you install and the user signs in on their machine with a device login they approve in the Ada dashboard. No API key is involved. The CLI is the only way a switch reaches Ada, even when the assistant has an Ada connector or MCP.

## The docs

Write every command from these, not from memory:

- `adacli <agent> --help` lists the commands this AI Agent has, and `--help` on a command gives its options. Read a command's help before its first use, and go by it.
- `adacli agent-context` prints every command, its options, the exit codes and the error format as JSON, for the release in use. `adacli docs guide` prints the full user guide.
- The CLI's pages: `https://docs.ada.cx/adacli/overview.md`, `https://docs.ada.cx/adacli/getting-started.md`, `https://docs.ada.cx/adacli/output-and-exit-codes.md`, `https://docs.ada.cx/adacli/versioning.md`, and one page per command, listed in `https://docs.ada.cx/adacli/commands/llms.txt`.
- What the kinds are: `https://docs.ada.cx/docs/automation/playbooks/step-reference.md` for a Playbook's steps, `https://docs.ada.cx/docs/knowledge/content-ingestion/web-import.md` for website sources, `https://docs.ada.cx/docs/automation/custom-instructions.md` for Custom Instructions.

The commands and options below come from Ada's adacli documentation as it stood on December 16, 2026. That documentation names no release number, and `adacli --version` gives the release in use. Where the docs or a command's help give a command another shape, go by them. The rules of this skill hold either way.

Ada's docs say of the CLI: "Do not build an integration or a script on adacli. adacli is for a person or an AI assistant that works in a terminal." They add: "Most output comes from the Ada service, so it can change without a new adacli release." The docs give almost no field name of the `--json` output. So this skill names what to read by its meaning, and you learn the field names from each answer, as the next section says.

## Rules for every read

- Ada is **read-only**. A switch runs these commands and no other: `status`, `knowledge list`, `knowledge get`, `knowledge sources list`, `persona show`, `coaching list`, `coaching get`, `playbooks list`, `playbooks get`, `playbooks steps-schema`, `api-tools list`, `api-tools get`, `code-tools list`, `mcp-tools list`, `handoffs list`, `handoffs get`, `handoffs integrations list`, `channels webchat show`, `team list` and `conversations export`. Beside them it runs `--help`, `--version`, `upgrade`, `agent-context` and `docs guide`.
- adacli holds more, among them `snapshot`, `chat`, `loop`, `changesets`, `api-keys`, `session-tracking`, `skills`, `logout` and every command that creates, updates, deletes, sets, enables, disables, configures, connects, syncs, scrapes, imports or tests. All of those stay unrun. `snapshot export` stays out because Ada's docs say its files keep a credential that sits in a header other than `Authorization`, in a URL or in a request body. No command carries `--yes` or `--confirm`.
- Every command names the AI Agent first: `adacli <agent> <command> <subcommand>`. `<agent>` is the address the user gave in "Connect", the same in every command.
- `--json` goes after the command name: `adacli <agent> knowledge list --json`. A failed command writes its error as JSON to standard error and leaves standard output empty.
- Learn an answer's field names before you print any value. Pipe the first answer of each command into `jq -r '[paths | map(if type == "number" then "[]" else tostring end) | join(".")] | unique | .[]'`, which prints the names of the fields and no value. Then write a `jq` filter that prints only what the kind's section names. Use `node` where the machine has no `jq`.
- An email address and a header's value stay out of the conversation, except the customer emails the Helpdesk branch carries in its calls.
- Go by the exit code, since the text of a message can change:
    - `0`: the read is good.
    - `3`: the session has ended. Go back to step 3 of "Connect", then run the read again.
    - `4`: the user's role may not read this. The kind gets one `leave` line, reason "the user's Ada role may not read it", and the switch carries on.
    - `5`: the item is gone. Its line reads `leave`, reason "deleted in Ada".
    - `6`: too many requests. Ada's docs give no number for the limit. Wait a minute and run the read again.
    - `8`: adacli did not reach Ada. Run the read again, up to five times, a few seconds apart.
    - `20`: a read of many pages stopped early, and its output is not complete. Run it again.
    - `21`: nothing in the date range. `22`: an empty read that adacli cannot confirm. Run it once more before you write "none found".
- adacli hides the commands of a feature the AI Agent does not have. A kind whose command is not in `adacli <agent> --help` reads "none found".
- Lists come one page at a time. Read every page, with the paging options the command's help gives.
- Team members and conversations are read only by the Helpdesk branch, under "Helpdesk kinds" below.

## The session

The sign-in is the user's, from the login command to the approval. adacli keeps the session in `~/.adacli/sessions.json`, a plain file. Your part is to watch `adacli <agent> status`.

- Never open, print, copy or edit anything under `~/.adacli`.
- Never run `adacli <agent> login` yourself, and never ask for the user's Ada email or password. No command carries `--email`, `--password`, `--password-stdin` or `--device-code`, and none sets `ADACLI_EMAIL` or `ADACLI_PASSWORD`.
- The answer of `status` may name the user. Send it to `/dev/null` and go by its exit code.
- A session ends after 24 hours without a command, and after 10 days at most, unless the AI Agent sets other timeouts.

## Connect

A switch from Ada needs a tool that runs commands on the user's machine: a Mac, Linux with glibc on x64 or arm64, or Windows on x64. With none, say so and end the switch.

Ask once for the address of the user's Ada dashboard, if they have not given it, such as `https://acme.eu.ada.support/`. It is no secret. adacli takes the address as it is, and it is `<agent>` in every command. A bare handle such as `acme` reaches only an AI Agent in Ada's default region, so use the address.

Do every step here yourself except the sign-in.

1. **Install.** `adacli --version`. When the command is not found, install it yourself and say in one line that you did: `brew install adasupport/tap/adacli` on a Mac, `curl -fsSL https://static.ada.support/adacli/install.sh | sh` on Linux, and in PowerShell on Windows `irm https://static.ada.support/adacli/install.ps1 | iex`. Ada supports only the latest release, so when adacli says a newer one exists, run `adacli upgrade` and then the command it shows.
2. **Look for a sign-in.** `adacli <agent> status >/dev/null 2>&1; echo $?`. `0` means a session is there and adacli reaches the AI Agent, so go to step 5. `3` means there is none. `8` means adacli did not reach Ada: check the address with the user.
3. **Start the wait.** When the tool that runs commands can run one in the background and bring you back when it ends, start this one in the background now: `n=0; until adacli <agent> status >/dev/null 2>&1 || [ $n -ge 180 ]; do sleep 5; n=$((n+1)); done; adacli <agent> status >/dev/null 2>&1; echo $?`. It ends the moment the session is there, or after 15 minutes. It has to run in the background, because your turn ends on the sign-in message while it runs.
4. **Hand the sign-in to the user.** End the turn with this message, every part of it, in the user's language. It is the whole of your answer, written out in full even when the app also shows a summary box or a button.

    > Sign in to Ada, and I carry on by myself. Both steps are yours, because the approval comes from your own Ada account.
    >
    > 1. Run this line: `adacli <agent> login`. It shows a code and a web address, and tries to open the address in your browser.
    > 2. On that page, sign in to the Ada dashboard as you always do. On "Authorize adacli on this machine?", check that the code on the page is the code in your terminal, select the confirmation check box and click Approve. The code lasts 10 minutes.
    >
    > adacli may offer to install its own skills for your assistant. The switch does not need them. adacli also sends Ada usage data for each command: your email and name, the command's name and whether it worked, never its output.
    >
    > I am watching for the sign-in and go on as soon as it lands. You do not need to reply.

    Put the user's address in place of `<agent>`. Where the assistant's prompt box runs a line as a command, as a line that starts with `!` does in Claude Code, give the line in that form, such as `! adacli https://acme.eu.ada.support/ login`, and say that they type it into the message box. Anywhere else, say that they run it in their own terminal.

    With no wait running, the message's last line asks them to say when they have signed in.

    When the wait brings you back with `0`, or the user says they have signed in, go on with step 5. When the wait ends with any other code, say so in one line and wait for the user. A code that ran out is no failure: they run the line again.

    An account with SSO or two-factor sign-in works with this login and with no other.
5. **Check.** `adacli <agent> status >/dev/null 2>&1; echo $?` prints `0`. Then `adacli <agent> playbooks list --json | jq '.playbooks | length'` prints a number, which proves a read. When the AI Agent has no `playbooks` command, use `knowledge list --json` and print the names of its fields.

Done when `status` exits with `0` and the read has printed.

The address of the AI Agent, without `https://`, is the name of the workspace the switch reads. Keep it for the plan.

## Kinds and their fates

Each section names its commands without `adacli <agent>` in front. Each `list` and `get` runs with `--json`.

When taking stock ends with no `move` line, the switch ends at the plan: it creates no agent, since an empty one only fills an agent slot. The plan then lists what gives the switch something to move: the Custom Instructions pasted in, or the Helpdesk branch.

### Knowledge articles

`knowledge list` lists every article. Print each one's id and title, whether it is active, its language, and the id or name of the Knowledge source it came from. Then `knowledge get <id>` for each article that moves, up to five at a time, printing its title and body.

- Active, and not from a website source that moves under "Synced websites": `move`, as one text source.
- Active, and from a website source that moves: no line. Its website moves, and Chatbase reads the page again.
- Not active: `leave`, reason "not active in Ada". A draft is an article that is not active.

Ada keeps one language per article and no translated copies, so each active article moves in the language it has.

The body moves **verbatim** as Markdown: every word, in its order. Images and videos stay out, with their count noted on the article's line. When the body is HTML, turn it into Markdown by the same rule. Headings keep their level, so an `<h2>` is `##`. Lists, tables, links, code blocks, bold and italic stay what they are. Decode HTML entities.

An AI Agent holds up to 50,000 articles by default, and a `get` runs once per article. Say the count in the plan.

### Synced websites

`knowledge sources list` lists the Knowledge sources. Print each one's id, name and kind, and for a website import its addresses and its excluded paths.

- A website import that starts from one address: `move`. It becomes one Chatbase website source, which Chatbase crawls again from the same address. A crawl stays under its address and may find more or fewer pages than Ada held. Its excluded paths go on the line, for the report, since the user sets them again under Exclude paths in the dashboard.
- A website import that lists several single pages: no line. Its active articles move as articles.
- Any other source, such as a helpdesk's knowledge base or a Knowledge API source: no line. Its active articles move as articles.

The number of active articles a website source holds, counted from `knowledge list`, is how many pages Ada held for it. It goes on the websites' row of the plan and beside the crawl counts in the report.

### The Persona

`persona show` prints the Persona: personality, company description, message length, time zone, emoji use, and the manners Ada switches on or off, such as asking for more help, offering a human agent only after other options, leaving out customers' personal details and not talking about competitors. Print each setting, and of the contact details only the mode, not the phone numbers and addresses it lists.

One line, "Persona": `move`. Write each setting as one rule in words, and together they open the instructions of the agent's Chat Bubble. With an approved list of contact details, the line says that the user adds those details to the instructions by hand.

### Custom Instructions

The documented commands list none for Custom Instructions. Read `adacli <agent> --help`. When it has a command for them, read that command's help and run its `list` and `get`, printing each one's id, title, text, whether it is live, and its audience.

- Live: `move`. Its text becomes a rule in the Chat Bubble's instructions. One with an audience stays a rule for that audience.
- Not live: `leave`, reason "not live in Ada". Use nothing of it but its title.

With no such command, one `leave` line, reason "adacli has no command that lists them". The plan says that the user may paste them from the dashboard, under Config > AI AGENT > Settings, on the Custom instructions tab. Each one pasted gets a `move` line.

### Coaching

`coaching list` lists the coaching items, and `coaching get <id>` shows one. Print each one's id, type, module, intent, text and status. An item points at a past conversation: print nothing of that conversation.

- Live: `move`. It becomes one rule in the Chat Bubble's instructions, written as "When" and its intent, then its text. One with availability rules stays a rule for the end users those rules name, and the line notes it.
- Not live: `leave`, reason "not live in Ada".

The instructions hold 30,000 characters. Fill them in this order: the Persona, the Custom Instructions, the hand-off rules from "Handoffs" below, then the coaching items in the order listed. A coaching item that no longer fits is `leave`, reason "no room in the Chat Bubble's instructions", and the report lists the count.

### Playbooks

`playbooks list` lists them: its answer holds `playbooks`, each with a `name` and an `is_active`. Print each one's id, `name` and `is_active`. Then `playbooks get <id> --content` for each active one, which adds its Markdown for a v1 Playbook or its step tree for a v2 Playbook. `playbooks steps-schema` prints the v2 step format: read it once before the first v2 Playbook.

- `is_active` is true: `move`. Each becomes a Chatbase Procedure.
- Any other: `leave`, reason "not active in Ada". Use nothing of it but its name.

Reading a Playbook:

- Its name is the name. Ada allows 128 characters and Chatbase 100, so a longer one is cut and the line says so. Its description, which says when the Playbook runs, is the trigger, cut to 500 characters.
- A v1 Playbook is Markdown: each instruction in it is an instruction step, and a condition with its outcomes is a branch.
- A v2 Playbook has sections, read in order, and General Guidelines, which become the first instruction steps.
- `SEND` is an instruction step that says what to tell the customer. A fixed message keeps its words.
- `ASK` is an instruction step that asks the customer for the value.
- `IF/ELSE` is a branch. Fold a nested group of conditions into one condition.
- `RUN` with an API tool mentions the Custom Action that tool becomes. For an API tool with no `move` line, a Custom Action named after it.
- `RUN` with a Handoff hands the conversation to a person: the Create ticket Action.
- `RUN` with a linked Playbook stands for that Playbook, so put its steps in its place.
- `RUN` with a Code tool or an MCP tool: a Custom Action named for what it does.
- `RUN` with Exit ends the Procedure there.
- `NOTE` never runs and is dropped.

`SET`, `GO TO`, a `RUN` with Clear authentication, CSAT survey or End call, and a variable named in a step have no match in Chatbase. Say in the step what each did, in words, and note it on the Playbook's line. Availability rules on a Playbook go on its line too, for the report.

### API tools

`api-tools list` lists every API tool. Print each one's id, name and description, and whether it is on. Then `api-tools get <id>` for each one that is on, up to five at a time, printing:

- its name, description and method
- of its URL, the part before the `?`, without a sign-in name and password in front of its host
- the name of each query parameter after the `?`, with its value only when the value holds a `{{...}}` placeholder
- the name of each request header, never its value
- its body, with every text value that holds no `{{...}}` placeholder replaced by `REPLACE_ME`, since some APIs take their key in the body
- each input's name, type and description
- each output's name and key, and whether the AI Agent may see it
- whether it uses a token Ada keeps for it

Fates:

- On: `move`. Each becomes a Chatbase Custom Action.
- Off: one `leave` line with their count, reason "switched off in Ada".

Drafting the Action:

- `whenToUse` is the description. With none, write one sentence from the tool's name and inputs, and note it on the tool's line.
- The address is the printed part of the URL, the method is the tool's method in capital letters, and the printed body goes over as it is. Ada writes a placeholder as `{{order_id}}`, as Chatbase does.
- Each query parameter printed with its value becomes a parameter.
- Each input becomes an input. `text` is `text`, `number` is `number` and `boolean` is `boolean`. `list` and `dict` have no match: the input is `text`, its description says which shape to give, and the line notes it. With no description, write one from its name.

On the tool's line, note what the user enters in Chatbase by hand:

- a value for each header
- each query parameter printed without its value, and each body field printed as `REPLACE_ME`, with its value
- when the tool uses a token Ada keeps, the header that carries it
- the response fields to select once the Action's test has run in the dashboard. Chatbase fills them from a test call only, and a switch makes none, so the Action stays incomplete until the user selects them. An output's key is a JMESPath expression on the response body: name the keys of the outputs the AI Agent may see.

### Code tools and MCP tools

`code-tools list` and `mcp-tools list` give their counts. Print each one's id and name, and nothing of a Code tool's source.

- Code tools: one `leave` line with their count, reason "runs Python inside Ada".
- MCP tools: one `leave` line with the count of connections, reason "a Chatbase Custom Action calls an HTTP address, not an MCP server".

### Handoffs

`handoffs list` lists them, and `handoffs get <id>` shows one. Print each one's id, name and description, and whether it is live. Print nothing of its blocks, which may hold a request with its headers. `handoffs integrations list` names the helpdesks Ada hands over to: print each one's name and whether it is configured and on.

- A live handoff: `move`. Its description, which tells the AI Agent when to hand off, becomes a hand-off rule in the Chat Bubble's instructions. Where a Playbook runs it, the Procedure mentions the Create ticket Action.
- A handoff that is not live: `leave`, reason "not live in Ada".
- Each integration that is on: `leave`, reason "a connection to another helpdesk, set up in the Chatbase dashboard". The report names it, because that helpdesk is where the team's tickets are.

### The AI Agent's name

`channels webchat show` prints the chat's appearance settings. Print the Agent name, which is the name in the header of the chat window, and nothing else.

One line, "Agent name":

- Empty, or a name of Ada's own such as "Ada": `leave`, reason "Ada's own name for its agent".
- Any other name: `move`. It becomes the display name of the agent's Chat Bubble.

## Helpdesk kinds

Read by the Helpdesk branch, in this order. `<source>` is `ada`. A manifest line holds an id and no name, email or text.

Ada is an AI Agent with no helpdesk of its own. It hands a conversation to another helpdesk, and that helpdesk holds the tickets, the macros and the customer list. Say so in the Helpdesk plan, and name the integrations that are on.

### Tags

Ada has no ticket tags. "None found".

### Companies and contacts

Ada has no companies. adacli has no command that lists end users, so contacts get one `leave` line, reason "adacli has no command that lists end users". A ticket that moves carries its customer's email and name, and Chatbase finds or adds the customer by email.

### Macros

Ada has no macros or saved replies. "None found".

### Team members

`team list` lists the people who can use the Ada dashboard. Print each one's id, name and role, never the email. Each one is one `leave` line, reason "invited in the Chatbase dashboard". The report lists their names, and gives the id of one whose name is an email address. They are the people who build the AI Agent, and may not be the ones who answer customers.

### Conversations

Ada has no tickets. `conversations export` writes the conversations of a date range to a file. Read `conversations export --help` first.

`(umask 077; mkdir -p ~/.chatbase-switch && adacli <agent> conversations export --start <date> --end <date> --transcripts --json --limit 100000 -o ~/.chatbase-switch/switch-ada-conversations.json)`, with dates as `YYYY-MM-DD`. Read the last 12 months, or as far back as the user asked. With no dates, adacli reads the last 30 days only. This window stands in for the branch's question of how far back to read.

- The file holds customers' messages, so it lands in `~/.chatbase-switch/`, readable by the user alone and outside any project folder. Never print it whole. The Helpdesk report's Next list tells the user to delete it, with any `switch-ada-conversations.json.partial` beside it, and to run `adacli <agent> logout`.
- An export to a file stops at 50,000 rows, or at the `--limit` given, 100,000 at most. When the count reaches the limit, older conversations are unread: say so in the plan.
- Exit code `20` writes the rows it read to `switch-ada-conversations.json.partial` and leaves the file as it was. Run the export again. Exit code `21` means the range holds no conversation: "none found".
- Always export to a file. An export to standard output stops at 10,000 rows and puts every message in the conversation.

Print the names of the file's fields, as "Rules for every read" gives, and the count of conversations. Ada's docs do not say which fields the export holds. Find three things among the names:

- a field of the conversation that holds the end user's email
- a field of each transcript message that says who sent it
- a value of that field that marks a human agent, apart from the end user and the AI Agent

Ada's Data Export API, a different route, describes a message's sender as the end user or Ada and no one else. So expect that the export may tell no human agent apart.

Fates:

- The export has no field for the end user's email, or none that marks a human agent's message: one `leave` line with the count of conversations, reason "Ada's export does not show a teammate's messages or a customer email". Their tickets are in the helpdesk Ada hands over to.
- A conversation with no email for its end user: `leave`, reason "no customer email".
- A conversation in which no human agent's message holds text: `leave`, reason "no teammate took part".
- Any other conversation: `move`.

A conversation that moves becomes `chatbase_import_tickets` input:

- `externalId` is its id, prefixed `conversation-`.
- `subject` is the first 80 characters of the end user's first message, since an Ada conversation has no subject.
- `createdAt` is the time the conversation was created, as an ISO time.
- `statusCategory`: a conversation the export shows as ended is `closed`, and any other is `on_you`. Ada has no state that matches `new`, `on_customer`, `on_hold` or `cancelled`.
- `customer` is the end user's `email` and `name`. With no name, the part of the email before the `@`. There is no `contactExternalId`, since no contact was imported.
- `tags` are empty, so the ticket carries `imported-from-ada` alone and the cap of 19 imported tags is never reached.
- `messages` are the transcript's messages in order, each with its own time as `createdAt`. A message with no text is dropped.
- A message's `role` comes from its sender. The end user is `customer`, the AI Agent is `ai` and a human agent is `agent`. Ada has no internal notes, so nothing is `note`. An event that is no message, such as a handoff notice or a reasoning step, is dropped.
- `authorName` is the sender's name. With none, "Customer", "Teammate" or "AI", by role.
