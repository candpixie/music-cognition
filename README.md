# Computational Models of Music Perception (working book)

Built with Jupyter Book 2 (MyST).

```bash
pip install jupyter-book
cd music-perception-book
jupyter book start   # live preview at localhost
jupyter book build --html
```

Add a source: put its BibTeX in references.bib (from Zotero + Better BibTeX, or doi.org), then cite it with {cite:t}`key` or {cite:p}`key`.

Live site: https://candpixie.github.io/music-cognition/ (built by .github/workflows/deploy.yml on every push to main).
