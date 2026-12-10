# Shagun Garg – Personal Website

A simple academic website built with **Quarto** (the same tool as aneeshnaik.com).
Style: calm, white, serif name + clean sans text, one water-blue accent.
Inspired by aneeshnaik.com (simple top) + joshuadimasaka.com (news list).

---

## 1. Folder map

| File / folder        | What it is                                                        |
|----------------------|-------------------------------------------------------------------|
| `index.qmd`          | **Home page**: photo, intro, highlights strip, News, Research     |
| `bio.qmd`            | Bio page (first person, written from CV – please personalise)     |
| `research.qmd`       | Research page (three themes; add figures here)                    |
| `publications.qmd`   | All journal papers + selected talks                               |
| `awards.qmd`         | Awards & Grants page (grants with amounts, projects, honours)       |
| `news.qmd`           | Full news timeline by year (tags: Award, Paper, Talk, Press, Role…) |
| `_quarto.yml`        | Site settings: menu, footer, site URL                             |
| `styles.css`         | All the design (colours, fonts, spacing)                          |
| `images/`            | `profile.jpg` (from Personal_stuff/Images/Professional Photos/Shagun_pic.png), `favicon.svg` |
| `files/`             | Put `Shagun_Garg_CV.pdf` here (the CV link expects this name)     |
| `docs/`              | The **built website** (auto-generated – never edit by hand)       |

---

## 2. Everyday commands (run inside this folder)

    quarto preview     # live preview in browser; auto-refreshes when you save
    quarto render      # rebuild the site into docs/ before publishing

---

## 3. To-do before going live

- [ ] Replace every `TODO` link in `index.qmd` and `publications.qmd`
      (Google Scholar, LinkedIn, ORCID, GitHub, email)
- [ ] Add CV: `files/Shagun_Garg_CV.pdf` (a general CV, not a job-tailored one)
- [ ] Read and personalise `bio.qmd`
- [ ] Add months to News dates if you want (currently years only)
- [ ] Add DOI links to papers in `publications.qmd`
- [ ] Add 1–2 figures per theme in `research.qmd` (flood map, Delhi InSAR, lakes)
- [ ] Set `site-url` in `_quarto.yml` once you know the final address

---

## 4. How to update things

**Add a news item** – in `index.qmd`, copy a line at the TOP of the News list:

    - [2027]{.news-date} <span>Your news here, with **bold** and [links](https://...).</span>

**Change the highlights strip** (4 facts under your name) – edit the
`<section class="highlights">` block in `index.qmd`.

**Add a paper** – copy a `::: {.pub}` block in `publications.qmd`.

**Change the accent colour / fonts** – top of `styles.css` (`--accent`).

**Change the photo** – replace `images/profile.jpg` (square, ~640×640 px).

---

## 5. Publish for free (GitHub Pages)

1. Create a GitHub account (if needed) and a new public repo named
   `<your-username>.github.io`.
2. In this folder:

       git init
       git add .
       git commit -m "First version of website"
       git branch -M main
       git remote add origin https://github.com/<your-username>/<your-username>.github.io.git
       git push -u origin main

3. On GitHub: repo → **Settings → Pages** → Source: *Deploy from a branch* →
   Branch `main`, folder `/docs` → Save.
4. Site goes live at `https://<your-username>.github.io` in a minute or two.
5. Every update afterwards: `quarto render` → `git add .` → `git commit -m "..."` → `git push`.

Optional: buy a custom domain (e.g. shagungarg.com, ~£10/year) and add it under
Settings → Pages → Custom domain.

---

## 6. Ideas for later

- A "Talks & media" page (BBC, Nature India, Mongabay, The Wire articles, conference talks)
- Teaching & service page (Downing tutoring, EGU/IGARSS sessions, reviewing)
- Small figures/thumbnails beside each research theme
- Google Analytics or Plausible to see who visits

---

## 7. Research page images (`images/research/`)

| File | Source |
|------|--------|
| `flood_before.jpg`, `flood_after.jpg` | OneDrive › SG_PHD/MRES/Dataset/Coherence_flood/Figure_papers/sistan (Sistan_preflood / Sistan_flood) |
| `lakes_2020.jpg`, `lakes_2024.jpg` | Projects/Conferences/ICCS_seminar_draft/figs (helmand_2020 / helmand_2024) |
| `lake_timeseries.gif` | Projects/Conferences/ICCS_seminar_draft/figs/blr18_talk.gif |
| `delhi_map.jpg` | cropped from Downloads/Delhi land subsidence _ CSIC portrait poster.png (low-res – replace with the original figure from the Sci. Reports paper) |

**Before/after slider**: copy one `<div class="ba">…</div>` block in `research.qmd` and swap the two image paths (both images must be the same size/extent).

## 8. Logos (`images/logos/`) – "Affiliations & funding" on the home page
SVG (vector) where one exists publicly: Virginia Tech, ESA, Helmholtz, Leibniz Hannover (from uni-hannover.de),
IIT Bombay, IIT Roorkee, UNU, BMFTR, BP, DAAD. High-res PNG: Cambridge, GFZ (English), IPI and EO AFRICA
(from their own websites), EPSRC/UKRI. Sources: Wikimedia Commons / Wikipedia unless noted.
Add one: save it in `images/logos/` and add an `<img>` line in the `logo-row` block of `index.qmd`
(add `class="lg-sq"` for square marks so they get a little more height).

## 9. Research page structure
1. **The big picture**: your overarching vision + Observe / Learn / Inform pillars (edit the `vision` block)
2. **Covered by**: press logos in `images/press/` (add article links where marked TODO)
3. **Tabs** (`::: {.panel-tabset}`): Floods · Land subsidence · Lakes & reservoirs · Collaborations.
   Each `## Heading` inside the tabset is one tab. Add a tab by adding another `## Name` section.
