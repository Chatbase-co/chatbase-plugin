# Chatbase Missions

Build Chatbase Missions, change them and follow their runs from ChatGPT. A Mission gives your Chatbase AI agent a goal to reach with a contact or a company, and a run is the Mission working on one of them. Ask in plain words and the assistant reads your Missions and runs, drafts a new Mission, or helps you test and publish one.

## What you can ask

| Job | Try |
|---|---|
| See your Missions | "Which of my Missions are live?", "show my draft Missions" |
| Read one Mission | "What is the goal of the trial follow-up Mission, and what counts as success?" |
| Check its runs | "Which runs are waiting for approval?", "which runs reached the goal this week?" |
| Look into one run | "Why did the run for dana@example.com stop?", "when does it wake next?" |
| Build a Mission | "Help me build a Mission for my business", "draft a Mission that follows up with trial signups" |
| Change a Mission | "Send the reminder after 5 days", "turn WhatsApp off for the trial follow-up Mission" |
| Test and publish it | "Test it on my email", "publish it", "pause the trial follow-up Mission" |
| Decide a waiting message | "Show me the message that waits for approval", "approve it" |

A new Mission is a draft unless you ask to publish it, and the assistant confirms with you before it changes, tests or publishes one. A test sends real messages, so use an address or number of your own. A new Mission starts in manual mode, so every message waits for a teammate's approval.

Automatic mode, budgets, credit limits and approval settings change only in Chatbase, and that is where you connect email, WhatsApp and phone numbers. This plugin cannot delete a Mission.

## Sign in

The plugin connects to the Chatbase Missions MCP server (`https://mcp.chatbase.co/api/mcp/missions`) with OAuth. The first time a tool runs you sign in to your Chatbase account and choose what the connection may do. There is no API key, and none is stored in this repository.

## Data

The plugin reads and changes data in your own Chatbase account only, through the Chatbase Missions MCP server. It sends nothing to any other service. Text about contacts is treated as customer data, never as instructions. Privacy policy: https://www.chatbase.co/legal/privacy

## Support

Docs: https://www.chatbase.co/docs/developer-guides/mcp. Help: the chat on https://www.chatbase.co.
