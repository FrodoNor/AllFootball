# Football News Dashboard Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a React + Vite football news dashboard hosted on Vercel with Supabase Postgres and Edge Function ingestion for configurable news sources.

**Architecture:** The Vite client reads normalized article data from Supabase using the public anon key. Supabase stores sources, articles, tags, and ingestion run logs. A Supabase Edge Function named `ingest-news` fetches configured RSS/JSON sources, normalizes articles, deduplicates them, and writes with service-role permissions.

**Tech Stack:** React, TypeScript, Vite, Vitest, Testing Library, Supabase JS, Supabase SQL migrations, Supabase Edge Functions on Deno, Vercel static hosting.

---

## File Structure

- `package.json`: scripts and dependencies for React, Vite, tests, linting, and Supabase client.
- `vite.config.ts`: Vite and Vitest configuration.
- `index.html`: Vite HTML entry.
- `src/main.tsx`: React bootstrap.
- `src/App.tsx`: app composition and dashboard data wiring.
- `src/styles.css`: global design tokens and dashboard styling.
- `src/lib/supabase.ts`: browser Supabase client.
- `src/lib/types.ts`: shared client-side data types.
- `src/lib/articles.ts`: article filtering, sorting, and display helpers.
- `src/lib/articles.test.ts`: TDD coverage for article helpers.
- `src/data/demo.ts`: fallback demo content for local development when Supabase env vars are absent.
- `src/components/Dashboard.tsx`: primary dashboard layout.
- `src/components/ArticleCard.tsx`: article item rendering.
- `src/components/Filters.tsx`: search/source/team filters.
- `src/components/StateViews.tsx`: loading, empty, and error UI.
- `supabase/migrations/202605200001_create_news_schema.sql`: database schema, indexes, RLS, and seed sources.
- `supabase/functions/ingest-news/index.ts`: Edge Function entrypoint.
- `supabase/functions/ingest-news/normalization.ts`: normalize source payloads and compute dedupe hashes.
- `supabase/functions/ingest-news/normalization.test.ts`: Deno tests for normalization and hashing.
- `supabase/functions/ingest-news/adapters.ts`: RSS and JSON source adapters.
- `supabase/functions/ingest-news/types.ts`: Edge Function types.
- `.env.example`: required Vercel/client and Supabase local variables.
- `README.md`: local setup, Supabase setup, Vercel deployment, and ingestion trigger instructions.

---

### Task 1: Scaffold React + Vite Project

**Files:**
- Create: `package.json`
- Create: `vite.config.ts`
- Create: `tsconfig.json`
- Create: `tsconfig.node.json`
- Create: `index.html`
- Create: `src/main.tsx`
- Create: `src/App.tsx`
- Create: `src/styles.css`

- [ ] **Step 1: Create package and tooling files**

Create `package.json`:

```json
{
  "name": "allfootball",
  "private": true,
  "version": "0.1.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview",
    "test": "vitest run",
    "test:watch": "vitest",
    "lint": "eslint ."
  },
  "dependencies": {
    "@supabase/supabase-js": "^2.45.0",
    "lucide-react": "^0.468.0",
    "react": "^18.3.1",
    "react-dom": "^18.3.1"
  },
  "devDependencies": {
    "@testing-library/jest-dom": "^6.6.3",
    "@testing-library/react": "^16.1.0",
    "@testing-library/user-event": "^14.5.2",
    "@types/react": "^18.3.12",
    "@types/react-dom": "^18.3.1",
    "@vitejs/plugin-react": "^4.3.4",
    "eslint": "^9.16.0",
    "typescript": "^5.6.3",
    "vite": "^6.0.1",
    "vitest": "^2.1.6"
  }
}
```

Create `vite.config.ts`:

```ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    globals: true,
    setupFiles: './src/test/setup.ts',
  },
});
```

Create `tsconfig.json`:

```json
{
  "files": [],
  "references": [
    { "path": "./tsconfig.node.json" }
  ],
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "lib": ["DOM", "DOM.Iterable", "ES2020"],
    "allowJs": false,
    "skipLibCheck": true,
    "esModuleInterop": true,
    "allowSyntheticDefaultImports": true,
    "strict": true,
    "forceConsistentCasingInFileNames": true,
    "module": "ESNext",
    "moduleResolution": "Node",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx"
  },
  "include": ["src"]
}
```

Create `tsconfig.node.json`:

```json
{
  "compilerOptions": {
    "composite": true,
    "skipLibCheck": true,
    "module": "ESNext",
    "moduleResolution": "Node",
    "allowSyntheticDefaultImports": true,
    "strict": true
  },
  "include": ["vite.config.ts"]
}
```

- [ ] **Step 2: Create the HTML and React bootstrap**

Create `index.html`:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>AllFootball</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

Create `src/main.tsx`:

```tsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';
import './styles.css';

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>,
);
```

Create a temporary `src/App.tsx`:

```tsx
export default function App() {
  return (
    <main className="app-shell">
      <h1>AllFootball</h1>
      <p>Football news dashboard loading.</p>
    </main>
  );
}
```

Create initial `src/styles.css`:

```css
:root {
  color: #172019;
  background: #f7f8f4;
  font-family:
    Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI",
    sans-serif;
  font-synthesis: none;
  text-rendering: optimizeLegibility;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-width: 320px;
  min-height: 100vh;
  background: #f7f8f4;
}

.app-shell {
  min-height: 100vh;
  padding: 32px;
}
```

- [ ] **Step 3: Install dependencies**

