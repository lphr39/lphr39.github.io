# Notes for Claude

Academic website built with Jekyll (Academic Pages template) and served by GitHub Pages at
https://www.luispablodelahorra.com. Page addresses kept from the previous site: `/`, `/home`
(redirects to `/`), `/cv`, `/teaching`, `/in-the-media`; `/research` redirects to
`/publications/`. Other pages: `/working-papers/`, `/materials/` (under construction; will hold
seminar slides).

## This repository is public

GitHub Pages on a free account requires a public repository, so everything committed here is
visible to anyone. Keep tracked files strictly about the website: never commit personal,
account, billing or administrative information. That goes in the local tracking files below.

## Session start and tracking (local files, not in git)

- At the start of a session, read `MEMORY.md` and `quality_reports/project_status.md` if they
  exist. They live only in the local working folder (git-ignored) and hold preferences,
  decisions, pending tasks and account/DNS details.
- `/checkpoint` (`.claude/skills/checkpoint/`) updates them and `SESSION_REPORT.md`, then
  commits and pushes the website changes.
- Memory is document-based: `[LEARN:category]` entries in `MEMORY.md`. Do not use the
  harness per-file memory (`~/.claude/projects/.../memory/`).

## Editing content

- Each page is one file in `_pages/` (see README.md for the map). The template's
  collections (`_publications`, `_talks`, `_teaching`, `_portfolio`, `_posts`) are not used.
- Publications and Working papers: content in `_data/research.yml` (publications,
  book_chapters, working_papers, work_in_progress; invited_seminars is kept but not shown),
  newest first. `_includes/ref-list.html` turns each entry into a card. The title links to the
  first link; `venue` has the journal and volume in italics (Markdown); `note` replaces the
  year in the card.
- Home page: `_pages/about.md`, no title; one opening sentence, then short sections
  (Research, Teaching, Background, Public writing). Keep it short.
- Teaching: courses in `_data/teaching.yml` (same cards); the supervision cards are HTML in
  `_pages/teaching.md`. Keep HTML lines unindented (indented HTML in Markdown becomes code).
- In the media: articles grouped by year under `### YEAR {#yYEAR}`, newest first. When adding
  an article, add the year heading if needed and update the counts in the `year-nav` line.
  Dead links point to a verified Wayback Machine copy and end in "(archived)"; articles with
  no copy have no link. Never link to esflspain.org (the domain now serves a gambling site).
- Links to files in `files/` use `{{ site.url }}/files/...`.
- Look: sober, monochrome. `site_theme: "anthracite"` (own palette in `_sass/theme/`) and
  `masthead_color` (top bar) in `_config.yml`. Styles for the bar, the grey background and the
  cards are in `_sass/layout/_custom.scss`, using the theme's CSS variables.
- The site is in English.
- Repository notes (`CLAUDE.md`, `README.md`) are excluded from the build in `_config.yml`;
  any new note file at the root must be added there too, or Jekyll will publish it.

## CV

The PDF lives in `files/CV_EN_Luis_Pablo_de_la_Horra.pdf`. To update it, replace that file
and keep the name, so existing links keep working.

## Publishing

- Push to `master` triggers `.github/workflows/jekyll.yml` (build + deploy to Pages).
- Ruby/Jekyll is not installed locally, so check changes on the live site after the workflow
  finishes (`gh run list`, `gh run watch`).
- `url` in `_config.yml` must match the address the site is served from.
- The custom domain is set in the repository's Pages settings; DNS is managed outside this
  repository (details in the local tracking files).
