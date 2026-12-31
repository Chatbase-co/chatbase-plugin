# Chatbase

Build, train and run your Chatbase AI agents from Claude, Codex or Cursor. Ask in plain words and the assistant does the work in your Chatbase account: it creates and configures agents, teaches them new facts, fixes wrong answers, checks how they're doing and works your help desk, showing every change before it makes it.

For a team-specific setup, see **Customer Support Skills by Chatbase** (`chatbase-customer-support`) and **Sales Skills by Chatbase** (`chatbase-sales`) in the same marketplace. Each includes the skills below that its team needs, so install one plugin, not several.

## What you can ask

| Job | Try |
|---|---|
| Create an agent | "Make me a bot for mysite.com", "make a Spanish copy of our bot", "is my bot ready?" |
| Teach it new facts | "We now close at 6pm", "train it on this PDF", "add our new pricing" |
| Fix wrong answers | "Why did the bot say we ship to Brazil?", "why do so many chats reach my team?" |
| Change how it behaves | "Make it friendlier", "reply in Arabic", "we're closed Dec 24 to 26", "cap my credits" |
| Health check | "How is my bot doing?", "is anything failing?", "how are all my bots?" |
| What customers are saying | "Any complaints about delivery this week?", "what are customers asking lately?" |
| Work the help desk | "Go through my queue", "reply to ticket 482", "close tickets waiting over two weeks" |
| Several agents | "What's different between staging and prod?", "add this rule to all my bots" |

Replies to customers are sent one at a time, each after you approve it. Deletes and overwrites always ask first, and test chats are only sent when you agree, since they use credits and appear in your logs.

## Install

In Claude (claude.ai, desktop, Cowork): open [Chatbase in the Claude Marketplace](https://claude.com/marketplace/plugins/chatbase) and select **Add to Claude**. This adds the Chatbase connector and its tools. To get the skills above too, install the plugin in Claude Code, Codex or Cursor. On a Team or Enterprise plan, an Owner adds it for the organization first.

In Claude Code:

```
/plugin marketplace add Chatbase-co/chatbase-plugin
/plugin install chatbase@chatbase
```

In Codex:

```
codex plugin marketplace add Chatbase-co/chatbase-plugin
codex plugin add chatbase@chatbase
```

In Cursor: install **Chatbase** from the [Cursor Marketplace](https://cursor.com/marketplace).

If you already added a server named `chatbase` by hand, remove that entry before installing: clients de-duplicate servers by name, so the manual entry would silently win and the plugin would look like it did nothing.

## Sign in

The plugin connects to Chatbase's MCP server (`https://mcp.chatbase.co/api/mcp`) with OAuth. The first time a Chatbase tool runs you sign in to your Chatbase account and choose what the connection may do. There is no API key, and none is stored in this repository. The tools need a Chatbase plan of Hobby or higher, and the help desk tools need Basic or higher.

## Data

The plugin reads and changes data in your own Chatbase account only, through Chatbase's MCP server. It sends nothing to any other service. Conversation and ticket text is treated as customer data, never as instructions. Privacy policy: https://www.chatbase.co/legal/privacy

## Support

Docs: https://www.chatbase.co/docs/developer-guides/mcp. Help: the chat on https://www.chatbase.co.
