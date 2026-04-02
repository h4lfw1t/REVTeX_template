# REVTeX Template

A complete, ready-to-use REVTeX 4.2 LaTeX template designed for writing physics papers (ideal for APS, AIP, PRB, PRL, etc. submissions). 

## Features
- **Configured Preamble:** Uses `revtex4-2` with standard APS options (`aps`, `prl`, `reprint`, `groupedaddress`).
- **Essential Packages:** Pre-configured with `graphicx` (figures), `dcolumn` (table alignment), `bm` (bold math), `amsmath` (advanced math), and `hyperref` (clickable links).
- **Comprehensive Examples:** Includes boilerplate code for:
  - Abstract & metadata (title, author, affiliation)
  - Sections & subsections
  - Inline and block equations with labeling
  - Figure inclusion and referencing
  - Ruled tables with column alignment
  - Acknowledgments
  - BibTeX management

## Project Structure
- `src/main.tex`: The main LaTeX document containing the template.
- `src/main.bib`: The BibTeX database for your references.

## How to Compile

It is highly recommended to use **`latexmk`** as it fully automates the process of running LaTeX and BibTeX multiple times to resolve citations and references.

### Using `latexmk` (Recommended)
Navigate to the `src` directory and run:
```bash
latexmk -pdf main.tex
```

### Using `pdflatex` manually
If you do not have `latexmk` available, you must compile the document manually in a sequence to resolve the bibliography and cross-references:
```bash
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```
*(Note: Because the `revtex4-2` document class determines the bibliography style automatically based on the journal options in the `\documentclass`, you do not need to manually specify a `\bibliographystyle` in `main.tex`)*
