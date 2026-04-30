# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

This repository **is not an application**. It is the distribution source for a single Claude Code slash command — `/miluim-sticker` — that adds an "עסק של מילואימניק" circular sticker badge to a user's website. Users install it by `curl`-ing the command file from this repo's GitHub raw URL into their own `~/.claude/commands/` (global) or `.claude/commands/` (per-project).

The "product" is therefore the markdown file itself plus the PNG asset, both consumed via GitHub raw URLs:
- Command: `.claude/commands/miluim-sticker.md` → installed by end users as a slash command
- Asset (CDN option for end users): `assets/miluim-sticker.png` served from `raw.githubusercontent.com/leecohen14/miluim-sticker/main/assets/miluim-sticker.png`

There is no build, no test suite, no package manager, and no runtime code. Edits in this repo ship to users on the next `git push` to `main` (the install instructions pin to `main`).

## Repository layout

- `.claude/commands/miluim-sticker.md` — the slash command shipped to users. Contains the full instruction set Claude follows when a user runs `/miluim-sticker` in their own project: framework detection, placement rules (size 68–80px, rotation -12° to -6°, RTL handling), the asset-source question (CDN vs. local copy), and per-framework code snippets.
- `assets/miluim-sticker.png` — the sticker image served via GitHub raw as the CDN option. Renaming/moving this file breaks every prior install.
- `assets/thumbnail.png` — cover image used only by `guide.pdf`.
- `guide.md` + `guide.css` + `guide.pdf` — the Hebrew end-user installation/usage guide. `guide.pdf` is generated from `guide.md` (frontmatter declares `pdf_options` and `stylesheet: ./guide.css`, consumed by `md-to-pdf`-style tooling). The PDF is committed; regenerate it after editing `guide.md`.
- `README.md` — short English version of the install/usage instructions.

## Editing rules specific to this repo

- **The command file's URL is part of the public API.** The installation `curl` commands in `README.md` and `guide.md` point to `main/.claude/commands/miluim-sticker.md`. Don't rename or move that file.
- **The CDN asset URL is also part of the public API.** Don't rename `assets/miluim-sticker.png` or change its path — sites that previously installed via the CDN option will break.
- **Two install scopes must stay in sync.** When updating install instructions, update both the global and per-project blocks, and both Mac/Linux and Windows PowerShell variants in `guide.md`.
- **The slash command is self-contained instructions for a different Claude.** When editing `.claude/commands/miluim-sticker.md`, remember it executes in the *user's* project, not this one — references to "this skill's repo" mean this repo, but file paths in code snippets must be relative to the user's project (e.g. `public/assets/`).
- **Hebrew + RTL content** appears throughout `guide.md` and the command file. Preserve Hebrew text exactly; don't auto-translate or reorder mixed RTL/LTR lines.
