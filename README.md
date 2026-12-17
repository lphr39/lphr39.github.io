# Luis Pablo de la Horra Ruiz – academic website

Source of [www.luispablodelahorra.com](https://www.luispablodelahorra.com), built with the
[Academic Pages](https://github.com/academicpages/academicpages.github.io) Jekyll template
and hosted on GitHub Pages.

## Where things are

| What | File |
|---|---|
| Home page (bio) | `_pages/about.md` |
| CV page | `_pages/cv.md` (shows `files/CV_EN_Luis_Pablo_de_la_Horra.pdf`) |
| Publications, Working Papers | `_data/research.yml` (shown by `_pages/publications.md`, `working-papers.md`) |
| Materials | `_pages/materials.md` |
| Teaching | `_data/teaching.yml` and `_pages/teaching.md` |
| In the media | `_pages/in-the-media.md` |
| Top menu | `_data/navigation.yml` |
| Name, sidebar, profile links, site address | `_config.yml` |
| Profile photo | `images/profile.jpg` |
| Downloadable files | `files/` |

## Publishing

Every push to `master` runs the workflow in `.github/workflows/jekyll.yml`, which builds the
site and deploys it to GitHub Pages. It takes about two minutes.

## License

The template is MIT-licensed (see `LICENSE`). The content is © Luis Pablo de la Horra Ruiz.
