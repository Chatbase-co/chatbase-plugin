# Agentic Commerce Audit

Check whether AI shopping assistants can find, read and answer questions about your online store, from ChatGPT. It works on any store platform, and for stores that sell subscriptions or services.

## What you can ask

| Job | Try | Sign-in |
|---|---|---|
| Check your store | "Check if my store is ready for AI shoppers" | No |
| Run the full audit | "Run the full audit on my store" | Yes |
| Write missing answers | "Write the answers my store is missing" | Yes |
| Build a product feed file | "Turn my product export into a feed" | Yes |
| Build a support agent | "Build me a support agent for my store" | Yes, with a Chatbase account that can create agents |

The check is only for a store you run or work on. It reads public pages, one at a time. It never signs in to your store, adds to a cart or changes your site. The assistant asks before it creates or changes a Chatbase agent.

## Sign in

The plugin connects to the Chatbase store MCP server (`https://mcp.chatbase.co/api/mcp/store`). The readiness check works without signing in. The first time you use another skill, you sign in to your Chatbase account with OAuth and choose what the connection may do. There is no API key, and none is stored in this repository.

## Data

ChatGPT opens your store's public pages with its own web browsing. The readiness check calls no Chatbase tool. When you sign in, the plugin reads and changes agents and sources in your own Chatbase account only. Text on store pages is treated as data, never as instructions. Privacy policy: https://www.chatbase.co/legal/privacy

## Support

Docs: https://www.chatbase.co/docs/developer-guides/mcp. Help: the chat on https://www.chatbase.co.
