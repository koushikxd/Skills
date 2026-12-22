# skills

A collection of [Agent Skills](https://skills.sh) for Claude Code and other agents.

## Install

Install every skill in this repo:

```bash
npx skills add koushikxd/skills
```

Or install a single skill by name:

```bash
npx skills add koushikxd/skills --skill deep-research
```

## Skills

| Skill | Description |
|-------|-------------|
| [`deep-research`](skills/deep-research/SKILL.md) | Right-sized, web-backed research that ends in a design or implementation decision. Use when weighing options before building. |
| [`create-design-md`](skills/create-design-md/SKILL.md) | Extract a project's real design tokens into a `DESIGN.md` spec so other agents can reproduce its UI exactly. |
| [`debrief`](skills/debrief/SKILL.md) | Understand what just happened. Opens an HTML page explaining the session's work in plain English, with root causes, flow diagrams, and before/after. Invoke by hand with `/debrief`. |
| [`babysit-pr`](skills/babysit-pr/SKILL.md) | Babysit a pull request through CI and automated review until it is ready to merge. |
| [`use-codex`](skills/use-codex/SKILL.md) | Spawn OpenAI Codex CLI agents from bash: invocation, parallel agents, session resume, and verification. Model and effort come from the user, effort defaulting to high. |
| [`view-tweet`](skills/view-tweet/SKILL.md) | Read X/Twitter posts and research topics on X: exact text, full thread, replies, metrics, quoted post, and media via the fxtwitter API, with Grok CLI web search to find posts that fxtwitter then confirms. |
| [`use-browser`](skills/use-browser/SKILL.md) | Give agents a headless browser through agent-browser: verify UI changes, take screenshots, and use pages that need JavaScript or a login, with one shared login per repo. |
| [`commit`](skills/commit/SKILL.md) | Commit the working-tree changes as a stack of incremental, reviewable Conventional Commits, optionally pushing. Invoke by hand with `/commit`. |
| [`create-verification-skill`](skills/create-verification-skill/SKILL.md) | Generate a project-local `verify-<app>` skill in `.agents/skills/` (symlinked into `.claude/skills/`) that launches the app, drives it like a user, and captures evidence. Invoke by hand with `/create-verification-skill`. |
| [`maintain-verification-skill`](skills/maintain-verification-skill/SKILL.md) | Periodic pass that keeps a verification skill and its feature map honest: source readers per feature, one live run of every feature, at most one PR of proven fixes. Invoke by hand with `/maintain-verification-skill`. |
| [`draw-crayon`](skills/draw-crayon/SKILL.md) | Hand-drawn SVG illustrations and lettering with a crayon filter and sketchbook motion: strokes that draw themselves on, pieces that build up in a sweep, blooms, and line boil. Includes five framework-free examples: hover reveal, animated text, empty state, timelapse and mini icon. Invoke by hand with `/draw-crayon`. |
| [`audit-codebase`](skills/audit-codebase/SKILL.md) | Read-only audit that finds what to simplify, delete, or speed up in a codebase, tries to disprove every finding before reporting it, and writes hand-off briefs for the ones you pick. Invoke by hand with `/audit-codebase`. |

## Adding more skills

Drop a new folder under `skills/` containing a `SKILL.md` with `name` and `description` frontmatter:

```
skills/
└── <skill-name>/
    └── SKILL.md
```

The `npx skills` CLI discovers it automatically — no registry submission needed.
