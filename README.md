# Lloyds Morgan — monochrome iOS single page + journal + AI writer

A one-page personal site in the style of an iPhone screen: pure black, white type, no
accent colour, no widgets, no animation. Behind it sits a full journal, a private operator
console, an AI article writer, and a search-engine distribution pipeline.

**Live routes**

| Route | What it is |
| --- | --- |
| `/` | The single page: status bar, name, bio, project grid, socials |
| `/blog` | Journal index — search, segmented sort, tag filters |
| `/blog/[slug]` | Article reader — contents list, share row, related entries |
| `/vault` | Operator console login (aliases: `/admin`, `/dashboard`) |
| `/vault/console` | Overview · Entries · Projects · Inbox · Search presence · Writer |
| `/sitemap.xml` | Generated from the database on every request |
| `/news-sitemap.xml` | Google News sitemap (48-hour window, `news:` namespace) |
| `/rss.xml` | Full feed |
| `/robots.txt` | Declares both sitemaps, disallows the console |
| `/api/admin/autopilot` | On-demand writer (signed-in only) — no schedule, no cron |

## Stack

Next.js (App Router) · TypeScript strict · PostgreSQL · Drizzle ORM · Tailwind CSS v4 ·
system fonts (SF Pro / SF Mono) · Groq Cloud for generation. No third-party scripts,
no trackers, no cookies — traffic is a first-party beacon.

## Getting started

```bash
cp .env.example .env      # fill in DATABASE_URL, ADMIN_PASSPHRASE, GROQ_API_KEY
npm install
npx drizzle-kit push      # create the tables
npm run dev               # http://localhost:3000
```

The database seeds itself on first request: four hand-written journal entries and the three
live projects (Facet, Halide, Jarvis). Everything is editable from the console.

### Scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | development server |
| `npm run build` | production build |
| `npm start` | serve the production build |
| `npm run typecheck` | `tsc --noEmit` |
| `npx drizzle-kit push` | apply schema changes |

## Operator console

`/vault` → passphrase from `ADMIN_PASSPHRASE`. The session is an HMAC-signed, `httpOnly`,
`sameSite=lax` cookie with a 7-day expiry. The path is `Disallow`-ed in `robots.txt`,
`noindex`-ed, and absent from every sitemap.

- **Entries** — Markdown editor with live preview, auto-slug, accent palette, draft/publish
  switch, featured flag, per-entry meta title and description with character counts.
- **Projects** — the app grid on the single page: name, one-line blurb, link, order.
- **Inbox** — messages from the contact form (read/unread, reply, delete).
- **Search presence** — sitemap/robots/RSS/news endpoints, the IndexNow key, the full URL
  set, per-URL submission, and a log of every attempt with the endpoint's response.
- **Writer** — the AI entry writer: daily cap, run history, newest entries, guardrails.

## Writer (on-demand AI articles)

> **No cron jobs and no scheduler.** Both were removed deliberately. Vercel counts every cron
> trigger as a function invocation, and a half-hourly schedule is ~48 a day — more than the
> Hobby plan allows. Entries are written when you press the button in **Console → Writer**,
> or by `POST /api/admin/autopilot` while signed in.

`src/lib/llm.ts` talks to Groq's OpenAI-compatible endpoint. `src/lib/publisher.ts` runs the
pipeline:

1. Ask the model for fresh topics — title, slug, 5–8 long-tail keywords, excerpt, intro,
   angle — with every existing title supplied so duplicates are avoided.
2. One call per article, 550–800 words, fixed structure: framing → 3–4 sections → *In short*
   → *Questions* (two FAQs) → *Where to see the work*.
3. Validate (≥220 words, one retry if truncated), insert, then the entry appears in the
   sitemap, news sitemap and RSS immediately.
4. Submit every new URL to IndexNow, **plus anything not yet accepted**, so a throttled
   response never strands an entry. Each attempt is logged with its status code.

