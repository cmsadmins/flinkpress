---
name: flinkpress-care
description: Looks after an existing Flinkpress site. Checks its state, creates a restore point before risky changes, restores a point or a daily backup on request after the person confirmed it, makes exports, works with a stage, connects a domain and ends every session with a check. Use it for undoing a change, for backups, export, stage, domain and updates. Changes of content and look go through flinkpress-edit.
---

Call the tool skill_load with name `flinkpress-care` and follow the current text it returns. Files it links come from skill_load too, with the argument file.

No flinkpress tools? The person signs in: in Claude Code /mcp, flinkpress (plugin:flinkpress:flinkpress), Authenticate; in Codex when installing the plugin or with `codex mcp login flinkpress`. Never ask for a password.
