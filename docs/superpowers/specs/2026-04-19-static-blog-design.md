# Static Blog Website Design

## Overview
A typography-focused static blog built with Astro. Markdown-driven content, deployed to GitHub Pages via GitHub Actions.

## Technology Stack
- **Framework**: Astro (static site generator)
- **Content**: Markdown (.md) files
- **Styling**: Pure CSS (no framework), typography-centric custom styles
- **Font**: Pretendard or Noto Sans KR (web font, optimized for Korean)
- **Deployment**: GitHub Pages via GitHub Actions

## Pages
| Route | Description |
|-------|-------------|
| `/` | Home - latest posts list with brief intro |
| `/posts` | All posts list |
| `/posts/[slug]` | Individual blog post rendered from Markdown |

## Design
- **Max content width**: ~680px, centered
- **Typography**: Large font sizes, generous line height, readable measure
- **Minimal UI**: Navigation, content, footer - nothing extraneous
- **Color scheme**: Light background, high contrast text, one accent color for links
- **Responsive**: Mobile-first, single column layout

## Project Structure
```
/
├── src/
│   ├── layouts/
│   │   └── BaseLayout.astro    # Shared HTML shell, head, nav, footer
│   ├── pages/
│   │   ├── index.astro         # Home page
│   │   └── posts/
│   │       ├── index.astro     # Posts list
│   │       └── [...slug].astro # Dynamic post page
│   └── styles/
│       └── global.css          # Typography and layout styles
├── content/
│   └── posts/
│       └── *.md                # Blog post Markdown files
├── public/
│   └── favicon.svg
├── astro.config.mjs
├── package.json
└── .github/
    └── workflows/
        └── deploy.yml          # GitHub Actions deploy workflow
```

## Deployment
- Push to `main` triggers GitHub Actions
- Action runs `npm run build` (Astro static build)
- Output deployed to GitHub Pages
- Repository: `choossang79-Nadine/day3-hello`
