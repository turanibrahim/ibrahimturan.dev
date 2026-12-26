# Investigation

## Repo state

- Repo: `/Users/ibrahimturan/Documents/code/personal/ibrahimturan.dev`, branch `master`, clean working tree, remote `origin` = GitHub `turanibrahim/ibrahimturan.dev`.
- Site: static Astro build (`npm run build` → `dist/`), hosted on Cloudflare Pages, deployed from `master` (`README.md:79-95`).
- Authoring: local EmDash CMS in `cms/` (`cms/astro.config.mjs`, SQLite `cms/data.db`). `cms/data.db`, `cms/uploads/` are gitignored; the committed sources of truth are `cms/seed/seed.json` + `cms/content/tr/` + exported `src/data/cms-content.json` + `public/cms/`.

## Current content state

- `cms/data.db` and `cms/seed/seed.json` are in sync: 16 posts entries = 8 canonical English (published, orders 1–8) + 8 drafts (7 Turkish drafts + 1 legacy English-locale Turkish-content post, `vite-uygulamasina-pwa-ozelligi-nasil-eklenir`). No post yet for the new article.
- Newest published post is `documentation-first-ai-development` (order 1, published 2026-09-20), with matching Turkish draft. All 7 Turkish article drafts remain unpublished, so `/tr/blog` is empty (`README.md:62-77`).
- No CMS dev server is running; CLI `emdash content` commands need an HTTP instance + auth, so they are not usable offline.

## Content model for posts

`cms/scripts/content-model.mjs:203-249` — collection `posts`, routable `/blog/{slug}`, fields:

- `title` (required string), `excerpt` (required text), `language` (`en` | `tr`, required)
- `body` (portableText, required), `published_on` (datetime, required, non-translatable)
- `reading_time` (integer minutes, required), `tags` (repeater `{ name }`, required)
- `cover` (image, required), `source_url` (optional url), `order` (number, required)

No schema change needed.

## Pipeline and constraints

- **Seed/import** — `cms/scripts/seed.mjs:97-171` (`ensureMediaRows`): reads every `$media.filename` from `public/cms/<filename>`, inserts a `media` row (idempotent by filename + sha1) and copies the file to `cms/uploads/<storageKey>`; `:173-198` swaps `$media` refs for EmDash media values; `:206-224` runs schema seed with `--on-conflict skip`, then content seed with caller args.
- **Translations** — `cms/scripts/apply-translations.mjs:136-158`: loops every canonical post that has an entry in `cms/content/tr/posts.json`, reads `cms/content/tr/posts/<slug>.md`, converts Markdown with `markdownToPortableText` from `emdash/client` (`:9`, `:27-39`), and builds a draft entry spreading the canonical post's data (so `order`, `cover`, `published_on`, `tags`, `reading_time` come from English) with `language: 'tr'`, translated title/excerpt/body (`:41-48`). `:160-186` merges translations over the base `cms/seed/seed.json`; `:191-200` spawns `seed.mjs --on-conflict update`. The language check is not enforced by validation, but we need the drafts to be proper `tr` locale entries.
- **Refresh seed** — `cms/scripts/refresh-seed.mjs` exports DB → `cms/seed/seed.json`, rewriting media back to `$media` refs and normalizing `translationOf` (`cms/scripts/translations.mjs:40-64`, sorts translation groups by `data.order`).
- **Export** — `cms/scripts/export.mjs:119-120` sorts entries by `data.order` ascending; `toPost` (`:311-328`) emits `title, slug, excerpt, bodyPortableText, tags[] (strings), publishedAt, readingTimeMinutes, language, image, sourceUrl?, order`; `:330-341` builds locale content; export copies only referenced media to `public/cms/` and writes `src/data/cms-content.json`. Only published entries per locale are exported (`groupTranslations` at `:68-84`), so Turkish drafts stay out of the snapshot.
- **Validation** — `scripts/validate-content.mjs:142-169` requires non-empty title/excerpt, Portable Text body (`:69-140`: only `block`, `code`, `image`; spans may only use `strong`, `em`, `code`, `underline`, `strike-through` or defined markDefs such as `link`; raw Markdown links in span text fail), cover with URL `/cms/...`, alt, mimeType, width/height, valid publishedAt, positive reading time, valid language, and at least one tag. `:222-260` also verifies every referenced media file exists in `public/cms`.

## Post content details

- Title: `Testing My AI Planning Workflow on a Real App`; slug: `testing-my-ai-planning-workflow-on-a-real-app`; language `en`.
- Excerpt: `Five and a half months of building Dumper across desktop, Android, and iOS with AI agents, 976 plan documents, and a lot of deleted features.`
- Remove the `_..._` subtitle line and the trailing `* * * Before publishing...` note. Keep all other content verbatim.
- Inline links in body point to `https://ibrahimturan.com/blog/documentation-first-ai-development/` (HTTP 200), `https://dumperapp.com`, `https://arslan.io/2026/09/11/how-i-manage-my-agents/` (HTTP 200). Inline code spans use backticks (`dumperapp.com`, `shadcn/ui`, `tinyjs`, `AGENTS.md`, `@create-task`, `@task`, `impeccable`).
- Headings are `###` in source; `markdownToPortableText` maps them to `h3` blocks (renderer maps h3 → `<h3>`; `src/utils/portable-text.ts`).
- Reading time: existing data ranges ~165–275 wpm; compute from body word count (~200 wpm) and keep positive integer.
- Ordering: new post must be first. Existing canonical orders 1–8 get +1; new post gets order 1. Because translations spread canonical data, Turkish drafts pick up the updated order automatically during `cms:translations`.
- Cover: required; generate 1200×630 image in the style of `public/cms/documentation-first-ai-development-cover.jpg` (top-down desk, open notebook, laptop edge, sticky notes). Save under `public/cms/testing-my-ai-planning-workflow-on-a-real-app-cover.<ext>` (filename must be unique in `public/cms`).

## Choices considered

1. **EmDash admin/UI via dev server + HTTP API** — closer to manual authoring, but needs a running Astro server, auth token/cookie plumbing, and still leaves DB/seed/export steps. More moving parts for an offline, one-off publish.
2. **Direct SQLite writes** — bypasses revisions, media rows, translation links, and search/usage index maintenance. Rejected.
3. **Seed file + existing scripts (`cms:translations` → `cms:refresh-seed` → `cms:export` → `build`)** — uses the repo's committed authoring pipeline; handles media insertion, canonical publish, Turkish draft generation, normalization, export and validation. Chosen.
