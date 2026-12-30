# UPSUBS editorial design system

The site is a personal technology journal, not a generic landing page. Its main jobs are discovery, thoughtful reading, and easy return visits. The visual system takes cues from the restraint and hierarchy of Apple's Human Interface Guidelines, modern web typography in Vercel Geist, and structured data display in IBM Carbon. This is our own brand and not a recreation of any of those products.

## Foundations

- Brand: 优阅 / UPSUBS. Keep the name in the header and footer.
- Surfaces: neutral light/dark surfaces, one user-adjustable accent, thin separators. Do not add decorative gradients, oversized shadows, or extra glass panels without a content reason.
- Typography: system fonts with CJK fallbacks; monospace only for small edition markers and numeric signals. Real titles are specific, not decorative filler.
- Spacing: a consistent 4 / 8 / 12 / 16 / 24 / 32 / 48 px rhythm with enough room between related controls.
- Interaction: 44 px primary touch targets, visible keyboard focus, reduced-motion support, and high-contrast light/dark variants. Use native anchor/button semantics.
- The responsive system is built in `src/styles/editorial.css`; reuse its semantic tokens before inventing a new component color. Layout is in `src/layouts/MainGridLayout.astro`.

## Editorial structure

- Home: stable reading-oriented introduction, one recent non-brief feature, topic shortcuts, chronological recent posts, and pagination. The feature remains long-form when daily briefs arrive.
- Existing categories/URLs remain valid. New categories: **设计与开发**, **科技简报**, **加密观察**. Topic cards show real publication counts and honest empty states. Never rename a published slug without an explicit redirect.
- Long-form article pages show a clear H1, description, date/category/tags, reading time, optional cover, reading column, and TOC on wide screens (expandable contents on narrow screens).
- Briefs need no fabricated cover; a typographic category/date fallback is available. An empty `image` is acceptable.
- Use concise titles and summaries without clickbait. Keep public sources attributable, date market reports precisely, distinguish observations from estimates, and do not include personal account data or private conversation details.
- Site identity, analytics configuration, content schema, RSS and sitemap endpoints are independent of the presentation. Preserve existing configuration and publication history.

## Regression checklist

1. `pnpm check` and `pnpm build` pass with the locked dependencies.
2. On the built site, compare article URL inventory and draft status against the repository; verify RSS/sitemap still work.
3. Visually check 1440 px desktop, 390 px mobile, and narrow 320 px in light/dark themes. Confirm no horizontal overflow and that body text is comfortably readable.
4. Open a post from the home grid, use TOC and archive filters, exercise both desktop and mobile Pagefind search, and toggle/persist the system appearance. Verify About and Privacy remain reachable.
5. Keep layout/code changes separate from content publication; verify a preview before switching a public production release.