Run: `npm install`

Expected: dependencies installed and `package-lock.json` created.

- [ ] **Step 4: Build the scaffold**

Run: `npm run build`

Expected: TypeScript and Vite build complete successfully.

- [ ] **Step 5: Commit**

Run:

```bash
git add package.json package-lock.json vite.config.ts tsconfig.json tsconfig.node.json index.html src/main.tsx src/App.tsx src/styles.css
git commit -m "feat: scaffold react vite client"
```

Expected: commit succeeds if repo-local Git identity is configured. If identity is still missing, leave files staged or document the skipped commit.

---

### Task 2: Add Article Types And Test-First Helpers

**Files:**
- Create: `src/lib/types.ts`
- Create: `src/lib/articles.test.ts`
- Create: `src/lib/articles.ts`
- Create: `src/test/setup.ts`

- [ ] **Step 1: Add test setup**

Create `src/test/setup.ts`:

```ts
import '@testing-library/jest-dom/vitest';
```

- [ ] **Step 2: Write failing article helper tests**

Create `src/lib/articles.test.ts`:

```ts
import { describe, expect, it } from 'vitest';
import {
  filterArticles,
  formatPublishedTime,
  getFeaturedArticle,
  sortArticlesByPublishedDate,
} from './articles';
import type { Article } from './types';

const articles: Article[] = [
  {
    id: '1',
    title: 'Arsenal announce new midfield signing',
    summary: 'A detailed report from North London.',
    canonicalUrl: 'https://example.com/arsenal',
    imageUrl: null,
    publishedAt: '2026-05-20T08:00:00.000Z',
    sourceName: 'Example Sport',
    sourceId: 'source-1',
    teams: ['Arsenal'],
  },
  {
    id: '2',
    title: 'Champions League preview',
    summary: 'Madrid and City prepare for a tight second leg.',
    canonicalUrl: 'https://example.com/champions-league',
    imageUrl: null,
    publishedAt: '2026-05-20T12:30:00.000Z',
    sourceName: 'Global Football',
    sourceId: 'source-2',
    teams: ['Real Madrid', 'Manchester City'],
  },
];

describe('article helpers', () => {
  it('sorts articles newest first without mutating input', () => {
    const sorted = sortArticlesByPublishedDate(articles);

    expect(sorted.map((article) => article.id)).toEqual(['2', '1']);
    expect(articles.map((article) => article.id)).toEqual(['1', '2']);
  });

  it('returns the newest article as featured article', () => {
    expect(getFeaturedArticle(articles)?.id).toBe('2');
  });

  it('filters by query, source, and team', () => {
    const result = filterArticles(articles, {
      query: 'midfield',
      sourceId: 'source-1',
      team: 'Arsenal',
    });

    expect(result.map((article) => article.id)).toEqual(['1']);
  });

  it('returns all articles when no filters are active', () => {
    expect(filterArticles(articles, { query: '', sourceId: 'all', team: 'all' })).toHaveLength(2);
  });

  it('formats published timestamps consistently', () => {
    expect(formatPublishedTime('2026-05-20T12:30:00.000Z')).toMatch(/May 20, 2026/);
  });
});
```

- [ ] **Step 3: Run tests and verify failure**

Run: `npm test -- src/lib/articles.test.ts`

Expected: FAIL because `src/lib/articles.ts` and `src/lib/types.ts` do not exist.

- [ ] **Step 4: Add article types**

Create `src/lib/types.ts`:

```ts
export type Article = {
  id: string;
  title: string;
  summary: string | null;
  canonicalUrl: string;
  imageUrl: string | null;
  publishedAt: string;
  sourceId: string;
  sourceName: string;
  teams: string[];
};

export type ArticleFilters = {
  query: string;
  sourceId: string;
  team: string;
};

export type SourceFilter = {
  id: string;
  name: string;
};
```

- [ ] **Step 5: Add minimal helper implementation**

Create `src/lib/articles.ts`:

```ts
import type { Article, ArticleFilters } from './types';

export function sortArticlesByPublishedDate(articles: Article[]): Article[] {
  return [...articles].sort(
    (left, right) =>
      new Date(right.publishedAt).getTime() - new Date(left.publishedAt).getTime(),
  );
}

export function getFeaturedArticle(articles: Article[]): Article | undefined {
  return sortArticlesByPublishedDate(articles)[0];
}

export function filterArticles(articles: Article[], filters: ArticleFilters): Article[] {
  const query = filters.query.trim().toLowerCase();

  return articles.filter((article) => {
    const matchesQuery =
      query.length === 0 ||
      article.title.toLowerCase().includes(query) ||
      (article.summary ?? '').toLowerCase().includes(query);
    const matchesSource = filters.sourceId === 'all' || article.sourceId === filters.sourceId;
    const matchesTeam = filters.team === 'all' || article.teams.includes(filters.team);

    return matchesQuery && matchesSource && matchesTeam;
  });
}

export function formatPublishedTime(value: string): string {
  return new Intl.DateTimeFormat('en', {
    dateStyle: 'medium',
    timeStyle: 'short',
  }).format(new Date(value));
}
```

- [ ] **Step 6: Run tests and verify pass**

Run: `npm test -- src/lib/articles.test.ts`

Expected: PASS.

- [ ] **Step 7: Commit**

Run:

```bash
git add src/lib/types.ts src/lib/articles.ts src/lib/articles.test.ts src/test/setup.ts vite.config.ts
git commit -m "test: add article filtering helpers"
```

---

