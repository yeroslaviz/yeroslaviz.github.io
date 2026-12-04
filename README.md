# yeroslaviz.github.io

Personal research portfolio for Assa Yeroslaviz, built with Jekyll and hosted free on GitHub Pages.

## The easy way to update the site

Most regular edits only require one small YAML file:

- `_data/profile.yml` — name, role, biography, email, and profile links
- `_data/expertise.yml` — expertise cards and skill lists
- `_data/publications.yml` — selected publications, newest first
- `index.html` — page sections and their wording
- `assets/css/site.css` — colors, layout, and responsive design
- `assets/js/site.js` — menu, scroll effects, publication filters, and subtle motion

### Add a publication

Add this block near the top of `_data/publications.yml`:

```yaml
- year: 2026
  venue: "Journal name"
  title: "Publication title"
  authors: "Author A, Author B, Yeroslaviz A, et al."
  url: "https://doi.org/..."
```

The home page and year filters update automatically.

### Add a blog post

Create a Markdown file in `_posts/` using the required `YYYY-MM-DD-title.md` filename:

```yaml
---
layout: post
title: "Post title"
date: 2026-12-04
description: "A short summary shown on the blog index."
image: "/assets/blog/post-image.jpg"
image_alt: "A useful description of the image"
tags:
  - bioinformatics
  - reproducibility
---

Write the article in Markdown below the front matter.
```

Posts are listed automatically at `/blog/` and use URLs under `/blog/YYYY/MM/DD/title/`.
The Blog link is intentionally hidden in `_layouts/default.html`; remove the surrounding
Liquid `{% comment %}` block whenever the blog is ready to appear in the main menu.

## Free hosting

The site uses GitHub Pages and has no paid services, database, tracking script, or JavaScript framework. GitHub rebuilds it automatically after changes are pushed to the publishing branch.

## Local preview

With a current Ruby and Jekyll installation:

```sh
jekyll serve --livereload
```

Then open `http://127.0.0.1:4000`.

## Design notes

The visual system uses a high-contrast scientific/editorial direction, system fonts, lightweight SVG/CSS animation, responsive layouts, keyboard-friendly navigation, and reduced-motion support. Existing photographs remain in `img/` so they can be swapped without changing the layout.
