# Socotra Buddy

A Socotra platform knowledge plugin for **Claude Code**, **Claude Cowork**, and **Cursor**. Ships a bundled mirror of [docs.socotra.com](https://docs.socotra.com) plus a curated config reference so you get grounded, actionable answers about Socotra configuration, Java plugins, and the API — without leaving your editor or hitting the web.

## What it does

Two knowledge sources work together:

- **Config reference** (`reference/`) — handcrafted schemas, workflows, and rules for every config component (coverages, exposures, products, coverage terms, charges, fields, quantifiers, and more)
- **Corpus** (`corpus/`) — 248-page AI-ready mirror of docs.socotra.com for official backing, API specs, and platform behavior

The AI knows to check the config reference first for hands-on config work, and fall back to the corpus for official documentation.

## Installation

### Claude Code

```bash
claude plugin install https://github.com/joshlawrence-web/socotra-buddy/releases/latest/download/socotra-buddy.plugin
```

Or download `socotra-buddy.plugin` from [Releases](https://github.com/joshlawrence-web/socotra-buddy/releases) and run:

```bash
claude plugin install ./socotra-buddy.plugin
```

### Claude Cowork

1. Download `socotra-buddy.plugin` from [Releases](https://github.com/joshlawrence-web/socotra-buddy/releases)
2. Drag the `.plugin` file into the Cowork chat, or go to **Settings → Plugins → Install from file**

### Cursor

1. Clone this repo to `~/socotra-buddy`:
   ```bash
   git clone https://github.com/joshlawrence-web/socotra-buddy.git ~/socotra-buddy
   ```
2. Copy the rule file into your project:
   ```bash
   mkdir -p /path/to/your/project/.cursor/rules
   cp ~/socotra-buddy/cursor/socotra-buddy.mdc /path/to/your/project/.cursor/rules/
   ```
3. The rule activates automatically when you ask Cursor about Socotra configuration, plugins, or the API.

> **Note:** The Cursor rule references files at `~/socotra-buddy/`. If you cloned elsewhere, update the paths in `socotra-buddy.mdc`.

## Corpus

The plugin bundles AI-ready Markdown derived from the public `docs.socotra.com` site (248 pages). Raw HTML is not included — derived content covers the vast majority of use cases.

The corpus is a point-in-time snapshot. Check `fetched_at` timestamps in `corpus/manifest.json` to gauge how current it is.

## Notes

- Never use or cite `ccdocs.socotra.com` — that domain is EOL.
- The config reference files in `reference/` are handcrafted and may be more up-to-date than the corpus for structural config questions.
