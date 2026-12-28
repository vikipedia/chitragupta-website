# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Marketing and documentation website for **Chitragupta** — a self-hosted floating license manager server for software vendors. Built with [Quarto](https://quarto.org) as a static site.

## Commands

```bash
quarto preview          # local dev server with hot-reload (localhost:4200)
quarto render           # full build → _site/
quarto render <file>    # render a single .qmd file
```

Deployment to GitHub Pages happens automatically via `.github/workflows/publish.yml` on push to `main`.

## Structure

```
_quarto.yml             # site config: navbar, theme (flatly), render exclusions
index.qmd               # landing page (full-width, no sidebar)
pricing.qmd / about.qmd / contact.qmd
styles/main.css         # CSS for hero band, feature grid, pricing cards
```

## Key Quarto patterns used

- **Marketing pages** use `page-layout: full` + `sidebar: false` in front matter → full-width, no sidebar/TOC
- **Multi-language code examples** use Quarto tabset panels (`::: {.panel-tabset}`)
- **Custom CSS classes** (`.hero-band`, `.feature-grid`, `.pricing-card`) are applied via fenced divs (`::: {.hero-band}`) in `.qmd` files
