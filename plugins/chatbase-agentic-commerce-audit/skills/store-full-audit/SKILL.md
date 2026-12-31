---
name: store-full-audit
description: Runs a deeper readiness audit of the user's own online store. Reads up to 40 public pages, tests 25 shopper questions, shows the evidence for every problem and returns a ranked fix list. Use after a store readiness check, or when the user says "full audit", "check more of my products", "give me the whole fix list", "re-check my store". Needs a sign-in.
---

# Full store audit

1. Tell the user this needs a Chatbase sign-in.
2. Call `chatbase_get_store_skill` with `skill: "store-full-audit"` and follow the `steps` it returns.

If the user doesn't want to sign in, stop here and offer what the readiness check already found. Don't make up the steps.
