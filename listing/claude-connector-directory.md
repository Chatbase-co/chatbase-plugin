# Claude connector directory listing: copy to paste

This is the text for the **Chatbase connector** listing in Claude's connectors directory
(`https://claude.ai/directory/connectors/chatbase`). The listing is edited in the Claude developer
portal, not from this repo, so this file is the copy to paste.

## Who and where

- Needs an **Owner** of the Chatbase organization on Claude, or someone with the **Directory** permission.
- Open <https://claude.ai/directory/manage>, open the Chatbase connector submission, edit the listing, save, then **submit for review**. Edits stay pending until an Anthropic reviewer approves them.
- Leave the **display name** (`Chatbase`) alone: changing it needs a re-review. The URL slug is permanent.

## Why

Claude's connector search matches words in the listing's name, one-liner, description and tool names.
Today the one-liner is 56 of 200 characters and the description is about a quarter of the 2,000
allowed, so searches such as "customer support", "chatbot", "knowledge base", "voice", "whatsapp"
and "lead" do not return Chatbase. The one-liner is also the meta description of
`claude.com/marketplace/connectors/chatbase`.

## One-liner (161/200)

```text
Official MCP server for your AI customer support chatbot and help desk: work tickets, fix wrong answers, update knowledge, review conversations, leads and calls.
```

## Description (1885/2000)

```text
The official Chatbase customer support MCP server and Claude connector. Chatbase is an AI customer support platform and AI agent builder for customer service and customer experience. Teams train AI chatbots on their own documents, help center and private data (a no-code knowledge base) and run them as live chat on their website, WhatsApp, Instagram, Messenger, Slack and email, and as AI voice agents on the phone. Human handoff goes through the Chatbase help desk, HubSpot or Salesforce. Agents also take ecommerce actions such as Shopify orders and Stripe refunds, and handle lead generation and lead capture, with leads sent to your CRM or Zapier.

What Claude can do in your Chatbase workspace:

Help desk ticketing: search, read, create and update support tickets, reply to customers, add internal notes, and check teams and statuses.

Fix wrong answers: search and export conversations and call transcripts, find the questions your AI agent could not answer, then add or edit knowledge sources (links, text, Q&A) and retrain.

Leads: read the leads and customer data your agents collect, for follow-up in your CRM.

Analytics: conversations, sentiment, escalations and ratings per agent.

Agents: create, clone and update support agents, for example one per store, brand or agency client, and configure actions and widgets.

Example requests: "Find the questions my agent couldn't answer this week and turn the top ones into Q&A." "Rank today's leads as hot, warm or cold." "Our return window is now 45 days, not 30: update my agent." "Write this week's support report for leadership."

Setup and access: remote MCP server, nothing to install. Sign in with Chatbase over OAuth 2.1, no API key. You choose permissions per resource, read-only is supported, and delete and export are off by default. Works in Claude, Claude Code and any MCP client. A Chatbase account is required.
```

If the portal does not keep the blank lines, join each line with a space. No markdown is used.

## Categories (up to 5)

Communication, Sales & marketing, Data & analytics, Productivity.
Today it is only Data & analytics and Productivity; other customer support connectors are listed in Communication.

## Use cases (portal step 4)

```text
Review customer conversations and call transcripts and fix wrong answers in the knowledge base. Triage, reply to and update help desk tickets. Read captured leads and agent analytics. Create or clone a support agent from a website. Users need a Chatbase account and approve the permissions they choose. The connector reads and writes data.
```

## Links

- Documentation: <https://www.chatbase.co/docs/developer-guides/mcp>
- Support and privacy policy: keep the current ones.

## Tools

The directory shows 24 tools; the MCP docs list more. Tools sync from the server, so after the
server exposes the full set, re-sync so the listing and its search text include every tool name
(for example `chatbase_search_conversations`, `chatbase_get_agent_analytics`,
`chatbase_list_collected_data`). If the server controls the order of `tools/list`, put these first,
because the directory shows only the first eight names:

1. `chatbase_list_agents`
2. `chatbase_create_agent`
3. `chatbase_create_source`
4. `chatbase_search_conversations`
5. `chatbase_list_tickets`
6. `chatbase_get_agent_analytics`
7. `chatbase_create_ticket_message`
8. `chatbase_update_ticket`

Every tool needs a `title` and a `readOnlyHint` or `destructiveHint` annotation.

## Check before pasting

The description makes these claims. Each maps to a page, and any bullet the live server cannot do should be deleted.

| Claim | Source |
|---|---|
| Tickets: search, read, create, update, reply, internal notes, teams, statuses | `docs/developer-guides/mcp` (Helpdesk tools) |
| Search and export conversations | `docs/developer-guides/mcp` (Conversations tools) |
| Call transcripts | chatbase.co/mcp ("Listens to every call"). **Confirm a live tool returns them.** |
| Leads and collected data | `docs/developer-guides/mcp` (`chatbase_list_collected_data`, needs `leads:read`) |
| Analytics: conversations, sentiment, escalations, ratings | `docs/api-reference/v2/agents/get-agent-analytics` |
| Create, clone, update agents; actions and widgets | `docs/developer-guides/mcp` (AI agents, Actions, Widgets) |
| OAuth 2.1, no API key; permissions per resource; read-only; delete and export off by default | `docs/developer-guides/mcp` (How sign-in works, Permissions) |
| Works in Claude Code and any MCP client | `docs/developer-guides/mcp` |
| Channels: website chat, WhatsApp, Slack, email, phone | chatbase.co/llms.txt, `docs/user-guides/chatbot/channels` |
| Instagram and Messenger | `docs/user-guides/integrations/instagram`, `.../messenger` |
| Handoff through HubSpot or Salesforce | `docs/user-guides/integrations/hubspot`, `.../salesforce` |
| Leads to Zapier | `docs/user-guides/integrations/zapier` |
| Shopify orders and Stripe refunds | chatbase.co/llms.txt, `docs/user-guides/chatbot/actions/shopify-actions`, `.../stripe-action` |
| Voice agents | `docs/user-guides/chatbot/voice` |
| Example requests | chatbase.co/mcp |

Do not add a free plan, "best" wording or other assistants' names to the listing.
