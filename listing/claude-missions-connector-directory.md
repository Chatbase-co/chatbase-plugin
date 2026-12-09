# Claude connector directory: Chatbase Missions submission

This is the copy for a new **MCP connector** submission in Claude's directory. The server is
`https://mcp.chatbase.co/api/mcp/missions`. It is a separate listing from the Chatbase connector.

## Who and where

- Needs an **Owner** of the Chatbase organization on Claude. On Enterprise, an Owner can also give a member the **Directory** permission under Organization settings > Roles.
- Open <https://claude.ai/directory/manage>, select **Submit new**, choose **MCP connector**, and fill the ten steps below.
- The URL slug is permanent once published.

## Before submitting

- All eleven tools were called through the MCP Inspector on 2026-12-09 with the reviewer account, and all passed. Step 8 asks you to confirm this.

## 1. Connection

```text
https://mcp.chatbase.co/api/mcp/missions
```

One URL for every user. Leave **Users connect to different URLs** off.

## 2. Tools

Eleven tools sync from the server. Ten are read-only and one writes.

| Tool | Kind |
|---|---|
| `chatbase_list_mission_agents` | read |
| `chatbase_list_missions` | read |
| `chatbase_get_mission` | read |
| `chatbase_get_mission_analytics` | read |
| `chatbase_list_mission_tools` | read |
| `chatbase_list_mission_runs` | read |
| `chatbase_get_mission_run` | read |
| `chatbase_get_mission_run_history` | read |
| `chatbase_get_mission_run_timeline` | read |
| `chatbase_whoami` | read |
| `chatbase_create_mission` | write |

If the portal flags a tool for a missing title or hint, fix it on the server before submitting.

## 3. Listing

Server name:

```text
Chatbase Missions
```

One-liner (155/200):

```text
Official Chatbase MCP server for Missions: create goal-driven outreach for your AI agent and track every run, its status, its plan and who it has messaged.
```

Description (1816/2000):

```text
The official Chatbase Missions MCP server and Claude connector. A Mission gives your Chatbase AI agent a goal to reach with a contact or a company, such as following up with trial signups, reminding customers about a renewal or re-engaging leads. You set the goal, the outcomes that count as success, the steps every run must take, and limits on how long a run may go. Each run is the Mission working on one contact or company.

What Claude can do with your Missions:

List an agent's Missions and filter them by status: draft, live, paused or archived.

Read a Mission's goal, instructions, required steps, outcomes and limits.

List a Mission's runs and find the ones that are active, need approval, reached the goal or stopped.

Open one run to see its status and why, its plan, what it has remembered, when it next wakes, and which contacts it has already messaged. Read its history and its timeline of messages, replies and decisions.

See how a Mission is doing: runs by status, goals reached, value earned, and why runs failed or stopped. Check which actions and channels it can use, and its budget.

Create a new Mission as a draft, or publish it once you confirm.

A Mission created here runs in manual mode, so every message waits for a teammate's approval in Chatbase. This connector cannot change or stop an existing Mission or run.

Example requests: "Which of my Missions are live, and how many runs has each one had?" "Show the runs that are waiting for approval." "Why did the run for this contact stop, and has she been messaged?" "Draft a Mission that follows up with trial signups."

Setup and access: remote MCP server, nothing to install. Sign in with Chatbase over OAuth 2.1, no API key. It works inside your own workspace and follows your workspace permissions. A Chatbase account is required.
```

If the portal does not keep the blank lines, join each line with a space. No markdown is used.

Categories: Sales & marketing, Communication, Productivity.

- Documentation: <https://www.chatbase.co/docs/developer-guides/mcp-missions>
- Privacy policy: <https://www.chatbase.co/legal/privacy>
- Support contact: the same one as the Chatbase connector listing.
- Icon: `plugins/chatbase-missions/assets/icon.png`
- Slug: `chatbase-missions`

## 4. Use cases

```text
See which Missions an AI agent has and where each run stands: active, waiting for approval, goal reached or stopped. Read one run's plan, memory, next wake time and the contacts it has messaged. Create a new Mission as a draft or publish it. Users need a Chatbase account with access to Missions and approve the permissions on the consent screen. The connector reads and writes data.
```

Reads and writes: **both**.

## 5. Company

Chatbase, Inc., <https://www.chatbase.co>. Primary contact: the same one as the Chatbase connector listing.

## 6. Authentication

- Authentication requirement: **Required**.
- Method: OAuth 2.0. The server supports dynamic client registration, so leave the client ID and secret empty.
- Scopes the server asks for: `missions:read`, `missions:write`, `contacts:read`.

## 7. Data handling

- The API is our own.
- Sponsored content: no.
- Personal health data: the Owner decides. Run details include contact names, emails and message text from the customer's workspace.

## 8. Test & launch

Confirm only after the custom connector test above. Do not put credentials in the portal. If the listing goes to Verified review, the reviewer asks for test access by email. The reviewer account used for the OpenAI review has sample Missions and runs ready.

## 9. Compliance

Seven acknowledgments, all required. How the server stands on each:

| Acknowledgment | Chatbase Missions |
|---|---|
| Directory guidelines | The Owner reads and accepts the Software Directory Terms and Policy. |
| First-party API | Calls only the Chatbase API, on `mcp.chatbase.co`. |
| Financial transactions | None. |
| AI media generation | None. |
| Prompt injection | Tool descriptions say what each tool does. Contact text is treated as data. |
| Conversation data | Collects nothing beyond the inputs of each tool call. |
| Public documentation | <https://www.chatbase.co/docs/developer-guides/mcp-missions> |

## 10. Review and submit

Read the summary, fix any quality warnings, then submit. By default the listing goes live as a Community connector after the automated scan.

## After it is listed

`plugins/chatbase-missions` can be submitted as a **Plugin bundle** from the same organization and paired with this connector, the same way the Sales and Customer Support bundles are submitted.
