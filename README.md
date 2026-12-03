# Chatbase MCP Server and Plugin for Claude Code, Codex and Cursor

The Chatbase MCP plugin lets you manage Chatbase agents, sources, conversations, and help-desk tickets from your editor, via the Model Context Protocol (MCP). It works in Claude Code, Codex and Cursor. The plugin connects to the Chatbase MCP server at `https://mcp.chatbase.co/api/mcp` and signs you in with OAuth, so there is no API key or token to configure.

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

The skills are generated in the chatbase repo (`docs/mcp/skills/`, with the plugin map in
`scripts/skill-sync/plugins.ts`) and synced here; edit them there, not in `plugins/*/skills/`.

## Install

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

### What is the Chatbase MCP plugin?

It lets you manage Chatbase agents, sources, conversations, and help-desk tickets from your editor, via the Model Context Protocol. It adds the Chatbase MCP server (`https://mcp.chatbase.co/api/mcp`) and general skills for agents, sources, conversations and the help desk.

### How do I install the Chatbase MCP plugin in Claude Code?

Run `/plugin marketplace add Chatbase-co/chatbase-plugin`, then `/plugin install chatbase@chatbase`. To install a role plugin instead, replace `chatbase@chatbase` with `chatbase-customer-support@chatbase` or `chatbase-sales@chatbase`.

### How do I install it in Codex or Cursor?

In Codex, run `codex plugin marketplace add Chatbase-co/chatbase-plugin`, then `codex plugin add chatbase@chatbase`. In Cursor, install Chatbase from the Cursor Marketplace, or copy `plugins/chatbase` to `~/.cursor/plugins/local/chatbase` and reload Cursor.

### How does authentication work?

Authentication is OAuth. You are prompted to sign in to your Chatbase account the first time a tool from this plugin is used. There is no API key or token to configure.

### Which plugin should I install?

Use `chatbase` for anyone using Chatbase from an editor. Use `chatbase-customer-support` for support and CX teams, and `chatbase-sales` for sales, SDR and RevOps teams. Each includes the general skills its team needs, so install one.

### Why does the plugin install look like it did nothing?

If a server named `chatbase` is already configured at the same URL, installing the plugin will not add a second entry. Clients de-duplicate server definitions by name, so the existing manual entry wins. Remove the existing manual `chatbase` entry first, then install the plugin.
