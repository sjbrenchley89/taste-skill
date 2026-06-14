# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

**Taste Skill** is a collection of portable **Agent Skills** that upgrade AI-built frontends so they don't look templated ("anti-slop"). Each skill is a self-contained `SKILL.md` instruction file an AI coding agent (Codex, Cursor, Claude Code) loads to get stronger layout, typography, motion, and spacing direction. The repo also ships **image-generation skills** that produce reference boards (website comps, mobile screens, brand kits) rather than code.

The artifacts are the skills themselves — there is no application, build system, or test suite. The deliverable is markdown instruction content plus supporting research and example images. License is MIT (Copyright Leonxlnx). Project site: tasteskill.dev.

## Repository Structure

```
taste-skill/
├── README.md            # Public-facing skill catalog, install instructions, FAQ
├── CHANGELOG.md         # SemVer-ish history; v1 -> v2 (experimental) rationale
├── skill.sh             # Local bash skill registry (install name -> SKILL.md path)
├── LICENSE              # MIT
├── skills/              # One folder per skill, each with a SKILL.md
│   ├── llms.txt         # One-line summary of every skill (for LLM discovery)
│   ├── taste-skill/         # Default skill (v2 experimental), install name design-taste-frontend
│   ├── taste-skill-v1/      # Preserved original, install name design-taste-frontend-v1
│   ├── gpt-tasteskill/      # gpt-taste — stricter GPT/Codex variant
│   ├── image-to-code-skill/ # image-to-code — generate refs, analyze, then implement
│   ├── redesign-skill/      # redesign-existing-projects — audit-first redesigns
│   ├── soft-skill/          # high-end-visual-design
│   ├── output-skill/        # full-output-enforcement — bans placeholders/truncation
│   ├── minimalist-skill/    # minimalist-ui — Notion/Linear editorial
│   ├── brutalist-skill/     # industrial-brutalist-ui
│   ├── stitch-skill/        # stitch-design-taste — Google Stitch + DESIGN.md export
│   ├── imagegen-frontend-web/    # website comps (images only)
│   ├── imagegen-frontend-mobile/ # mobile screens/flows (images only)
│   └── brandkit/            # brand-kit boards (images only)
├── assets/              # README banner + logo
├── examples/            # Showcase images (e.g. floria-*.webp) made with the skills
├── research/            # Background writing that informed the skills
│   └── laziness/        # LLM-laziness research: findings, root-causes, remediation
└── .github/
    ├── copilot-instructions.md  # Auto-read by GitHub Copilot to enforce the standard
    └── FUNDING.yml
```

Note: the **folder name** and the **install name** differ for several skills (e.g. folder `gpt-tasteskill` → install name `gpt-taste`). The install name is the `name:` field in the SKILL.md frontmatter and is the value `skill.sh` and `npx skills` key off of.

## Skill Format

Each skill is a directory under `skills/` containing a single `SKILL.md`. There are no `scripts/`, `references/`, or `assets/` subfolders inside skill folders here — everything lives in the one markdown file.

### Frontmatter

YAML frontmatter with exactly two fields (no `license`, `metadata`, etc. on the current skills):

```yaml
---
name: design-taste-frontend
description: Anti-slop frontend skill for landing pages, portfolios, and redesigns...
---
```

- `name`: the **install name** (kebab-case). This is what `--skill` and `skill.sh` resolve. It does not have to match the folder name.
- `description`: a dense, trigger-rich sentence (often several sentences) describing what the skill does and when to load it. These run long by design — they encode hard rules and scope so the agent can self-select the skill.

### Body conventions (observed in `skills/taste-skill/SKILL.md`)

- Imperative instructions written for another AI agent, not for end users.
- Numbered sections (`## 0. BRIEF INFERENCE`, `## 1. THE THREE DIALS`, etc.) with sub-sections (`### 0.A`).
- The flagship `taste-skill` uses three 1-10 **dials** declared inline in the body: `DESIGN_VARIANCE`, `MOTION_INTENSITY`, `VISUAL_DENSITY` (baseline `8 / 6 / 4`). Dials are set conversationally / inferred from the brief — users are explicitly told **not** to edit the file to change them.
- Hard "anti-slop" rules: anti-default discipline, AI-Tell bans, and a **complete em-dash ban** (no `—` anywhere — use `-` or restructure). This is enforced repo-wide in skill copy.
- A pre-flight checklist gates "shipping" the generated UI.

## How Skills Are Installed and Used

Skills install via the `npx skills add` CLI (vercel-labs/agent-skills), which scans the `skills/` folder:

```bash
# Install all skills
npx skills add https://github.com/Leonxlnx/taste-skill

# Install one skill by its install name (the frontmatter `name:`, not the folder)
npx skills add https://github.com/Leonxlnx/taste-skill --skill "design-taste-frontend"
```

Skills can also be used by copying a `SKILL.md` into a project or pasting it into a ChatGPT / Codex conversation. They are framework-agnostic (React, Vue, Svelte, vanilla).

### `skill.sh`

A small bash helper that holds a local registry mapping each **install name** to its SKILL.md path:

```bash
source ./skill.sh                  # prints usage + available skill names
source ./skill.sh design-taste-frontend  # prints skills/taste-skill/SKILL.md (note: keyed by registry key, see below)
```

Important: the `SKILLS` associative array in `skill.sh` is keyed by **folder-ish short names** (e.g. `taste-skill`, `gpt-taste`, `image-to-code-skill`), not always identical to the frontmatter install names. When editing skills, keep `skill.sh`, the frontmatter `name:`, the README table, and `skills/llms.txt` consistent.

## Editing Conventions

When modifying or adding skills, update **all four** registries that reference a skill so they stay in sync:

1. The skill's `SKILL.md` (frontmatter `name:` + `description:`, plus body).
2. `skill.sh` — add/rename the entry in the `SKILLS` map (path must point at the SKILL.md).
3. `README.md` — the Skills table (folder name, install name, description) and the "Which one should I use?" guidance.
4. `skills/llms.txt` — the one-line summary line for the skill.

Other rules drawn from repo history and the copilot instructions:

- **No em-dashes** (`—`) in skill copy or generated UI text. The v2 rewrite purged them deliberately; use `-` or rewrite the sentence. (A handful remain only where they intentionally reference the rule itself.)
- **Versioning**: experimental pre-releases iterate freely; the API (install names, dial names, section structure) locks at a stable release. The current default `taste-skill` is **v2 (experimental)**; the original is preserved unchanged as `taste-skill-v1`. Never break the v1 behavior or rename its install name.
- **Record changes** in `CHANGELOG.md` (sections grouped under Unreleased / version headings).
- **No placeholders / no truncation** in any generated implementation — write complete, working code. This is the entire premise of `output-skill` and is repeated in `.github/copilot-instructions.md`.
- Image-generation skills (`imagegen-frontend-web`, `imagegen-frontend-mobile`, `brandkit`) output **images only, never code**; keep that boundary explicit in their copy.

## Research

`research/` holds background writing that shaped the skills. The main topic is **LLM laziness** (`research/laziness/`): why models emit incomplete output (placeholder code, truncation, skipped sections), organized into `findings/`, `root-causes/`, and `remediation/`. This research underpins `output-skill` and the anti-slop rules. Treat it as reference material, not instruction files agents load.
