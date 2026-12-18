# CGLab website

Website of the **Comparative Genomics Lab (CGLab)** at IMBB-FORTH — <https://cgenomicslab.org>.

A single-page-scroll [Jekyll](https://jekyllrb.com/) site hosted on **GitHub Pages**. The
structure is based on the [Fraser Lab](https://github.com/fraserlab) site template, and the
visual design is inspired by the [UW Interactive Data Lab](https://idl.uw.edu/) — a near-white,
minimal layout with a left sidebar, a cursor-repelling pixel logo, and an IDL-style "People" page.

Feel free to clone and adapt it for your own lab.

---

## How it works

- **Jekyll 4** builds the static site from Markdown/HTML + [Liquid](https://shopify.github.io/liquid/) templates.
- **GitHub Pages** rebuilds and deploys automatically on every push to `main`
  (via `.github/workflows/jekyll.yml`). No manual build/upload step.
- Content lives in a few small places (below); most edits are one-line changes.

### Run it locally

```bash
bundle install                 # first time only
bundle exec jekyll serve       # then open http://localhost:4000
```

Changes to files rebuild automatically (except `_config.yml`, which needs a restart).

---

## Project structure

```
index.md                      Homepage: header, mission, and all sections
_config.yml                   Site settings and collections
_layouts/default.html         Page shell (sidebar + content + footer)
_includes/
  header.html                 Left sidebar: logo, nav, IMBB/FORTH logos
  footer.html                 Footer
  pixel-logo.html             Animated pixel "CGLab" logo (cursor-repel)
  research-spotlight.html     Homepage Research: one theme at a time (strip of figures)
  research-accordion.html     Homepage Research: themes in a row, the active one opens
  research-grid.html          Homepage Research: one row of tiles
  pub-row.html                One publication row (thumbnail, title, authors, links)
  lab-gallery.html            Lab photo carousel
  lab-timeline.html           Members timeline (auto-built from dates)
  interns-list.html           Interns text list
_members/*.md                 One file per person (current + alumni; alumni have an enddate)
_data/interns.yml             Interns (plain-text list)
_data/research.yml            Research themes (homepage + Research page)
_publications/*.md            One file per paper (+ _layouts/publication.html)
research/index.html           Full Research page
_data/webapps.yml             WebApps (KEDROS, …) shown on webapps/index.html
_data/projects.yml            Projects with outside partners, shown on projects/index.html
publications/index.md         Full Publications page
teaching/index.html           Full Teaching page
join/ internal/               Other sub-pages
visitors/                     Visitors map + statistics
scripts/                      Build-time helpers (statistics, base map)
static/css/main.css           All site styling
static/img/                   Images (members, lab, research, logos, teaching)
```

---

## Editing content

### People (current members)

Add or edit a file in `_members/`, e.g. `_members/surname.md`:

```yaml
---
name: Firstname Lastname
startdate: 2025-01-01        # used by the timeline
position: PhD Student        # Group Leader / Postdoc / PhD Student / MSc Student / Undergraduate
tagline: Comparative genomics, protein evolution, tea   # one line shown under the name
image: /static/img/members/surname.jpg
altimage: /static/img/members/surname_alt.jpg           # optional: shown on hover
email: name@example.com
orcid: 0000-0000-0000-0000   # optional
scholar: XXXXXXXX            # optional (Google Scholar user id)
github: username            # optional
---

Free text for the person's own page (bio, education, research interests).
```

- `position` drives grouping/ordering (Group Leader → Postdoc → PhD → MSc → Undergraduate) and the timeline colours.
- Photos go in `static/img/members/`. Square images look best.

### Alumni

Alumni are **not** a separate collection — a person becomes alumni simply by
adding an `enddate` to their existing `_members/*.md` file. **Do not move or rename
the file**: keeping it in `_members/` means their page URL (`/members/surname/`)
never changes, so links and search-engine results stay valid.

```yaml
enddate: 2026-03-31
subsequent: PhD at University of X    # optional "→ now …"
```

Once `enddate` is set, the person drops out of the People grid and shows in the
Alumni list (plain text, no photo) automatically.

### Interns

Edit `_data/interns.yml`:

```yaml
- name: Intern Name
  origin: University of Crete, Heraklion    # shown on the right, in accent colour
  # url: /members/someone/                  # optional link, only if a page exists
```

### Research

Themes live in **`_data/research.yml`** (title, figure, one-line blurb, Research-page text,
keywords, people, funding, optional tool button). Both the homepage and `/research/` are built
from it.

- Homepage style: `research_style` in `_config.yml`: `spotlight`, `accordion` or `grid`
  (compare them at `/preview/`). Entries with `home: false` (e.g. Tools) are not shown there.
- `strip:` lists the images shown side by side in the spotlight (theme figure + panels from
  its papers, in `static/img/research/panels/`, 440 px tall webp).
- Papers appear under a theme automatically when their `themes:` list contains the theme `id`.
- Figures live in `static/img/research/` (webp, white background, ~1400 px wide).

### Publications

One Markdown file per paper in `_publications/` (only work with an IMBB-FORTH affiliation; older
work stays on Google Scholar). Each file gets its own page at `/publications/<file-name>/` and
shows up on the homepage (4 most recent), on `/publications/` (by year), under its research
themes and on the page of every lab member who is an author.

```yaml
---
title: "Paper title"
authors:
  - name: Firstname Lastname
    member: surname            # file name in _members/ → name links to their page
  - name: Alexandros A. Pittis
    member: pittis
    corresponding: true
date: 2026-10-14               # posting / publication date (sorting + year)
venue: bioRxiv
status: preprint               # preprint | published
doi: 10.64898/2026.10.13.758597
pdf: https://www.biorxiv.org/content/10.64898/2026.10.13.758597v1.full.pdf
links:                         # optional
  - label: Code
    url: https://github.com/...
themes: [neurotransmission]    # ids from _data/research.yml
thumb: /static/img/pubs/<name>-thumb.webp     # 480×300, white background
figure: /static/img/pubs/<name>-fig.webp      # ≤1600 px wide
figure_caption: "Short caption."
---
Abstract (Markdown).
```

The BibTeX entry on each paper page is generated from these fields.

### WebApps

Web applications run by the lab (not code repositories, which are under "Code" → GitHub):
one entry per app in `_data/webapps.yml` (name, url, tagline, text, screenshot in
`static/img/webapps/`, the `_publications/` file of its paper, tags). Shown at `/webapps/`.

### Projects

Projects with partners outside the lab, each with a private page behind a login at
`projects.cgenomicslab.org/<id>/`: one entry per project in `_data/projects.yml` (id, name, tagline,
text, picture in `static/img/projects/`, url, optional partners, tags). Shown at `/projects/`.
Leave `url` out until the private page is live; the card then says it is in preparation.
The list is public, so name partners only with their agreement.

### Teaching / lab photos / navigation

- **Teaching**: text on the homepage `#teaching` section (`index.md`) and the full `teaching/index.html`.
- **Lab photos**: drop images in `static/img/lab/` and add `<div class="gallery-item">` blocks in `_includes/lab-gallery.html`.
- **Navigation / sidebar**: `_includes/header.html` (nav links, and the IMBB/FORTH footer logos).

### Visitors page (map + statistics)

`/visitors/` shows a world bubble map and bar charts of site visits. Visits are counted
with [GoatCounter](https://www.goatcounter.com/) (open source, no cookies, no personal
data). The page never talks to GoatCounter directly: the daily GitHub Actions build runs
`scripts/fetch_stats.py`, which writes the aggregated numbers to
`static/data/visitors.json`.

One-time setup:

1. Create a GoatCounter site and put its **code** (the `CODE` in `CODE.goatcounter.com`)
   into `goatcounter.code` in `_config.yml`. The code is public.
2. In GoatCounter, create an **API token** with only "Read statistics" and store it as the
   repository secret `GOATCOUNTER_API_KEY` (GitHub → Settings → Secrets and variables →
   Actions). Never commit the token.
3. In GoatCounter → Settings → Data collection, enable **Region** for all countries
   (needed for the country → regions drill-down).

**History is kept in the repo.** `.github/workflows/stats-archive.yml` saves each finished
month to `_data/visitors_archive.json` (committed by `github-actions[bot]`). "Last 12
months" and "All time" are built from those months plus the running one. Do not edit or
delete that file: it is the site's own copy of its history.

Files: `visitors/index.html` (page + styles), `static/js/visitors.js` (charts),
`static/js/gc.js` (GoatCounter's `count.js`, ISC licence, served from this site),
`static/data/world.json` (base map, regenerate with `scripts/build_worldmap.py`).
Preview locally with synthetic numbers: `python3 scripts/fetch_stats.py --demo`
(do not commit the resulting `visitors.json`).

---

## Customizing the look

### Colours & fonts

All theme colours are CSS variables at the top of `static/css/main.css`:

```css
:root {
  --primary: #652c90;   /* purple accent (links, highlights) */
  --accent:  #d5a928;   /* amber */
  --text:    #1b1b1b;
  --border:  #e5e7eb;
  ...
}
```

Fonts use an Avenir → Nunito Sans stack (Avenir is native on Apple devices; Nunito Sans is the
web fallback, loaded in `_layouts/default.html`).

### The pixel logo

`_includes/pixel-logo.html` draws the "CGLab" logo on a `<canvas>`. Each square springs to its
home position and flees the cursor (à la idl.uw.edu). Tunables are at the top:

| Constant | Meaning |
|----------|---------|
| `BOX`    | square size (px) |
| `PAD`    | empty room around the word so squares can fly out |
| `REPEL` / `RANGE` | how hard / how far the cursor pushes squares |
| `SPRING` / `DAMP` | how quickly squares return / how smooth the motion |
| `GHOST`  | faint colour revealed underneath |
| `COLORS` | the three letter colours (C / G / Lab) |

**Changing the logo shape:** edit `static/img/logo/new_logo.svg` (grid of coloured `<rect>`s),
then regenerate the coordinate list (`CELLS`) that the canvas uses:

```bash
python3 - <<'PY'
import re
s=open('static/img/logo/new_logo.svg').read()
BW=7.8633113; order={'#939597':0,'#652c90':1,'#d5a928':2}
cells=[]
for r in re.findall(r'<rect\b[^>]*/>', s, re.S):
    f=re.search(r'fill:(#[0-9a-fA-F]{6})',r).group(1)
    x=float(re.search(r'\bx="([-0-9.]+)"',r).group(1)); y=float(re.search(r'\by="([-0-9.]+)"',r).group(1))
    t=(re.search(r'transform="([^"]+)"',r) or [None,''])[1]
    if t=='':mx,my=x,y
    elif t=='rotate(90)':mx,my=-y-BW,x
    elif t=='scale(-1,1)':mx,my=-x-BW,y
    elif t.startswith('matrix(0,1,1,0,0,0)'):mx,my=y,x
    cells.append((mx,my,order[f]))
minx=min(c[0] for c in cells); miny=min(c[1] for c in cells)
cells=sorted(((round((mx-minx)/BW,3),round((my-miny)/BW,3),ci) for mx,my,ci in cells), key=lambda c:(c[1],c[0]))
mx=max(c[0] for c in cells); my=max(c[1] for c in cells)
print('GRID_W',round(mx+1,3),'GRID_H',round(my+1,3))
print('var CELLS=['+','.join('[%s,%s,%d]'%c for c in cells)+'];')
PY
```

Paste the printed `CELLS` and `GRID_W`/`GRID_H` values into `_includes/pixel-logo.html`.

---

## Deploying

Just commit and push to `main`:

```bash
git add -A
git commit -m "Update content"
git push
```

GitHub Actions rebuilds and publishes the site within a minute or two.

---

## Credits

- Template structure: [Fraser Lab](https://github.com/fraserlab)
- Design inspiration: [UW Interactive Data Lab](https://idl.uw.edu/)
- Built with [Jekyll](https://jekyllrb.com/) and GitHub Pages.
