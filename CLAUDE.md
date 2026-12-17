# Notes for Claude

This is Luis Pablo de la Horra Ruiz's academic website (Jekyll, Academic Pages template,
GitHub Pages). It was migrated from Google Sites in December 2026, keeping the old page
addresses: `/`, `/home` (redirects to `/`), `/cv`, `/research`, `/teaching`, `/in-the-media`.

## Editing content

- Each page is one Markdown file in `_pages/` (see README.md for the map). The template's
  collections (`_publications`, `_talks`, `_teaching`, `_portfolio`, `_posts`) are not used:
  a new paper, seminar or article is one more list item in the matching page.
- Keep the existing citation style on the Research page (APA-like, journal and volume in
  italics, `\[[Paper](https://doi.org/...)\]` after the reference). Escape literal square
  brackets as `\[` and `\]`.
- In the media: newest article first, same format as the existing items.
- Pages that link to files use `{% include base_path %}` and `{{ base_path }}/files/...`.
- The site is in English.

## CV

The PDF lives in `files/CV_EN_Luis_Pablo_de_la_Horra.pdf`. To update it, replace that file
and keep the name, so existing links keep working.

## Publishing

- Push to `master` triggers `.github/workflows/jekyll.yml` (build + deploy to Pages).
- Ruby/Jekyll is not installed on Luis's PC, so check changes on the live site after the
  workflow finishes (`gh run list`, `gh run watch`).
- `url` in `_config.yml` must match the address the site is served from.
