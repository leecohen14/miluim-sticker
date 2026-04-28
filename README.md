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

Claude Code will detect your framework, find the best placement, ask whether you want the CDN-hosted sticker or a local copy, and make the edit.

## Supported Frameworks

React, Next.js, Vue, Astro, SvelteKit, plain HTML/CSS — and anything else Claude can read.

## Credits

Built by [leecohen.ai](https://leecohen.ai) — Owner of [Clearlee-ai](https://clearlee.ai), a מילואימניק himself.