Each press writes `AUTOPILOT_CHUNK` entries (default 3). `DAILY_ARTICLE_TARGET` is a safety
ceiling, not a schedule — the button refuses to write past it until the next UTC day.

Calls are small and spaced (`LLM_DELAY_MS`) because free/developer Groq tiers allow roughly
10 requests per minute and ~100 per day per organisation. `LLM_MAX_CALLS` caps a runaway loop,
and `AUTO_PUBLISH=0` disables the writer completely.

### Read this before turning the volume up

Google's spam policies cover **scaled content abuse**: large numbers of similar, low-value
pages published at scale can cost you the whole domain. `DAILY_ARTICLE_TARGET=50` is about
1,500 pages a month. A safer default is `5`. Set `AUTOPILOT_MODE=draft` to have everything
written but held for review — drafts are never published and never submitted.

Spot-check output for invented specifics. The prompt forbids fabricated numbers, clients and
events, but a model will occasionally assert something plausible about a real project.

### Distribution reality

IndexNow is honoured by Bing, Yandex, Seznam and Naver. **Google does not participate** — it
discovers URLs from `sitemap.xml`, `news-sitemap.xml`, RSS and its own crawl budget. A `403`
from IndexNow usually means the engine could not verify the key at `keyLocation` (so
`/indexnow-key.txt` must resolve on the submitted host) or that identical submissions are
being throttled. Both cases are logged and retried automatically.

## SEO

Per article: canonical URL, meta title and description, long-tail `keywords`, OpenGraph
article tags with published/modified times, Twitter card, and JSON-LD for **BlogPosting +
BreadcrumbList + FAQPage** (the FAQ block is parsed back out of the Markdown).

Site-wide: **Person + WebSite + SearchAction** on every page, **ProfilePage + ItemList**
(with `SoftwareSourceCode` entries for the live projects) on the home page, `CollectionPage`
on the journal index, a live-generated sitemap, a news sitemap, an RSS feed, `robots.txt`
declaring both sitemaps, and a hosted IndexNow key file.

## Design system

All of it lives in `src/app/globals.css` as Tailwind v4 theme tokens:

- surfaces `#000000` → `#0d0d0d` → `#171717`
- text `#f5f5f7` / `#a1a1a6` / `#7c7c80`
- accent: white. There is no colour.
- retro utilities: `dither` (1-bit checkerboard), `pinstripe` (window title bars),
  `retro-card`, `retro-btn` (hard offset shadow, presses on `:active`), `sf-num`

The only motion on the public site is the blinking terminal caret, and it is disabled under
`prefers-reduced-motion` along with everything else.

## Data model

`posts` · `ventures` (the project grid) · `messages` · `seo_events` · `page_views` ·
`publish_runs` — all in `src/db/schema.ts`.

## Deploying

Vercel is the obvious target (the projects already live there).

1. Import the repo, add the environment variables from `.env.example`.
2. Provision Postgres (Neon, Supabase, Vercel Postgres) and set `DATABASE_URL`.
3. Set `NEXT_PUBLIC_SITE_URL` to your real domain — canonical tags, sitemaps and IndexNow
   submissions all use it.
4. Make sure `public/indexnow-key.txt` matches `INDEXNOW_KEY`.
5. Run `npx drizzle-kit push` against the production database once.
6. There is nothing to schedule — no `vercel.json`, no cron, no background timer. If you ever
   want automation again, add a cron that calls `POST /api/admin/autopilot` with a session
   cookie, and keep it to once a day so it fits the Hobby plan.

## Security notes

- Secrets live only in `.env` / `.env.local`, which are gitignored. `.env.example` has no
  values in it.
- Every `/api/admin/*` route checks the signed session cookie and returns 401 otherwise.
- The console is disallowed in `robots.txt`, `noindex`-ed, and excluded from the traffic
  beacon and every sitemap.
- Rendered Markdown is sanitised server-side with `sanitize-html` before it reaches the page.
- If an API key has ever been pasted into a chat, a screenshot or an issue, rotate it.
