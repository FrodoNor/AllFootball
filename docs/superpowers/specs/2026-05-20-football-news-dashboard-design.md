# Football News Dashboard Design

Date: 2026-05-20

## Goal

Build an MVP football news dashboard with a React + Vite client hosted on Vercel and a Supabase backend for database, ingestion functions, and scheduled source processing.

The first version focuses on reading normalized football news from configurable sources. Sources may be RSS feeds, JSON/API endpoints, or future per-site scrapers. The browser client must not scrape or call arbitrary news sites directly.

## Product Scope

The dashboard shows:

- Latest football articles.
- Top or featured articles based on recency and source metadata.
- Source filtering.
- Team or league tags when available.
- Search over article title and summary.
- Article detail/open-source links.
- Loading, empty, and error states.

Out of scope for the MVP:

- User accounts.
- Personalized feeds.
- Comments, likes, or social features.
- Fully implemented scraper adapters before target sites are selected.
- A separate backend service outside Supabase.

## Architecture

Use Approach B: a Supabase-backed ingestion pipeline.

The system has three main parts:

- React + Vite client deployed to Vercel.
- Supabase Postgres database with read policies for public dashboard data.
- Supabase Edge Function named `ingest-news` that imports configured sources and writes normalized articles.

The client reads from Supabase through the Supabase JavaScript client using:

- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`

The Edge Function uses server-side Supabase credentials and any ingestion secrets. These must not be exposed to the Vercel client.

## Database Design

### `sources`

Stores configurable feed definitions.

Fields:

- `id`
- `name`
- `type`: `rss`, `json_api`, or future `scraper`
- `url`
- `config`: JSONB adapter-specific options
- `enabled`
- `created_at`
- `updated_at`

### `articles`

Stores normalized news articles.

Fields:

- `id`
- `source_id`
- `title`
- `summary`
- `canonical_url`
- `image_url`
- `published_at`
- `dedupe_hash`
- `raw`: JSONB source payload
- `created_at`
- `updated_at`

Constraints and indexes:

- Unique `dedupe_hash`.
- Index `published_at DESC`.
- Index `source_id`.
- Full-text/search support for title and summary if needed by the implemented UI.

### `teams`

Stores teams or leagues used for tagging/filtering.

Fields:

- `id`
- `name`
- `slug`
- `type`: `team` or `league`
- `created_at`

### `article_teams`

Joins articles to teams or leagues.

Fields:

- `article_id`
- `team_id`

Constraints and indexes:

- Composite primary key on `article_id`, `team_id`.
- Index `team_id`.

### `ingestion_runs`

Records ingestion attempts.

Fields:

- `id`
- `started_at`
- `finished_at`
- `status`: `running`, `success`, or `failed`
- `source_count`
- `articles_seen`
- `articles_inserted`
- `articles_updated`
- `error`
- `metadata`: JSONB

## Ingestion Design

`ingest-news` loads enabled sources and dispatches each source to an adapter based on `sources.type`.

Initial adapters:

- `rss`: parse RSS/Atom-like feeds.
- `json_api`: fetch a configured JSON endpoint and map fields through `sources.config`.

Planned adapter:

- `scraper`: per-site adapter added only after choosing target sites and reviewing robots, terms, rate limits, and markup stability.

Each adapter returns normalized article candidates:

- `title`
- `summary`
- `canonical_url`
- `image_url`
- `published_at`
- `raw`

The ingestion pipeline:

1. Creates an `ingestion_runs` row.
2. Reads enabled sources.
3. Fetches each source independently.
4. Normalizes article candidates.
5. Generates a dedupe hash from canonical URL and source identity.
6. Upserts articles.
7. Logs source failures while continuing other sources.
8. Marks the run as `success` or `failed` with counts and error metadata.

Scheduled ingestion can be triggered by Supabase cron or an external scheduler that calls the Edge Function with a shared secret.

## Security And RLS

Public users can read published dashboard data:

- `articles`
- enabled `sources` metadata needed for filtering
- `teams`
- `article_teams`

Public users cannot write article, source, tag, or ingestion data.

Writes are restricted to server-side Supabase service-role usage from Edge Functions or trusted admin paths. The client only receives anon-key permissions.

## Frontend Design

The first screen is the usable dashboard, not a marketing landing page.

Main layout:

- Header with product name and search.
- Filter rail or compact filter bar for sources and teams/leagues.
- Featured/latest article region.
- Article list with title, source, summary, published time, image when available, and tags.
- Empty state when no articles match filters.
- Error state when Supabase reads fail.

Core interactions:

- Search filters article list locally or through a Supabase query wrapper.
- Source filter updates article list.
- Team/league tag filter updates article list.
- Article cards open the canonical source URL in a new tab.

The UI should be dense enough for repeated scanning, with restrained styling suitable for a football news dashboard.

## Testing And Verification

Automated tests should cover:

- Article normalization.
- Dedupe hash generation.
- Source adapter dispatch.
- Supabase query helper behavior with mocked clients.
- UI filter/search state helpers.

Verification should include:

- Vite build.
- Unit test run.
- Local browser check of dashboard loading, filtering, search, empty state, and article link behavior.
- Supabase migration syntax review.

## Deployment

Vercel hosts the client.

Required Vercel environment variables:

- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`

Supabase hosts:

- Postgres database.
- Edge Function `ingest-news`.
- Server-side secrets for ingestion.
- Optional scheduled trigger for ingestion.

## Implementation Defaults

- The first implementation should include seeded example source rows so the ingestion path can be exercised immediately.
- Search starts as client-side filtering over the fetched MVP article set. Postgres full-text search can be added when article volume requires it.
- The dashboard visual direction should be designed during frontend concepting before React implementation, using a restrained, scan-friendly football news style.
