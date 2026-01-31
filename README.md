# emoji2favicon

An [Agent Skill](https://agentskills.io) that converts emoji into favicon and icon assets.

Works with Claude Code, Cursor, GitHub Copilot, Gemini CLI, and other compatible AI agents.

## Install

```bash
npx skills add const/emoji2favicon
```

Or manually copy the `SKILL.md` to your skills directory:
- Claude Code: `~/.claude/skills/emoji2favicon/SKILL.md`
- Cursor: `.cursor/skills/emoji2favicon/SKILL.md`

## Usage

Once installed, your AI agent can use this skill automatically when you ask it to:

- "Create a favicon from the 🚀 emoji"
- "Generate app icons using the 🎨 emoji"
- "I need a favicon for my project, use the 🔥 emoji"

Or invoke directly in Claude Code:

```
/emoji2favicon 🚀
```

## What it generates

- `favicon.ico` (multi-size)
- `og-image.png` (1200x630 for social sharing)
- PNG favicons (16, 32, 48px)
- Apple touch icons (57-180px)

## Requirements

- Node.js / npm (for `npx`)
- Uses [emojico](https://github.com/threepointone/emojico) under the hood

## License

MIT
