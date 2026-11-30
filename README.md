# Galla Robert's Portfolio

This is the repository for my geospatial portfolio website, hosted at https://GallaRobert.github.io/

The site has two parts:

| Path | What it is | Where to edit |
|---|---|---|
| `/` | Portfolio: about, projects, experience, education, skills, CV | `portfolio/` (plain HTML + `portfoliostyle.css`) |
| `/notes/` | Notes site (Obsidian vault built with MkDocs Material) | `notes/`, following the workflow in `CLAUDE.md` |

This website is built using the following tools:

* HTML/CSS (portfolio)
* MkDocs + Material theme (notes)
* GitHub Pages
* GitHub Actions

## Portfolio layout

```
portfolio/
  index.html               # single-page portfolio
  portfoliostyle.css       # shared stylesheet
  assets/images/           # profile and conference photos, study-area map
  assets/cv/               # CV PDF linked from the CV section
  projects/<name>/         # one page per project, with its figures in img/
```

To add a project, copy one of the folders in `portfolio/projects/` and add a new
`<a class="project-item">` card to the Projects section of `portfolio/index.html`.

## Preview locally

```bash
pip install -r requirements.txt
mkdocs build                 # builds the notes into _site/notes
cp -r portfolio/. _site/     # adds the portfolio at the site root
python -m http.server -d _site 8000
```

Open http://localhost:8000 for the portfolio and http://localhost:8000/notes/ for the notes.
For live-reload while editing only the notes, `mkdocs serve` still works.

## Deploy

Every push to `main` runs `.github/workflows/deploy.yml`, which builds the notes, copies the portfolio
to the site root and publishes to GitHub Pages. In the repo settings, Pages must have
**Settings → Pages → Source = GitHub Actions**.

> The portfolio design is modelled on [maya-hall.github.io](https://maya-hall.github.io/). The notes site comes from the
> [Spatial Thoughts personal notes template](https://github.com/spatialthoughts/personal-notes-website-template).
