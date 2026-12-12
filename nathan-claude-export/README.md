# Nathan's Claude Skills & Plugins — Install Guide

Portable export of the custom skills and plugins from my Claude account, for installing into another Claude desktop instance (or claude.ai / Claude Code).

## What's inside

```
README.md
plugins/        14 plugin bundles (*.plugin.zip) — skills + agents + manifest, install as a unit
skills/         16 individual skill zips — same skills, for installing one at a time
repo-skills/    17 skills from the "claude skills" GitHub repo (Anthropic's public skills; reference copies)
```

### Plugins (`plugins/`)
| Plugin | Purpose |
|---|---|
| brain-dump | Turns chaotic idea dumps into a structured action system |
| brand-voice | Discover brand materials, generate guidelines, enforce voice (includes `quality-assurance` agent) |
| codebase-index | Relationship/dependency maps for component-based codebases |
| design-brief | Interview-driven design brief |
| design-system-session-log | Logs OptumRx design-system sessions to the Obsidian vault |
| figma-console-api | Figma Plugin API patterns for the Console MCP |
| job-hunter | Job search, tracker, tailored resume/cover letter workflow |
| meeting-insights-analyzer | Behavioral/communication insights from meeting transcripts |
| meeting-note-synthesis | Meeting notes → linked Obsidian notes (4 OptumRx projects) |
| optum-theme | Optum brand system for PowerPoint (54 layouts) |
| persuasive-pitch-coach | Structure/stress-test persuasive writing |
| pitch-deck | Persuasive pitch deck builder |
| product-case-study | Research-backed product design case study builder |
| ps-theme | Publicis Sapient "PS Radiant Red" PowerPoint theme (184 layouts; ~25 MB) |

`skills/` contains the skills from those plugins (brand-voice is split into `brand-voice-enforcement`, `discover-brand`, `guideline-generation`).

## Install — Claude desktop (recommended: plugins)

1. Open Claude desktop → **Customize** (or **Settings → Customize**) → **Plugins**.
2. Choose **Upload plugin** (or **Add → Upload**) and select a `plugins/<name>.plugin.zip`. Repeat per plugin.
3. Make sure each plugin is toggled **on**. Start a new chat; invoke by name (e.g. `/ps-theme`) or just describe the task.

## Install — individual skills

1. Claude desktop → **Settings → Capabilities → Skills** (or **Customize → Skills**) → **Upload skill**.
2. Select a zip from `skills/` (each zip contains a single top-level folder with `SKILL.md`).
3. Toggle the skill on. (Requires code execution / file creation enabled in Capabilities.)

## Install — Claude Code (CLI / desktop Code tab)

Skills (user-level, available in every project):
```bash
mkdir -p ~/.claude/skills
unzip skills/job-hunter.zip -d ~/.claude/skills/
```
Plugins: unzip into a folder and load it directly:
```bash
mkdir -p ~/claude-plugins/job-hunter && unzip plugins/job-hunter.plugin.zip -d ~/claude-plugins/job-hunter
claude --plugin-dir ~/claude-plugins/job-hunter
```

## After installing — things that won't carry over

- **Connectors / MCP servers** referenced by plugins (brand-voice: Notion, Drive, Gong, Box, Granola, Slack; figma-console-api: Figma Console MCP; job-hunter: Indeed/LinkedIn/Ladders; Obsidian-vault skills: filesystem access to your vault) must be connected separately in the new instance.
- **Obsidian vault paths** in `meeting-note-synthesis` and `design-system-session-log` may need editing to match the new machine.
- **job-hunter** needs your own `references/profile-template.md` filled in (resume/profile data is not included).
- **Fonts**: `ps-theme` (Futura Next) and `optum-theme` fonts must be installed on the machine that opens the decks.
- `repo-skills/` mostly duplicates Anthropic's built-in skills (docx, pptx, pdf, xlsx, skill-creator…); install only if you want a pinned copy.

## Not included: Claude Projects

Claude.ai **Projects** (custom instructions, knowledge files, chat history) live in your account, not on disk, so they can't be exported from here. To move them:
1. Open the project → copy **Instructions** into a text file; download each file under **Project knowledge**.
2. In the new account: **Projects → New project**, paste instructions, re-upload files.
3. For project *memory* / preferences: Settings → Capabilities → memory export/import (see the `import-memory` skill).

## Verify

Open a new chat and ask "What skills do you have?" — the installed names above should appear.
