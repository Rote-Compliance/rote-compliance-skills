# AGENTS.md — Rote Compliance Skills

Public Apache-2.0 repository of self-contained compliance skills (`skills/<skill-name>/SKILL.md`) and framework appendices (`frameworks/`). See `README.md` for the full catalog and usage patterns.

## Conventions & Guardrails

- **Self-contained skills:** Each skill lives at `skills/<skill-name>/SKILL.md` with YAML frontmatter (`name`, `description`, `version`, and `default_framework` where applicable), at least two few-shot examples, and no platform or runtime dependencies.
- **Framework appendix pattern:** Multi-framework skills compose with appendix files in `frameworks/*.md` rather than hardcoding a single framework.
- **Cross-agent discovery:** Skills in `skills/` are wired for both Claude plugins (`.claude-plugin/plugin.json`) and Antigravity (`.agents/skills.json`). Keep both aligned when restructuring skill directories.
- **Public repository hygiene:** Never commit personal filesystem paths, private credentials, or real client data.
- **Concurrent sessions:** Check `git status` before modifying files; use a linked git worktree under `.worktrees/<task>` when another branch or session is active.
