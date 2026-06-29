# GAP Note Overleaf Template

This is a clean LaTeX template derived from the structure of the older GAP note package, without reusing its text, figures, or bibliography entries.

## Files

- `main.tex`: main REVTeX manuscript template
- `references.bib`: placeholder BibTeX database
- `.gitignore`: ignores local LaTeX build products

## Overleaf Use

1. Upload the zip file to Overleaf as a new project.
2. Set the main document to `main.tex` if Overleaf does not detect it automatically.
3. Use `pdfLaTeX` plus BibTeX. Overleaf usually handles this automatically.

## Local Compile

```sh
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

Replace all placeholder text, title metadata, section names, table entries, figure captions, and bibliography entries before sharing the note.
