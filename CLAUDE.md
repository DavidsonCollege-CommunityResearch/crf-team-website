# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

The public marketing/recruiting site for Davidson College's Community Research Fellows (CRF) program: who the program is, the current team, six-plus years of cohort history, and a "Join CRF" page aimed at prospective student fellows. Built with Astro (static output, no server). It is the linked destination for the "Explore all CRF work" button on the sister site `crf-northmeck-portal` (North Meck Insights), which hosts the actual data dashboards fellows produce.

## Running it

- `npm install`
- `npm run dev`: local dev server, http://localhost:4321/crf-team-website
- `npm run build`: outputs static `.html` files to `dist/` (flat, not nested per-route; see `astro.config.mjs`'s `build.format: 'file'`)
- `npm run preview`: serves the `dist/` build
- No test suite or linter is configured.

## Architecture

Plain multi-page Astro static site: one `.astro` file per route under `src/pages/` (`index`, `about`, `team`, `cohorts`, `join`), each compiling to a flat `.html` file. Shared chrome (`Nav`, `Footer`) lives in `src/components/*.astro` and is assembled once in `src/layouts/BaseLayout.astro`. There is no client-side JS framework, no SPA routing, and no build-time data fetching; every page's content is authored directly in its `.astro` file as plain data (arrays of fellows/faculty/cohorts) mapped into markup. This is deliberately simpler than `crf-northmeck-portal`'s single-page-with-hidden-divs dashboard app; this site has no charts or bilingual toggle to justify that complexity.

`astro.config.mjs` sets `base: '/crf-team-website/'` (GitHub Pages project-site path) and `trailingSlash: 'never'`, matching the sister repo's convention. `import.meta.env.BASE_URL` doesn't reliably end in `/`, so pages normalize it with `.replace(/\/*$/, '/')` before building asset/link URLs; copy that pattern when adding a new page.

**Styling:** `public/css/styles.css` intentionally reuses the same CSS custom properties (`--accent`, `--ink`, `--paper`, oklch colors, Newsreader/Hanken Grotesk fonts) as `crf-northmeck-portal/public/css/styles.css`, so the two sites read as one brand, per an explicit decision to share visual identity for now. It is a much smaller stylesheet than the portal's, though; it only includes the components this site actually uses (nav, buttons, cards, member/faculty grids, the cohort accordion, callouts, footer), not the portal's dashboard/chart/glossary/accessibility-panel machinery. If the two sites' visual identity is ever allowed to diverge, this file is the one to change; there's no shared/linked stylesheet between the repos.

**Content is real but incomplete in places, and that's marked deliberately, not hidden:**
- The 2026 cohort's fellow bios (`src/pages/team.astro`) are placeholder text ("Three lines to introduce this Fellow...") pending real bios from each fellow, rendered with the `.placeholder` class and flagged by a `.scaffold-note` banner above the team grid.
- Mai Phan (2026 fellow) has no headshot on file; her card renders an initials placeholder instead of an `<img>` (see the `initials()` helper in `team.astro`).
- Two cohort years (2021, 2024) have no real project-summary copy yet; `src/pages/cohorts.astro`'s `cohorts` array marks these with `placeholder: true`, which renders italicized "Add a short summary..." text instead of inventing a description.
- `src/pages/join.astro` has no real application link/contact email yet, flagged with the same `.scaffold-note` pattern rather than a fabricated address.

When adding a new cohort year or fellow, follow the existing pattern in `cohorts.astro`/`team.astro`: plain data objects mapped to markup, with `placeholder`/`.placeholder` used honestly whenever real copy isn't available yet, matching the convention already established in the (unshipped) North Meck Insights prototype this content was sourced from.

## Deployment

`.github/workflows/deploy.yml` mirrors `crf-northmeck-portal`: pushing to `main` builds the Astro site and publishes it to GitHub Pages via `withastro/action` + `actions/deploy-pages`. `astro.config.mjs`'s `base` assumes the GitHub repo is named `crf-team-website`; update it first if the repo is renamed before its first deploy.
