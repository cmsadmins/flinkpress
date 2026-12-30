# Flinkpress plugin for Claude Code and Codex

Flinkpress hosts WordPress sites and lets your own AI agent build and change them. This plugin connects Claude Code or Codex to the Flinkpress server at `https://flinkpress.com/mcp` and adds the Flinkpress skills.

You sign in with your Flinkpress account (OAuth). The plugin holds no password, key or token.

## Install in Claude Code

In a terminal:

```
claude plugin install flinkpress --marketplace cmsadmins/flinkpress
```

Or in a Claude Code session:

```
/plugin install flinkpress --marketplace cmsadmins/flinkpress
```

Then sign in: run `/mcp`, pick `plugin:flinkpress:flinkpress` and choose Authenticate. Your browser opens the Flinkpress sign-in page.

In VS Code with the Claude Code extension, open this link: [Install in VS Code](vscode://anthropic.claude-code/install-plugin?plugin=flinkpress&marketplace=cmsadmins/flinkpress)

## Install in Codex

```
codex plugin marketplace add cmsadmins/flinkpress
```

Then open `/plugins` in Codex, pick Flinkpress, install it and sign in when asked. If you skipped the sign-in, run `codex mcp login flinkpress`.

Codex answers `Auth required` when it cannot keep the sign-in in the keyring of your system. Set `mcp_oauth_credentials_store = "file"` in `~/.codex/config.toml`, then run `codex mcp logout flinkpress` and `codex mcp login flinkpress`.

The browser does not open, or the sign-in fails in another way: [Your AI does not connect](https://flinkpress.com/docs/help/ai-connection/#signin).

## Getting started

Ask your agent: "Show me my Flinkpress sites and what to do next." It lists your sites and offers the next step.

## Skills

| Skill | What it does |
|---|---|
| `flinkpress-start` | Creates a private draft site, asks about your business, builds the site with the Leitvia skills and reports with a preview link. |
| `flinkpress-edit` | Changes texts, images, pages, the menu, colors and fonts of an existing site and offers to undo it. |
| `flinkpress-care` | Restore points, backups, exports, stage, domain and updates. |
| `flinkpress-golive` | Publishing a site, plans and add-ons. |

The skills in this plugin are short starters. Each one loads the current text from the Flinkpress server with the tool `skill_load`, so you always get the latest version without updating the plugin. If a skill changes while you work, the next answer of the server tells your agent to load it again.

The plugin itself changes rarely. To let Claude Code update it on its own, run `/plugin`, open Marketplaces, choose `flinkpress` and turn on auto-update.

In Claude Code the plugin also adds a session start hook. It prints a short note on the first step and on signing in. It makes no network request.

## Privacy

Flinkpress is run by CMS ADMINS in Germany, and your sites and account data are stored in Germany. The plugin only talks to `flinkpress.com`. Details: [privacy policy](https://flinkpress.com/privacy-policy/), [terms](https://flinkpress.com/terms/), [legal notice](https://flinkpress.com/legal-notice/).

Documentation: [connect Claude Code and Codex](https://flinkpress.com/docs/connect/claude-code-and-codex/), [what your AI may do](https://flinkpress.com/docs/connect/permissions/), [all tools](https://flinkpress.com/docs/reference/tools/), [all pages](https://flinkpress.com/docs/). Support: support@cms-admins.de

## License

GPL-2.0-or-later, see [LICENSE](LICENSE).
