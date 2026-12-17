# Notes for Claude

This is Luis Pablo de la Horra Ruiz's academic website (Jekyll, Academic Pages template,
GitHub Pages). It was migrated from Google Sites in December 2026, keeping the old page
addresses: `/`, `/home` (redirects to `/`), `/cv`, `/research`, `/teaching`, `/in-the-media`.

## Editing content

- Each page is one file in `_pages/` (see README.md for the map). The template's
  collections (`_publications`, `_talks`, `_teaching`, `_portfolio`, `_posts`) are not used.
- Research: the content is in `_data/research.yml` (publications, book chapters, working
  papers, work in progress, invited seminars), newest first. A new paper or seminar is one
  more entry there; `_includes/ref-list.html` turns each entry into a block. Keep the APA-like
  style: `venue` has the journal and volume in italics (Markdown), links go in `links`.
- Teaching: blocks written as HTML (`<div class="tcard">`) inside `_pages/teaching.md`.
  Keep those HTML lines unindented (indented HTML in Markdown becomes a code block).
- In the media: articles grouped by year under `### YEAR {#yYEAR}`, newest first. When adding
  an article, add the year heading if needed and update the counts in the `year-nav` line.
- Links to files in `files/` use `{{ site.url }}/files/...`.
- Styles for these blocks are in `_sass/layout/_custom.scss`, using the theme's CSS variables.
- The site is in English.

## CV

The PDF lives in `files/CV_EN_Luis_Pablo_de_la_Horra.pdf`. To update it, replace that file
and keep the name, so existing links keep working.

## Publishing

- Push to `master` triggers `.github/workflows/jekyll.yml` (build + deploy to Pages).
- Ruby/Jekyll is not installed on Luis's PC, so check changes on the live site after the
  workflow finishes (`gh run list`, `gh run watch`).
- `url` in `_config.yml` must match the address the site is served from.
