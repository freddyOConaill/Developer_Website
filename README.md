# Developer Portfolio

Static portfolio site built with [Astro](https://astro.build). Graphite / terminal
theme: near-black background, light grey text, single accent colour (cyan by
default, swap to violet in one place).

## Structure

Single-page site: the header nav links (`about` / `skills` / `projects` /
`contact`) are anchors that scroll to sections on `index.astro`, rather than
separate routes.

```
src/
  content/
    config.ts          # content collection schema for projects
    projects/*.md       # one file per project (frontmatter, body optional)
  components/
    Header.astro         # sticky nav with #anchor links
    Footer.astro
    ProjectCard.astro     # links out to repoUrl / liveUrl directly
    SkillBadge.astro
  layouts/
    BaseLayout.astro    # <head>, Header/Footer wrapper
  pages/
    index.astro          # the whole site: #about, #skills, #projects, #contact sections
  styles/
    tokens.css           # colour, font, spacing variables
    global.css           # resets + base element styles, smooth-scroll behaviour
public/
  favicon.svg
  fonts/                 # (empty) drop self-hosted font files here
  images/                # (empty) project screenshots etc.
```

## Theme

Colour tokens live in `src/styles/tokens.css`:

- `--color-bg`: `#0D0F12`
- `--color-text`: `#E8E9EB`
- `--color-accent`: `#7DD3FC` (cyan) — swap to `#A78BFA` (violet) to change schemes

## Adding a project

Add a new Markdown file to `src/content/projects/`, e.g. `src/content/projects/my-app.md`:

```md
---
title: "My App"
summary: "One-line summary."
stack: ["TypeScript", "Astro"]
year: 2026
repoUrl: "https://github.com/you/my-app"
liveUrl: "https://my-app.dev"
featured: true
order: 2
---

Longer write-up goes here.
```

It will automatically appear as a card in the `#projects` section on the home
page. The card links out directly to `repoUrl` / `liveUrl` — there's no
separate project detail page, in keeping with the single-page layout.

## Commands

```
npm install
npm run dev      # local dev server
npm run build    # type-check + static build to dist/
npm run preview  # preview the production build
```