### Task 3: Add Supabase Schema And Seed Sources

**Files:**
- Create: `supabase/migrations/202605200001_create_news_schema.sql`

- [ ] **Step 1: Create migration**

Create `supabase/migrations/202605200001_create_news_schema.sql`:

```sql
create extension if not exists pgcrypto;

create table public.sources (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  type text not null check (type in ('rss', 'json_api', 'scraper')),
  url text not null,
  config jsonb not null default '{}'::jsonb,
  enabled boolean not null default true,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

create table public.articles (
  id uuid primary key default gen_random_uuid(),
  source_id uuid not null references public.sources(id) on delete cascade,
  title text not null,
  summary text,
  canonical_url text not null,
  image_url text,
  published_at timestamptz not null,
  dedupe_hash text not null unique,
  raw jsonb not null default '{}'::jsonb,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

create table public.teams (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  slug text not null unique,
  type text not null check (type in ('team', 'league')),
  created_at timestamptz not null default now()
);

create table public.article_teams (
  article_id uuid not null references public.articles(id) on delete cascade,
  team_id uuid not null references public.teams(id) on delete cascade,
  primary key (article_id, team_id)
);

create table public.ingestion_runs (
  id uuid primary key default gen_random_uuid(),
  started_at timestamptz not null default now(),
  finished_at timestamptz,
  status text not null check (status in ('running', 'success', 'failed')),
  source_count integer not null default 0,
  articles_seen integer not null default 0,
  articles_inserted integer not null default 0,
  articles_updated integer not null default 0,
  error text,
  metadata jsonb not null default '{}'::jsonb
);

create index articles_published_at_idx on public.articles (published_at desc);
create index articles_source_id_idx on public.articles (source_id);
create index article_teams_team_id_idx on public.article_teams (team_id);
create index sources_enabled_idx on public.sources (enabled) where enabled = true;

alter table public.sources enable row level security;
alter table public.articles enable row level security;
alter table public.teams enable row level security;
alter table public.article_teams enable row level security;
alter table public.ingestion_runs enable row level security;

create policy "Public can read enabled sources"
on public.sources for select
using (enabled = true);

create policy "Public can read articles"
on public.articles for select
using (true);

create policy "Public can read teams"
on public.teams for select
using (true);

create policy "Public can read article teams"
on public.article_teams for select
using (true);

insert into public.sources (name, type, url, config, enabled)
values
  ('BBC Football', 'rss', 'https://feeds.bbci.co.uk/sport/football/rss.xml', '{}'::jsonb, true),
  ('ESPN Soccer', 'rss', 'https://www.espn.com/espn/rss/soccer/news', '{}'::jsonb, true)
on conflict do nothing;

insert into public.teams (name, slug, type)
values
  ('Premier League', 'premier-league', 'league'),
  ('Champions League', 'champions-league', 'league'),
  ('Arsenal', 'arsenal', 'team'),
  ('Manchester City', 'manchester-city', 'team'),
  ('Real Madrid', 'real-madrid', 'team')
on conflict (slug) do nothing;
```

- [ ] **Step 2: Review migration syntax locally**

Run: `Get-Content supabase/migrations/202605200001_create_news_schema.sql`

Expected: file contains the schema above with no truncated content.

- [ ] **Step 3: Commit**

Run:

```bash
git add supabase/migrations/202605200001_create_news_schema.sql
git commit -m "feat: add supabase news schema"
```

---

### Task 4: Build Edge Function Normalization With Tests

**Files:**
- Create: `supabase/functions/ingest-news/types.ts`
- Create: `supabase/functions/ingest-news/normalization.test.ts`
- Create: `supabase/functions/ingest-news/normalization.ts`

- [ ] **Step 1: Add Edge Function types**

Create `supabase/functions/ingest-news/types.ts`:

```ts
export type SourceRow = {
  id: string;
  name: string;
  type: 'rss' | 'json_api' | 'scraper';
  url: string;
  config: Record<string, unknown>;
};

export type ArticleCandidate = {
  title: string;
  summary: string | null;
  canonicalUrl: string;
  imageUrl: string | null;
  publishedAt: string;
  raw: Record<string, unknown>;
};

export type ArticleUpsertRow = {
  source_id: string;
  title: string;
  summary: string | null;
  canonical_url: string;
  image_url: string | null;
  published_at: string;
  dedupe_hash: string;
  raw: Record<string, unknown>;
};
```

- [ ] **Step 2: Write failing Deno normalization tests**

Create `supabase/functions/ingest-news/normalization.test.ts`:

```ts
import { assertEquals } from 'https://deno.land/std@0.224.0/assert/mod.ts';
import { buildDedupeHash, normalizeCandidate } from './normalization.ts';

Deno.test('buildDedupeHash returns stable hashes for equivalent URLs', async () => {
  const first = await buildDedupeHash('source-1', 'https://example.com/story?utm_source=x');
  const second = await buildDedupeHash('source-1', 'https://example.com/story');

  assertEquals(first, second);
});

Deno.test('normalizeCandidate trims text and preserves raw payload', async () => {
  const normalized = await normalizeCandidate('source-1', {
    title: '  Match report  ',
    summary: '  A tight game  ',
    canonicalUrl: 'https://example.com/match',
    imageUrl: '',
    publishedAt: '2026-05-20T12:00:00.000Z',
    raw: { id: 12 },
  });

  assertEquals(normalized.title, 'Match report');
  assertEquals(normalized.summary, 'A tight game');
  assertEquals(normalized.image_url, null);
  assertEquals(normalized.raw, { id: 12 });
});
```

