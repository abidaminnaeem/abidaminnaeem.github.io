# abidaminnaeem.github.io

Source code for the academic website of **Abid Amin Naeem** (publishes as M. Abid): <https://abidaminnaeem.github.io/>.

The site is built with [al-folio](https://github.com/alshedivat/al-folio) **v1.2**, a Jekyll theme for academics. It is deployed to GitHub Pages by GitHub Actions.

> **Status:** This version was migrated from AcademicPages and has **not been deployed yet**. Follow the steps in [Deploying for the first time](#deploying-for-the-first-time-safe-migration) to preview it before it replaces the live site.

---

## Version 2 updates

- Revised About and Research pages, advisor and ORNL mentor links, capitalized navigation, UTK teaching, and web-only CV.
- Research figures and publication previews are extracted from the supplied seminar presentation; no external images were added.
- Static YAML, asset and archive checks passed. A full Jekyll build was not run in the editing environment (Bundler executable and Docker unavailable). Preview locally before deployment.

## Contents

- [What is where](#what-is-where)
- [Local preview](#local-preview)
- [Deploying for the first time (safe migration)](#deploying-for-the-first-time-safe-migration)
- [Everyday updates](#everyday-updates)
- [Configuration reference](#configuration-reference)
- [Troubleshooting](#troubleshooting)

---

## What is where

| You want to change…                        | Edit this file                                                             |
| ------------------------------------------ | -------------------------------------------------------------------------- |
| Bio, research interests, home-page photo   | `_pages/about.md`, `assets/img/prof_pic.jpg`                               |
| News on the home page                      | `_news/*.md` (one file per item)                                           |
| Publications (all sections)                | `_bibliography/papers.bib`                                                 |
| Venue badge colors                         | `_data/venues.yml`                                                         |
| Research themes                            | `_pages/research.md`                                                       |
| Experience                                 | `_pages/experience.md`                                                     |
| Teaching                                   | `_pages/teaching.md`                                                       |
| Talks                                      | `_pages/talks.md`                                                          |
| Awards, service, leadership, certificates  | `_pages/awards-service.md`                                                 |
| Structured CV page                         | `_data/cv.yml`                                                             |
| Email and profile links (icons everywhere) | `_data/socials.yml`                                                        |
| Contact page                               | `_pages/contact.md`                                                        |
| Menu order and the "more" dropdown         | `nav_order` in each page's front matter; `_pages/more.md` for the dropdown |
| Site name, description, SEO, features      | `_config.yml`                                                              |
| Deployment                                 | `.github/workflows/deploy.yml`                                             |

The layouts, styles, and scripts are provided by the `al_folio_*` Ruby gems listed in the `Gemfile`, so there are no `_layouts/` or `_sass/` folders here. That keeps upgrades simple.

---

## Local preview

You only need one of the two options below.

### Option A: Docker (recommended, no Ruby setup)

1. Install [Docker Desktop](https://www.docker.com/products/docker-desktop/).
2. From the repository folder, run:

   ```bash
   docker compose pull
   docker compose up
   ```

3. Open <http://localhost:8080>. The page reloads when you save a file. Changes to `_config.yml` restart the server automatically.
4. Stop with `Ctrl+C`, then `docker compose down`.

### Option B: Native Ruby

Requirements: Ruby 3.2 or later, Bundler, ImageMagick (`brew install imagemagick` or `sudo apt install imagemagick`), and Node.js 20 or later.

```bash
bundle install
npm ci
bundle exec jekyll serve --livereload
```

Open <http://localhost:4000>.

Before you push, check formatting (the Prettier workflow enforces it):

```bash
npm run format        # fixes formatting in place
npm run lint:prettier # checks only
```

---

## Deploying for the first time (safe migration)

The current AcademicPages site and its full Git history stay untouched until the last step. Each step can be undone.

### 1. Back up the current site

```bash
git clone https://github.com/abidaminnaeem/abidaminnaeem.github.io.git
cd abidaminnaeem.github.io
git tag academicpages-final        # permanent marker of the old site
git push origin academicpages-final
git branch academicpages-backup
git push origin academicpages-backup
```

### 2. (Recommended) Preview on a throw-away repository

1. On GitHub, create a new **public** repository named `alfolio-preview`. Leave it empty.
2. Push this code to it:

   ```bash
   cd path/to/this/unzipped/folder
   git init -b main
   git add -A
   git commit -m "al-folio migration"
   git remote add origin https://github.com/abidaminnaeem/alfolio-preview.git
   git push -u origin main
   ```

3. In the preview repo, open **Settings → Actions → General → Workflow permissions**, choose **Read and write permissions**, and save.
4. Open the **Actions** tab and wait for **Deploy site** to turn green. The first run takes about 5–10 minutes. If it did not start, run it manually with **Run workflow**.
5. Open **Settings → Pages** and set **Source = Deploy from a branch**, **Branch = `gh-pages` / `(root)`**.
6. Visit <https://abidaminnaeem.github.io/alfolio-preview/>. The workflow detects the repository name and builds the preview under that sub-path automatically.

Review every page on desktop and on your phone, in both light and dark mode (toggle in the top bar). When you are happy, delete the preview repository.

### 3. Switch the real site

```bash
cd abidaminnaeem.github.io            # your clone from step 1
git checkout -b al-folio
# remove the old AcademicPages files from this branch only (history is kept)
git rm -r -q .
# copy in the new site (adjust the path to where you unzipped it)
rsync -a --exclude .git --exclude node_modules path/to/unzipped/folder/ ./
# (no rsync, e.g. on Windows? copy everything from the unzipped folder into this one
#  with File Explorer/Finder, including hidden files such as .github and .gitignore)
git add -A
git commit -m "Migrate website from AcademicPages to al-folio v1.2"
git push -u origin al-folio
```

Open a pull request from `al-folio` into `master` on GitHub. The **Deploy site** workflow builds the pull request as a check without deploying it. When the check is green:

1. **Settings → Actions → General → Workflow permissions →** **Read and write permissions**.
2. Merge the pull request. **Deploy site** runs on `master` and creates the `gh-pages` branch.
3. **Settings → Pages → Source = Deploy from a branch, Branch = `gh-pages` / `(root)`**. Until you change this, GitHub keeps serving the old site.
4. After a minute or two, visit <https://abidaminnaeem.github.io/> and hard-refresh (`Ctrl+Shift+R` or `Cmd+Shift+R`).

**To roll back:** set **Settings → Pages** back to `master`, then run `git revert` on the merge commit, or reset `master` to the `academicpages-final` tag.

---

## Everyday updates

Edit files on GitHub (the pencil icon) or locally, then commit to `master`. The site rebuilds automatically in a few minutes.

**Add a publication.** Append a BibTeX entry to `_bibliography/papers.bib`, then add these site-specific fields:

```bibtex
@article{abid2027example,
  title       = {Paper Title},
  author      = {Abid, M. and San, O.},
  journal     = {Journal Name},
  year        = {2027},
  doi         = {10.xxxx/xxxxx},     % DOI button + Altmetric/Dimensions badges
  arxiv       = {27xx.xxxxx},        % arXiv button
  code        = {https://github.com/abidaminnaeem/repo},  % Code button
  website     = {https://...},       % project page button
  pdf         = {paper.pdf},         % file placed in assets/pdf/
  abbr        = {JCP},               % badge; set its color in _data/venues.yml
  pubtype     = {journal},           % preprint | journal | chapter | conference
  selected    = {true},              % also show on the home page
  bibtex_show = {true},
}
```

Your name is bolded automatically for author entries matching `Abid, M.` (configured under `scholar:` in `_config.yml`). When a preprint is published, change `pubtype` to `journal` and update the venue fields.

**Add a news item.** Create `_news/YYYY-MM-short-name.md`:

```markdown
---
layout: post
date: 2027-03-15
inline: true
related_posts: false
---

Our paper on ... was accepted to [Journal](https://...).
```

**Add a project.** Copy any file in `_pages/research.md`. Set `title`, `description`, `img` (card image), `importance` (sort order), and `category` (`ongoing` or `earlier`). Cite papers with `{% cite bibkey %}`.

**Update the CV.** Edit `_data/cv.yml`. No PDF is distributed.

**Add a page to the menu.** Create `_pages/name.md` with `layout: page`, `permalink: /name/`, `nav: true`, and a `nav_order`. Alternatively, add it to the children list in `_pages/more.md`.

**Upgrade al-folio.** Follow the [al-folio upgrade guide](https://github.com/alshedivat/al-folio/blob/main/docs/INSTALL.md). Because the theme runtime ships as gems, most upgrades only change version pins in `Gemfile` and `_config.yml`.

---

## Configuration reference

What is set in `_config.yml`:

- `url: https://abidaminnaeem.github.io`, `baseurl:` (empty, because the site is served from the domain root).
- **Publications.** jekyll-scholar reads `_bibliography/papers.bib`, sorts entries newest first, and highlights the author `Abid, M.`. The custom `pubtype` field is hidden from the BibTeX shown to visitors.
- **Math.** MathJax is on (`enable_math: true`). Write `$...$` or `$$...$$` in any page.
- **SEO.** Open Graph and Schema.org metadata (`serve_og_meta`, `serve_schema_org`), a sitemap, `robots.txt`, keywords, and a site description. To verify ownership in Google Search Console, set `google_site_verification` and `enable_google_verification: true`.
- **Social links.** Defined in `_data/socials.yml`: email, Google Scholar, ORCID, ResearchGate, GitHub, LinkedIn, Medium, and the CV PDF.
- **Appearance.** Light and dark mode (`enable_darkmode`), the original al-folio purple theme color, responsive images (`imagemagick`), and image zoom.

What the GitHub Actions workflows (`.github/workflows/`) do:

| Workflow                | When it runs                         | What it does                                              |
| ----------------------- | ------------------------------------ | --------------------------------------------------------- |
| `deploy.yml`            | push to `master`/`main`, PRs, manual | Builds the site; on push, publishes `_site` to `gh-pages` |
| `broken-links-site.yml` | after each deploy                    | Checks internal links in the built site                   |
| `prettier.yml`          | push / PR                            | Checks formatting                                         |
| `axe.yml`               | manual                               | Accessibility audit                                       |
| `update-citations.yml`  | manual (schedule disabled)           | Refreshes Google Scholar citation counts (needs setup)    |
| `upgrade-check.yml`     | push / PR                            | Reports al-folio upgrade/compatibility issues             |

---

## Troubleshooting

- **The site looks unstyled or links 404 on the preview repo.** Make sure the build used the `deploy.yml` in this repository; it sets the sub-path automatically. On the real site, `baseurl` must stay empty.
- **The Deploy workflow fails with a permission error.** Set **Settings → Actions → General → Workflow permissions** to **Read and write**.
- **Changes are not showing.** Check the Actions tab for a red build, and make sure Pages serves from `gh-pages`. Then hard-refresh the page.
- **A publication is missing.** The usual cause is a BibTeX syntax error, such as a missing comma or an unbalanced `{}`. The Actions log shows the line.
- More help: [al-folio FAQ](https://github.com/alshedivat/al-folio/blob/main/docs/FAQ.md) and [Troubleshooting](https://github.com/alshedivat/al-folio/blob/main/docs/TROUBLESHOOTING.md).

---

Theme: [al-folio](https://github.com/alshedivat/al-folio) (MIT License). See `LICENSE`.
