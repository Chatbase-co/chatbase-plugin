---
name: support-agent-builder
description: Builds a Chatbase AI support agent for the user's own online store from its website and confirmed answers, with the store's logo and colors, then tests it on the shopper questions the store failed. Use when the user says "build me a support agent", "make a chatbot for my store", "answer these questions for my customers". Needs a sign-in and a Chatbase account that can create agents.
---

# Support agent builder

1. Tell the user this needs a Chatbase sign-in.
2. Call `chatbase_get_store_skill` with `skill: "support-agent-builder"` and follow the `steps` it returns.

If the user doesn't want to sign in, stop here and offer what the readiness check already found. Don't make up the steps.
