---
name: store-answer-writer
description: Writes the FAQ, shipping, returns and product answers an online store is missing, using only facts the merchant confirms. Use after a readiness check or audit, or when the user says "write the missing answers", "fix my FAQ", "draft my shipping policy page", "my return policy says two different things". Needs a sign-in.
---

# Store answer writer

1. Tell the user this needs a Chatbase sign-in.
2. Call `chatbase_get_store_skill` with `skill: "store-answer-writer"` and follow the `steps` it returns.

If the user doesn't want to sign in, stop here and offer what the readiness check already found. Don't make up the steps.
