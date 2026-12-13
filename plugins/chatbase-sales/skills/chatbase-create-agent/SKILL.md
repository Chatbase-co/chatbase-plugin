---
name: chatbase-create-agent
description: Creates a Chatbase AI agent from a website URL or sitemap, or as a copy of an existing agent for a new brand, language or client, gives it the site's logo and colors, writes real instructions, a greeting and starter questions and checks whether the crawl has finished. Use when the user says "make me a bot for mysite.com", "set up Chatbase for my store", "train an AI agent on my website", "build an AI agent from my website URLs", "build an AI support assistant from my site", "make a Spanish copy of our bot", "is my bot ready?".
---

# Create a Chatbase AI agent from your website

Creates a Chatbase AI agent from a website, where a sitemap URL gives a cleaner crawl than the homepage, or copies an existing agent for a new brand, language or client. It starts the crawl without waiting for it, gives the agent the site's logo and colors, drafts about 15 lines of instructions, a greeting and three starter questions for approval, and checks whether the agent is ready to test. Runs on the Chatbase MCP server.

Never wait for a crawl or for training: start it, finish the setup, and let the user come back.

## From a website

1. Confirm the name and URL. A sitemap URL gives a cleaner crawl than the homepage.
2. Ask in one message, skipping what you already know: what the business does, the tone, what the bot must never do, and where to send people who need a human (email, phone, or a demo or booking link). If you can browse, read the homepage instead of asking what the business does.
3. `chatbase_create_agent` with `name`, `url` and `brandFromUrl: true`. This already adds the site as a source, starts the crawl and gives the agent the site's logo and colors — don't add the site again. If `pendingSteps` contains `ADD_SOURCE`, add the site with `chatbase_create_source` (`type: "link"`, `linkType: "sitemap"` or `"crawl"`). If it contains `BRANDING`, brand it as chatbase-edit-agent describes.
4. The new agent has generic instructions. Draft real ones (role, scope, tone, handoff, never-do rules; about 15 lines), a greeting and three starter questions. Show them; on approval, `chatbase_update_agent` with `instructions`, `initialMessages` and `suggestedMessages`.
5. `chatbase_list_sources` once (the create call returns no source id) and read the site row's `metadata.crawlStatus`. Still fetching: "Your site is being read, usually for a few minutes. Ask me 'is my bot ready?' later." Done: offer three test questions with `chatbase_chat`.
6. Next steps: add FAQs or PDFs (chatbase-teach-agent), deploy from the dashboard, a check-up after a week (chatbase-agent-checkup).

## "Is my bot ready?"

`chatbase_get_agent` (`status`) and `chatbase_list_sources` (the site row's `metadata.crawlStatus` and page counts) together.

## Crawl failed

The site may block crawlers. Add the key pages (pricing, FAQ, contact) as single links with `linkType: "individual"`, and suggest adding the site's content from a PDF through chatbase-teach-agent.

## From an existing agent

1. `chatbase_list_agents`; match the template by name; confirm the new name.
2. `chatbase_clone_agent`. Training starts on its own; don't wait for it. Notion sources aren't copied.
3. Draft the new name, instructions, greeting and starter questions for the new brand or language. Ask for brand facts you don't know (contact details, website). On approval, `chatbase_update_agent` on the copy.
4. Explain that the copied sources still hold the old brand's facts and language. Offer to add the new brand's website (`chatbase_create_source`) and to delete old brand-specific sources (`chatbase_delete_source`, one confirmation each — it can't be undone).

## Ask first

Creating or cloning the agent; the instructions; each source deletion; test chats.

## Watch out

`AGENT_LIMIT_REACHED` means the plan has no free agent slot. Crawl page limits depend on the plan.