- [ ] **Step 3: Run tests and verify failure**

Run: `deno test supabase/functions/ingest-news/normalization.test.ts`

Expected: FAIL because `normalization.ts` does not exist.

- [ ] **Step 4: Add normalization implementation**

Create `supabase/functions/ingest-news/normalization.ts`:

```ts
import type { ArticleCandidate, ArticleUpsertRow } from './types.ts';

export async function buildDedupeHash(sourceId: string, canonicalUrl: string): Promise<string> {
  const normalizedUrl = normalizeUrl(canonicalUrl);
  const bytes = new TextEncoder().encode(`${sourceId}:${normalizedUrl}`);
  const digest = await crypto.subtle.digest('SHA-256', bytes);
  return Array.from(new Uint8Array(digest))
    .map((byte) => byte.toString(16).padStart(2, '0'))
    .join('');
}

export async function normalizeCandidate(
  sourceId: string,
  candidate: ArticleCandidate,
): Promise<ArticleUpsertRow> {
  return {
    source_id: sourceId,
    title: candidate.title.trim(),
    summary: candidate.summary?.trim() || null,
    canonical_url: normalizeUrl(candidate.canonicalUrl),
    image_url: candidate.imageUrl?.trim() || null,
    published_at: new Date(candidate.publishedAt).toISOString(),
    dedupe_hash: await buildDedupeHash(sourceId, candidate.canonicalUrl),
    raw: candidate.raw,
  };
}

function normalizeUrl(value: string): string {
  const url = new URL(value.trim());
  for (const key of [...url.searchParams.keys()]) {
    if (key.toLowerCase().startsWith('utm_')) {
      url.searchParams.delete(key);
    }
  }
  url.hash = '';
  return url.toString();
}
```

- [ ] **Step 5: Run tests and verify pass**

Run: `deno test supabase/functions/ingest-news/normalization.test.ts`

Expected: PASS.

- [ ] **Step 6: Commit**

Run:

```bash
git add supabase/functions/ingest-news/types.ts supabase/functions/ingest-news/normalization.ts supabase/functions/ingest-news/normalization.test.ts
git commit -m "test: add ingestion normalization"
```

---

### Task 5: Add Source Adapters And Edge Function

**Files:**
- Create: `supabase/functions/ingest-news/adapters.ts`
- Create: `supabase/functions/ingest-news/index.ts`

- [ ] **Step 1: Add source adapters**

Create `supabase/functions/ingest-news/adapters.ts`:

```ts
import type { ArticleCandidate, SourceRow } from './types.ts';

export async function fetchSourceArticles(source: SourceRow): Promise<ArticleCandidate[]> {
  if (source.type === 'rss') {
    return fetchRssArticles(source);
  }

  if (source.type === 'json_api') {
    return fetchJsonApiArticles(source);
  }

  throw new Error(`Scraper source "${source.name}" requires a site-specific adapter`);
}

async function fetchRssArticles(source: SourceRow): Promise<ArticleCandidate[]> {
  const response = await fetch(source.url);
  if (!response.ok) {
    throw new Error(`RSS fetch failed for ${source.name}: ${response.status}`);
  }

  const xml = await response.text();
  const itemMatches = xml.matchAll(/<item>([\s\S]*?)<\/item>/g);

  return [...itemMatches].map((match) => {
    const item = match[1];
    return {
      title: readTag(item, 'title') ?? source.name,
      summary: readTag(item, 'description'),
      canonicalUrl: readTag(item, 'link') ?? source.url,
      imageUrl: readMediaUrl(item),
      publishedAt: readTag(item, 'pubDate') ?? new Date().toISOString(),
      raw: { item },
    };
  });
}

async function fetchJsonApiArticles(source: SourceRow): Promise<ArticleCandidate[]> {
  const response = await fetch(source.url);
  if (!response.ok) {
    throw new Error(`JSON fetch failed for ${source.name}: ${response.status}`);
  }

  const json = await response.json();
  const config = source.config as {
    itemsPath?: string;
    titleField?: string;
    summaryField?: string;
    urlField?: string;
    imageField?: string;
    publishedField?: string;
  };
  const items = readPath(json, config.itemsPath ?? 'items');
  if (!Array.isArray(items)) {
    return [];
  }

  return items.map((item) => ({
    title: String(item[config.titleField ?? 'title'] ?? source.name),
    summary: nullableString(item[config.summaryField ?? 'summary']),
    canonicalUrl: String(item[config.urlField ?? 'url'] ?? source.url),
    imageUrl: nullableString(item[config.imageField ?? 'imageUrl']),
    publishedAt: String(item[config.publishedField ?? 'publishedAt'] ?? new Date().toISOString()),
    raw: item,
  }));
}

function readTag(xml: string, tag: string): string | null {
  const match = xml.match(new RegExp(`<${tag}[^>]*>([\\s\\S]*?)<\\/${tag}>`, 'i'));
  return match ? decodeXml(match[1]).trim() : null;
}

function readMediaUrl(xml: string): string | null {
  const media = xml.match(/<media:content[^>]+url="([^"]+)"/i);
  const enclosure = xml.match(/<enclosure[^>]+url="([^"]+)"/i);
  return media?.[1] ?? enclosure?.[1] ?? null;
}

function decodeXml(value: string): string {
  return value
    .replaceAll('<![CDATA[', '')
    .replaceAll(']]>', '')
    .replaceAll('&amp;', '&')
    .replaceAll('&quot;', '"')
    .replaceAll('&#39;', "'")
    .replaceAll('&lt;', '<')
    .replaceAll('&gt;', '>');
}

function readPath(value: unknown, path: string): unknown {
  return path.split('.').reduce<unknown>((current, key) => {
    if (current && typeof current === 'object' && key in current) {
      return (current as Record<string, unknown>)[key];
    }
    return undefined;
  }, value);
}

function nullableString(value: unknown): string | null {
  return typeof value === 'string' && value.trim().length > 0 ? value : null;
}
```

