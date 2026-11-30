# hainesm6-agent-skills

My agent skills, packaged as a Claude plugin marketplace so one repo installs them
everywhere: Claude Code, claude.ai, the desktop app, Claude in Chrome and mobile.

## Install

**claude.ai / desktop app (covers web, Chrome and mobile too):**
Plugins → Add → Add marketplace → enter `hainesm6/hainesm6-agent-skills` → Sync,
then install the `hainesm6-agent-skills` plugin.

**Claude Code:**
```
/plugin marketplace add hainesm6/hainesm6-agent-skills
/plugin install hainesm6-agent-skills@hainesm6-agent-skills
```

Skills appear as `hainesm6-agent-skills:<skill-name>`.

## Update

Push to `main`, then re-sync the marketplace (claude.ai: Sync; Claude Code:
`/plugin marketplace update hainesm6-agent-skills`).

## Add a skill

Create `skills/<skill-name>/SKILL.md`:

```markdown
---
name: <skill-name>
description: What it does and when Claude should use it.
---

Instructions for Claude.
```

Supporting files (`scripts/`, `references/`, `assets/`) can sit alongside `SKILL.md`.
Bump `version` in `.claude-plugin/plugin.json` when you release changes.

## Layout

```
.claude-plugin/
  marketplace.json   # the marketplace; lists the one plugin (this repo root)
  plugin.json        # plugin manifest
skills/
  <skill-name>/SKILL.md
```
