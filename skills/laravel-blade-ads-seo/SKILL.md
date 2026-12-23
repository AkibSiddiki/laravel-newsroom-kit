---
name: laravel-blade-ads-seo
description: >-
  Use this skill when building or auditing Laravel Blade public portals for
  slug-based ad slots, in-article ad injection, responsive lazy-loaded images,
  agentic/ARIA accessibility, print styles, and SEO metadata.
---

# Laravel Blade Ads, Media & SEO

Follow these conventions when building or updating public-facing Laravel Blade templates.

## 1. Slug-Based Ad Components & In-Article Injection
- Render ad slots through a reusable Blade component (`<x-ad slug="<slot-slug>" />`) backed by a per-request cached lookup, hiding empty slots cleanly.
- Render ad creatives at their natural dimensions centered with `img-fluid` (never force `w-100` or fixed `max-height` that distorts banners).
- For in-article ads, use a helper that splits HTML on `</p>` and injects ad slot markup after target paragraphs (e.g. 2nd and 4th `</p>`) only when enough paragraphs exist.

## 2. Images, Lazy Loading & Asset Cache-Busting
- Version custom stylesheets/scripts with `?v={{ filemtime(public_path('assets/css/app.css')) }}`.
- Select image variants by rendered desktop width (`thumb` ≤ 200px, `sm` ≤ 400px, `bg` > 400px) with a clean placeholder fallback (`object-fit: contain` or `cover` with `object-position: center top` for portraits).
- Add `loading="lazy"` to all below-the-fold images, thumbnails, avatars, and modals; keep LCP hero images and header logos eager.

## 3. Accessibility & Agentic Browsing (Lighthouse)
- On Bootstrap tablists (`ul.nav[role="tablist"]`), put `role="presentation"` on every `<li class="nav-item">` so `role="tab"` links have valid ARIA parentage.
- Add descriptive `aria-label` attributes to all icon-only buttons and links (search triggers, social icons, mobile toggles).

## 4. Print Layout & Timezone Hygiene
- In `@media print`, hide navigation, sidebars, ads, and interactive controls; render a clean single-column article with brand logo, headline, author, publish timestamp, and body.
- Set `'timezone' => env('APP_TIMEZONE', 'Asia/Dhaka')` (or your target zone) in `config/app.php` and only display an "Updated" timestamp when `updated_at` is strictly after `published_at` at minute precision.

## 5. SEO, Sitemaps & RSS
- Include Open Graph, Twitter Card, canonical URLs, Schema.org JSON-LD (`NewsArticle` / `WebSite`), `noindex` on search/error pages, dynamic `robots.txt`, chunked XML sitemaps, and W3C RSS 2.0 feeds.
