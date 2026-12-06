# AGENTS.md

Guidelines for agents and contributors editing this repository.

## Scope

- Static single-page personal portfolio for **Zhannur Yeleussizova** (3rd-year Information Systems student at KBTU).
- **Hard constraints**:
  - Plain HTML5, CSS3, and vanilla JavaScript only. No frameworks, no build tools, no bundlers, no external CDNs, no web fonts, and no analytics.
  - All paths must remain relative (`./...`) so the site works directly in `/htdocs` on InfinityFree over HTTPS.
  - **Facts only**: Never invent achievements, grades, links, projects, school details, or personal contact data (no phone, email, address, LinkedIn, or contact form).
  - Keep total page weight well under 2 MB using local SVG/WebP assets only.

## Conventions

- **HTML (`index.html`)**:
  - Use semantic landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`).
  - Do not hardcode visible UI strings, `<title>`, `aria-label`, or `alt` text in HTML; bind them via `data-i18n`, `data-i18n-aria-label`, and `data-i18n-alt`.
  - Keep the `<noscript>` notice concise and present in all three languages (`kk`, `ru`, `en`).
- **Translations (`translations.js`)**:
  - Maintain one `window.TRANSLATIONS` object with top-level keys `kk`, `ru`, `en`.
  - All three language objects must have **identical nested key sets**.
  - Save in UTF-8 without BOM; preserve Kazakh characters (`ә ғ қ ң ө ұ ү һ і`).
- **Internationalization (`i18n.js`)**:
  - Preserve resolution priority: `?lang=` URL param -> `localStorage` (`try/catch`) -> `"ru"`.
  - Fall back to `"ru"` when any translation key is missing.
  - Switching languages must update `<html lang>`, `<title>`, `<meta name="description">`, and keep the current scroll position.
- **Navigation (`nav.js`)**:
  - Manage the mobile hamburger toggle (`aria-expanded`, `Escape` key, outside click, resize reset) while keeping `.lang-switcher` outside the collapsible menu.
  - Keep `aria-current="location"` synchronized with the active section anchor.
- **Styles (`style.css`)**:
  - Mobile-first media queries using CSS custom properties.
  - Light theme with a single accent color (`--accent`) and WCAG AA contrast.
  - Respect `@media (prefers-reduced-motion: reduce)`.

## Checks Before Finishing Changes

1. **i18n key parity**: Verify `kk`, `ru`, and `en` in `translations.js` have identical key trees and no empty strings.
2. **HTML binding audit**: Verify every `data-i18n`, `data-i18n-aria-label`, and `data-i18n-alt` attribute in `index.html` resolves to a valid key in `translations.js`, and no hardcoded visible text exists outside `<noscript>`.
3. **Language switching**: Test `?lang=kk`, `?lang=ru`, `?lang=en`, `localStorage` persistence, and switching via `KZ | RU | EN` buttons without losing scroll position.
4. **Responsive layout**: Inspect widths from `360px` and `375px` up to `1440px` to confirm zero horizontal scrolling and proper mobile menu behavior.
5. **Accessibility**: Verify skip link, keyboard focus indicators, `aria-current="location"`, `aria-expanded`, `alt` attributes, and `prefers-reduced-motion`.
6. **Asset weight**: Confirm all files stay local and total site size remains under 2 MB.
