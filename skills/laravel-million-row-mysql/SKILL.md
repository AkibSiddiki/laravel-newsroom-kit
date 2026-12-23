---
name: laravel-million-row-mysql
description: >-
  Use this skill when designing, optimizing, or migrating high-volume (1M+ row)
  Laravel and MySQL tables, writing partition-safe migrations, fixing slow feeds
  or search queries, or converting PHP-side report loops into SQL aggregates.
---

# Laravel Million-Row & Partition-Safe MySQL

Follow these patterns when working with large content tables (e.g. 500k–1M+ rows) in Laravel + MySQL.

## 1. Partition-Safe Migrations
Laravel should never create or alter MySQL partitions directly, because partitioning is an operational DBA decision (e.g. `RANGE` partitioning by primary key).

When adding foreign keys or `FULLTEXT` indexes to a table that *might* be partitioned in production:
1. Check `information_schema.PARTITIONS` for `PARTITION_NAME IS NOT NULL`.
2. Skip the foreign key or `FULLTEXT` index when partitioned (MySQL forbids FKs and `FULLTEXT` on partitioned tables).
3. Wrap index creation in idempotent `SHOW INDEX FROM <table> WHERE Key_name = ?` checks.
4. For backfills, never load the table with `->get()`. Use `DB::table(...)->chunkById(1000, ...)` with an in-memory lookup map and `insertOrIgnore()`.

## 2. Sargable Queries & Column Projection
- **Omit `longText` body columns** on feeds, lists, sitemaps, and admin tables by defining a `scopeSelectList()` on the model.
- **Avoid `OR col IS NULL` in `scopePublished()`:** Backfill `NULL` publish timestamps in a chunked migration and query `published_at <= now()` with a composite index `(status, deleted_flag, published_at)`.
- **Avoid `FIND_IN_SET()`:** Use a normalized primary foreign key (`category_id = ?`) or a bridge table (`content_tag`) instead of comma-separated IDs.
- **Avoid `whereDate()`:** Use sargable bounds (`whereBetween('published_at', [$start->startOfDay(), $end->endOfDay()])`) so MySQL can use B-Tree indexes and partition pruning.

## 3. Search & Popular Content Windows
- **Search:** Probe `SHOW INDEX` (cached) to check whether a `FULLTEXT` index exists. Use `MATCH(title, brief) AGAINST(? IN NATURAL LANGUAGE MODE)` when available, and fall back to `title LIKE ?` when partitioned (never `LIKE` scan `longText` body columns).
- **Popular/Trending:** Bound popular queries to a configurable rolling window (e.g. `POPULAR_NEWS_DAYS=7` in `.env`, `0` = all-time) with a composite index on `(status, published_at)` and hit-count joins.

## 4. SQL-Aggregated Reports & Targeted Cache/JSON Invalidation
- Replace PHP collection grouping over thousands of rows with SQL `GROUP BY` + `SUM(CASE WHEN ... THEN 1 ELSE 0 END)`.
- Cache expensive dashboard/sitemap counts for 5–10 minutes.
- On single-article create/update/publish/delete, regenerate only the affected home/category/special feeds rather than running `generateAll()`.

## 5. Verification
1. Run `EXPLAIN` on updated feed, search, and report queries to confirm index usage (`type: ref`/`range`, no `Using filesort` on 1M-row scans where avoidable).
2. Run the project's test suite (`php artisan test`) after clearing config cache (`php artisan optimize:clear`).
