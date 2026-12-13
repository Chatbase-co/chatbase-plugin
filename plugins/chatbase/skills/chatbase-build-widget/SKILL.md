---
name: chatbase-build-widget
description: Builds, changes or deletes a Chatbase Widget, the card, form, list or chart that a Chatbase AI agent's Action shows inside the chat, such as an order card, a booking form or a product list with prices. Writes the widget code, checks it with a dry run against the same rules as the dashboard's Widget editor, fixes every error and saves it. Asks for approval first when an enabled Action already shows the widget, because an update goes live at once. Use when the user says "show the order as a card", "add a booking form", "make the product widget show prices", "the widget looks wrong", "delete the old widget".
---

# Build, change or delete a Chatbase widget

Builds, changes or deletes a Chatbase Widget, the card, form, list or chart that an Action shows in the chat. The assistant writes the widget code, checks it with a dry run against the same rules as the dashboard's Widget editor, fixes every error, then saves it. A change to a widget that an enabled Action uses goes live at once, so it shows what changes and asks first. Runs on the Chatbase MCP server.

You write the code; the server checks it exactly as the dashboard's Widget editor does and refuses it with every error if anything is wrong. Read the reference, draft, dry-run until clean, then save.

## Steps

1. `chatbase_list_agents` for the `agentId`. To change a widget, `chatbase_list_widgets`, then `chatbase_get_widget`: keep its `updatedAt`, `functions` and `attachedActions`.
2. Find out what the widget shows and where its data comes from:
   - An Action that calls an API and shows a widget (`customActionType` `server-with-widget`): the widget's variables are filled from the API response. Its field names are in `attachedActions[].apiResponse.fields`; name the schema fields to match them exactly.
   - An Action that only shows a widget (`widget-only`): the variables come from what the Action collects (`collectedVariables`) or are fixed in `defaultState`.
   - A new widget with no Action yet: agree the variable names with the user first, since the Action will have to supply them.
3. `chatbase_get_widget_reference`: `overview` first, then `components`. Add `functions` for buttons and forms, `states` for loading and error views, `design` and `examples` for layout. Use `types` when a prop's exact values matter, and `icons` with a `query` to find an icon name. Never guess a component, prop or icon.
4. Draft all of it:
   - `schemaCode`: a Zod object with every variable the markup reads.
   - `defaultState`: a realistic value for every variable. It is what the user sees until real data arrives.
   - `jsxCode`: widget components only, no HTML elements and no React hooks. Keep it small; a widget sits in a chat window about 366px wide.
   - `functions`: one entry for every `functionName` the markup calls, as `{ handler, config }`.
   - `stateConditions`: only for a widget with State components; `{}` otherwise.
5. Send it with `dryRun: true`. Fix every error in the list, then dry-run again. After three failed rounds, simplify the widget instead of patching further.
6. Save with `chatbase_create_widget`, or `chatbase_update_widget` with only the changed fields and `expectedUpdatedAt`. Give the user the `dashboardUrl` to see it.
7. A new widget shows to nobody until an Action uses it. Attach it with an action tool that sets an Action's widget, if this server has one; otherwise ask the user to pick it in the Action's settings from the dashboard.
8. Offer to test it with `chatbase_chat`, asking something that makes the agent run the Action. Say first that it uses credits and appears in the conversation logs.

## Changing a live widget

- An update is live at once in every Action in `liveInActions`. When one of them is enabled, show the user what changes and get approval first.
- `functions` replaces the whole map. Start from the `functions` you read, change what you need, and send all of it back.
- On `WIDGET_CHANGED`, someone edited the widget meanwhile: read it again and reapply your change. Never resend the same payload.
- The dashboard's draft is updated to match each write. On `WIDGET_HAS_DRAFT`, the user has unpublished dashboard changes to this widget: ask them to publish or discard those changes, then read it again.

## Secrets in functions

Header, parameter and URL-query values of `server` and `upload` functions read as `[set]`. Leave `[set]` in place to keep a stored value, and write a real value only when the user gives you a new one. A `[set]` with nothing stored behind it is dropped and named in `warnings`; ask the user for that value. Never repeat a secret the user gives you back in your reply.

## Deleting

Confirm first: no tool restores a widget. The Actions in `detachedActions` keep their type but show nothing afterwards. Tell the user each one needs another widget attached, or a type that shows no widget.

## Common mistakes

- A schema field named differently from the API response field, so the widget renders empty.
- A variable read in the markup but missing from `schemaCode` or `defaultState`.
- A button calling a `functionName` that has no entry in `functions`.
- Rebuilding the whole widget for a small change. Change only what was asked and keep the rest word for word.
