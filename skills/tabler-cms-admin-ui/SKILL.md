---
name: tabler-cms-admin-ui
description: >-
  Use this skill when building or fixing Laravel CMS admin panels built with
  Tabler, Bootstrap 5, Cropper.js, and CKEditor 5—including sidebar navigation,
  CRUD layouts, drag-and-drop image cropping, and modal contrast fixes.
---

# Tabler CMS Admin UI Patterns

Use these conventions when building or refining Tabler-based Laravel admin panels.

## 1. Layout, Sidebar & Theme
- Align the desktop sidebar brand header height (`3.75rem`) with the top utility navbar (`3.75rem`).
- Group sidebar items into logical collapsible sections using Bootstrap `collapse`, expanding a section **only when one of its routes is active**.
- Suppress duplicate active indicator bars if Tabler draws both `::before` and `::after` on vertical nav items.
- Apply brand accent colors cleanly via `:root` CSS custom properties (`--tblr-primary`, `--tblr-link-color`, etc.).

## 2. CRUD & Table Consistency
- **Full Edit Parity:** Every CRUD module (categories, tags, menus, pages, ads, events, users) should include a working Edit flow alongside Create and Delete.
- **Stacked Create + List Layout:** For medium-complexity resources (ads, events, users), use a full-width Create card above a full-width paginated List card, with a dedicated Edit page.
- **Tables & Pagination:** Use `.table.card-table.table-vcenter`, `.btn-list.flex-nowrap.justify-content-end.align-items-center` for row actions, `.btn-sm` (`min-height: 36px`) / `.btn-sm.btn-icon` (`36×36px`), and a consistent `pagination::tabler` partial in `.card-footer` with search and entry count summaries.
- **Badge & Select Sizing:** Use `bg-green-lt` / `bg-secondary-lt` instead of bare `bg-success` / `bg-secondary` so text stays readable, and give status `<select>` fields at least `col-md-2`.

## 3. Universal Drag-and-Drop + Cropper.js Modal
When globally enhancing `input[type="file"][accept*="image"]` with a `.cms-dropzone` and a Cropper.js modal:
1. **Exclude rich-text editors:** Always skip inputs inside `.ck, .ck-editor, .ck-toolbar, .ck-balloon-panel` or with `.ck-hidden` so CKEditor 5 toolbars are never broken.
2. **Size the crop modal properly:** Use `modal-xl` and a block container (`.cms-crop-stage { height: 64vh; min-height: 420px; }`, never `display: flex`) and initialize `new Cropper(...)` inside Bootstrap's `shown.bs.modal` event so the canvas never measures `0px`.
3. Provide aspect-ratio presets (Recommended, `16:9`, `4:3`, `1:1`, `Free`) plus `Use Original` and `Crop & Use Image`.

## 4. Modal `<pre>` Contrast
Tabler's `bg-light` inside modals can produce low-contrast text. Always style code/SQL `<pre>` blocks in modals with explicit colors (e.g. `background:#f8fafc; color:#1e293b;`).
