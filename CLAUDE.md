# tabeamittmann.github.io — site notes

Personal site for Tabea C. Mittmann (MD candidate, University of Münster). Static GitHub Pages, hand-written HTML/CSS, no build step.

## File map

- `index.html` — homepage (Editorial Monograph + Research Dossier: about/postdoc focus, featured research & publications with pathway schematic, methods toolkit, experience & education, honors & languages, contact)
- `cv/index.html` — formal CV page (single-page scroll: summary, education, clinical, research, publications, honors, teaching, methods, languages)
- `styles.css` — all site styles, shared across both pages
- `img/photo.jpg` — portrait photo used on the website and Open Graph preview
- `data/` — private source material from the user (CV PDFs, LinkedIn exports). Gitignored, not deployed.
- `resume/` — separate LaTeX project building three PDFs:
  - `cv.tex` + `publications.tex` → `docs/Tabea-Mittmann-CV.pdf` (2 pages)
  - `cv-photo.tex` + `publications.tex` + `photo.jpg` → `docs/Tabea-Mittmann-CV-Photo.pdf` (Lebenslauf-style variant with headshot in the header)
  - `resume.tex` → `docs/Tabea-Mittmann-Resume.pdf` (1 page)
- `docs/` — built PDFs (committed; linked from `index.html` and `cv/index.html`).

## Design system

Editorial Monograph + Research Dossier aesthetic. Two-column layout: sticky sidebar with portrait + name + postdoc status pill + nav + contact, and a serif/sans content column on the right.

- **Palette** (`:root` of `styles.css`, WCAG AA/AAA verified):
  - `--bg: #f6f3eb` / `--surface: #fbf9f4` (warm cream paper)
  - `--ink: #1a1612` / `--text: #2a2622`
  - `--muted: #5e564d` (6.50:1 on `--bg`; dark mode `#9e9587`, 6.26:1)
  - `--rule: #dad3c3`
  - `--accent: #8b2d52` (rose-berry pink, 7.30:1 AAA; dark mode `#d98fa7`, 7.44:1 AAA)
  - `--accent-underline: #8b2d5273` (visible resting link underline)
  - Auto dark mode via `prefers-color-scheme`.
- **Type**: Newsreader (variable serif) for headings, lede, and prose; Inter (sans) for UI chrome, pill tags, author lists, and buttons; JetBrains Mono for dates and exact-case DOIs.
- **Layout**: `.page` is a 268px sidebar + flexible content column, max 1080px wide. Below 920px the sidebar collapses into a compact horizontal identity + wrap nav so About and Research stay above the fold on mobile.
- **Section heading pattern**: `<h2 class="eyebrow"><span class="roman">i.</span> Section name</h2>` — real semantic `<h2>` headings with rose italic Roman numerals.
- **No hero, no typing animation, no scroll-prompt arrow, no fade-in** — those are sibling-site patterns; this site is intentionally quieter.
- **Active nav state**: scrolling syncs an `.active` class onto the matching sidebar link.

## Updating content

- Both `index.html` and `cv/index.html` are hand-edited HTML — make changes directly.
- The publications list lives in three places that must stay in sync:
  - `index.html` (Publications section)
  - `cv/index.html` (Publications section)
  - `resume/publications.tex` (shared by `cv.tex` and `cv-photo.tex`; `resume.tex` keeps its own inline list)
- After changing `resume/*.tex` or `resume/publications.tex`, rebuild PDFs:
  ```bash
  cd resume && make
  ```
  PDFs land in `docs/` and are committed.

## Don'ts

- Do not introduce a build step (Jekyll, Vite, Astro, etc.) without explicit user approval.
- Do not commit transient LaTeX artifacts (`build/`, `.aux`, `.log`) — `.gitignore` already covers these.
- Do not add a `writing/` channel — this site intentionally does not have one (unlike the sibling site).

## Verification

After any HTML change, run from the repo root:

```bash
python3 -c "
from html.parser import HTMLParser
class V(HTMLParser):
    def __init__(self):
        super().__init__()
        self.stack = []; self.errors = []
        self.void = {'meta','link','br','hr','img','input','area','base','col','embed','source','track','wbr'}
    def handle_starttag(self, tag, attrs):
        if tag not in self.void: self.stack.append((tag, self.getpos()))
    def handle_endtag(self, tag):
        if not self.stack: self.errors.append(f'orphan </{tag}> at {self.getpos()}'); return
        top, pos = self.stack[-1]
        if top != tag: self.errors.append(f'expected </{top}> opened {pos} got </{tag}> at {self.getpos()}')
        self.stack.pop()
import glob
for f in sorted(glob.glob('**/*.html', recursive=True)):
    if f.startswith('resume/'): continue
    v = V(); v.feed(open(f).read())
    print(f'{f}: {\"OK\" if not v.stack and not v.errors else \"FAIL\"}')
"
```

Then preview locally: `python3 -m http.server`, open `http://localhost:8000/`.
