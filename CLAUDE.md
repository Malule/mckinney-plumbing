# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A static website for a plumbing company. Built with plain HTML, CSS, and JavaScript — no frameworks, no build tools, no package manager.

## Development

Open any `.html` file directly in a browser, or serve the project root with any static file server:

```bash
# Python (no install needed)
python -m http.server 8080

# Node (if available)
npx serve .
```

There is no build step, no compilation, and no dependencies to install.

## Architecture

- All pages are standalone `.html` files at the project root
- Shared styles live in `css/` and are linked via `<link>` tags
- JavaScript goes in `js/` and is loaded via `<script>` tags
- Images and assets go in `assets/` or `images/`
- No module bundling — scripts are loaded in order, globals are acceptable

## Conventions

- Vanilla JS only — no jQuery, no frameworks
- CSS custom properties (`--var`) for theming (colors, fonts, spacing)
- Mobile-first responsive design using media queries
- Semantic HTML5 elements (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`)

## Client

This site is currently customized for McKinney Plumbing & Drain Clean Services.
Phone placeholder: (214) 555-7674

## Purpose

This is a reusable plumbing company website template. To use for a new client:
- Update company name, headline, and phone number
- Replace testimonials with client-specific reviews
- Update services list to match client offerings
- Commit each version separately in Git

## Built by

Gabriel's son — March 2026