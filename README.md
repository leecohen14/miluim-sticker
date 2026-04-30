# Miluim Sticker — Claude Code Skill

Add an "עסק של מילואימניק" sticker badge to any website — automatically.

Claude Code reads your codebase, finds the right spot, and places the sticker with the correct size, position, and rotation. Works with any framework.

## Installation

**Global** (works in any project you open with Claude Code):
```bash
mkdir -p ~/.claude/commands
curl -o ~/.claude/commands/miluim-sticker.md \
  https://raw.githubusercontent.com/leecohen14/miluim-sticker/main/.claude/commands/miluim-sticker.md
```

**Per-project**:
```bash
mkdir -p .claude/commands
curl -o .claude/commands/miluim-sticker.md \
  https://raw.githubusercontent.com/leecohen14/miluim-sticker/main/.claude/commands/miluim-sticker.md
```

## Usage

Open any web project in Claude Code and run:
```
/miluim-sticker
```

The skill talks to you in Hebrew. It detects your framework, picks the best placement, asks one short question (hosted link / local file / "you decide"), makes the edit, and — if Chrome or Chromium is installed locally — takes a screenshot of your site so you can see the result inline.

## Supported Frameworks

React, Next.js, Vue, Astro, SvelteKit, plain HTML/CSS — and anything else Claude can read.

## Credits

Built by [leecohen.ai](https://leecohen.ai) — Owner of [Clearlee-ai](https://clearlee.ai), a מילואימניק himself.
