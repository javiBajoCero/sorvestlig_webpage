# AGENTS.md — Architecture notes for coding agents

This is a static site built with **Hugo** (theme: `hugo-theme-hello-friend-ng`, a git submodule
under `themes/`). There is no build step to run locally for content edits — Hugo reads
`content/**/*.md` files directly. CI builds and deploys via [.github/workflows/main.yml](.github/workflows/main.yml)
(GitHub Pages, triggered on push to `master`). Custom domain is set in [CNAME](CNAME).

## Trilingual content model

The site serves **three languages**: English (`en`, default), Spanish (`es`), and Norwegian
Bokmål (`no`). Languages are declared in [hugo.toml](hugo.toml) under `[languages]`, each with
its own menu entries.

Every content page normally exists as **three separate files**, one per language, using Hugo's
filename-suffix convention:

```
content/careers/some-job.md       <- English (no suffix = default language)
content/careers/some-job.es.md    <- Spanish
content/careers/some-job.no.md    <- Norwegian
```

All three files share the same `translationKey` in front matter — this is what links them
together so the language switcher (flag icons) can jump between translated versions of the
same page. Example front matter:

```yaml
---
title: "Cloud and Embedded Systems Engineer (IoT / Energy Platforms)"
date: 2026-07-31
translationKey: "career-masense-cloud-embedded-1"
---
```

**When adding or editing content, always update all three language files together** unless the
content is explicitly meant to stay untranslated (e.g. a proper product/project name). In that
case still create all three files with matching `translationKey`, just keep the untranslated
string identical across them — this preserves the language switcher and per-language URLs.

Diacritics/special characters are generally avoided in body text (plain ASCII-ish) in this repo's
existing content, even though the theme fully supports UTF-8 — follow existing style unless asked
to change it.

## Content sections

- `content/careers/` — job postings. Each posting uses `[Apply](mailto:...)` links. Closed
  postings should be greyed out and clearly marked (see `closed` front matter param below).
- `content/projects/` — portfolio/project write-ups. This is the section rendered on the homepage
  list (`mainSections = ["projects"]` in hugo.toml).
- `content/team/` — team member profiles, rendered with a custom layout
  ([layouts/team/list.html](layouts/team/list.html)) that reads params like `email`, `role`,
  `description`, `photo` from the single member page.
- Homepage content lives in `content/_index.md` / `_index.es.md` / `_index.no.md` and is rendered
  by [layouts/index.html](layouts/index.html).

## Custom front matter params in use

- `translationKey` — links translated variants of the same page (required on every page).
- `closed` (careers only, bool) — set `true` on a job posting that is no longer accepting
  applicants. The custom [layouts/careers/list.html](layouts/careers/list.html) greys it out and
  shows a "closed" badge; the posting body itself should also state it's closed instead of
  inviting applications.
- `email`, `role`, `description`, `photo` (team only) — consumed by
  [layouts/team/list.html](layouts/team/list.html).

## Layout overrides vs theme

- Never edit files under `themes/hugo-theme-hello-friend-ng/` — it's a git submodule tracking an
  upstream repo. Site-specific behavior belongs in the top-level `layouts/` and `static/`
  directories, which Hugo overlays on top of the theme.
- `layouts/index.html`, `layouts/team/list.html`, `layouts/partials/footer.html`,
  `layouts/partials/menu.html` already override theme defaults. Follow the same pattern
  (mirror the theme's path under `layouts/<section>/list.html` or `single.html`) when a section
  needs custom rendering.
- Site CSS overrides live in [static/css/extended/custom.css](static/css/extended/custom.css)
  (loaded via `params.customCSS` in hugo.toml) — do not touch the theme's SCSS under
  `themes/.../assets/scss/`.
- Translation strings (UI chrome, not content) live in `i18n/*.toml` at the repo root and are
  merged over the theme's own `themes/.../i18n/*.toml` by language code. Only `i18n/no.toml`
  exists at the root today; `en`/`es` UI strings currently fall back entirely to the theme's
  built-in translations unless a root `i18n/en.toml` / `i18n/es.toml` is added for a specific key.

## Quick checklist for future edits

1. Identify if the change is content (goes in `content/`) or presentation (goes in `layouts/` /
   `static/`).
2. For content changes, touch all three language files (`.md`, `.es.md`, `.no.md`) with matching
   `translationKey`.
3. For new site-wide UI strings, add the key to `i18n/en.toml`, `i18n/es.toml`, and `i18n/no.toml`
   at the repo root (create the `en`/`es` files if they don't exist yet).
4. Never modify anything inside `themes/hugo-theme-hello-friend-ng/` directly.