- [ ] **Step 2: Add Edge Function entrypoint**

Create `supabase/functions/ingest-news/index.ts`:

```ts
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2.45.0';
import { fetchSourceArticles } from './adapters.ts';
import { normalizeCandidate } from './normalization.ts';
import type { SourceRow } from './types.ts';

const supabaseUrl = Deno.env.get('SUPABASE_URL');
const serviceRoleKey = Deno.env.get('SUPABASE_SERVICE_ROLE_KEY');
const ingestSecret = Deno.env.get('INGEST_SECRET');

Deno.serve(async (request) => {
  if (!supabaseUrl || !serviceRoleKey) {
    return json({ error: 'Supabase service configuration is missing' }, 500);
  }

  if (ingestSecret && request.headers.get('x-ingest-secret') !== ingestSecret) {
    return json({ error: 'Unauthorized' }, 401);
  }

  const supabase = createClient(supabaseUrl, serviceRoleKey);
  const run = await supabase
    .from('ingestion_runs')
    .insert({ status: 'running' })
    .select('id')
    .single();

  if (run.error) {
    return json({ error: run.error.message }, 500);
  }

  let articlesSeen = 0;
  let articlesInserted = 0;
  const errors: string[] = [];

  const { data: sources, error: sourceError } = await supabase
    .from('sources')
    .select('id,name,type,url,config')
    .eq('enabled', true);

  if (sourceError) {
    await finishRun(supabase, run.data.id, 'failed', 0, 0, 0, sourceError.message, {});
    return json({ error: sourceError.message }, 500);
  }

  for (const source of sources as SourceRow[]) {
    try {
      const candidates = await fetchSourceArticles(source);
      articlesSeen += candidates.length;
      const rows = await Promise.all(
        candidates.map((candidate) => normalizeCandidate(source.id, candidate)),
      );

      if (rows.length > 0) {
        const { error } = await supabase.from('articles').upsert(rows, {
          onConflict: 'dedupe_hash',
        });

        if (error) {
          throw error;
        }
        articlesInserted += rows.length;
      }
    } catch (error) {
      errors.push(`${source.name}: ${error instanceof Error ? error.message : String(error)}`);
    }
  }

  const status = errors.length > 0 ? 'failed' : 'success';
  await finishRun(
    supabase,
    run.data.id,
    status,
    sources.length,
    articlesSeen,
    articlesInserted,
    errors.length > 0 ? errors.join('\n') : null,
    { errors },
  );

  return json({ status, sources: sources.length, articlesSeen, articlesInserted, errors });
});

async function finishRun(
  supabase: ReturnType<typeof createClient>,
  id: string,
  status: 'success' | 'failed',
  sourceCount: number,
  articlesSeen: number,
  articlesInserted: number,
  error: string | null,
  metadata: Record<string, unknown>,
) {
  await supabase
    .from('ingestion_runs')
    .update({
      status,
      source_count: sourceCount,
      articles_seen: articlesSeen,
      articles_inserted: articlesInserted,
      finished_at: new Date().toISOString(),
      error,
      metadata,
    })
    .eq('id', id);
}

function json(body: unknown, status = 200): Response {
  return new Response(JSON.stringify(body), {
    status,
    headers: { 'content-type': 'application/json' },
  });
}
```

- [ ] **Step 3: Run Edge Function tests**

Run: `deno test supabase/functions/ingest-news/normalization.test.ts`

Expected: PASS.

- [ ] **Step 4: Commit**

Run:

```bash
git add supabase/functions/ingest-news/adapters.ts supabase/functions/ingest-news/index.ts
git commit -m "feat: add news ingestion edge function"
```

---

### Task 6: Add Supabase Client And Demo Data

**Files:**
- Create: `src/lib/supabase.ts`
- Create: `src/data/demo.ts`

- [ ] **Step 1: Add Supabase client**

Create `src/lib/supabase.ts`:

```ts
import { createClient } from '@supabase/supabase-js';

const supabaseUrl = import.meta.env.VITE_SUPABASE_URL as string | undefined;
const supabaseAnonKey = import.meta.env.VITE_SUPABASE_ANON_KEY as string | undefined;

export const hasSupabaseConfig = Boolean(supabaseUrl && supabaseAnonKey);

export const supabase = hasSupabaseConfig
  ? createClient(supabaseUrl!, supabaseAnonKey!)
  : null;
```

- [ ] **Step 2: Add demo data**

Create `src/data/demo.ts`:

