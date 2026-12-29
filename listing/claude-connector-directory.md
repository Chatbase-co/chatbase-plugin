# Claude connector directory listing: copy to paste

This is the text for the **Chatbase connector** listing in Claude's connectors directory
(`https://claude.ai/directory/connectors/chatbase`). The listing is edited in the Claude developer
portal, not from this repo, so this file is the copy to paste.

## Who and where

- Needs an **Owner** of the Chatbase organization on Claude, or someone with the **Directory** permission.
- Open <https://claude.ai/directory/manage>, open the Chatbase connector submission, edit the listing, save, then **submit for review**. Edits stay pending until an Anthropic reviewer approves them.
- Leave the **display name** (`Chatbase`) alone: changing it needs a re-review. The URL slug is permanent.

## Why

The one-liner and the description are what people read in the directory, so both open with what
customers ask for in their own words. The one-liner also appears on
<https://claude.com/marketplace/plugins/chatbase>.

## One-liner (198/200)

```text
Set up an AI chatbot for customer service on your website, train it on your help center, fix wrong answers, reply to support tickets, follow up on leads and see what your customers are asking about.
```

## Description (1995/2000)

```text
Chatbase is an AI customer support platform. Build an AI chatbot for customer service, train it on your website, help center and documents, and run it as live chat on your site, WhatsApp, Instagram, Messenger, Slack and email, or as a voice agent on the phone. Claude can set it up and run it with you.

Ask Claude to:
- "Set up a customer service chatbot for mysite.com."
- "What did customers ask this week that my chatbot couldn't answer?"
- "Our return window is now 45 days. Update my agent."
- "Show every ticket still waiting on a reply and draft the answers."
- "Which of today's leads are ready to buy?"
- "Write this week's support report."

Tools by job:
- Agents: create a chatbot from a website, clone one per store, brand or client, change instructions, tone and branding, test it in chat, see where it's deployed.
- Knowledge base: add, edit and remove links, text and Q&A, then retrain.
- Conversations: search and export chat logs, find unanswered questions, fix wrong answers.
- Help desk: search, read, create, assign and close support tickets, reply to customers, add internal notes.
- Help desk migration: import tickets, contacts, macros and tags from Zendesk, Intercom or another help desk.
- Leads: read captured leads and collected customer data.
- Analytics and reports: conversation volume, topics, sentiment, escalations and help desk activity, plus scheduled reports and a report of bugs and feature requests customers raised.
- Actions, Procedures and Widgets: let the agent look up orders, issue refunds, book meetings, follow your step-by-step policies and show interactive cards.
- Integrations: check which tools, such as Shopify, Stripe or HubSpot, are connected.

Setup: nothing to install and no API key. Sign in with Chatbase and choose what Claude can access. Read-only works, and delete and export are off by default. Needs a Chatbase workspace on the Basic plan or higher. On Claude Team and Enterprise, an Owner adds Chatbase for the organization first.
```

The detail page renders Markdown, so the lists use `- `. Without it the lines run together.

## Categories (up to 5)

Communication, Sales & marketing, Data & analytics, Productivity. These are already set.
On Dec 29, 2026 the portal did not offer Customer support for connectors, although the marketplace
shows Intercom, Pylon, Zoho Desk and Gleap in it. Ask `mcp-review@anthropic.com` to add it.

## Use cases (portal step 4)

Locked once the server is published. To change them, email `mcp-review@anthropic.com`.

```text
Set up a customer service chatbot from a website. Review customer conversations and fix wrong answers in the knowledge base. Triage, reply to and update help desk tickets. Import tickets, contacts and macros from another help desk. Read captured leads and agent analytics. Users need a Chatbase account and approve the permissions they choose. The connector reads and writes data.
```

## Links

- Documentation: <https://www.chatbase.co/docs/developer-guides/mcp>
- Support and privacy policy: keep the current ones.

## Tools

On Dec 29, 2026 the directory showed 55 tools. These 14 live tools were missing. The
portal reads the server again each time you submit, so check that they appear after the next one:

- Leads and analytics: `chatbase_list_leads`, `chatbase_list_analytics`
- Help desk migration: `chatbase_import_tickets`, `chatbase_import_contacts`, `chatbase_create_macros`, `chatbase_create_ticket_tags`, `chatbase_delete_imported_tickets`
- Scheduled reports: `chatbase_list_routines`, `chatbase_save_routine`, `chatbase_delete_routine`
- Setup: `chatbase_get_onboarding`, `chatbase_list_deployments`, `chatbase_get_deployment`, `chatbase_list_integrations`

Keep these first, because the directory shows them before the rest:

1. `chatbase_list_agents`
2. `chatbase_create_agent`
3. `chatbase_create_source`
4. `chatbase_search_conversations`
5. `chatbase_list_tickets`
6. `chatbase_get_agent_analytics`
7. `chatbase_create_ticket_message`
8. `chatbase_update_ticket`

Every tool has a `title` and a `readOnlyHint` or `destructiveHint`. A unit test in the chatbase repo fails if one is missing.

## Check before pasting

The description makes these claims. Each maps to a page, and any bullet the live server cannot do should be deleted.

| Claim | Source |
|---|---|
| Create an agent from a website, clone, update, style, test in chat | `chatbase_create_agent` (takes a URL), `chatbase_clone_agent`, `chatbase_update_agent`, `chatbase_update_agent_styles`, `chatbase_chat` |
| Tickets: search, read, create, assign, close, reply, internal notes | Helpdesk tools in `docs/developer-guides/mcp` |
| Import tickets, contacts, macros and tags | `chatbase_import_tickets`, `chatbase_import_contacts`, `chatbase_create_macros`, `chatbase_create_ticket_tags` |
| Search and export conversations | Conversations tools in `docs/developer-guides/mcp` |
| Leads and collected data | `chatbase_list_leads`, `chatbase_list_collected_data` (both need `leads:read`) |
| Conversations, topics, sentiment, escalations, help desk activity | `chatbase_list_analytics`, `chatbase_get_agent_analytics`, `chatbase_list_activity_segments` |
| Scheduled reports; bugs and feature requests | `chatbase_save_routine`, `chatbase_get_product_report` |
| Actions, Procedures and Widgets | Their tools in `docs/developer-guides/mcp`; orders, refunds and bookings in `docs/user-guides/chatbot/actions` |
| Which integrations are connected | `chatbase_list_integrations` (connecting one happens in the dashboard) |
| Permissions per resource; read-only; delete and export off by default; Basic plan or higher | `docs/developer-guides/mcp` (How sign-in works, Permissions, Limits) |
| Channels: website, WhatsApp, Instagram, Messenger, Slack, email, phone | `docs/user-guides/chatbot/channels`, `docs/user-guides/chatbot/voice`, `docs/user-guides/integrations` |
| An Owner adds it on Claude Team and Enterprise | <https://claude.com/docs/connectors/directory> |

Do not add a free plan, "best" wording or other assistants' names to the listing.
