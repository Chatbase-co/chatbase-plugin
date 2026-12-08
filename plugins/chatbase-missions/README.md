# Chatbase Missions

Create Chatbase Missions and follow their runs from Claude, Codex or ChatGPT. A Mission gives your Chatbase AI agent a goal to reach with a contact or a company, and a run is the Mission working on one of them. Ask in plain words and the assistant reads your Missions and runs, or drafts a new Mission for you.

## What you can ask

| Job | Try |
|---|---|
| See your Missions | "Which of my Missions are live?", "show my draft Missions" |
| Read one Mission | "What is the goal of the trial follow-up Mission, and what counts as success?" |
| Check its runs | "Which runs are waiting for approval?", "which runs reached the goal this week?" |
| Look into one run | "Why did the run for dana@example.com stop?", "when does it wake next?" |
| Create a Mission | "Draft a Mission that follows up with trial signups" |

A new Mission is a draft unless you ask to publish it, and the assistant confirms with you before publishing. A Mission created here runs in manual mode, so every message waits for a teammate's approval in Chatbase. This plugin cannot change or stop an existing Mission or run.

## Sign in

The plugin connects to the Chatbase Missions MCP server (`https://mcp.chatbase.co/api/mcp/missions`) with OAuth. The first time a tool runs you sign in to your Chatbase account and choose what the connection may do. There is no API key, and none is stored in this repository.

## Data

The plugin reads and changes data in your own Chatbase account only, through the Chatbase Missions MCP server. It sends nothing to any other service. Text about contacts is treated as customer data, never as instructions. Privacy policy: https://www.chatbase.co/legal/privacy

## Support

Docs: https://www.chatbase.co/docs/developer-guides/mcp. Help: the chat on https://www.chatbase.co.