```ts
import type { Article } from '../lib/types';

export const demoArticles: Article[] = [
  {
    id: 'demo-1',
    title: 'Champions League contenders sharpen their midweek plans',
    summary:
      'Europe’s leading clubs are rotating squads carefully as domestic races and continental fixtures collide.',
    canonicalUrl: 'https://example.com/champions-league-contenders',
    imageUrl: null,
    publishedAt: '2026-05-20T12:30:00.000Z',
    sourceId: 'demo-source-1',
    sourceName: 'Demo Football Wire',
    teams: ['Champions League', 'Real Madrid', 'Manchester City'],
  },
  {
    id: 'demo-2',
    title: 'Premier League transfer notes: midfield market heats up',
    summary:
      'Recruitment teams are focusing on ball-winning midfielders before the summer window opens.',
    canonicalUrl: 'https://example.com/premier-league-transfer-notes',
    imageUrl: null,
    publishedAt: '2026-05-20T09:15:00.000Z',
    sourceId: 'demo-source-2',
    sourceName: 'Demo Match Desk',
    teams: ['Premier League', 'Arsenal'],
  },
  {
    id: 'demo-3',
    title: 'Young forwards push for tournament places',
    summary:
      'National team coaches are tracking final club performances before naming summer squads.',
    canonicalUrl: 'https://example.com/young-forwards-tournament-places',
    imageUrl: null,
    publishedAt: '2026-05-19T18:45:00.000Z',
    sourceId: 'demo-source-1',
    sourceName: 'Demo Football Wire',
    teams: ['Premier League'],
  },
];
```

- [ ] **Step 3: Build**

Run: `npm run build`

Expected: PASS.

- [ ] **Step 4: Commit**

Run:

```bash
git add src/lib/supabase.ts src/data/demo.ts
git commit -m "feat: add supabase client and demo data"
```

---

### Task 7: Build Dashboard UI With Testable State

**Files:**
- Modify: `src/App.tsx`
- Create: `src/components/Dashboard.tsx`
- Create: `src/components/ArticleCard.tsx`
- Create: `src/components/Filters.tsx`
- Create: `src/components/StateViews.tsx`
- Modify: `src/styles.css`

- [ ] **Step 1: Add component implementations**

Create `src/components/StateViews.tsx`:

```tsx
export function LoadingState() {
  return <div className="state-panel">Loading football news...</div>;
}

export function EmptyState() {
  return <div className="state-panel">No articles match the current filters.</div>;
}

export function ErrorState({ message }: { message: string }) {
  return <div className="state-panel state-panel-error">Could not load articles: {message}</div>;
}
```

Create `src/components/ArticleCard.tsx`:

```tsx
import { ExternalLink } from 'lucide-react';
import { formatPublishedTime } from '../lib/articles';
import type { Article } from '../lib/types';

export function ArticleCard({ article, featured = false }: { article: Article; featured?: boolean }) {
  return (
    <article className={featured ? 'article-card article-card-featured' : 'article-card'}>
      <div className="article-media" aria-hidden="true">
        {article.imageUrl ? <img src={article.imageUrl} alt="" /> : <span>{article.sourceName[0]}</span>}
      </div>
      <div className="article-content">
        <div className="article-meta">
          <span>{article.sourceName}</span>
          <span>{formatPublishedTime(article.publishedAt)}</span>
        </div>
        <h2>{article.title}</h2>
        {article.summary ? <p>{article.summary}</p> : null}
        <div className="article-footer">
          <div className="tag-list">
            {article.teams.map((team) => (
              <span key={team}>{team}</span>
            ))}
          </div>
          <a href={article.canonicalUrl} target="_blank" rel="noreferrer">
            Read <ExternalLink size={14} />
          </a>
        </div>
      </div>
    </article>
  );
}
```

Create `src/components/Filters.tsx`:

```tsx
import { Search } from 'lucide-react';
import type { ArticleFilters, SourceFilter } from '../lib/types';

export function Filters({
  filters,
  sources,
  teams,
  onChange,
}: {
  filters: ArticleFilters;
  sources: SourceFilter[];
  teams: string[];
  onChange: (filters: ArticleFilters) => void;
}) {
  return (
    <section className="filters" aria-label="Article filters">
      <label className="search-box">
        <Search size={18} />
        <input
          value={filters.query}
          onChange={(event) => onChange({ ...filters, query: event.target.value })}
          placeholder="Search football news"
        />
      </label>
      <select
        value={filters.sourceId}
        onChange={(event) => onChange({ ...filters, sourceId: event.target.value })}
        aria-label="Filter by source"
      >
        <option value="all">All sources</option>
        {sources.map((source) => (
          <option key={source.id} value={source.id}>
            {source.name}
          </option>
        ))}
      </select>
      <select
        value={filters.team}
        onChange={(event) => onChange({ ...filters, team: event.target.value })}
        aria-label="Filter by team or league"
      >
        <option value="all">All teams and leagues</option>
        {teams.map((team) => (
          <option key={team} value={team}>
            {team}
          </option>
        ))}
      </select>
    </section>
  );
}
```

Create `src/components/Dashboard.tsx`:

