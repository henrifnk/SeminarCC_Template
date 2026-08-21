# Seminar Book Template

Bookdown skeleton for the "Climate and Statistics" seminar series at the
Department of Statistics, LMU Munich. Copy this folder, run the setup checklist
below, and it renders and deploys out of the box.

## Setup checklist for a new seminar

All seminar-specific strings are marked with `<<PLACEHOLDER>>`. Find them with:

```
grep -rn "<<" --include="*.Rmd" --include="*.yml" --include="DESCRIPTION" .
```

| Placeholder | Meaning | Appears in |
| --- | --- | --- |
| `<<BOOK_TITLE>>` | Title on the cover and in the TOC sidebar | `index.Rmd`, `_output.yml`, `DESCRIPTION` |
| `<<AUTHORS>>` | Editors of the book | `index.Rmd` |
| `<<ORGANIZER>>` | Author of the preface | `index.Rmd` |
| `<<SEMINAR_NAME>>` | Name of the seminar as announced | `index.Rmd` |
| `<<SEMESTER>>` | e.g. `summer 2027` | `index.Rmd` |
| `<<GH_USER>>` / `<<REPO>>` | GitHub owner and repository name | `index.Rmd`, `_bookdown.yml` |

Then:

1. Replace `cover.jpg` with the cover image for this edition.
2. Rename `NN_Topic.Rmd` to the actual chapter topics and rename the matching
   `work/NN_Topic/` folders and `bib/NN-topic.bib` files alongside them. Use
   **hyphens, not underscores**, in the `.bib` file names — see the note below.
3. Delete the chapters you do not need (the template ships 12), together with
   their `work/` folder and their `bib/` file.
4. Update the `bibliography:` list in `index.Rmd` so it names exactly the `bib/`
   files that still exist, with `packages.bib` last.
5. Write the preface paragraphs in `index.Rmd` and adjust `Package:` in `DESCRIPTION`.
6. Leave the `bib/*.bib` files empty — they are intentionally stubs.

> **Do not put underscores in `.bib` file names.** Pandoc escapes `_` in the
> `\bibdata{...}` line it writes for natbib, bibtex then reports
> `I found no database files`, and the PDF build fails. The HTML build succeeds
> either way, so the breakage is easy to miss. `bib/02-drought-prediction.bib`
> is fine; `bib/02_drought_prediction.bib` is not.

## Structure

```
index.Rmd            preface, book metadata, YAML header
NN_Topic.Rmd         one file per chapter, rendered in filename order
99-references.Rmd    bibliography, generates packages.bib
bib/NN-topic.bib     one bibliography per chapter, add entries here
_bookdown.yml        book filename, output dir, repo link
_output.yml          gitbook / pdf_book / epub_book settings
Makefile             `make` builds html, pdf and epub
css/, latex/         styling for html and pdf output
krantz.cls           LaTeX document class used by pdf_book
work/NN_Topic/       per-chapter R, data, figures, results
.github/workflows/   renders on push to master and deploys to gh-pages
```

Chapters are matched to their working directory and bibliography by name: the
code behind `03_Topic.Rmd` lives in `work/03_Topic/R/`, its data in
`work/03_Topic/data/`, and its references in `bib/03-topic.bib`. Keep the three
in sync when renaming, and mirror any rename in the `bibliography:` list in
`index.Rmd`.

## Style guide for students

- One chapter per student, in the file assigned to them. Do not edit other
  chapters.
- Give the chapter heading an anchor: `# My Topic {#mytopic}`. Cross-reference
  it with `\@ref(mytopic)`.
- Keep every path relative to the repository root, so the book builds on the CI
  runner as well as locally.
- Cite via `[@key]` with the entry added to your own `bib/NN-topic.bib` — the
  one matching your chapter. Do not add entries to another chapter's file.
- Figures belong in a code chunk, not as a committed image, whenever they are
  produced by R.

## Building the book

Prerequisites: git, R, and a LaTeX installation (`tinytex::install_tinytex()`)
for the PDF.

```
git clone git@github.com:<<GH_USER>>/<<REPO>>.git
```

Start R in the project folder and install the dependencies:

```r
install.packages("devtools")
devtools::install_dev_deps()
```

Render:

```r
bookdown::render_book('./', 'bookdown::gitbook')   # HTML
bookdown::render_book('./', 'bookdown::pdf_book')  # PDF
```

or build all three formats with `make`.

## Deployment

`.github/workflows/deploy-bookdown.yaml` renders the book on every push to
`master`/`main` and force-pushes `_book/` to the `gh-pages` branch using the
built-in `GITHUB_TOKEN` — no personal access token required.

Before the first run:

1. Create an empty `gh-pages` branch.
2. Settings → Pages → serve from branch `gh-pages`, folder `/`.
3. Settings → Actions → General → Workflow permissions → read **and write**.
4. If a ruleset protects `gh-pages`, add GitHub Actions to its bypass list and
   allow force pushes on that branch.
