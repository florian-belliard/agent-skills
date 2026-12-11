# Agent skills

Plugins and Agent Skills by Florian Belliard, free to install and to adapt (MIT).

**Looking for a flat to rent in France?** This repository hosts [`rental-search`](plugins/rental-search/README.md), a free plugin for Claude (beta). Several times a day it reads the new listings, keeps those that match your criteria, files them in Notion and emails you a recap. It prepares your applications, and nothing goes to an agency or a landlord without your ok. It looks for whole flats: not a room in a flatshare, not a house.

> [!WARNING]
> **Beta, tested by its author only**, on his own Claude account and computer: it may well not work on yours. If something breaks, or if you have any feedback, [tell him](https://github.com/florian-belliard/agent-skills/issues/new/choose), in French or in English.

You need a computer with the Claude desktop app ([download](https://claude.com/download)), a paid Claude plan (it does not work with ChatGPT, nor on Claude's free plan), a Gmail address and a free Notion account. **[Install and start](plugins/rental-search/README.md)** · En français : [démarrage rapide](plugins/rental-search/LISEZMOI.md)

The rest of this page is for other plugins and for contributors.

## What's here

- **Plugins**, in `plugins/<name>/`: a tool built on one vendor's features, installed from that vendor's catalog. Today they are all Claude plugins, listed in `.claude-plugin/marketplace.json`.
- **Portable skills**, in `skills/<name>/`: plain [Agent Skills](https://agentskills.io) that any agent supporting the format can load. None yet. The plugins below are not portable skills: do not install them with `npx skills add`, which would copy their skills without the plugin they need.

A tool offered to several vendors stays one folder, with one manifest per vendor inside. [`CONTEXT.md`](CONTEXT.md) explains the layout.

## Install a Claude plugin

- **Claude desktop app, claude.ai and Cowork**: open **Customize > Plugins** (the sidebar may show **Plugins** or **Explore** instead), select **Add > Add marketplace**, choose **Add from a repository** if asked, enter `florian-belliard/agent-skills`, then add the plugin. It is saved to your account, so Claude Code receives it too when you sign in there with the same account.
- **Claude Code** (2.1.275 or later): `/plugin install <plugin> --marketplace florian-belliard/agent-skills` (from 2.1.292, also `claude plugin install <plugin> --marketplace florian-belliard/agent-skills` in a shell). On an older version: `/plugin marketplace add florian-belliard/agent-skills`, then `/plugin install <plugin>@florian-belliard`. A plugin installed this way stays in Claude Code: it is not added to your Claude account, so the desktop app and claude.ai do not receive it. Each plugin's page says where it runs.

A plugin's skills rely on each other and on the vendor's features: install the plugin, never its skills one by one, a copy of its files, or `npx skills add`. `rental-search` runs in Claude's apps only: ChatGPT and other assistants cannot run it. An AI agent asked to install a plugin for someone cannot do it by reading these files: give the person the install steps above.

## Updates

Plugins carry no version number: every change merged to `main` is the new version.

- **Desktop app and claude.ai**: in **Customize > Plugins**, turn on **Sync automatically** for this marketplace, or use **Check for updates**.
- **Claude Code**: auto-update is off by default for marketplaces outside Anthropic's. Turn it on in `/plugin` › **Marketplaces** › `florian-belliard` › **Enable auto-update**, or update by hand with **Update marketplace** on the same screen.

## Catalog

<!-- One "### `plugin`" heading per plugin, then one "| `skill` | … |" row per skill.
     `task check` fails when this section and plugins/ disagree. -->

### `rental-search`

A rental search agent for the Claude desktop app, in beta: whole flats to rent in France, optimised for Paris. It needs a paid Claude plan, Notion and Gmail, and does its best work with the computer awake and the Claude app open at run times. To start, open the Claude desktop app and say "I'm looking for a flat to rent, help me set up the agent." In French: « Je cherche un appartement à louer, aide-moi à configurer l'agent. » The rest, privacy and removal included: [`plugins/rental-search/README.md`](plugins/rental-search/README.md).

| Skill | What it does | Requires |
|---|---|---|
| `setup` | Sets the agent up in conversation, in seven steps, and resumes where the user stopped. | Notion and Gmail connectors, scheduled tasks; the built-in browser is recommended |
| `run` | One pass, started by the scheduled tasks: new listings filtered, deduplicated, scored and filed in Notion, then an email recap. | Notion, Gmail; the built-in browser on the computer (a cloud fallback reads emails only) |
| `apply` | Applies to the listings the user names, and drafts replies to agencies. Nothing is sent without the user's ok. | Built-in browser, Gmail, Notion |
| `tune` | Changes a running agent (criteria, pause, hours, sites) and answers questions about a listing. | Notion, scheduled tasks; the built-in browser to update alerts |

## Feedback and contributing

Questions, bugs and ideas, in French or in English: [open an issue](https://github.com/florian-belliard/agent-skills/issues/new/choose), or write to support@florianbelliard.com if you have no GitHub account. A security problem goes through [`SECURITY.md`](SECURITY.md), never an issue. To change the code or a skill, read [`CONTRIBUTING.md`](CONTRIBUTING.md) first.

## License

MIT. See [`LICENSE`](LICENSE).
