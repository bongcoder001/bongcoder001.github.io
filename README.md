# BongCoder — Papers & Concepts

A clean GitHub Pages site for your paper notes, concepts, notebooks, images, videos, and PDFs.

## Quick start
1. Push this branch to GitHub and enable **Settings → Pages**. Source: **Deploy from a branch**, Branch: **main** (or your default), Folder: **/**.
2. If this repo is named **coolcoder001.github.io**, your site is at `https://bongcoder001.github.io/` and `baseurl` stays empty.
   If not, your site will be at `https://bongcoder001.github.io/` and `baseurl` is already set to `/bongcoder_site` in `_config.yml`.
3. Add content:
   - Papers → place Markdown files in `_papers/`
   - Concepts → place Markdown files in `_concepts/`
   - Notebooks → add `.ipynb` in `notebooks/` (the action renders to `assets/notebooks/`); add a `_notebooks/*.md` entry linking to the rendered HTML
   - PDFs → put in `files/`; images in `assets/images/`; videos in `assets/videos/`
4. Each Markdown file supports frontmatter keys like `title`, `date`, `year`, `venue`, `tags`, `summary`, and optional `pdf`, `code`, `slides`, `video` links.

## Minimal frontmatter template
```md
---
title: Example Title
date: 2025-10-22
year: 2025
venue: NeurIPS
tags: [Calibration, CTR]
summary: What you understood in 1–2 lines.
pdf: /files/example.pdf
code: https://github.com/example/repo
video: https://youtu.be/...
slides: https://...
---

Your distilled notes.
```

## Notebook rendering
Drop notebooks into `notebooks/`. The **nbconvert** GitHub Action turns them into HTML on push and commits to `assets/notebooks/`.

— Generated on 2025-10-22
