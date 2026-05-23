# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project shape

Single-page personal site. Everything lives in `index.html`: HTML shell, embedded `<style>` block, and an inline `<script>` that renders the page from a JS object. The directory contains only `index.html` and an empty `README.md` — no build pipeline, package manager, dependency manifest, test suite, or git repo.

## How to develop

- Preview: open `index.html` directly in a browser (e.g., `xdg-open index.html`). No dev server required; fonts load from Google Fonts CDN.
- There are no lint, build, or test commands.

## Architecture / editing contract

`index.html` has three concerns, in this order:

- **`:root` CSS custom properties** (top of `<style>`) — the color palette (`--paper`, `--ink`, `--rust`, `--line`, …) and `--max` content width. Theme tweaks go here.
- **Component CSS** — section-scoped rules for masthead, thesis, timeline (`.era` / `.role`), `.caps`, `.creds`, and footer. Rarely needs editing.
- **A single `profile` object** inside the `<script>` (around line 226) — the source of truth for all visible copy: name, role line, `meta` links, `thesisLines`, `eras[].roles[]`, `capabilities`, `stack`, `certs`, `education`, footer links.

**Rendering pattern.** The script appends to `#app` via `app.innerHTML += …` in sequence: masthead → thesis → timeline → capabilities → credentials → footer. `lineToHTML([...])` lets a string array contain `{ hl: "…" }` objects, which render as rust-colored italic highlights inside prose (used in `thesisLines` and `footLines`).

**Reveal animation.** The `rv` class plus a staggered `animation-delay` (set by the `D()` helper) drive the on-load fade-in. `prefers-reduced-motion` disables it.

**Editing convention** (called out in the file itself at lines 16–18 and 221–225): change copy by editing the `profile` object; touch CSS only for visual changes.
