# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Qlerify Plugins is a plugin distribution repository that packages AI agent skills for working with Qlerify — a domain modeling and workflow management platform. The plugins enable AI assistants (Claude Code, Gemini CLI, Cursor) to synchronize domain-driven design (DDD) models between local codebases and Qlerify workflows.

There is **no build system, no dependencies, and no tests**. This is a pure documentation/configuration project distributed via Git.

## Architecture

The repository has two layers:

1. **Marketplace registry** (`.claude-plugin/marketplace.json`) — registers the plugin collection for Claude Code's marketplace system.
2. **Plugin packages** — `plugins/qlerify/`, the plugin users install, with every skill: the Qlerify modeler skills
   and the Qlerify Live connector skill. `plugins/mcp-companion/` is the earlier plugin with the modeler skills only.

### Plugin Structure

```
plugins/qlerify/
├── .claude-plugin/plugin.json   # Plugin manifest (name, version, keywords)
└── skills/
    ├── workflow-creation/       # Build and validate Qlerify workflows, reverse-engineer code into aggregates
    ├── code-generation/SKILL.md # Generate code from a Qlerify domain model
    ├── sync/SKILL.md            # Bidirectional domain model sync skill
    ├── download/SKILL.md        # Fast data export via curl+jq skill
    ├── connector-building/
    │   ├── SKILL.md             # Build, test and fix Qlerify Live connectors for a whole workflow
    │   └── references/
    │       └── connector-rules.md  # The connector rules, read before the first connector
    ├── live-view/SKILL.md       # From a request to a live view: model, load into Live, connectors, figures, link
    └── case-status/SKILL.md     # Answer where a case stands and what is waiting, with a key that only reads

plugins/mcp-companion/           # Frozen: the modeler skills as they were before they moved into plugins/qlerify/
```

**`mcp-companion` is frozen.** It stays in the marketplace only so existing installs keep working, until it is
removed. Make every skill change in `plugins/qlerify/` and do not edit or version-bump `plugins/mcp-companion/`.

**`case-status`, `connector-building` and `live-view` are copies: never edit them here.** Their originals are in the
qlerify-live repo, in `src/mcp/skills/`, because Qlerify Live delivers them itself over MCP. This plugin carries them
for apps that take no skills from a server. Change them there and copy them here with the command in qlerify-live's
`CLAUDE.md` ("Skills: one original, a copy in the plugin"), then bump the version as below. The other skills have
their originals here.

### Key Design Decisions

- **Skills are markdown files** with YAML frontmatter — no code compilation needed.
- **settings.json uses an explicit allowlist** — only listed tools/commands are permitted. The plugin has read-only file access and no write/edit capabilities.
- **Multi-platform**: The same skill markdown files are shared across Claude Code (marketplace plugin), Gemini CLI (git path install), and Cursor (remote rules). Installation mechanisms differ per platform (see README.md).
- **The download skill bypasses AI context processing** by piping `curl | jq` directly to files for ~100x faster large data exports.

## Versioning (don't forget the bump)

**Every releasable change to the plugin requires a version bump — this is easy to forget, so treat it as a required step of the change, not an afterthought.** Any edit that will be published (a skill, a reference doc, a tool description, `settings.json`) counts.

Bump the changed plugin's version in **both** files, keeping them **identical**:

- `plugins/<plugin>/.claude-plugin/plugin.json` → `version`
- `.claude-plugin/marketplace.json` → the `version` **inside that plugin's entry** of the `plugins` array. Do **not**
  touch the marketplace's own top-level `version` (currently `1.0.0`) — that tracks the marketplace itself, not the
  plugin.

Follow semver: **patch** (`0.4.14 → 0.4.15`) for doc fixes and wording tweaks, **minor** (`0.4.x → 0.5.0`) for new skills, tools, or capabilities. Do the bump in the same commit as the change so a release is never published with a stale version.

## Domain Concepts

The skills operate on DDD concepts from Qlerify workflows: **Entities** (persistent domain objects), **Commands** (state-changing operations), **Read Models/Queries** (data retrieval views), **Aggregate Roots**, **Bounded Contexts**, **Domain Events**, **Lanes** (actors/systems), and **Groups** (workflow phases).

## Integration

The modeler skills require a configured Qlerify MCP server (`https://mcp.qlerify.com`) with API key authentication.
The MCP server provides 29+ tools for CRUD operations on workflow elements.

`connector-building`, `live-view` and `case-status` require the Qlerify Live MCP server
(`https://<live-domain>/mcp`), configured under the name `qlerify-live` with a token from Live's Organization admin →
MCP tab. Its tools come from qlerify-live's `src/mcp/`. `live-view` also needs the modeler server to build a new
view. `case-status` is checked from qlerify-live with `npm run eval:asking:fixture`, which asks a real agent a
set of questions with known answers, and with `npm run eval:compare`, which puts 24 questions both to an agent that
looks the answers up and to one that uses `ask` (it needs an AI provider): run both after changing that skill.
`workflow-creation/references/live-readiness.md` holds what Live needs from a model; keep it in step with
qlerify-live's model checks (`modelProblems` in `src/twin/apply-plan.ts`).
