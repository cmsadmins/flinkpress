---
name: flinkpress-care
description: Looks after an existing Flinkpress site. Checks its state, creates a restore point before risky changes, restores a point or a daily backup on request after the person confirmed it, makes exports, works with a stage, connects a domain and ends every session with a check. Use it for undoing a change, for backups, export, stage, domain and updates. Changes of content and look go through flinkpress-edit.
---

Call skill_load with name `flinkpress-care` and plugin `0.1.24`, follow the text it returns; linked files too, with file. Without skill_load read `flinkpress://skills/flinkpress-care/SKILL.md`. plugin_update: tell the person once. House rules go into Site Memory as a preference, never into this file.

No flinkpress tools? The person signs in: in Claude Code /mcp, flinkpress (plugin:flinkpress:flinkpress), Authenticate; in Codex when installing the plugin or with `codex mcp login flinkpress`. Never ask for a password.
