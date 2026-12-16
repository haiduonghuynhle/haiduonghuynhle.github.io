# Huynh Le Hai Duong — Academic Portfolio

A lightweight, responsive Jekyll site for **https://haiduonghuynhle.github.io**.
System fonts, local CSS, native HTML BibTeX disclosure, and no JavaScript or
custom plugins. Compatible with GitHub Pages' built-in Jekyll pipeline.

## Local preview

Install Ruby 3.3 and Bundler, then run from the repository root:

```sh
bundle install
bundle exec jekyll serve
```

Visit **http://localhost:4000**. Restart Jekyll after editing `_config.yml`.
If macOS selects its older system Ruby, put your installed Ruby on `PATH` first.
The `github-pages` gem pins the dependency set used by GitHub Pages; commit the
generated `Gemfile.lock` after installing successfully.

To check a production build:

```sh
JEKYLL_ENV=production bundle exec jekyll build --strict_front_matter
```

## GitHub Pages deployment

1. Create the public repository **haiduonghuynhle.github.io** under the
   **haiduonghuynhle** account.
2. Commit these source files to `main`, at the repository root.
3. Open **Settings → Pages → Build and deployment**.
4. Choose **Deploy from a branch**, branch **main**, folder **/ (root)**, and Save.
5. Wait for the Pages build to finish; visit **https://haiduonghuynhle.github.io**.

Keep `url: "https://haiduonghuynhle.github.io"` and `baseurl: ""` in `_config.yml`.
Do not add `.nojekyll`, upload `_site`, or install custom plugins. No custom
GitHub Actions workflow or external theme is required.

## Personalize before publishing

- Replace `assets/img/avatar.jpg` (the included **HD initials placeholder**) with
  your portrait. Update `author.avatar_alt` in `_config.yml`.
- Add your actual CV at `assets/pdf/cv.pdf`, then set the CV entry's
  `available: true`. The site deliberately does not ship a fake CV PDF.
- Fill the empty Scholar, ORCID, LinkedIn, and OpenReview URLs in `_config.yml`.
  Missing links display as plain `[TODO: Label]` text, without broken anchors.
- Confirm your role, affiliation, email, bio, and News entries in `index.md`.
- Replace the example in `_data/publications.yml` with exact titles, author
  order, venue, status, links, and BibTeX. The example is explicitly marked TODO;
  it is not a claim of publication. Remove it if not ready to list a paper.
- Fill `projects.md`, `awards.md`, and `service.md` with verified details.

Find all remaining editorial markers:

```sh
rg 'TODO' _config.yml _data _layouts index.md projects.md awards.md service.md
```

## Publications

Add entries to `_data/publications.yml`. Use integer years, real YAML booleans
(`selected: true`), and an ordered list of author names. The exact name
`Huynh Le Hai Duong` is automatically bolded. Use `selected: false` for work that
should appear only on the full Publications page.

```yaml
- title: "Exact paper title"
  authors:
    - Huynh Le Hai Duong
    - Coauthor Name
  venue: "Official venue name"
  year: 2027
  status: Accepted
  selected: true
  paper: /assets/pdf/paper.pdf
  code: https://github.com/haiduonghuynhle/REPLACE_WITH_REAL_REPOSITORY
  project: ""
  bibtex: |
    @inproceedings{yourCitationKey,
      author = {Huynh Le Hai Duong and Coauthor Name},
      title = {Exact paper title},
      booktitle = {Official venue name},
      year = {2027}
    }
```

Optional fields (`status`, `paper`, `code`, `project`, `bibtex`) can be blank or
omitted. Publications are grouped by year, newest first; YAML order is retained
within each year. The Home page selects entries with `selected: true`.
BibTeX is escaped and displayed in a keyboard-accessible native `<details>`
element. Open it, select the citation, and copy using your browser's standard
copy command; there is no clipboard script.

## File map

```text
.
├── _config.yml
├── _data/publications.yml
├── _includes/publication.html
├── _layouts/default.html
├── assets/
│   ├── css/style.css
│   ├── img/avatar.jpg
│   └── pdf/.gitkeep
├── index.md
├── publications.md
├── projects.md
├── awards.md
├── service.md
├── 404.html
├── Gemfile
├── .gitignore
└── README.md
```

Navigation and author metadata live in `_config.yml`; the publication component
is shared by Home and Publications. All internal assets and links use
`relative_url`. The base layout supplies canonical URLs, page descriptions,
Open Graph metadata, a skip link, active navigation, and a commented optional
traffic-widget placeholder. Analytics are disabled by default.
