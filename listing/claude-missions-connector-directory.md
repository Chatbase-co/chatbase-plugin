# Claude connector directory: Chatbase Missions submission

This is the copy for a new **MCP connector** submission in Claude's directory. The server is
`https://mcp.chatbase.co/api/mcp/missions`. It is a separate listing from the Chatbase connector.

## Who and where

- Needs an **Owner** of the Chatbase organization on Claude. On Enterprise, an Owner can also give a member the **Directory** permission under Organization settings > Roles.
- Open <https://claude.ai/directory/manage>, select **Submit new**, choose **MCP connector**, and fill the ten steps below.
- The URL slug is permanent once published.

## Before submitting

- Call every tool through the MCP Inspector with the reviewer account. Step 8 asks you to confirm this. The last check, on 2026-12-09, covered only the eleven tools the server had then.

## 1. Connection

```text
https://mcp.chatbase.co/api/mcp/missions
```

One URL for every user. Leave **Users connect to different URLs** off.

## 2. Tools

67 tools sync from the server: 25 only read and 42 write. The last row also holds tools that only look something up, such as `chatbase_search_mission_tickets`. They count as writes because each lookup is recorded on the run.

| What it is for | Kind | Tools |
|---|---|---|
| Read Missions and runs | read | `chatbase_whoami`, `chatbase_list_mission_agents`, `chatbase_list_missions`, `chatbase_get_mission`, `chatbase_get_mission_analytics`, `chatbase_list_mission_tools`, `chatbase_list_mission_runs`, `chatbase_get_mission_run`, `chatbase_get_mission_run_history`, `chatbase_get_mission_run_timeline`, `chatbase_list_mission_wakes`, `chatbase_open_mission_approvals` |
| Read contacts and companies | read | `chatbase_list_contacts`, `chatbase_get_contact`, `chatbase_get_contact_timeline`, `chatbase_list_companies`, `chatbase_get_company`, `chatbase_get_company_timeline`, `chatbase_open_contacts` |
| Read tickets and conversations | read | `chatbase_list_tickets`, `chatbase_get_ticket`, `chatbase_search_tickets`, `chatbase_list_ticket_messages`, `chatbase_search_conversations`, `chatbase_export_conversations` |
| Build and manage Missions | write | `chatbase_create_mission`, `chatbase_update_mission`, `chatbase_update_mission_status`, `chatbase_start_mission_test_run`, `chatbase_start_mission_runs`, `chatbase_send_mission_event`, `chatbase_decide_mission_request`, `chatbase_update_mission_lessons` |
| Change contacts and companies | write | `chatbase_create_contact`, `chatbase_update_contact`, `chatbase_update_company` |
| Work a run's turn, for a Mission that runs on the assistant | write | `chatbase_add_mission_contact`, `chatbase_ask_mission_owner`, `chatbase_brief_mission_owner`, `chatbase_call_mission_contact`, `chatbase_claim_mission_wake`, `chatbase_complete_mission_step`, `chatbase_complete_mission_wake`, `chatbase_create_mission_task`, `chatbase_end_mission_run`, `chatbase_enrich_mission_company`, `chatbase_get_mission_conversation`, `chatbase_get_mission_ticket`, `chatbase_hand_off_mission_step`, `chatbase_list_mission_whatsapp_templates`, `chatbase_log_mission_step`, `chatbase_reach_mission_milestone`, `chatbase_remember_mission_run`, `chatbase_run_mission_agent_action`, `chatbase_save_mission_handoff_note`, `chatbase_search_mission_contacts`, `chatbase_search_mission_conversations`, `chatbase_search_mission_knowledge`, `chatbase_search_mission_tickets`, `chatbase_send_mission_email`, `chatbase_send_mission_in_app_message`, `chatbase_send_mission_slack`, `chatbase_send_mission_sms`, `chatbase_send_mission_whatsapp`, `chatbase_update_mission_contact`, `chatbase_update_mission_plan`, `chatbase_withdraw_mission_request` |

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

Description (1701/2000):

```text
The official Chatbase Missions MCP server and Claude connector. A Mission gives your Chatbase AI agent a goal to reach with a contact or a company, such as following up with trial signups, reminding customers about a renewal or re-engaging leads. You set the goal, the outcomes that count as success, the steps every run must take, and limits on how long a run may go. Each run is the Mission working on one contact or company.

What Claude can do with your Missions:

Build a Mission as a draft, then change its goal, instructions, outcomes, limits, Actions and channels.

Test it on your own email address or phone number, then publish, pause or resume it.

Start runs for people you name, and find the runs that are active, need approval, reached the goal or stopped.

Open one run to see its status and why, its plan, what it remembers, when it next wakes, and who it has messaged.

Approve, edit or reject a message that waits for approval.

See how a Mission is doing: goals reached, value earned, and why runs failed or stopped.

Look up the contacts, companies, tickets and conversations behind a run.

A new Mission starts in manual mode, so every message waits for a teammate's approval. Automatic mode, budgets and approval settings change only in Chatbase.

Example requests: "Which of my Missions are live, and how many runs has each one had?" "Show the runs that are waiting for approval." "Draft a Mission that follows up with trial signups." "Pause the renewal Mission."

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
See which Missions an AI agent has and where each run stands: active, waiting for approval, goal reached or stopped. Read one run's plan, memory, next wake time and the contacts it has messaged. Build a Mission as a draft, change it, test it, publish it and pause it. Approve or reject a message that waits for approval. Users need a Chatbase account with access to Missions and approve the permissions on the consent screen. The connector reads and writes data.
```

Reads and writes: **both**.

## 5. Company

Chatbase, Inc., <https://www.chatbase.co>. Primary contact: the same one as the Chatbase connector listing.

## 6. Authentication

- Authentication requirement: **Required**.
- Method: OAuth 2.0. The server supports dynamic client registration, so leave the client ID and secret empty.
- Scopes the server asks for: `missions:read`, `missions:write`, `contacts:read`, `contacts:write`, `chatlogs:export`, `helpdesk_tickets:read`.

## 7. Data handling

- The API is our own.
- Sponsored content: no.
- Personal health data: no. Missions is not available to HIPAA accounts. Run details include contact names, emails and message text from the customer's workspace.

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
