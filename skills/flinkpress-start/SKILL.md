---
name: flinkpress-start
description: Starts a new website on Flinkpress. Creates a private draft site for the account that connected this agent, waits until it is ready, asks about the business, agrees on the look, builds the site with the Leitvia skills, checks it and reports with a preview link. Use it first, whenever a person wants a new site or asks what to do after connecting.
---

Call skill_load with name `flinkpress-start` and plugin `0.1.25`, follow the text it returns; linked files too, with file. Without skill_load read `flinkpress://skills/flinkpress-start/SKILL.md`. plugin_update: tell the person once. House rules go into Site Memory as a preference, never into this file.

No flinkpress tools? The person signs in: in Claude Code /mcp, flinkpress (plugin:flinkpress:flinkpress), Authenticate; in Codex when installing the plugin or with `codex mcp login flinkpress`. Never ask for a password.
