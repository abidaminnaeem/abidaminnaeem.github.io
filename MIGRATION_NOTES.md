# Migration notes: AcademicPages → al-folio v1.2

Prepared on 1 December 2026. This file is excluded from the built website.

## What was done

- **Template.** Started from al-folio **v1.2**, the latest tagged release. All demo content was removed: posts, the Einstein bio, demo projects, books, teaching demos, bibliography, images, JSON resume, and the plugin catalog. Maintainer-only files were also removed: tests, docs, release, Docker-image, and screenshot workflows.
- **Design.** The original al-folio look is unchanged: purple theme color, light and dark mode, and a responsive navbar that collapses on phones.
- **Pages.**
  - The menu holds About, Research, Publications, Experience, Teaching, and CV.
  - A **more** dropdown holds talks, awards & service, and contact.
- **Publications.** All 48 items from the CV are in `_bibliography/papers.bib`: 9 preprints, 28 journal articles, 1 book chapter, and 10 conference papers & abstracts. They are grouped by type, and your name is bolded automatically. Six first-author neural-operator papers are marked `selected` for the home page.
- **DOIs.** Twelve DOIs were taken from Crossref: ten journal DOIs and two SSRN preprint DOIs. Eleven are linked to your ORCID record, and one (the population balance equations paper) came from a Crossref title search. arXiv IDs are taken from the CV.
- **CV.**
  - `/cv/` renders a structured CV from `_data/cv.yml`.
  - No downloadable CV PDF is included.
  - The old broken CV link, which pointed back to the homepage, is fixed.
- **SEO and social.**
  - Open Graph, Schema.org, sitemap, and robots metadata are on, along with keywords, a description, and a favicon/touch icon.
  - Social icons cover email, Google Scholar, ORCID, ResearchGate, GitHub, LinkedIn, Medium, and the CV.
- **Deployment.** `deploy.yml` builds at `/` for `abidaminnaeem.github.io` and at `/<repo>` for any other repository, so a preview repo needs no edits. Pull requests are built but not deployed.

## Fixes carried over from the old site

| Old site                                                                | Now                                                                |
| ----------------------------------------------------------------------- | ------------------------------------------------------------------ |
| "CV" menu item pointed to the homepage                                  | Structured CV page                               |
| "Graduate Teching Assistant"                                            | "Graduate Teaching Assistant"                                      |
| NC State TA dated 2022 but courses ran to 2024                          | Aug. 2022 – May 2024                                               |
| MTH-664 listed for both PDEs I and II                                   | MTH-612 PDEs I (Spring 2020); MTH-664 PDEs II (Fall 2020), per CV  |
| NC State role labeled "Undergraduate course" and graduate assistantship | Listed as Graduate Teaching Assistant for undergraduate MA courses |
| Teaching URLs used `2015-spring-teaching-*` template slugs              | Single `/teaching/` page                                           |
| Empty "Follow" list item; cut-off "Let's Connect" sentence              | Rewritten bio and contact text                                     |
| Email `mabid@vol.utk.edu`                                               | `mabid@vols.utk.edu` (as in the CV)                                |
| Publications only linked to Google Scholar                              | Full on-site list with DOI/arXiv buttons, BibTeX, and search       |
| Template posts, talks, portfolio, and PDFs (paper1.pdf, etc.)           | Not migrated                                                       |

## Needs your review (information not in the CV, or conflicting)

1. **Name.** The website uses **Abid Amin Naeem**, but the CV header says **Muhammad Abid** and papers say **M. Abid**. The site says "publishes as M. Abid". To change the display name, edit `first_name`, `middle_name`, and `last_name` in `_config.yml`, plus `name` in `_data/cv.yml`.
2. **PhD program.** The old site said _PhD in Aerospace & Mechanical Engineering_. The CV says _PhD in Computational Science, Engineering & Mathematics_ (UTK), and the site now follows the CV. Similarly, the NC State M.S. was _Applied and Computational Mathematics_ on the old site and _Computational Science, Engineering & Mathematics_ in the CV.
3. **Student vs. candidate.** The site says "PhD student". Change it to "PhD candidate" in `_pages/about.md`, `_config.yml`, `_data/cv.yml`, and `_pages/contact.md` if you have advanced to candidacy.
4. **Advisor.** Advisor and ORNL mentor are now named on About and Experience.
5. **Missing identifiers.**
   - Extreme Residual Operator Learning Networks has no arXiv ID.
   - The book chapter _Innovations in Industrial Nanofluid Heat Transfer_ has no publisher, editors, or DOI.
   - DOIs are missing for about 18 journal articles. Crossref did not return them with confidence: Neuro-symbolic control, Williamson nanofluid, Lid-driven cavity, Heat/wave equations, Ellis nanofluid, Background radiation, Boundary-driven heat flow, Facial expression, Perovskite, Staggered cylinders (J. Applied Fluid Mechanics), Mobile phone DSS, Wolbachia, Edge cloud, Bakery, Software effort (ISI 2023), Core-shell chromatography (Math. Problems in Engineering), Gradient elution (J. Liq. Chromatogr.), and Neutrosophic Jordan–Bialgebra.
6. **DOIs to spot-check.**
   - SSRN DOIs are used for PolyNO (`10.2139/ssrn.7544211`) and Extreme-Scale SR (`10.2139/ssrn.7661456`).
   - WLNO has two SSRN DOIs in Crossref, so only its arXiv link is used.
7. **Code, project, and paper links.** No repository URLs are in the CV, so no Code buttons are shown. Add `code = {...}` to `papers.bib` entries when repos are public.
8. **Peer review and memberships.** These are not in the CV. A hidden template is in `_pages/awards-service.md`.
9. **Conference organization roles.** The CV lists the 2018–2021 conferences without a role. The site says "Organizing team"; adjust it if needed.
10. **Talk format.** Conference abstracts are listed as presentations. Mark them talk or poster if you want.
11. **News dates.** News items use the 1st of the month, inferred from CV dates and arXiv IDs. Adjust them to exact dates. Items such as SIAM CSE27 acceptance, APS DFD 2026, and the Senator award have no month in the CV, so they were not added as news.
12. **SAMSI bullet.** The CV says "improved … accuracy **to** 18%". Check whether you mean "by 18%".
14. **Medium blog.** The old "Blog Posts" menu item linked to Medium. It is now a Medium icon in the social links. al-folio can also import Medium posts into an on-site blog (`external_sources` in `_config.yml`) if you want a blog page.
15. **Google Scholar citation badges.** These are off until you add `google_scholar_id` fields to BibTeX entries and enable `update-citations.yml`.

## Validation performed

- YAML for `_config.yml`, all front matter, and `_data/*.yml` parses.
- BibTeX parses: 48 entries, no duplicate keys, and every `{% cite %}` key exists.
- Internal page links, project URLs, images, and the CV PDF path were checked against the source tree.
- Prettier formatting check passes, which is what the `prettier.yml` workflow runs.
- **Not yet done:** a full `jekyll build`. The build environment could not download Ruby gems, so the first complete build happens on GitHub Actions (preview repo or pull request).