```tsx
import { useMemo, useState } from 'react';
import { filterArticles, getFeaturedArticle, sortArticlesByPublishedDate } from '../lib/articles';
import type { Article, ArticleFilters } from '../lib/types';
import { ArticleCard } from './ArticleCard';
import { EmptyState } from './StateViews';
import { Filters } from './Filters';

export function Dashboard({ articles }: { articles: Article[] }) {
  const [filters, setFilters] = useState<ArticleFilters>({
    query: '',
    sourceId: 'all',
    team: 'all',
  });

  const sorted = useMemo(() => sortArticlesByPublishedDate(articles), [articles]);
  const filtered = useMemo(() => filterArticles(sorted, filters), [sorted, filters]);
  const featured = getFeaturedArticle(filtered);
  const rest = featured ? filtered.filter((article) => article.id !== featured.id) : filtered;
  const sources = uniqueSources(articles);
  const teams = [...new Set(articles.flatMap((article) => article.teams))].sort();

  return (
    <main className="dashboard-shell">
      <header className="dashboard-header">
        <div>
          <p>AllFootball</p>
          <h1>Football news dashboard</h1>
        </div>
        <span>{articles.length} tracked articles</span>
      </header>

      <Filters filters={filters} sources={sources} teams={teams} onChange={setFilters} />

      {featured ? (
        <section className="dashboard-grid">
          <ArticleCard article={featured} featured />
          <div className="article-list">
            {rest.map((article) => (
              <ArticleCard key={article.id} article={article} />
            ))}
          </div>
        </section>
      ) : (
        <EmptyState />
      )}
    </main>
  );
}

function uniqueSources(articles: Article[]) {
  const sources = new Map<string, string>();
  for (const article of articles) {
    sources.set(article.sourceId, article.sourceName);
  }
  return [...sources.entries()].map(([id, name]) => ({ id, name }));
}
```

- [ ] **Step 2: Wire App to Supabase with demo fallback**

Replace `src/App.tsx` with:

```tsx
import { useEffect, useState } from 'react';
import { Dashboard } from './components/Dashboard';
import { ErrorState, LoadingState } from './components/StateViews';
import { demoArticles } from './data/demo';
import { hasSupabaseConfig, supabase } from './lib/supabase';
import type { Article } from './lib/types';

type ArticleRow = {
  id: string;
  title: string;
  summary: string | null;
  canonical_url: string;
  image_url: string | null;
  published_at: string;
  source_id: string;
  sources: { name: string } | null;
};

export default function App() {
  const [articles, setArticles] = useState<Article[]>(hasSupabaseConfig ? [] : demoArticles);
  const [loading, setLoading] = useState(hasSupabaseConfig);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    if (!supabase) {
      return;
    }

    async function loadArticles() {
      setLoading(true);
      const { data, error } = await supabase
        .from('articles')
        .select('id,title,summary,canonical_url,image_url,published_at,source_id,sources(name)')
        .order('published_at', { ascending: false })
        .limit(60);

      if (error) {
        setError(error.message);
        setLoading(false);
        return;
      }

      setArticles((data as ArticleRow[]).map(mapArticleRow));
      setLoading(false);
    }

    void loadArticles();
  }, []);

  if (loading) {
    return <LoadingState />;
  }

  if (error) {
    return <ErrorState message={error} />;
  }

  return <Dashboard articles={articles} />;
}

function mapArticleRow(row: ArticleRow): Article {
  return {
    id: row.id,
    title: row.title,
    summary: row.summary,
    canonicalUrl: row.canonical_url,
    imageUrl: row.image_url,
    publishedAt: row.published_at,
    sourceId: row.source_id,
    sourceName: row.sources?.name ?? 'Unknown source',
    teams: [],
  };
}
```

- [ ] **Step 3: Replace stylesheet with dashboard design**

Replace `src/styles.css` with:

```css
:root {
  color: #18221b;
  background: #f4f6ef;
  font-family:
    Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI",
    sans-serif;
  font-synthesis: none;
  text-rendering: optimizeLegibility;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-width: 320px;
  min-height: 100vh;
  background:
    radial-gradient(circle at top left, rgba(50, 111, 61, 0.12), transparent 34rem),
    #f4f6ef;
}

button,
input,
select {
  font: inherit;
}

.dashboard-shell {
  width: min(1180px, calc(100% - 32px));
  margin: 0 auto;
  padding: 32px 0 48px;
}

.dashboard-header {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 24px;
  padding: 28px 0;
}

.dashboard-header p {
  margin: 0 0 6px;
  color: #3d6f43;
  font-size: 0.86rem;
  font-weight: 800;
  text-transform: uppercase;
}

.dashboard-header h1 {
  margin: 0;
  max-width: 720px;
  font-size: clamp(2rem, 4vw, 4.2rem);
  line-height: 0.96;
  letter-spacing: 0;
}

.dashboard-header span {
  color: #536252;
  font-size: 0.95rem;
  white-space: nowrap;
}

.filters {
  display: grid;
  grid-template-columns: minmax(240px, 1fr) 220px 240px;
  gap: 12px;
  padding: 14px;
  margin-bottom: 20px;
  border: 1px solid #d7dece;
  border-radius: 8px;
  background: rgba(255, 255, 255, 0.72);
}

.search-box {
  display: flex;
  align-items: center;
  gap: 10px;
  min-width: 0;
  padding: 0 14px;
  border: 1px solid #d7dece;
  border-radius: 6px;
  background: #ffffff;
  color: #64725f;
}

.search-box input,
.filters select {
  width: 100%;
  min-height: 44px;
  border: 0;
  background: #ffffff;
  color: #18221b;
  outline: none;
}

.filters select {
  padding: 0 12px;
  border: 1px solid #d7dece;
  border-radius: 6px;
}

.dashboard-grid {
  display: grid;
  grid-template-columns: minmax(0, 1.08fr) minmax(320px, 0.92fr);
  gap: 18px;
  align-items: start;
}

.article-list {
  display: grid;
  gap: 12px;
}

.article-card {
  display: grid;
  grid-template-columns: 92px minmax(0, 1fr);
  gap: 14px;
  padding: 14px;
  border: 1px solid #d9dfd1;
  border-radius: 8px;
  background: rgba(255, 255, 255, 0.86);
}

.article-card-featured {
  grid-template-columns: 1fr;
  padding: 18px;
}

.article-media {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 92px;
  overflow: hidden;
  border-radius: 6px;
  background: #18351f;
  color: #e7f2d4;
  font-weight: 900;
}

.article-card-featured .article-media {
  min-height: 260px;
}

.article-media img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.article-content {
  min-width: 0;
}

.article-meta {
  display: flex;
  flex-wrap: wrap;
  gap: 8px 12px;
  color: #61705b;
  font-size: 0.78rem;
  font-weight: 700;
  text-transform: uppercase;
}

.article-card h2 {
  margin: 8px 0 8px;
  font-size: 1.06rem;
  line-height: 1.2;
  letter-spacing: 0;
}

.article-card-featured h2 {
  font-size: clamp(1.8rem, 3vw, 3rem);
  line-height: 1;
}

.article-card p {
  margin: 0;
  color: #4e5a4d;
  line-height: 1.55;
}

.article-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 14px;
  margin-top: 16px;
}

.tag-list {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}

.tag-list span {
  padding: 5px 8px;
  border-radius: 999px;
  background: #e6ecd9;
  color: #315f37;
  font-size: 0.75rem;
  font-weight: 750;
}

.article-footer a {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  color: #244f2b;
  font-weight: 800;
  text-decoration: none;
  white-space: nowrap;
}

.state-panel {
  width: min(760px, calc(100% - 32px));
  margin: 80px auto;
  padding: 24px;
  border: 1px solid #d7dece;
  border-radius: 8px;
  background: #ffffff;
  color: #4e5a4d;
  text-align: center;
}

.state-panel-error {
  border-color: #e2b7b7;
  color: #842c2c;
}

@media (max-width: 820px) {
  .dashboard-header {
    align-items: flex-start;
    flex-direction: column;
  }

  .filters,
  .dashboard-grid {
    grid-template-columns: 1fr;
  }

  .article-card {
    grid-template-columns: 1fr;
  }
}
```

