# AGENTS.md

Instructions for coding agents working on the **FONS Slovensko** website (`https://fons.skauting.sk`).

## Overview & Stack

- Static site built with **Jekyll 3.10** and the **Alembic** theme (`remote_theme: daviddarnes/alembic@main` in `_config.yml`, gem metadata in `Gemfile` and `alembic-jekyll-theme.gemspec`), hosted on GitHub Pages via `CNAME`.
- Local overrides and custom components live in `_layouts/`, `_includes/`, `_sass/`, and `assets/`.
- Merging to `main` deploys directly to production.

## Local Development & Verification

```bash
bundle install            # first-time setup
bundle exec jekyll serve  # preview at http://localhost:4000/
bundle exec jekyll build  # verify build output in _site/
```

- `jekyll serve` auto-rebuilds on file saves **except `_config.yml`**, which requires restarting the server.
- Because `_config.yml` uses `remote_theme`, building needs network access to GitHub unless the theme is already cached.
- Never commit generated directories (`_site/`, `.sass-cache/`, `.jekyll-cache/`).

## Repository Map

- **Content pages (root `*.md`)**:
  - `index.md` (`layout: title`) — homepage: animated hero (`#typed-line1`/`#typed-line2`), current year dates/prices/registration (`inverted_section`), two 3-column feature grids (`.grid-Nx3`), quote, two-column FAQ (`qa_admonition`).
  - `tim.md` (`layout: page`) — instructor flip-cards (`.grid-Nx3` + `instructor-item.html`).
  - `jesen.md` (`layout: page`) — autumn meetup (*Jesenné stretnutie*): two-column HTML layout, Mapy.com embed, registration form, embedded Google Sheets schedule (`iframe`).
  - `historie.md` (`layout: page`) — course history (`figure.html` + `justified.html`).
  - `gdpr.md` — privacy policy (`indexing: false`, `sitemap: false`).
  - `404.md`, `offline.md` — error and offline pages (`indexing: false`, `sitemap: false`).
  - `examples.md` — showcase of supported Markdown and Liquid includes.
  - `matrix/index.html` — standalone HTML page (not Jekyll-templated).
- **Config, templates & assets**:
  - `_config.yml` — site metadata, `exclude:` list, `navigation_header`, `css_inline: true`.
  - `_layouts/` — `default.html`, `page.html`, `title.html`.
  - `_includes/` — `site-footer.html` (CZ/SK contact phones, email, social icons, partner logos), `nav-header.html`, and custom blocks (`instructor-item.html`, `qa_admonition.html`, `admonition.html`, `inverted_section.html`, `two_columns.html`, `three_columns.html`, `justified.html`, `figure.html`, `button.html`, `icon.html`, `map.html`, `video.html`).
  - `_sass/` — `_settings.scss` (colors, typography) and `_theme.scss` (layout & custom component styles).
  - `assets/` — `images/<page>/`, `logos/`, `scripts/main.js` (scroll `.top-bar`, title typing animation, `[data-qa-admonition]` accordion, `.instructor-item` click-to-flip), `styles.scss`.
  - `.github/CODEOWNERS` — ownership rules (`* @mohwald` and `/.github/ @mohwald`, with Markdown, HTML, CSS/SCSS, and image/logo assets unowned).

## Content & Component Conventions

- **Bilingual Czech & Slovak**: Pages and instructor bios intentionally mix Czech and Slovak. Preserve each page/bio's existing language; do not normalize one into the other.
- **Instructor cards (`tim.md`)**:
  - Keep cards sorted **alphabetically by display name**.
  - Inside `description="..."`, separate the bio text from `#hashtags` with a `====` line — `_includes/instructor-item.html` splits bio and tags on `====`.
  - Store team photos at `assets/images/tim/<slug>.jpg` as **`160x160` JPEG** (`assets/images/tim/cover.jpg` is the page banner).
  - When removing an instructor or retiring a temporary event page, remove orphaned images under `assets/images/` and any stale entry in `_config.yml` `navigation_header` (unless asked to keep them).
- **Navigation (`_config.yml` `navigation_header`)**:
  - Internal links use trailing slashes (e.g., `/tim/`, `/jesen/`); external links use full `https://` URLs.
  - Icon-only social links use `title: ""` and are matched by domain in `_includes/nav-header.html`.
- **Liquid captures & columns**:
  - `two_columns.html` and `three_columns.html` pass captured content through `markdownify`; avoid 4-space indentation inside `{% capture %}` blocks (Kramdown parses it as a code block) or follow `jesen.md`'s raw HTML structure.
- **Root documentation files**:
  - Any root non-page file (e.g., `README.md`, `AGENTS.md`) **must** be listed under `exclude:` in `_config.yml`, otherwise Jekyll publishes it directly to the live site.
- **Obfuscated email**: Visible footer/nav email intentionally uses `fons{zavinac}scouting.sk`; preserve existing contact formats unless asked to change them.

## Common Maintenance Tasks

- **Annual course update**:
  1. `index.md` — summer & autumn dates, EUR/CZK prices (Junák/SLSK vs. non-scout), registration status & Google Form link, FAQ refund cutoff dates.
  2. `tim.md` & `assets/images/tim/` — add/remove instructors and `160x160` portraits.
  3. `_includes/site-footer.html` — update CZ/SK phone contacts and names (and partner logos if changed).
  4. `gdpr.md` — update `Poslední úprava` date if terms changed.
- **Autumn meetup (*Jesenné stretnutie*)**:
  - Update `jesen.md` (dates, meeting times, price, Google Form, Google Sheets harmonogram `iframe`, shared table link) and toggle `/jesen/` in `_config.yml` `navigation_header` if needed.

## Git, PR & Multi-User Workflow

- **Never commit, push, or force-push unless explicitly asked.** When helping resolve conflicts or rebase a branch, stop before committing/pushing so the user can review and push.
- **CODEOWNERS boundary**: `.github/CODEOWNERS` leaves content, templates, styles, and media (`*.md`, `*.html`, `*.css`, `*.scss`, image extensions, `/assets/images/`, `/assets/logos/`) unowned so team members can edit pages, footer contacts, styles, and photos via PR without code-owner review. Config, scripts, and repo files (`_config.yml`, `CNAME`, `Gemfile`, `*.gemspec`, `assets/scripts/`, `assets/*.json`, `/.github/`) still require `@mohwald` approval.
- **Branch & PR conventions**: Create topic branches (`feat/...`, `fix/...`), write short imperative commit messages, and merge via PR to `main`.
- **Collaborator PR branches**: Always check out a local tracking branch (`git switch <branch>`) instead of working on a detached HEAD (`git checkout origin/<branch>`). When rebasing a collaborator branch onto `main`, verify that concurrent additions on `main` (e.g., new `navigation_header` entries in `_config.yml` or recent page links) are preserved.
