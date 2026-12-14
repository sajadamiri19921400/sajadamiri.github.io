# sajadamiri19921400.github.io

Personal academic website of **Sajad Amiri, MD** — medical doctor and researcher in radiomics and
artificial intelligence for medical imaging.

🌐 **Live site:** https://sajadamiri19921400.github.io

## Where things are

| What | File / folder |
|---|---|
| Home page (About me, contact, experience) | `_pages/about.md` |
| Name, sidebar links (Scholar, ORCID, LinkedIn, YouTube …), site settings | `_config.yml` |
| Publications (one Markdown file each; `category: manuscripts` or `preprints`) | `_publications/` |
| Projects | `_portfolio/` |
| CV page and PDF | `_pages/cv.md`, `files/Sajad_Amiri_Resume.pdf` |
| Header menu | `_data/navigation.yml` |
| Profile photo | `images/profile.png` (replace with your own square photo, same name) |

Pushing to `master` rebuilds the site automatically with GitHub Pages (usually within a minute or two).

### Add a publication

Create `_publications/YYYY-MM-DD-short-name.md`:

```markdown
---
title: "Paper title"
collection: publications
category: manuscripts        # or: preprints, conferences, books
permalink: /publication/YYYY-short-name
excerpt: "One-sentence summary."
date: YYYY-MM-DD
venue: "Journal name"
paperurl: "https://doi.org/..."
citation: "Author, A., Amiri, S. (YYYY). *Paper title*. Journal."
---

Short description of the paper.
```

## Preview locally

```bash
bundle install
bundle exec jekyll serve -l -H localhost   # http://localhost:4000
```

or with Docker: `docker compose up`.

## Credits

Built with the [Academic Pages](https://github.com/academicpages/academicpages.github.io) template
(based on [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/)), MIT License — see `LICENSE`.
