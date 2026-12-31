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
Set up an AI customer service chatbot for your website, mobile app, WhatsApp, Messenger, Instagram, SMS, email, phone, Slack and Microsoft Teams. Fix wrong answers, work tickets, follow up on leads.
```

## Description (1895/2000)

```text
Chatbase is an AI customer support platform. Build one AI chatbot for customer service, train it on your site, help center and documents, and run it on every channel: website, mobile app, WhatsApp, Messenger, Instagram, SMS, email, phone, Slack and Microsoft Teams. Claude can set it up and run it with you.

Ask Claude to:
- "Set up a customer service chatbot for mysite.com."
- "What did customers ask this week that my chatbot couldn't answer?"
- "Our return window is now 45 days. Update my agent."
- "Show every ticket still waiting on a reply and draft the answers."
- "Which of today's leads are ready to buy?"
- "Write this week's support report."

Tools by job:
- Agents: create a chatbot from a website, clone one per store, brand or client, change instructions, tone and branding, test it in chat, see which channels it's live on.
- Knowledge base: add, edit and remove links, text and Q&A, then retrain.
- Conversations: search and export chat logs and phone call transcripts, find unanswered questions, fix wrong answers.
- Help desk: search, read, create, assign and close support tickets, reply to customers, add internal notes.
- Help desk migration: import tickets, contacts, macros and tags from Zendesk, Intercom or another help desk.
- Leads: read captured leads and collected customer data.
- Analytics and reports: conversation volume, sentiment, escalations and help desk activity, plus scheduled reports.
- Actions, Procedures and Widgets: let the agent look up orders, issue refunds, book meetings, follow your step-by-step policies and show interactive cards.
- Integrations: check which tools, such as Shopify, Stripe or HubSpot, are connected.

Setup: nothing to install and no API key. Sign in with Chatbase and choose what Claude can access. Needs a Chatbase workspace on the Hobby plan or higher. Phone, SMS, Stripe, HubSpot and help desk tools need Basic or higher.
```

The detail page renders Markdown, so the lists use `- `. Without it the lines run together.

## Categories (up to 5)

Communication, Sales & marketing, Data & analytics, Productivity, Commerce & shopping.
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

On Dec 29, 2026 the directory showed 55 tools. These 14 live tools were missing.
Submitting an edit does not add new tools by itself: select **Refresh from server** in the edit form, check the
list, then submit:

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
| Search and export conversations, phone call transcripts included | Conversations tools in `docs/developer-guides/mcp`. `chatbase_export_conversations` returns the transcripts |
| Leads and collected data | `chatbase_list_leads`, `chatbase_list_collected_data` (both need `leads:read`) |
| Conversations, sentiment, escalations, help desk activity | `chatbase_get_agent_analytics`, `chatbase_list_activity_segments`. Leave topics out: they need the Business plan |
| Scheduled reports | `chatbase_save_routine`. Leave the bugs and feature requests report out: it starts from an MCP event subscription, which claude.ai connectors don't support yet |
| Actions, Procedures and Widgets | Their tools in `docs/developer-guides/mcp`; orders, refunds and bookings in `docs/user-guides/chatbot/actions` |
| Which integrations are connected | `chatbase_list_integrations` (connecting one happens in the dashboard) |
| You choose what Claude can access | `docs/developer-guides/mcp` (How sign-in works, Permissions) |
| Hobby plan or higher; Basic or higher for phone, SMS, Stripe, HubSpot and the help desk | The API's plan errors: `SUBSCRIPTION_API_RESTRICTED_PLAN` and `SUBSCRIPTION_HELPDESK_RESTRICTED_PLAN`. Phone and SMS: the plan's channel list. Stripe and HubSpot: `docs/user-guides/integrations` |
| Channels: website, mobile app (iOS and Android SDKs), WhatsApp, Messenger, Instagram, SMS, email, phone, Slack, Microsoft Teams | `docs/user-guides/chatbot/channels` |

Do not add a free plan, "best" wording or other assistants' names to the listing.
