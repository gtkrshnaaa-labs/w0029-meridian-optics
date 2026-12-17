# Product Requirements Document: Meridian Optics & Star Maps

- Repository: `w0029-meridian-optics`
- Concept: Telescope shop, star map press, and observing studio
- Owner: gtkrshnaaa
- Status: Implemented (v1)
- Design direction: Deep cosmos night sky with cream atlas plates, solar gold rules, and orbital diagram layouts

## 1. Product Summary
Meridian Optics is a design stock astronomy shop with an instrument catalogue, observing guide, observatory visit details, night journal, and observing list tray.

## 2. Goals
- Present instruments with aperture, focal length, mount, and weight facts.
- Teach dark adaptation, collimation, and star map basics.
- Support an observing list, saved favourites, and quick look.
- Create a deep, precise cosmos visual identity with real warmth.

## 3. Non-Goals
- No user accounts, payments, or backend service in v1.
- No third-party booking, ticketing, or e-commerce API integrations.

## 4. Target Audience
First-time stargazers, amateur astronomers, and design-conscious visitors drawn to instruments and printed sky tools.

## 5. Brand and Visual Direction
Deep cosmos night sky, cream atlas plates, solar gold rules, comet teal accents, Syne display type with Chivo body copy, orbital diagrams, and coordinate labels. This repository ships a bespoke `src/styles/site.css` with no shared stock template stylesheet.

## 6. Routes and Information Architecture
| Route | Purpose |
| --- | --- |
| `index.html` | Home with hero, featured items, story band, journal preview, and visit call to action |
| `pages/instruments.html` | Instrument cabinet catalog with search, filters, and list |
| `pages/instruments/<slug>.html` | Eight detail pages with facts, notes, and related items |
| `pages/journal.html` | Journal index |
| `pages/journal/<slug>.html` | Four full journal articles |
| `pages/observing.html` | Observing Guide |
| `pages/visit.html` | Observatory |

## 7. Content Model
- Catalog item: id, name, category, price, unit, badge, short copy, description, notes, story, four fact pairs (Aperture, Focal length, Mount, Weight), three detail sections, tint, and Three.js model metadata.

## 8. MVP Features
- Home, catalog, eight detail pages, journal index and four articles, and 2 info pages.
- Live search, category filters, empty state reset, quick look modal with focus trap, favorites, and persistent observing list drawer.
- Eight procedural Three.js renders screenshotted through headless Chromium and optimized to 720px PNGs.
- Automated Playwright coverage and sealed 100/100 visual verification evidence.

## 9. Interaction and State
- Storage prefix: `meridian-optics` for favorites and observing list state in localStorage.
- Modal and drawer trap focus, close on Escape, and restore focus on close.

## 10. Accessibility and Performance
- Semantic landmarks, skip link, visible focus rings, live status region, and zero automated axe violations.
- Images use intrinsic dimensions, lazy loading below the fold, and compressed optimized PNG renders.

## 11. Technical Constraints
- Static HTML, modular CSS, and classic deferred JavaScript through `window.MeridianOpticsApp`.
- Works from `file://` and from an unprivileged nginx container with dynamic 50% host resource caps.
- Pinned dependencies: `@axe-core/playwright` 4.14.1, `@playwright/test` 1.65.2, `three` 0.187.0.

## 12. Implementation Status
All PRD routes, data models, interactions, Three.js item renders, automated checks, and sealed verification evidence are implemented in v1. Verification package: `tests/verifications/tasks/task-002-meridian-optics/VERIFICATION.md`.
