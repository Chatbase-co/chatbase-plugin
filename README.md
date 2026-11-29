# Chatbase MCP Plugin

Manage Chatbase agents, sources, conversations, and help-desk tickets from your editor, via the
Model Context Protocol.

## What it does

One plugin with skills for each part of running a Chatbase agent:

- **Build and manage agents:** create an agent from a website, teach it new facts, change its
  instructions and settings, fix wrong answers, check its health, and work the help desk queue.
- **Customer support:** weekly or monthly support reports, rolling a policy change out everywhere
  the agent answers from, grouping customers who hit the same bug into one issue, finding the
  questions the agent couldn't answer, writing procedures, end-of-shift handoffs, and updating the
  agent for a product launch.
- **Sales:** a ranked digest of new leads, handing a hot lead to a rep (CRM note, Slack message,
  first email draft), setting the agent up to qualify visitors and book demos, finding buying
  intent, fixing how the agent handles objections, call prep, follow-up drafts, and a pipeline
  report.

Every change is shown before it's made and applied only after you approve it. Emails are saved as
drafts and never sent.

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
