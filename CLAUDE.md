# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working
with code in this repository.

## Project Overview

This is a Reveal.js presentation about AllStar (amateur radio VoIP
linking system). It loads Reveal.js from the unpkg CDN, at the version
pinned in the `unpkg.com/reveal.js@<version>` URLs in `index.html` and
`hotspot.html` — no build step or npm required.

## Development

**Serve locally:**

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

You can also open `index.html` directly in a browser — speaker notes work
with direct file access in Zen browser.

## Dependency updates

[Renovate](https://docs.renovatebot.com) (`renovate.json`) opens pull
requests when a new Reveal.js release is out, updating every unpkg URL in
both HTML files together. There is no CI, so check both presentations
locally before merging one. Renovate changes only the version in each
URL: a major release can also move files (6.0 moved the plugins from
`plugin/<name>/<name>.js` to `dist/plugin/<name>.js`), so read its
upgrade notes and fix the paths on the pull request's branch.

## Reveal.js Keyboard Shortcuts

- Arrow keys / Space — Navigate slides
- `s` — Open speaker notes window
- `F` — Fullscreen
- `O` / `Esc` — Slide overview
- `B` / `.` — Pause (black screen)

## Slide Editing

All slides live in `index.html` inside `<section>` elements within
`<div class="slides">`. Add speaker notes with `<aside class="notes">`
inside any section.

## Keeping README.md and index.html in Sync

`README.md` contains the authoritative presentation outline. Whenever you
add, remove, rename, or reorder slides in `index.html`, you must also
update the outline in `README.md` in the same response — and vice versa.
