# Laravel Newsroom & CMS Kit — Always-On Rules

## 1. 1M-Row & Partition-Safe Laravel / MySQL
- **Never create or alter MySQL partitions in Laravel migrations.** If production tables are partitioned manually, check `information_schema.PARTITIONS` before adding foreign keys or `FULLTEXT` indexes and skip them gracefully when partitioned.
- **Chunked migrations only:** Never call `->get()` on large content tables inside migrations or seeders; use `chunkById(1000, ...)` with cached lookup maps and bulk `insertOrIgnore()`.
- **Sargable queries & column projection:** Avoid `FIND_IN_SET()`, `whereDate()`, and `OR timestamp_col IS NULL` on high-volume tables. Use explicit `select([...])` / `selectList()` scopes to omit `longText` body columns from feeds, lists, and JSON exports.
- **Targeted invalidation:** Regenerate only the affected category/special/home caches or JSON feeds on single-record save/publish/delete instead of rebuilding all feeds globally.

## 2. Tabler Admin UI Guardrails
- Use `bg-*-lt` (soft-tinted) classes for Tabler status badges rather than bare `bg-success` / `bg-secondary`.
- Give `Status` `<select>` inputs at least `col-md-2` width so `"Active"` / `"Inactive"` labels never clip.
- Keep `.btn-sm` at `min-height: 36px` (`36×36px` for `.btn-sm.btn-icon`) and wrap row actions in `.btn-list.flex-nowrap.justify-content-end.align-items-center`.
- Set explicit high-contrast styles (e.g. `background:#f8fafc; color:#1e293b;`) on `<pre>` blocks inside Tabler modals instead of relying on `bg-light`.
- When enhancing `input[type="file"]` globally with drag-and-drop or Cropper.js, always exclude rich-text editor internal inputs (e.g. `.ck, .ck-editor, .ck-toolbar, .ck-balloon-panel, .ck-hidden`).

## 3. Public Frontend Blade, Ads & Accessibility
- Append `?v={{ filemtime(public_path(...)) }}` to custom CSS/JS assets to prevent stale browser caches.
- Keep `loading="lazy"` on non-LCP images (cards, thumbnails, footers, modals) and keep above-the-fold LCP hero images eager.
- Render ad slot images at their natural dimensions centered with `img-fluid` (never force `w-100` or fixed slot `max-height`).
- Add `role="presentation"` to `<li class="nav-item">` inside `ul[role="tablist"]` and `aria-label` to all icon-only buttons and links.
