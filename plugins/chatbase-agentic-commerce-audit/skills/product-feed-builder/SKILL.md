---
name: product-feed-builder
description: Turns an online store's product export into a file in OpenAI's product feed format and lists every product with missing or invalid fields. Use when the user says "build my product feed", "make a feed for ChatGPT", "check my product data". Needs a sign-in.
---

# Product feed builder

1. Tell the user this needs a Chatbase sign-in.
2. Call `chatbase_get_store_skill` with `skill: "product-feed-builder"` and follow the `steps` it returns.

If the user doesn't want to sign in, stop here and offer what the readiness check already found. Don't make up the steps.
