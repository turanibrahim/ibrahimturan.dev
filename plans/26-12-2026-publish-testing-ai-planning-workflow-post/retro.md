# Retro: Publish "Testing My AI Planning Workflow on a Real App"

## Result

Published the English post at `/blog/testing-my-ai-planning-workflow-on-a-real-app/` as the new featured post (order 1). Added a Turkish draft from `cms/content/tr/posts/testing-my-ai-planning-workflow-on-a-real-app.md`; it stays a draft, so `/tr/blog` is still empty.

- Exported snapshot: 9 English posts, 0 Turkish posts.
- Previous English posts moved from orders 1–8 to 2–9; Turkish drafts inherited the new orders from their canonical entries.
- New cover: `public/cms/testing-my-ai-planning-workflow-on-a-real-app-cover.webp`, 1200×630, 54.3 KB, `image/webp`, alt text describes the notebook, sticky notes, laptop, and phone.
- `npm run build` passed: content validation, `astro check`, and static build all succeeded. The new route, cover, title, excerpt, eight `h2` sections, lists, inline code, and all links were found in `dist/blog/testing-my-ai-planning-workflow-on-a-real-app/index.html`.
- `public/cms/` had no deleted media; `cms/seed/seed.json` changed only in `content.posts` (orders plus the new English entry and regenerated Turkish draft). Profile, experiences, projects, technologies, settings, schema, and taxonomies were unchanged.

## What Happened

1. Generated a 1200×630 cover into `public/cms/`, resized the generated 2832×1488 image with `cwebp` because `sips` cannot write WebP.
2. Cleaned the English Markdown: removed the title, subtitle, and trailing editorial note; changed `###` section headings to `##` to match the blog's top-level `h2` style; replaced `**[Dumper](https://dumperapp.com)**` with a plain link so the converter could emit a proper link mark.
3. Backed up `cms/seed/seed.json`, `cms/data.db`, and `cms/content/tr/posts.json` to the temp directory before editing.
4. Updated `cms/seed/seed.json`: incremented the eight canonical English orders, appended the new published English entry with order 1, reading time 7, tags `ai`, `planning`, `productivity`, `mobile`, and the cover `$media` reference.
5. Added the Turkish translation source and `posts.json` title/excerpt.
6. Ran `npm run cms:translations`, `npm run cms:refresh-seed`, `npm run cms:export`, and `npm run build`.
7. Verified the snapshot, seed, git diff, and built HTML.

## What Went Wrong

- **The cover generator produced `.webp` at 2832×1488.** `sips` could resize it but could not write WebP. `cwebp -resize 1200 630 -q 82` solved it.
- **`markdownToPortableText` does not parse a link nested inside bold.** `**[Dumper](https://dumperapp.com)**` became a single plain span with raw Markdown syntax, which `scripts/validate-content.mjs` rejects. `[**Dumper**](...)` still produced raw `**` text. Using a plain `[Dumper](...)` link was the clean fix; the name is no longer bold, which is acceptable since the link styling distinguishes it.
- **Planning count was off by one.** The repo had 15 post entries in `cms/seed/seed.json` (8 published `en` entries including the legacy Turkish-language `vite-...` post, plus 7 Turkish drafts), not 16. After this change it has 17 (9 published `en`, 8 Turkish drafts). The "16" was a counting mistake in `investigation.md`, not a lost entry; the backup was not needed.
- **`astro check` re-added a generated line to `.astro/types.d.ts`.** That file is unrelated to the post, so it was reverted before committing to keep the diff scoped.
- **Turkish text needs a `siz` voice.** The existing Turkish posts use the formal second person; the translation was aligned to that instead of mixing `sen`/`siz`.
- **Raw HTML-entity check.** `Dumper: Habits & Journal` renders as `Dumper: Habits &amp; Journal` in the built HTML, which is expected escaping, not a content problem.

## Verification

- `src/data/cms-content.json`: new post is `en` index 0 with order 1, title, excerpt, reading time 7, tags, `/cms/testing-my-ai-planning-workflow-on-a-real-app-cover.webp` (1200×630), 40 Portable Text blocks, 8 `h2` headings, and 4 link marks.
- `cms/seed/seed.json`: new canonical entry plus paired Turkish draft; all Turkish drafts remain `status: "draft"`; only `content.posts` changed.
- `dist/blog/index.html` lists the new post; `/blog/testing-my-ai-planning-workflow-on-a-real-app/` exists; `/tr/blog` still has no posts and no new Turkish route.
- Built page contains the title, excerpt, all section headings (including `Skills Instead of AGENTS.md` where `AGENTS.md` is inline code), the Fatih Arslan link, the documentation-first link, both Dumper links, the bullet lists, and the cover image. No raw `](...)`, `**`, or `###` remain.
- No commit included `cms/data.db`, `cms/uploads/`, temp files, or the backup.

## Follow-ups

- Review and publish the Turkish draft from the EmDash admin when ready. It is intentionally excluded from the export until then.
- After pushing `master`, confirm Cloudflare Pages picks up the commit and the live URL renders the new post and cover.
- The cover is WebP; all other covers are JPG/PNG. It is supported by the existing image pipeline and browsers, so no conversion is needed unless a uniform format is preferred later.
