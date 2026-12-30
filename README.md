# Chatbase MCP Server for Customer Support: Plugin for Claude Code, Codex and Cursor

Chatbase is a platform for building AI agents that answer customer questions, take actions, and hand conversations to your team. The Chatbase MCP server is an MCP server for customer support. It lets Claude, ChatGPT, Claude Code, Codex, Cursor and other MCP clients manage your Chatbase AI agents, the sources they are trained on, conversations and help-desk tickets, without leaving your editor or chat.

This repository holds the Chatbase MCP plugin for Claude Code, Codex and Cursor. It adds the server and ready-made skills for support and sales work. The server runs at `https://mcp.chatbase.co/api/mcp` and signs you in with OAuth, so there is nothing to host and no API key to paste. It needs a Chatbase workspace on the Hobby plan or higher, and the help desk tools need Basic or higher. Full reference: [Chatbase MCP docs](https://www.chatbase.co/docs/developer-guides/mcp).

## Plugins

| Plugin | For | What it adds |
|---|---|---|
| `chatbase` | Anyone using Chatbase from an editor | The Chatbase MCP server and general skills for agents, sources, conversations and the help desk |
| `chatbase-customer-support` | Support and CX teams | Help desk queue and replies, fixing wrong answers, policy changes everywhere, bug clusters, knowledge gaps, procedures, launch updates, shift handoffs and a weekly support report |
| `chatbase-sales` | Sales, SDR and RevOps teams | Lead digest, hot-lead handoffs, call prep, follow-up drafts, buying signals, objections, qualification and booking setup, and a weekly pipeline report |

All three use the same MCP server (`https://mcp.chatbase.co/api/mcp`) and each includes the general
skills its team needs, so install one. To install a role plugin in Claude Code or Codex, replace
`chatbase@chatbase` below with `chatbase-customer-support@chatbase` or `chatbase-sales@chatbase`.
The role plugins are not on the Cursor Marketplace yet.

## What you can ask

| You say | What happens |
|---|---|
| "List my Chatbase agents" | Lists the AI agents in your workspace |
| "Add our new return policy as a source" | Adds a text, Q&A or link source to an agent and starts training it |
| "What did customers ask about refunds this week?" | Searches conversations by text and filters |
| "Show open help desk tickets and draft a reply to the oldest" | Reads tickets and posts a reply or internal note |
| "Who are today's leads worth following up?" | Reads leads and the conversations behind them (`chatbase-sales`) |
| "What did customers ask this month that the agent could not answer?" | Finds knowledge gaps in your agent's answers (`chatbase-customer-support`) |

The skills are generated in the chatbase repo (`docs/mcp/skills/`, with the plugin map in
`scripts/skill-sync/plugins.ts`) and synced here; edit them there, not in `plugins/*/skills/`.

## Install

### Claude (web, desktop and mobile)

Open [Chatbase in the Claude Marketplace](https://claude.com/marketplace/plugins/chatbase), select **Add to Claude** and sign in to Chatbase. On a Claude Team or Enterprise plan, an Owner adds Chatbase for the organization first, in [Organization settings > Connectors](https://claude.ai/admin-settings/connectors). Claude only suggests connectors your organization has added.

### Claude Code

```
/plugin marketplace add Chatbase-co/chatbase-plugin
/plugin install chatbase@chatbase
```

### Codex

```
codex plugin marketplace add Chatbase-co/chatbase-plugin
codex plugin add chatbase@chatbase
```

### Cursor

Install **Chatbase** from the [Cursor Marketplace](https://cursor.com/marketplace), or test it
locally by copying `plugins/chatbase` to `~/.cursor/plugins/local/chatbase` and reloading Cursor.

All three platforms read the same `plugins/chatbase/.mcp.json` server definition.

### Already have a `chatbase` MCP server configured manually?

If a server named `chatbase` is already configured at the same URL — Claude Code and Codex
alike — installing this plugin will not add a second entry. Clients de-duplicate server
definitions by name, so the pre-existing manual entry silently wins and the plugin's own
definition is never used. There's no error; it just looks like the install did nothing. Remove
the existing manual `chatbase` entry first, then install the plugin.

## Authentication

Authentication is **OAuth** — you'll be prompted to sign in to your Chatbase account the first
time a tool from this plugin is used. There is no API key or token to configure, and none is
shipped in this repository.

## Frequently asked questions

### Is there an MCP server for customer support?

Yes. The Chatbase MCP server lets an AI assistant list your AI agents, manage the sources they are trained on, read conversations and handle help-desk tickets. It is a remote server at `https://mcp.chatbase.co/api/mcp`, so there is nothing to install or self-host.

### What is the Chatbase MCP server?

A remote Model Context Protocol server that connects an AI assistant to your Chatbase workspace over OAuth 2.1. Chatbase is a platform for building AI agents that answer customer questions, take actions, and hand conversations to your team. The server gives your assistant the same workspace you use in the dashboard.

### How do I connect Claude Code to Chatbase?

Run `/plugin marketplace add Chatbase-co/chatbase-plugin`, then `/plugin install chatbase@chatbase`. To add only the server, run `claude mcp add --transport http chatbase https://mcp.chatbase.co/api/mcp`, then `/mcp` and choose Authenticate. Sign in to Chatbase when the browser opens.

### Which AI assistants and editors work with it?

Claude and ChatGPT connect to Chatbase in one click ([add it to Claude](https://claude.com/marketplace/plugins/chatbase)). Claude Code, Codex and Cursor have installable plugins here. Any other client that supports remote MCP servers over HTTP can use the same endpoint. Do not add an `Authorization` header, because the client handles OAuth itself.

### Which Chatbase plan do I need?

The workspace needs the Hobby plan or higher. The help desk tools need Basic or higher. Without a paid plan, most tools return an error. You can make 1,000 requests every 10 seconds in each workspace, shared by all your connections to it.

### What permissions does the assistant get?

Only what you approve on the consent screen, covering AI agents, sources, conversations, help desk, analytics and leads. Delete permissions are shown but not selected by default. Every other permission starts selected, including conversation export, so clear the ones you don't want to grant. Approve read permissions alone for read-only access. Revoke any app under Settings, General, Connected apps.

### Can the assistant react to new tickets?

Yes. Connected assistants can subscribe to MCP Events and react when a ticket is created, a conversation escalates or a phone call ends. MCP Events is a new feature built on a draft extension to the Model Context Protocol, so client support is still arriving.

### Which plugin should I install?

Install `chatbase` for the server and the general skills. Install `chatbase-customer-support` for help desk work, fixing wrong answers, knowledge gaps and weekly support reports. Install `chatbase-sales` for lead digests, call prep and follow-up drafts. Each includes the general skills, so install one.

### Why does the server not show up after I install the plugin?

A `chatbase` server is probably already configured by hand at the same URL. Clients de-duplicate by name, so the manual entry wins and the plugin's own definition is never used. Remove the manual `chatbase` entry, then install the plugin.
