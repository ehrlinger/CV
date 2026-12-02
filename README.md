# John Ehrlinger — CV Repository

Source files for John Ehrlinger's curriculum vitae and NIH biographical sketch.

## Files

| File | Description |
|---|---|
| `JohnEhrlinger-CV.qmd` | Quarto source: the canonical CV. CI renders it to Markdown (required) and PDF (best-effort) |
| `apa-cv.csl` | Citation style for the publication sections |
| `bold-author.lua` | Pandoc filter that bolds "Ehrlinger" in the bibliographies |
| `JohnEhrlinger-Biosketch-NIH.md` | NIH Biographical Sketch (Markdown) |
| `JohnEhrlinger-Biosketch-NIH.tex` | NIH Biographical Sketch (LaTeX, nihbiosketch.cls) |
| `cv-primary.bib` | Primary publications (BibTeX) |
| `submitted.bib` | Manuscripts under revision (BibTeX) |
| `inprep.bib` | Manuscripts in preparation (BibTeX) |
| `technotes.bib` | Technical notes / arXiv preprints (BibTeX) |
| `talks.bib` | Conference presentations (BibTeX) |

## Building the CV PDF

Requires [Quarto](https://quarto.org). The Markdown CV needs no LaTeX; the PDF needs a TeX install (e.g., `quarto install tinytex`).

```bash
quarto render JohnEhrlinger-CV.qmd --to gfm            # Markdown CV (the primary deliverable)
quarto render JohnEhrlinger-CV.qmd --to quarto-cv-pdf  # PDF
```

The rendered `JohnEhrlinger-CV.md` is gitignored: CI builds and deploys it.

## Building the NIH Biosketch PDF

The biosketch uses Paul Magwene's `nihbiosketch.cls`. Download it once:

```bash
curl -fsSL \
  https://raw.githubusercontent.com/pmagwene/latex-nihbiosketch/master/nihbiosketch.cls \
  -o nihbiosketch.cls
```

Then compile:

```bash
xelatex JohnEhrlinger-Biosketch-NIH
```

## Making a change

`main` is protected: work on a branch and open a pull request. CI renders the CV on every PR, so a broken render shows up before merge.

## GitHub Actions (auto-build)

`.github/workflows/build-cv.yml` runs on pushes to `main`, on pull requests, and on manual dispatch. It:

1. Tests the manifest renderers in `tools/` and checks that the generated Software section matches hvtiR's manifest (`tools/render_packages.py --check`)
2. Renders `JohnEhrlinger-CV.qmd` to Markdown. This step is required: if it fails, the job fails
3. Renders the PDF CV and compiles `JohnEhrlinger-Biosketch-NIH.tex` with `xelatex` (both best-effort; a LaTeX failure never blocks the Markdown)
4. Uploads the outputs as build artifacts
5. On `main` only, deploys to the `gh-pages` branch (`keep_files: true`, so a missing PDF keeps the last good copy)

`.github/workflows/sync-packages.yml` regenerates the Software section from hvtiR's manifest on a schedule. Do not hand-edit text between its sync markers.

## GitHub Pages (ehrlinger.github.io/CV)

After the first successful Actions run:

1. Go to **Settings → Pages** in the CV repo
2. Set Source to **Deploy from branch → gh-pages → / (root)**
3. The CV landing page will be live at `https://ehrlinger.github.io/CV`

To link from your main `ehrlinger.github.io` page, add:

```markdown
[CV](https://ehrlinger.github.io/CV)
```

## Keeping formats in sync

The CV is `JohnEhrlinger-CV.qmd`. Its publication sections are filled from the named bibliographies in its YAML header (`nocite: '@*'`), so a `.bib` edit is the whole update:

- **Professional Experience**: edit `JohnEhrlinger-CV.qmd`
- **Publications**: `cv-primary.bib`
- **In Revision / Submitted**: `submitted.bib`. **In Preparation**: `inprep.bib`
- **NIH Biosketch** — maintained in both `.md` and `.tex`; Personal Statement should be tailored per grant before submission

## Notes

- `eRA Commons User Name` in the biosketch is marked `⚠️ [FILL IN BEFORE SUBMISSION]`
- `nihbiosketch.cls` is not committed to the repo — the Actions workflow downloads it at build time
- PDFs are excluded from version control by default (`.gitignore`); the Actions workflow generates them
