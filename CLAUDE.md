# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is a GitHub profile README repository: the repo name matches the GitHub username (`antenmanuuel`), so GitHub renders `README.md` at the top of the user's profile page at https://github.com/antenmanuuel. It has no source code, no build, no dependencies and no tests. Its files are `README.md` plus two hand-written animated banners it embeds, `header.svg` and `footer.svg` (CSS animations inside the SVG; GitHub serves them as images, so no scripts or external fonts).

## Working in it

- Changes are edits to `README.md` and the two SVGs. To preview one, push to `main` and check the profile page. GitHub renders it with GitHub-flavored Markdown and accepts a limited set of inline HTML (for example `<h1 align="center">` and `<img width=...>`, which the README already uses).
- Layout: numbered sections (`01` / `whoami` ... `06` / toolbox). Content (experience, metrics, projects, skills) mirrors `src/data/portfolio.ts` in the `antenmanuuel-portfolio` repo; keep the two in sync.
- Palette is blues: `#1F3A5F`, `#2E5C8A`, `#3D7AB8`, `#5B9BD5` for accents, `#16304F` for skill chips, `#0D1B2A` for toolbox badges. The SVGs use the same colors.
- The typing line is a live image from `readme-typing-svg.demolab.com`; its text is the `lines=` query parameter (URL-encoded, `;`-separated).
- Every badge comes from `img.shields.io`. Toolbox badges use `logo=<simple-icons slug>`; if a slug doesn't exist the badge renders with no icon, so check with `curl -s "https://img.shields.io/badge/x-000?logo=<slug>" | grep -c '<image'` (1 means the icon exists).
- Only link public repos: a private repo link 404s for visitors.
