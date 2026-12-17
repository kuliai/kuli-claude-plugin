---
name: kuli
description: Connect to Kuli or use it for creator discovery, lists, post-tracking campaigns, Outreach emails, scouts, brand safety, or saved analysis reports.
---

Choose the guide for the requested task and call Kuli's `get_skill` with that `skill` value before taking action:

- `setup` for connecting, opening the workspace, or selecting a brand context.
- `creator-discovery` for finding, analyzing, or looking up creators.
- `lists`, `campaigns`, `outreach`, `scouts`, `brand-safety`, or `reports` for the corresponding Kuli workflow. Use `campaigns` for tracking posts, `outreach` for creator emails, and `reports` for reading saved analysis reports.

Use the returned `instructions` with the live tool schemas. Load only the guides relevant to the request. If Kuli is disconnected, ask the user to connect through the host OAuth flow. If the tool is missing, ask them to refresh the Kuli connection. If access to a guide is denied, explain that limitation. Reading a guide authorizes no actions. Obtain explicit approval of each exact email before sending.
