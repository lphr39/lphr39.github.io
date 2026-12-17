# Notes for Claude

This is Luis Pablo de la Horra Ruiz's academic website (Jekyll, Academic Pages template,
GitHub Pages). It was migrated from Google Sites in December 2026, keeping the old page
addresses: `/`, `/home` (redirects to `/`), `/cv`, `/teaching`, `/in-the-media`. The old
`/research` page was split into `/publications/` (which `/research` redirects to) and
`/working-papers/`. `/materials/` (under construction) will hold seminar slides (DiD, RDD).

## Editing content

- Each page is one file in `_pages/` (see README.md for the map). The template's
  collections (`_publications`, `_talks`, `_teaching`, `_portfolio`, `_posts`) are not used.
- Publications and Working Papers: the content is in `_data/research.yml`
  (publications, book_chapters, working_papers, work_in_progress; invited_seminars is kept
  but not shown), newest first. A new paper or seminar is one more entry there; `_includes/ref-list.html` turns each
  entry into a card. The title links to the first link; `venue` has the journal and volume in
  italics (Markdown); `note` replaces the year in the card (e.g. a month for talks).
- Home page: `_pages/about.md`, no title; one opening sentence, then short sections
  (Research, Teaching, Background, Public writing). Keep it short.
- Teaching: courses in `_data/teaching.yml` (same cards); the supervision cards are HTML in
  `_pages/teaching.md`. Keep HTML lines unindented (indented HTML in Markdown becomes code).
- In the media: articles grouped by year under `### YEAR {#yYEAR}`, newest first. When adding
  an article, add the year heading if needed and update the counts in the `year-nav` line.
  Dead links point to a verified Wayback Machine copy and end in "(archived)"; articles with
  no copy have no link. Never link to esflspain.org (the domain now serves a gambling site).
- Links to files in `files/` use `{{ site.url }}/files/...`.
- Look: sober, monochrome. `site_theme: "anthracite"` (own palette in `_sass/theme/`) and `masthead_color` (top bar)
  in `_config.yml`. Styles for the bar, the grey background and the cards are in
  `_sass/layout/_custom.scss`, using the theme's CSS variables.
- The site is in English.

## CV

The PDF lives in `files/CV_EN_Luis_Pablo_de_la_Horra.pdf`. To update it, replace that file
and keep the name, so existing links keep working.

## Publishing

- Push to `master` triggers `.github/workflows/jekyll.yml` (build + deploy to Pages).
- Ruby/Jekyll is not installed on Luis's PC, so check changes on the live site after the
  workflow finishes (`gh run list`, `gh run watch`).
- `url` in `_config.yml` must match the address the site is served from:
  https://www.luispablodelahorra.com (custom domain set in the repo's Pages settings).

## Domain and DNS

- Domain registered at DonDominio (DonDominio nameservers). Since 17 Dec 2026 the zone has:
  `www` CNAME `lphr39.github.io`; apex A 185.199.108-111.153 and AAAA 2606:50c0:8000-8003::153;
  TXT `_github-pages-challenge-lphr39` (GitHub domain verification, keep it); TXT
  `google-site-verification=...` verifies the Google Search Console domain property (keep it).
- The DNS zone is attached to DonDominio's "Mini" hosting plan (1,21 EUR/year, automatic
  renewal since 17 Dec 2026): if that plan lapses, the zone and the GitHub records may be lost.
  The plan has no mailboxes (0 accounts); leave the mail records (MX, SPF, DKIM,
  mail/smtp/imap/pop/webmail/autoconfig/autodiscover CNAMEs, SRV) as they are.
- The DonDominio SSL certificate (paid until 08/11/2027) is no longer used by the website;
  Luis plans not to renew it.
- A copy of the zone before the move is in `dns-backup/` (local only, git-ignored).
- The old Google Sites site was unpublished and moved to the Drive trash on 17 Dec 2026; a
  local HTML copy is in `old-google-site/` (git-ignored).