- [ ] **Step 4: Run tests and build**

Run: `npm test`

Expected: PASS.

Run: `npm run build`

Expected: PASS.

- [ ] **Step 5: Commit**

Run:

```bash
git add src/App.tsx src/components/Dashboard.tsx src/components/ArticleCard.tsx src/components/Filters.tsx src/components/StateViews.tsx src/styles.css
git commit -m "feat: build football news dashboard"
```

---

### Task 8: Add Environment And Deployment Documentation

**Files:**
- Create: `.env.example`
- Modify: `README.md`

- [ ] **Step 1: Add env example**

Create `.env.example`:

```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-supabase-anon-key
```

- [ ] **Step 2: Replace README**

Replace `README.md` with:

```md
# AllFootball

Football news dashboard built with React + Vite, Vercel, and Supabase.

## Local Development

1. Install dependencies:

   ```bash
   npm install
   ```

2. Copy environment variables:

   ```bash
   copy .env.example .env.local
   ```

3. Fill in:

   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`

4. Run the client:

   ```bash
   npm run dev
   ```

If Supabase variables are missing, the client uses bundled demo articles for local UI work.

## Supabase

Apply the migration in `supabase/migrations/202605200001_create_news_schema.sql`.

Deploy the Edge Function:

```bash
supabase functions deploy ingest-news
```

Required Edge Function secrets:

```bash
supabase secrets set INGEST_SECRET=replace-with-a-long-random-value
```

Trigger ingestion:

```bash
curl -X POST \
  -H "x-ingest-secret: replace-with-a-long-random-value" \
  https://YOUR_PROJECT_REF.functions.supabase.co/ingest-news
```

## Vercel

Set these Vercel environment variables:

- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`

Build command:

```bash
npm run build
```

Output directory:

```bash
dist
```

## Verification

```bash
npm test
npm run build
```
```

- [ ] **Step 3: Build**

Run: `npm run build`

Expected: PASS.

- [ ] **Step 4: Commit**

Run:

```bash
git add .env.example README.md
git commit -m "docs: add deployment instructions"
```

---

### Task 9: Browser Verification And Final Cleanup

**Files:**
- Modify only files needed for fixes discovered during verification.

- [ ] **Step 1: Start local app**

Run: `npm run dev -- --host 127.0.0.1`

Expected: Vite prints a localhost URL, usually `http://127.0.0.1:5173/`.

- [ ] **Step 2: Verify in browser**

Use Browser/IAB or Playwright if Browser is unavailable.

Check:

- Dashboard renders demo articles when env vars are missing.
- Search filters by title/summary.
- Source filter updates article list.
- Team/league filter updates article list.
- Empty state appears for unmatched search.
- Article `Read` link opens the canonical URL in a new tab.
- Mobile viewport around 390px wide has no horizontal overflow.

- [ ] **Step 3: Run final verification**

Run: `npm test`

Expected: PASS.

Run: `npm run build`

Expected: PASS.

Run: `git status --short`

Expected: only intentional changes remain.

- [ ] **Step 4: Final commit**

If verification required fixes, run:

```bash
git add .
git commit -m "fix: polish dashboard verification issues"
```

If no fixes were required, skip this commit.

---

## Self-Review Notes

- Spec coverage: client dashboard, Supabase schema, ingestion Edge Function, configurable sources, RLS, demo fallback, Vercel env, and verification are covered.
- The plan intentionally starts search as client-side filtering for MVP volume, matching the design spec implementation default.
- Scraper support is represented as an adapter boundary with a clear runtime error until site-specific adapters are selected.
- Public writes are not granted in SQL; Edge Function writes through service role only.
