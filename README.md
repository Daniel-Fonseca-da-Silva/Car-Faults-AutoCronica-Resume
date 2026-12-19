<p align="center">
  <img src="docs/assets/feature-graphic.png" alt="Auto Crónica feature graphic" width="100%">
</p>

<p align="center">
  <img src="docs/assets/icon-512.png" alt="Auto Crónica icon" width="96">
</p>

<h1 align="center">Auto Crónica</h1>

<p align="center">
  <strong>Chronic reliability by vehicle model.</strong><br>
  What typically fails on a given make / model / year / engine, how severe it is, at what mileage, and how it gets fixed.
</p>

<p align="center">
  <a href="https://autocronica.autos">autocronica.autos</a> ·
  Android (Google Play) ·
  <code>pt-PT</code> · <code>pt-BR</code> · <code>en-GB</code> · <code>en-US</code> · <code>es-ES</code> · <code>es-MX</code> · <code>fr-FR</code> · <code>de-DE</code> · <code>it-IT</code>
</p>

---

## The problem

People buying a used car, or who already own one, usually find out about the model's chronic faults too late. The information exists, but it's spread across forums, YouTube videos, ADAC/TÜV reports and Facebook groups, and rarely in a form that answers the question that matters:

> *"For this model, with this engine and from this year, what usually fails, at what mileage, how serious is it, and how does it get fixed?"*

**Auto Crónica** puts that answer in one place. The user picks a vehicle and gets a structured list of known issues: severity, typical mileage, sources, step-by-step fixes, and community reviews and comments.

**What it is not:** it does not do VIN/plate history, odometer-fraud checks or accident records. That belongs to services like carVertical, Certidão Automóvel or IPO. The analysis here is **per model**, not per individual vehicle. All AI-generated content is labelled as such and is **indicative**: it does not replace a mechanic.

## The four systems

The platform is four independent repositories. The Nest backend is the only data entry point, and no client talks to the AI service directly.

| System | Role | Stack | Repository | Details |
|---|---|---|---|---|
| **car-faults-api** | Core backend: catalog, lookup, auth, community, admin, caching | NestJS 11 · TypeORM · PostgreSQL 16 · Redis 7 · Cloudflare R2 | [GitHub](https://github.com/Daniel-Fonseca-da-Silva/car-faults-api) | [Part 02](#02--car-faults-api-nestjs-backend) |
| **car-faults-ai-api** | Stateless AI microservice: generates and translates known issues | FastAPI · Pydantic · httpx · Gemini → Groq → Mistral → OpenRouter · keyword RAG | [GitHub](https://github.com/Daniel-Fonseca-da-Silva/car-faults-ai-api) | [Part 03](#03--car-faults-ai-api-ai-microservice) |
| **car-faults-web** | Public site with programmatic SEO, user area and admin panel | Next.js 16 (App Router) · React 19 · Tailwind 4 · shadcn/ui · next-intl | [GitHub](https://github.com/Daniel-Fonseca-da-Silva/car-faults-web) | [Part 04](#04--car-faults-web-nextjs-frontend) |
| **car_faults_app** | Mobile app (Android on Google Play; the Flutter project also supports iOS) | Flutter · Material 3 · Provider · Dio · AdMob | [GitHub](https://github.com/Daniel-Fonseca-da-Silva/car-faults-app) | [Part 05](#05--car_faults_app-flutter-mobile-app) |

```mermaid
flowchart LR
  subgraph Clients
    Web["car-faults-web<br/>Next.js"]
    App["car_faults_app<br/>Flutter"]
  end

  subgraph Backend
    Nest["car-faults-api<br/>NestJS"]
    PG[("PostgreSQL")]
    Redis[("Redis")]
    R2[("Cloudflare R2")]
  end

  subgraph AI
    Py["car-faults-ai-api<br/>FastAPI"]
    KB[["RAG corpus<br/>app/knowledge"]]
    LLM["Gemini → Groq → Mistral → OpenRouter"]
  end

  Web -- "REST /v1 (Bearer via BFF)" --> Nest
  App -- "REST /v1 (Bearer + X-Client: mobile)" --> Nest
  Nest --> PG
  Nest --> Redis
  Nest --> R2
  Nest -- "POST /lookup · /translate (Bearer)" --> Py
  Py --> KB
  Py --> LLM
  Web -. "Turnstile (anti-bot)" .-> CF["Cloudflare Turnstile"]
  Nest -. siteverify .-> CF
```

## The app at a glance

Screenshots of the Flutter app on a tablet, in `en-GB` and `pt-PT`.

<table>
  <tr>
    <td align="center" width="33%"><img src="docs/assets/tablet/vehicle-tablet-en-01.webp" alt="Vehicle"><br><sub><b>Vehicle</b>: photo, garage/favorites, tech specs and a severity summary of known issues</sub></td>
    <td align="center" width="33%"><img src="docs/assets/tablet/vehicle-tablet-en-02.webp" alt="Known issue"><br><sub><b>Known issue</b>: description, sources, rating and a step-by-step fix with votes</sub></td>
    <td align="center" width="33%"><img src="docs/assets/tablet/vehicle-tablet-pt-02.webp" alt="Fix and comments (pt-PT)"><br><sub><b>Fix and comments</b> (<code>pt-PT</code>): community comment with a photo</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/assets/tablet/defects-tablet-en.webp" alt="Most-reported faults"><br><sub><b>Defects</b>: most-reported faults (tap a card to open its lookup), with a label when the content falls back to another language</sub></td>
    <td align="center"><img src="docs/assets/tablet/favorite-tablet-en.webp" alt="Favorites"><br><sub><b>Favorites</b>: saved models to compare</sub></td>
    <td align="center"><img src="docs/assets/tablet/about-tablet-en.webp" alt="About"><br><sub><b>About</b>: the problem, the solution and who is behind it</sub></td>
  </tr>
</table>

## Features

**For every visitor**
- Search by make (from a fixed list of manufacturers), model, year (from 1900), fuel type, engine and (optionally) number of doors.
- Vehicle page: tech specs, known issues, and a summary by severity (`low`, `medium`, `high`, `critical`).
- For each known issue: detailed description, typical mileage, sources, and step-by-step fixes. Fixes no longer include a cost estimate.
- Export a vehicle's known issues to **PDF** or **Excel** (web), generated in the browser. See [Exporting known issues](#exporting-known-issues-pdf-and-excel).
- Read community reviews (1-5 stars) and comments.
- A defects hub you can browse by make → model → year → fuel → engine, with canonical, indexable URLs (web). Only models that have known issues appear in the catalog, so there are no thin pages.
- Languages:
  - **Web, API and AI service:** `pt-PT` (default on the web), `pt-BR`, `en-GB`, `en-US`, `es-ES`, `es-MX`, `fr-FR`, `de-DE` and `it-IT`, each with its own hreflang and SEO metadata.
  - **Mobile app:** `en-GB` (default), `pt-PT`, `pt-BR`, `es-ES` and `fr-FR`.

**For signed-in users (Google login)**
- Rate known issues, comment (with an optional photo) and vote on fixes (👍/👎).
- **Garage**: save your own vehicles and see each one's known issues.
- **Favorites**: save models you're interested in.
- Report abusive comments or reviews.
- Profile with personal stats (searches, issues viewed, votes) and account deletion.

**For administrators (`role = admin`)**
- CRUD for vehicle models (with a catalog photo, and a filter for models with or without an image), known issues and fixes.
- The admin area is guarded on the server (layout guard + `role` check in the API).
- Moderation queue for reports: mark as reviewed, dismiss, or remove the content.

## How a lookup works (summary)

The platform's central request is `GET /v1/lookups`. It goes through three levels before calling the AI, so most requests never reach an LLM:

1. **Redis**: a cached response for exactly those criteria and language.
2. **PostgreSQL**: the model is in the catalog and has known issues in the requested language.
3. **Translation**: the model has known issues in another language, and the AI translates them (cheaper and more consistent than generating again).
4. **Generation**: unknown vehicle; the AI generates known issues and fixes, which are saved in one transaction.

The request can also carry an optional commercial name (e.g. `Polo 6N1`), which is part of the match. The lookup language can be any of the 9 supported locales; it is part of the Redis cache key and is sent to the AI service for generation and translation.

Before steps 3 and 4, the request has to pass the anti-abuse gate: **Cloudflare Turnstile** on the web (the widget is localized to the page language), and a **per-IP rate limit in Redis** for the mobile app. Details in [Part 01 · Architecture](#01--architecture).

**Progress is reported while it runs.** A search does not wait silently for the answer. The API streams the stages that actually execute (`cache`, `database`, `ai`, `translate`, `saving`) through `GET /v1/lookups/stream`, and the web relays them. Inside the AI stages, the AI service reports its own real steps (knowledge-base retrieval, each provider attempt, validation). The UI never shows a step that did not run. See [The lookup flow](#the-lookup-flow) and [Search with Turnstile](#search-with-turnstile).

## Quick start (full local environment)

The repositories reference each other by relative path, so clone them side by side.

```bash
# 0. Clone the four repositories next to each other
git clone https://github.com/Daniel-Fonseca-da-Silva/car-faults-api.git
git clone https://github.com/Daniel-Fonseca-da-Silva/car-faults-ai-api.git
git clone https://github.com/Daniel-Fonseca-da-Silva/car-faults-web.git
git clone https://github.com/Daniel-Fonseca-da-Silva/car-faults-app.git car_faults_app

# 1. AI service (stub mode, no LLM keys needed)
cd car-faults-ai-api
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt -r requirements-dev.txt
cp .env.example .env            # AI_PROVIDER_MODE=stub, set API_KEY
uvicorn app.main:app --reload --port 8000

# 2. Backend (Postgres + Redis + API via Docker)
cd ../car-faults-api
cp .env.example .env            # AI_PROVIDER=http, AI_API_KEY = the AI service's API_KEY, TURNSTILE_ENABLED=false
docker compose up -d --build
docker compose exec api npm run migration:run

# 3. Web
cd ../car-faults-web
npm install && cp .env.example .env.local
npm run dev                     # http://localhost:3000

# 4. Mobile app
cd ../car_faults_app
flutter pub get && cp env/dev.example.json env/dev.json
flutter run --dart-define-from-file=env/dev.json
```

The full walkthrough, with every environment variable, is in [Part 08 · Development, quality and deployment](#08--development-quality-and-deployment).

## Quality

All four repositories follow the same rule: **lint + tests with at least 90% coverage** on every pull request and every push to `main` (GitHub Actions).

| Repository | Lint | Tests | Test files |
|---|---|---|---|
| car-faults-api | ESLint + Prettier | Jest (unit + e2e) | ~140 |
| car-faults-ai-api | Ruff + mypy + pip-audit | pytest | 12 modules / ~168 cases |
| car-faults-web | ESLint (next) | Jest + React Testing Library | ~157 |
| car_faults_app | `dart format` + `flutter analyze --fatal-infos` | flutter_test | ~106 |

## Documentation

The detailed documentation of the platform lives in this README. Each part is a section below; use the links to jump to it.

| # | Part | Contents |
|---|---|---|
| 01 | [Architecture](#01--architecture) | System view, main flows (lookup, login, upload), design decisions |
| 02 | [car-faults-api](#02--car-faults-api-nestjs-backend) | Nest modules, full endpoint reference, caching, pagination, rate limits |
| 03 | [car-faults-ai-api](#03--car-faults-ai-api-ai-microservice) | HTTP contract, provider chain, prompts, RAG, output quality checks |
| 04 | [car-faults-web](#04--car-faults-web-nextjs-frontend) | Routes, programmatic SEO, BFF, session, i18n, cookie consent, admin |
| 05 | [car_faults_app](#05--car_faults_app-flutter-mobile-app) | Flutter architecture, screens, mobile auth, AdMob/UMP, publishing |
| 06 | [Data model](#06--data-model) | ER diagram, tables, enums, partial unique indexes, migrations |
| 07 | [Security and privacy](#07--security-and-privacy) | Authentication, authorization, anti-abuse, secrets, GDPR |
| 08 | [Development, quality and deployment](#08--development-quality-and-deployment) | End-to-end local setup, environment variables, CI, deployment, troubleshooting |

## 01 · Architecture

This document explains how the four systems fit together, the most important end-to-end flows, and why the main design decisions were made.

- [System view](#system-view)
- [Boundaries and responsibilities](#boundaries-and-responsibilities)
- [The lookup flow](#the-lookup-flow)
- [Web: from search to canonical page](#web-from-search-to-canonical-page)
- [Authentication: web](#authentication-web)
- [Authentication: mobile app](#authentication-mobile-app)
- [Community: reviews, comments, votes and reports](#community)
- [Content internationalization](#content-internationalization)
- [Caching and invalidation](#caching-and-invalidation)
- [Architecture decisions](#architecture-decisions)

---

### System view

```mermaid
flowchart TB
  subgraph Users
    B["Browser"]
    M["Android / iOS"]
  end

  subgraph WebApp["car-faults-web (Next.js)"]
    RSC["Server Components<br/>+ Server Actions"]
    BFF["/api/bff · /api/auth/session<br/>/api/lookup/prepare"]
  end

  subgraph Core["car-faults-api (NestJS)"]
    CTRL["Controllers /v1"]
    SVC["Services<br/>Lookups · Community · Admin"]
    AIC["AI providers<br/>(stub | http)"]
  end

  subgraph Data
    PG[("PostgreSQL 16")]
    RD[("Redis 7")]
    R2[("Cloudflare R2")]
  end

  subgraph AI["car-faults-ai-api (FastAPI)"]
    LK["/lookup"]
    TR["/translate"]
    CH["ProviderChain"]
    RAG["KeywordRetriever"]
  end

  G["Gemini (+ backup key)"] --- GR["Groq"] --- MI["Mistral"] --- OR["OpenRouter :free"]

  B --> RSC
  B --> BFF
  RSC --> CTRL
  BFF --> CTRL
  M --> CTRL
  CTRL --> SVC --> PG
  SVC --> RD
  SVC --> R2
  SVC --> AIC --> LK & TR
  LK --> RAG
  LK --> CH
  TR --> CH
  CH --> G
```

| Component | State | Where it runs (production) |
|---|---|---|
| car-faults-web | Stateless, SSR | Vercel (`autocronica.autos`) |
| car-faults-api | Stateless; state lives in Postgres/Redis | Distroless Docker container on a managed PaaS |
| PostgreSQL | Source of truth | Managed Postgres |
| Redis | Cache, rate limits, OAuth codes, JWT denylist | Managed Redis |
| Cloudflare R2 | Comment and catalog images | R2 bucket with a public domain |
| car-faults-ai-api | **Fully stateless** | Distroless Docker container |
| car_faults_app | Client | Google Play (Android) |

### Boundaries and responsibilities

The most important rule in the architecture: **only `car-faults-api` talks to `car-faults-ai-api`.** Clients never call the AI directly.

| Responsibility | Owner | Why |
|---|---|---|
| Persistence, catalog, users | car-faults-api | One source of truth for web and app |
| Authentication and authorization | car-faults-api | One JWT, valid for both clients |
| Deciding *when* to call the AI | car-faults-api | Cache/DB first; the AI is the last resort and the most expensive one |
| AI anti-abuse protection | car-faults-api | Turnstile (web) and rate limit (mobile), checked on the server |
| Prompts, providers, failover, RAG | car-faults-ai-api | Keep LLM SDKs and logic out of the business backend |
| SEO, sitemap, rendering | car-faults-web | Indexable page per vehicle |
| Ad consent (GDPR) | web and app | AdSense (web) / AdMob + UMP (app) |

### The lookup flow

`GET /v1/lookups?brand=…&model=…[&name=…]&year=…&engine=…&fuelType=…[&doors=…][&language=…]`

```mermaid
flowchart TD
  A["Lookup request"] --> K{"Redis<br/>vehicle:lookup:…"}
  K -- HIT --> R["Response"]
  K -- MISS --> V{"VehicleModel exists?<br/>(brand, model, name, engine,<br/>fuelType, doors, year in range)"}
  V -- no --> G1["Anti-abuse gate"] --> AI1["AI: POST /lookup"] --> P1["Transaction:<br/>create VehicleModel (single year)<br/>+ KnownIssues + Fixes"]
  V -- yes --> L{"Issues in requested language?"}
  L -- yes --> F["Attach fixes + votes"]
  L -- no --> E{"Issues in another language?"}
  E -- no --> G2["Anti-abuse gate"] --> AI2["AI: POST /lookup"] --> P2["Transaction:<br/>save KnownIssues + Fixes"]
  E -- yes --> G3["Anti-abuse gate"] --> AI3["AI: POST /translate<br/>(preferred source: en-GB)"] --> P3["Transaction:<br/>save translated copy"]
  P1 & P2 & P3 & F --> S["Write to Redis<br/>(REDIS_LOOKUP_CACHE_TTL_MS)"] --> R
```

Key points (in `car-faults-api/src/lookups/lookups.service.ts`):

- **Year matching by range.** A `VehicleModel` has `yearFrom`/`yearTo`. The service first looks for an open-ended row (`yearTo IS NULL`, `yearFrom <= year`), then a closed range that contains the year. Models created by the AI start with `yearFrom = yearTo = year`, so repeating the exact same year hits the database. An admin can widen the range later.
- **`doors` is optional but part of the identity.** A 3-door and a 5-door Polo can be different entries. A row with `doors = NULL` means "unknown": it matches any requested door count, but an exact match always wins, and a different known door count is not a match.
- **`name` is optional and part of the identity.** It is compared by equality. A request without a name matches only rows stored without one (`IS NULL`), never any row with a name. The name is also sent to the AI service, which returns it with the generation code when known, or `null` when it was not given.
- **The anti-abuse gate only applies on the AI path.** Cache and DB hits don't need Turnstile and don't use the mobile quota:
  - `X-Client: mobile` → `AiRateLimiterService`: a `throttle:ai:mobile:{ip}` counter in Redis (`INCR` + `PEXPIRE`), capped by `THROTTLE_AI_MOBILE_LIMIT`/`_TTL_MS`. If Redis fails, the request **is allowed** (fail-open), the same as the cache.
  - Any other client → `TurnstileService`: requires the `x-turnstile-token` header, checked against Cloudflare's `siteverify`. On failure → `403` with `code: "TURNSTILE_REQUIRED"`.
- **Translate instead of generate.** If the vehicle already has issues in another language, the API asks the AI service to translate them. That keeps the same set of issues across languages and is cheaper than a new generation.
- **Everything in one transaction.** Model, issues and fixes are saved atomically, so a failure halfway through never leaves a partial catalog entry.
- **Careful retry towards the AI** (`post-ai-with-retry.ts`): at most 2 attempts, only for network errors or **fast** `429/502/503/504` responses (< 5 s). A slow failure means the AI service has already gone through its own provider chain; retrying would just double 47-96 s of latency.
- **Activity.** With a session (optional guard), the search is logged in `activity_logs` (type `search`) without blocking the response.
- **Progress.** `GET /v1/lookups/stream` takes the same parameters and applies the same rules, but answers as server-sent events. Each stage is reported when it starts (`cache` → `database` → `ai` or `translate` → `saving`, with a fixed total of 4 steps), so a cache or database hit only sends the stages it ran. The `ai` and `translate` stages also carry the AI service's sub-steps as `detail`. The `done` event is sent only after the transaction has committed, so the page the user is sent to can already read the new data.

#### Lookup by path (read-only)

`GET /v1/lookups/by-path?make=…&model=…&year=…&fuelType=…&engine=…` resolves URL slugs to an existing `VehicleModel` (through the indexed slug columns). It **never triggers the AI** and doesn't need Turnstile: this is the endpoint public/indexed pages use. If the vehicle doesn't exist it returns `404`. The result is cached by vehicle id and language (see the caching table).

### Web: from search to canonical page

The web keeps the *expensive, protected* action (generate) separate from the *cheap, indexable* one (read):

```mermaid
sequenceDiagram
  participant U as Browser
  participant T as Turnstile widget
  participant W as Next.js (/api/lookup/prepare)
  participant N as car-faults-api
  participant P as Page /defects/[make]/[model]/[year]/[fuelType]/[engine]

  U->>T: solve challenge
  T-->>U: token
  U->>W: POST {criteria, turnstileToken}
  W->>N: GET /v1/lookups (x-turnstile-token)
  N-->>W: 200 (cache/DB/AI)
  W-->>U: { href: "/en-GB/defects/volkswagen/polo/2015/gasoline/1-2-tsi" }
  U->>P: navigate
  P->>N: GET /v1/lookups/by-path (SSR)
  N-->>P: vehicle + known issues
  P-->>U: HTML with JSON-LD and breadcrumbs
```

The result: the first search for a vehicle "warms up" the catalog, and from then on the page lives at a stable URL that can be shared and is listed in `sitemap.xml`.

### Authentication: web

Login is Google OAuth2 driven by the backend, but the browser session lives in a cookie **on the web's domain**, not the API's.

```mermaid
sequenceDiagram
  participant U as Browser
  participant W as car-faults-web
  participant N as car-faults-api
  participant G as Google
  participant R as Redis

  U->>N: GET /v1/auth/google?state=en-GB
  N->>G: redirect (consent)
  G->>N: GET /v1/auth/google/callback?code=…
  N->>N: create/link user, sign JWT {sub, jti}
  N->>R: oauth:code:{random code} = JWT (TTL 60 s)
  N-->>U: 302 → WEB_APP_URL/en-GB/auth/callback?code={code}
  U->>W: /en-GB/auth/callback → /api/auth/session?code=…
  W->>N: POST /v1/auth/session/exchange {code}
  N->>R: GET + DEL (single use)
  N-->>W: { accessToken }
  W-->>U: Set-Cookie access_token (httpOnly, SameSite=Lax) → redirect /en-GB
```

From then on:

- **Server Components and Server Actions** use `serverApiFetch`, which reads the cookie and sends `Authorization: Bearer {jwt}` to the API.
- **Client Components** use `apiFetch`, which calls `/api/bff?path=/v1/…` (GET only). The BFF adds the Bearer on the server. The browser never sees the token.
- **Logout**: the API stores the `jti` in `jwt:deny:{jti}` in Redis until the token expires, and the web clears the cookie.

The single-use exchange code exists because the redirect from the API to the web can't safely carry the JWT in the URL (it would end up in logs and history). The code is valid for 60 s and can only be used once.

### Authentication: mobile app

```mermaid
sequenceDiagram
  participant A as Flutter app
  participant G as Google Sign-In (Android)
  participant N as car-faults-api
  participant S as Secure Storage

  A->>G: signIn (serverClientId = GOOGLE_SERVER_CLIENT_ID)
  G-->>A: idToken
  A->>N: POST /v1/auth/google/mobile {idToken}
  N->>N: verifyIdToken (audience: web client ID + Android client ID)
  N-->>A: { accessToken, user }
  A->>S: store access_token (Keystore/Keychain)
  A->>N: later requests: Authorization: Bearer + X-Client: mobile
  N-->>A: 401 on any request → app deletes token and signs out
```

The session is restored at startup (`AuthRepository.restoreSession`). A `401` from **any** authenticated repository triggers the same `onUnauthorized` callback, so the app never ends up "half signed in".

### Community

| Action | Endpoint | Rules |
|---|---|---|
| Rate an issue | `POST /v1/reviews` | 1 review per (user, issue), rating 1-5, optional comment |
| Comment | `POST /v1/comments` | Text + optional `imageUrl`, which **must** be a URL from the R2 bucket |
| Upload a photo | `POST /v1/storage/comment-images` | multipart, JPEG/PNG/WebP, max 5 MB, returns a public URL |
| Vote on a fix | `POST /v1/fixes/:id/vote` | `like`/`dislike`, 1 vote per (user, fix), can be changed or removed |
| Report | `POST /v1/reports` | On a comment or review; 1 report per user and content item |
| Moderate | `/v1/admin/reports` | Admin: `reviewed`/`dismissed`, or remove the content |

Image upload is a separate step: the client first uploads the file to R2 through the API, gets the URL back, and only then creates the comment. The `IsR2ImageUrl` validator stops anyone from injecting arbitrary external URLs.

**Fixes** are curated: generated by the AI (`source = ai`) or created by admins. Users vote on them but the clients don't let them submit new ones.

### Content internationalization

There are two levels of i18n:

1. **Interface**: message files (`messages/{locale}/*.json` on the web, `lib/l10n/*.arb` in the app).
2. **Content**: every `known_issue` has a `locale` column. The same vehicle can have its set of issues in any of the nine product locales, generated or translated on demand (see the lookup flow).

#### Content locales and fallback

The nine product locales are `pt-PT`, `pt-BR`, `en-GB`, `en-US`, `es-ES`, `es-MX`, `fr-FR`, `de-DE` and `it-IT`. For aggregated listings (`GET /v1/platform/faults`, the "most reported faults"), if the requested language has no content yet, the API falls back to the first locale that does, in the order `pt-PT → pt-BR → en-GB → en-US → es-ES → es-MX → fr-FR → de-DE → it-IT`, and returns `contentLocale` on each item so the client knows which language the text is in. The web only indexes defect pages in the locales that have content.

### Caching and invalidation

| Redis key | Contents | TTL |
|---|---|---|
| `vehicle:lookup:{brand}:{model}:{name}:{year}:{engine}[:doors][:fuel][:lang]` (empty `name` segment when there is no name) | Full lookup response | `REDIS_LOOKUP_CACHE_TTL_MS` |
| `vehicle:lookup-by-id:{vehicleModelId}:{lang}` | Lookup by path, once the vehicle is resolved (`/lookups/by-path`) | `REDIS_LOOKUP_CACHE_TTL_MS` |
| `user:{id}` | User (used by `JwtStrategy`) | `REDIS_USER_CACHE_TTL_MS` |
| `user:stats:{id}` | Profile stats | `REDIS_USER_STATS_CACHE_TTL_MS` |
| `platform:stats` | Home page totals | `REDIS_PLATFORM_CACHE_TTL_MS` |
| `platform:faults:{locale}:{limit}:{cursor}:{filters…}` | A page of most-reported faults | `REDIS_PLATFORM_CACHE_TTL_MS` |
| `oauth:code:{code}` | JWT waiting to be exchanged | 60 s |
| `jwt:deny:{jti}` | Revoked token (logout) | Until the token's `exp` |
| `throttle:ai:mobile:{ip}` | Count of AI calls from the app | `THROTTLE_AI_MOBILE_TTL_MS` |

**Invalidation.** When an admin changes a model, an issue or a fix, or a user votes on a fix, `buildLookupCacheKeysForVehicleModel` builds **every** possible lookup key for that model (each year in its range × with/without doors × with/without fuel type × each language) and deletes them. Changes show up immediately instead of waiting for the TTL.

**Redis failures never take requests down.** Cache reads and writes are wrapped in `try/catch` and logged as `warn`. The worst case is a trip to the database.

### Architecture decisions

| Decision | Rejected alternative | Reason |
|---|---|---|
| Separate AI service in Python | Calling LLMs directly from Nest | Isolates SDKs, versioned prompts and failover. The backend only knows a stable HTTP contract (`AiLookupResult`). |
| Chain of free-tier providers (Gemini, with a backup key → Groq → Mistral → OpenRouter) | A single paid provider | Zero cost at this stage; one provider failing doesn't take the product down. |
| Cache → DB → AI | Always generating | Latency (the AI takes tens of seconds) and cost. Each vehicle is generated **once** per language. |
| Translate rather than generate for another language | Generating per language | Consistency across languages and fewer tokens. |
| Keyword RAG over files versioned in Git | Vector database | The corpus is small; it keeps the service stateless and auditable in Git. Phase 2 (embeddings) is planned. |
| Turnstile on the web, per-IP rate limit on the app | Turnstile on both | Turnstile is a browser widget; the app identifies itself with `X-Client: mobile` and has its own quota. |
| Token in a web-domain cookie + BFF | Cross-site cookie from the API | Avoids `SameSite=None` and third-party cookies; the JWT never reaches browser JavaScript. |
| Cursor (keyset) pagination | `page`/`offset` | Stable under concurrent inserts and efficient on large tables. |
| Soft delete + partial unique indexes | TypeORM `@Unique` | Lets users delete and re-create (e.g. review again) without breaking uniqueness. |
| Distroless nonroot Docker images | Full `slim` images | Minimal attack surface: no shell or package manager in production. |
| Stub forbidden in production | Silent fallback | Both services **refuse to start/respond** with fake AI in production. Invented content never reaches users. |


## 02 · car-faults-api (NestJS backend)

The core backend of Auto Crónica. It is the only data source for the web and the app, and the only component allowed to call the AI service.

- [Stack](#stack)
- [Module layout](#module-layout)
- [Bootstrap and global conventions](#bootstrap-and-global-conventions)
- [Endpoint reference](#endpoint-reference)
- [Cursor pagination](#cursor-pagination)
- [Rate limiting](#rate-limiting)
- [AI integration](#ai-integration)
- [Storage (Cloudflare R2)](#storage-cloudflare-r2)
- [Health check and logs](#health-check-and-logs)
- [Environment variables](#environment-variables)

---

### Stack

| Layer | Technology |
|---|---|
| Framework | NestJS 11 (Express), TypeScript 5 |
| ORM / DB | TypeORM 0.3 · PostgreSQL 16 |
| Cache | Redis 7 (`@nestjs/cache-manager` + Keyv, plus `ioredis` directly for counters) |
| Auth | Passport (Google OAuth20 + JWT), `google-auth-library` for mobile ID tokens |
| Validation | `class-validator` / `class-transformer` |
| API docs | Swagger (`/docs`, `/docs-json`) |
| Security | Helmet, configurable CORS, `@nestjs/throttler`, Cloudflare Turnstile |
| Storage | Cloudflare R2 via `@aws-sdk/client-s3` |
| Logging | `nestjs-pino` (JSON in production, `pino-pretty` in dev) |
| Health | `@nestjs/terminus` |
| Runtime | Node 24, `distroless/nodejs24` nonroot image |

### Module layout

```
src/
  main.ts                 # bootstrap: helmet, cookies, CORS, versioning, ValidationPipe, Swagger
  app.module.ts           # global ThrottlerGuard + every module
  common/                 # client (X-Client), cors, enums, pagination (cursor/keyset), throttler, slugify
  database/               # DataSource + TypeORM options
  redis/                  # ioredis client, cache-manager, health indicator, key prefixes
  logger/                 # pino-http
  health/                 # GET /v1/health
  auth/                   # Google OAuth (web), ID token (mobile), JWT, guards (Jwt, OptionalJwt, Admin, Google)
  users/                  # profile, stats, deletion (anonymization)
  vehicle-models/         # vehicle catalog
  known-issues/           # known issues + public "top faults" listing
  fixes/                  # fixes + votes
  lookups/                # cache → DB → AI orchestration, mobile rate limit
  ai/                     # lookup/translate providers (stub | http) + retry
  turnstile/              # Cloudflare Turnstile verification
  reviews/                # 1-5 star reviews
  comments/               # comments (+ R2 URL validator)
  reports/                # content reports
  activity-log/           # searches, issues viewed, favorites
  user-vehicles/          # garage
  storage/                # R2 uploads
  platform/               # public stats, top faults, catalog for the sitemap
  admin/                  # CRUD for vehicles/issues/fixes + moderation
  migrations/             # 25 TypeORM migrations (full list in 06)
```

Every domain module follows the same pattern: `controller` → `service` → `repository` (a wrapper around TypeORM's `Repository`) → `entity`, with separate input and response DTOs. Responses **never** return entities directly: they always go through a `*ResponseDto`, so internal columns don't leak.

### Bootstrap and global conventions

In `src/main.ts`:

- **URI versioning**: every route lives under `/v1`.
- **Global `ValidationPipe`** with `whitelist`, `forbidNonWhitelisted` and `transform`. Unknown fields return `400`, and query strings are converted to the right types.
- **Helmet** (CSP off, since the API serves no HTML) and **cookie-parser**.
- **CORS** from `CORS_ORIGINS` (comma-separated list).
- **Swagger** at `/docs` with Bearer auth. It is the source of truth for schemas.
- **Global `ThrottlerGuard`** (`APP_GUARD`).

### Endpoint reference

Legend: 🌐 public · 🔓 optional session · 🔐 JWT required · 🛡️ JWT + admin required

#### Auth: `/v1/auth` (`THROTTLE_AUTH_*` limit)

| Method | Route | | Description |
|---|---|---|---|
| GET | `/auth/google?state={locale}` | 🌐 | Starts OAuth; `state` comes back on the callback to build the web URL |
| GET | `/auth/google/callback` | 🌐 | Creates/links the user, sets the `access_token` cookie, creates an exchange code and redirects to `WEB_APP_URL/{locale}/auth/callback?code=…` |
| POST | `/auth/session/exchange` | 🌐 | `{ code }` → `{ accessToken }` (single use, 60 s) |
| POST | `/auth/google/mobile` | 🌐 | `{ idToken }` → `{ accessToken, user }`. Accepts both the web and the Android client ID as audience |
| POST | `/auth/logout` | 🌐 | Revokes the `jti` (Redis denylist) and clears the cookie → `204` |

**Account linking:** if the `googleId` already exists, the user signs into that account. If not, but the email exists, the `googleId` is linked to that account. Otherwise a new account is created.

#### Lookup: `/v1/lookups` (`THROTTLE_LOOKUPS_*` limit)

| Method | Route | | Description |
|---|---|---|---|
| GET | `/lookups` | 🔓 | `brand, model, name?, year (≥1900), engine, fuelType, doors? (1-6), language?`. `engine` is normalized to litres between 0.6 and 8.4 (e.g. `1.6`) or `electric`. `name` (e.g. `Polo 6N1`) is optional and part of the vehicle's identity: when omitted, only vehicles stored without a name match. Headers `x-turnstile-token` (web) or `X-Client: mobile`. May trigger the AI |
| GET | `/lookups/stream` | 🔓 | Same parameters, headers and rules as `/lookups`, answered as server-sent events: `stage` events (`stage`, `step`, `total`, and `detail` inside `ai`/`translate`), then `done`, or `error` with the HTTP status `/lookups` would have returned. The web uses it through `POST /api/lookup/prepare` |
| GET | `/lookups/by-path` | 🌐 | `make, model, year, fuelType, engine, doors?, language?` as slugs. Read-only, cached in Redis; `404` if it doesn't exist |

Response (`LookupResponseDto`):

```jsonc
{
  "vehicle": {
    "id": "uuid", "brand": "Ford", "model": "Fiesta", "name": "Fiesta Mk4",
    "yearFrom": 1999, "yearTo": 1999, "engine": "1.25", "doors": 5,
    "fuelType": "gasoline", "imageUrl": "https://{r2-public-domain}/vehicles/{uuid}.jpg",
    "techSpecs": { "power_hp": 75 }
  },
  "knownIssues": [
    {
      "id": "uuid",
      "title": "Heater control valve (HCV) failure",
      "description": "…",
      "severity": "medium",           // low | medium | high | critical
      "typicalKm": 80000,
      "sources": ["https://…"],
      "fixes": [
        { "id": "uuid", "summary": "…", "steps": "…",
          "source": "ai", "likes": 0, "dislikes": 0 }
      ]
    }
  ]
}
```

Specific errors: `403 { code: "TURNSTILE_REQUIRED" }`, `429` (global throttler or mobile AI quota), `503` (AI service unavailable).

#### Platform (public): `/v1/platform`

| Method | Route | Description | Cache |
|---|---|---|---|
| GET | `/platform/stats` | `{ reportsCount, vehiclesCount, faultsCount }` (`reportsCount` = total number of comments) | Redis |
| GET | `/platform/faults` | Known issues ranked by **number of comments**; filters `locale, brand, model, year, engine, fuelType, doors`; language fallback with `contentLocale` (see [01 · Architecture](#content-locales-and-fallback)) | Redis |
| GET | `/platform/vehicles` | Paginated catalog (used by the web's `sitemap.xml`). Only models that have known issues; each item includes the display name, `contentLocales` and `updatedAt` (real last-update date for the sitemap) | Redis |

#### Community

| Method | Route | | Description |
|---|---|---|---|
| GET | `/fixes?knownIssueId=` | 🔓 | Fixes with `likes`/`dislikes` and, with a session, `myVote` |
| POST · PATCH · DELETE | `/fixes`, `/fixes/:id` | 🔐 | `source = user` fixes (only the author can edit/delete). The current clients show the curated catalog and don't expose creation |
| POST | `/fixes/:id/vote` | 🔐 | `{ value: "like" \| "dislike" }` (creates or changes); you can't vote on your own fix (`403`) |
| DELETE | `/fixes/:id/vote` | 🔐 | Removes the vote |
| GET | `/reviews?knownIssueId=` | 🌐 | Paginated reviews |
| POST · PATCH · DELETE | `/reviews`, `/reviews/:id` | 🔐 | 1 per user and issue; only the author can edit/delete |
| GET | `/comments?knownIssueId=` | 🌐 | Paginated comments |
| POST · PATCH · DELETE | `/comments`, `/comments/:id` | 🔐 | `body` + `imageUrl?` (must belong to `R2_PUBLIC_BASE_URL`) |
| POST | `/reports` | 🔐 | `{ contentType: comment\|review, contentId, reason, details? (≤1000) }`; `409` if already reported |

`reason`: `spam`, `offensive`, `inappropriate_photo`, `harassment`, `other`.

#### User

| Method | Route | | Description |
|---|---|---|---|
| GET | `/users/me` | 🔐 | Profile |
| GET | `/users/me/stats` | 🔐 | `searchesCount, defectsConsultedCount, savedVehiclesCount, votesCount, dislikesCount, favoritedVehiclesCount` (Redis cache) |
| PATCH | `/users/me` | 🔐 | `name?`, `avatarUrl?` |
| DELETE | `/users/me` | 🔐 | **Anonymizes and soft-deletes**: name, email, avatar and googleId are replaced/cleared |
| GET | `/user-vehicles` | 🔐 | Paginated garage |
| GET | `/user-vehicles/status?vehicleModelId=&year=` | 🔐 | Is the vehicle already in the garage? |
| GET · POST · PATCH · DELETE | `/user-vehicles[/:id]` | 🔐 | CRUD. With `vehicleModelId` it inherits catalog data; without it, `brand/model/engine` and `name` are required, and the vehicle is resolved through the lookup (a `PATCH` that would leave no name returns `400`) |
| POST | `/activity-logs` | 🔐 | Records `defect_consulted` (and other creatable types) |
| GET | `/activity-logs/favorites` | 🔐 | Paginated favorites |
| GET | `/activity-logs/favorites/:vehicleModelId` | 🔐 | Favorite status |
| DELETE | `/activity-logs/favorites/:vehicleModelId` | 🔐 | Removes a favorite |

> Favorites are stored as `activity_logs` rows of type `vehicle_favorite` (with the `year` in `metadata`), protected by a partial unique index. That way they reuse the activity infrastructure and feed the profile stats.

#### Storage

| Method | Route | | Description |
|---|---|---|---|
| POST | `/storage/comment-images` | 🔐 | multipart `file`, JPEG/PNG/WebP, ≤ 5 MB → `{ url }` |
| POST | `/storage/vehicle-images` | 🛡️ | Same rules; catalog photo for a model |

#### Admin: `/v1/admin` 🛡️

| Resource | Routes | Notes |
|---|---|---|
| Models | `GET /admin/vehicle-models` (filters `brand`, `model`), `GET /:id` (includes paginated issues), `POST`, `PATCH /:id`, `DELETE /:id` | Any write invalidates the model's lookup keys |
| Known issues | `GET /admin/known-issues`, `GET /:id`, `POST`, `PATCH /:id`, `DELETE /:id` | Same |
| Fixes | `GET /admin/fixes/:id`, `POST`, `PATCH /:id`, `DELETE /:id` | Same |
| Reports | `GET /admin/reports?status=`, `PATCH /:id` (`reviewed`/`dismissed`), `DELETE /:id/content` | Removing the content marks the report `reviewed`; the listing includes a preview and whether the content still exists |

There is no endpoint to promote administrators: the `admin` role is assigned directly in the database.

#### Health

`GET /v1/health` 🌐 (not throttled): heap memory (`HEALTH_MEMORY_HEAP_LIMIT_BYTES`), DB ping and Redis ping.

### Cursor pagination

Every listing returns `{ items, nextCursor }`. To get the next page, send `?cursor={nextCursor}`. `nextCursor: null` means you're on the last page. The cursor is opaque (base64 of a resource-specific keyset), and an invalid cursor returns `400`.

| Endpoint | Default `limit` | Max |
|---|---:|---:|
| `/fixes`, `/reviews`, `/comments`, `/user-vehicles`, `/activity-logs/favorites` | 20 | 100 |
| `/admin/known-issues`, `/admin/vehicle-models`, `/admin/reports` | 20 | 100 |
| `/platform/faults` | 9 | 48 |
| `/platform/vehicles` | 50 | 200 |

### Rate limiting

| Name | Applies to | Variables |
|---|---|---|
| default | Every route (global guard) | `THROTTLE_TTL_MS`, `THROTTLE_LIMIT` |
| auth | `/auth/*` | `THROTTLE_AUTH_TTL_MS`, `THROTTLE_AUTH_LIMIT` |
| lookups | `/lookups/*` | `THROTTLE_LOOKUPS_TTL_MS`, `THROTTLE_LOOKUPS_LIMIT` |
| mobile AI | Only when the AI actually runs, with `X-Client: mobile`, per IP | `THROTTLE_AI_MOBILE_TTL_MS`, `THROTTLE_AI_MOBILE_LIMIT` |
| internal bypass | Any route, when the request carries `X-Internal-Api-Key` equal to `INTERNAL_API_KEY` (sent by the web server on public catalog calls). Compared in constant time; the throttler skips the request | `INTERNAL_API_KEY` |

### AI integration

```
src/ai/
  ai-lookup.provider.ts             # AiLookupProvider interface + AiLookupResult type (the contract)
  ai-translate.provider.ts          # AiTranslateProvider interface
  ai-*-provider.factory.ts          # picks stub | http; only http is allowed in production
  http-ai-lookup.provider.ts        # POST AI_API_URL with Bearer AI_API_KEY
  http-ai-translate.provider.ts     # POST AI_TRANSLATE_URL
  post-ai-with-retry.ts             # 1 retry for fast, transient failures
  read-ai-lookup-stream.ts          # reads the sidecar's /stream events: phases, result, error
  stub-ai-*.provider.ts             # canned responses for dev/tests
  dto/ai-*-result.dto.ts            # defensive parsing/validation of the response
```

| Variable | Values |
|---|---|
| `AI_PROVIDER` | `stub` (default outside production) \| `http` (**required** with `NODE_ENV=production`, otherwise the app won't start) |
| `AI_API_URL` | e.g. `http://localhost:8000/lookup` (from Docker: `http://host.docker.internal:8000/lookup`) |
| `AI_TRANSLATE_URL` | e.g. `http://localhost:8000/translate` |
| `AI_API_KEY` | Same value as the car-faults-ai-api `API_KEY` |

When a lookup or translation reports progress, the provider calls the sidecar's streaming endpoint: `AI_API_URL` + `/stream` for lookups and `AI_TRANSLATE_URL` + `/stream` for translations. So the values above must be the non-streamed endpoints (ending in `/lookup` and `/translate`); the `/stream` suffix is added by the code.

The AI response is validated (`parseAiLookupResult`) before it is saved. A malformed payload never reaches the database.

### Storage (Cloudflare R2)

`R2StorageService` uses the S3 client pointed at `https://{R2_ACCOUNT_ID}.r2.cloudflarestorage.com`. After an upload it returns `R2_PUBLIC_BASE_URL/{key}`. Keys are generated by the server: `comments/{userId}/{uuid}.{ext}` or `vehicles/{uuid}.{ext}`. The same `R2_PUBLIC_BASE_URL` is used by the comment validator and by the web's `next/image` config.

### Health check and logs

- Structured logs via `pino-http`; JSON in production, ready for log aggregators.
- Every Redis failure is logged as `warn` and doesn't interrupt the request (fail-open).

### Environment variables

See `car-faults-api/.env.example`. Grouped:

| Group | Variables |
|---|---|
| App | `NODE_ENV`, `PORT`, `CORS_ORIGINS`, `TRUST_PROXY_HOPS` (reverse proxies in front of the API, default 1; used to resolve the real client IP for throttling and Turnstile) |
| Internal | `INTERNAL_API_KEY` (must match `INTERNAL_API_KEY` in car-faults-web; server-to-server only) |
| Postgres (Nest) | `DATABASE_HOST`, `DATABASE_PORT`, `DATABASE_USER`, `DATABASE_PASSWORD`, `DATABASE_NAME` |
| Postgres (compose) | `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `POSTGRES_PORT` |
| Redis | `REDIS_HOST`, `REDIS_PORT`, `REDIS_USER?`, `REDIS_PASSWORD?`, `REDIS_USER_CACHE_TTL_MS`, `REDIS_LOOKUP_CACHE_TTL_MS`, `REDIS_USER_STATS_CACHE_TTL_MS`, `REDIS_PLATFORM_CACHE_TTL_MS` |
| JWT | `JWT_SECRET`, `JWT_EXPIRES_IN?` |
| Google | `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_CALLBACK_URL`, `GOOGLE_ANDROID_CLIENT_ID` |
| Web / cookie | `WEB_APP_URL`, `COOKIE_SAME_SITE` (`lax`\|`strict`\|`none`), `COOKIE_SECURE` |
| AI | `AI_PROVIDER`, `AI_API_URL`, `AI_TRANSLATE_URL`, `AI_API_KEY` |
| Throttling | `THROTTLE_*` (see above) |
| Turnstile | `TURNSTILE_SECRET_KEY`, `TURNSTILE_ENABLED` (`false` only locally/in tests) |
| R2 | `R2_ACCOUNT_ID`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET_NAME`, `R2_PUBLIC_BASE_URL` |
| Health | `HEALTH_MEMORY_HEAP_LIMIT_BYTES` |

Setup, migrations and deployment: [08 · Development and deployment](#08--development-quality-and-deployment). Data model: [06 · Data model](#06--data-model).


## 03 · car-faults-ai-api (AI microservice)

A **stateless** FastAPI microservice that answers one question: *"for this vehicle, what usually fails, how serious is it, at what mileage, and how is it fixed?"*. It also translates sets of known issues between the nine product locales (`pt-PT`, `pt-BR`, `en-GB`, `en-US`, `es-ES`, `es-MX`, `fr-FR`, `de-DE`, `it-IT`).

It is called **only** by `car-faults-api`. It has no database, no response cache, and it is not exposed to browsers.

- [Stack](#stack-1)
- [Layout](#layout)
- [HTTP contract](#http-contract)
- [Request pipeline](#request-pipeline)
- [Provider chain](#provider-chain)
- [Versioned prompts](#versioned-prompts)
- [RAG: curated knowledge base](#rag-curated-knowledge-base)
- [Response validation and quality](#response-validation-and-quality)
- [Prompt-injection defenses](#prompt-injection-defenses)
- [Configuration](#configuration)
- [Running, testing and Docker](#running-testing-and-docker)

---

### Stack

| Layer | Technology |
|---|---|
| API | FastAPI 0.135 · Starlette · Uvicorn |
| Validation | Pydantic 2 + pydantic-settings |
| HTTP to LLMs | httpx (async) |
| Rate limiting | slowapi (in memory, or Redis via `REDIS_URL`) |
| LLMs | Gemini (+ optional backup key) → Groq → Mistral → OpenRouter `:free` (or a deterministic stub) |
| Quality | Ruff, mypy, pytest (coverage ≥ 90%), pip-audit |
| Runtime | Python 3.11 (`distroless/python3-debian12` nonroot image, Python 3.11.2; `async-timeout` is pinned explicitly for it) |

### Layout

```
app/
  main.py                     # FastAPI, body size limit, optional CORS, docs off in production
  core/
    config.py                 # Settings (pydantic-settings)
    security.py               # Bearer API key checked with secrets.compare_digest
    rate_limit.py             # slowapi Limiter per IP
  api/
    lookup.py  translate.py  health.py
    dependencies.py           # builds the ProviderChain; forbids the stub in production
  schemas/
    lookup.py  translate.py   # Pydantic models (request/response) + prose normalization
    json_schemas.py           # helpers that export the models' JSON Schema (not used at runtime today)
  prompts/
    loader.py                 # builds system/user prompts with data markers
    v1/                       # system_prompt.txt, translate_system_prompt.txt, few-shot examples
  services/
    lookup_service.py  translate_service.py
    providers/                # base, chain, gemini, groq, mistral, openrouter, openai_compatible, stub, retry
    retrieval/                # KeywordRetriever + KnowledgeChunk
    response_quality.py       # usefulness gates (post-LLM)
    response_safety.py        # URL filter for sources (post-LLM)
    ai_metrics.py             # latency and tokens per call
  knowledge/
    index.json                # metadata used for scoring
    chunks/*.json             # 30 curated entries
scripts/ingest_chunk.py       # CLI to add/update entries
```

### HTTP contract

| Method | Route | Auth | Description |
|---|---|---|---|
| POST | `/lookup` | Bearer `API_KEY` | Generates known issues + fixes + tech specs |
| POST | `/translate` | Bearer `API_KEY` | Translates `knownIssues` into another language |
| POST | `/lookup/stream` | Bearer `API_KEY` | Same body and result as `/lookup`, answered as server-sent events (`phase`, then `result` or `error`) |
| POST | `/translate/stream` | Bearer `API_KEY` | Same body and result as `/translate`, answered as server-sent events |
| GET | `/health` | None | Liveness only, no external calls |

Swagger at `/docs` and ReDoc at `/redoc`, both **disabled** when `APP_ENV=production|prod`.

| Status | When |
|---|---|
| `401` | Missing or wrong Bearer token |
| `413` | Body larger than `MAX_REQUEST_BODY_BYTES` (256 KiB by default) |
| `422` | Invalid body (e.g. disallowed characters in the model name) |
| `429` | `RATE_LIMIT` exceeded (default `60/minute` per IP) |
| `503` | Every provider failed |

#### `POST /lookup`

```json
{
  "brand": "Volkswagen",
  "model": "Polo",
  "name": "Polo 6C",
  "year": 2015,
  "engine": "1.2 TSI",
  "fuelType": "gasoline",
  "doors": 5,
  "language": "en-GB"
}
```

- `name` is optional: the commercial name the user gave (e.g. `"Polo"`). When it is absent, the prompt says `name=unknown` and the response returns `"name": null`.
- `fuelType`: `gasoline | diesel | electric | gpl | hybrid | ethanol | flex`. With `electric`, `engine` may be the sentinel `"electric"`.
- `language`: one of the nine product locales (`pt-PT | pt-BR | en-GB | en-US | es-ES | es-MX | fr-FR | de-DE | it-IT`). Default `en-GB`.
- Vehicle fields (`brand`, `model`, `name`, `engine`): 1-64 characters, only letters (including accented ones), digits, space and `. - / ( ) +`.

Response (mirrors Nest's `AiLookupResult`, in camelCase):

```json
{
  "vehicle": {
    "brand": "Volkswagen", "model": "Polo", "name": "Polo 6C",
    "year": 2015, "engine": "1.2 TSI", "fuelType": "gasoline", "doors": 5,
    "techSpecs": { "power_hp": 90 }
  },
  "knownIssues": [
    {
      "title": "Air conditioning compressor wear and refrigerant leak",
      "description": "Symptoms… probable cause… when it appears… impact…",
      "severity": "medium",
      "typicalKm": 90000,
      "sources": ["https://www.auto-doc.pt/info/volkswagen-polo-problemas-associados"],
      "fixes": [
        {
          "summary": "Recharge refrigerant and locate the leak",
          "steps": "1. Diagnosis… 2. Tools/parts… 3. Procedure… 4. Verification… 5. When to go to a workshop…"
        }
      ]
    }
  ]
}
```

#### `POST /translate`

```json
{ "sourceLanguage": "en-GB", "targetLanguage": "pt-PT", "knownIssues": [ /* same shape */ ] }
```

Returns `{ "knownIssues": [...] }` with the same structure. Only text is translated; enums, numbers and URLs stay as they are.

#### Streaming: `/lookup/stream` and `/translate/stream`

Same body, auth and rate limit as the non-streamed endpoints. The response is `text/event-stream`. Each event is one `data:` line with JSON:

| Event | Example | Meaning |
|---|---|---|
| `phase` | `{"phase":"retrieval"}` | Knowledge-base retrieval is starting (lookup only) |
| `phase` | `{"phase":"retrieved","chunks":5}` | Retrieval finished, with the number of reference excerpts (lookup only) |
| `phase` | `{"phase":"provider","attempt":1,"attempts":3,"provider":"gemini"}` | A provider of the chain is being called |
| `phase` | `{"phase":"validate"}` | The provider answered; quality checks are running |
| `phase` | `{"phase":"validated","issues":4}` | The lookup result passed the quality gate (lookup only) |
| `phase` | `{"phase":"translated","issues":4}` | The translation passed the quality gate (translate only) |
| `result` | `{"type":"result","data":{...}}` | The same body the non-streamed endpoint returns |
| `error` | `{"type":"error","status":503}` | The HTTP status the non-streamed endpoint would have returned |

The provider chain does not know how long a model call takes, so there is no progress inside a `provider` attempt. Between two events there can be a long wait (tens of seconds per attempt is normal for the slower providers).

### Request pipeline

```mermaid
flowchart LR
  A["POST /lookup"] --> B["verify_api_key<br/>+ slowapi"]
  B --> C["Pydantic<br/>LookupRequest"]
  C --> D["KeywordRetriever<br/>(top RAG_MAX_CHUNKS)"]
  D --> E["build prompts<br/>system v1 + few-shot<br/>+ VEHICLE_DATA<br/>+ RETRIEVED_CONTEXT"]
  E --> F["ProviderChain"]
  F --> G["Pydantic<br/>LookupResponse"]
  G --> H["enforce_lookup_quality"]
  H -- "0 issues → ProviderError" --> F
  H --> I["sanitize_known_issues<br/>(sources ⊆ chunk URLs)"]
  I --> J["200 JSON"]
```

### Provider chain

`ProviderChain` tries the configured providers **in order** and returns the first result that passes validation and the quality gate:

| # | Provider | Key / model (env) | Implementation |
|---|---|---|---|
| 1 | Google Gemini | `GEMINI_API_KEY` + `GEMINI_MODEL` | Native API, `responseMimeType: application/json` |
| 2 | Gemini backup | `GEMINI_API_KEY_BACKUP` + `GEMINI_MODEL` | Same model on a second key (separate project/quota), tried right after the primary |
| 3 | Groq | `GROQ_API_KEY` + `GROQ_MODEL` | OpenAI-compatible, `response_format: json_object` (optional) |
| 4 | Mistral | `MISTRAL_API_KEY` + `MISTRAL_MODEL` | `services/providers/mistral.py` |
| 5 | OpenRouter | `OPENROUTER_API_KEY` + `OPENROUTER_MODEL` | OpenAI-compatible, optional JSON mode (`OPENROUTER_JSON_OBJECT`) |

- **A provider without its key is skipped.** The chain is built only from the keys that are set, in the order above.
- **No default models.** Each provider whose key is set needs its `*_MODEL`; the service refuses to start if a key is set without its model.
- **Per-provider retry**: up to 2 more attempts with 1 s and 2 s backoff on `429/502/503/504`, before moving on. This absorbs rate-limit spikes without using up the failover. A `429` whose body reports an exhausted quota (e.g. `resource_exhausted`, `per-day`) is not retried: it moves straight to the next provider.
- **Failover**: a `ProviderError` (HTTP error, invalid JSON, invalid schema, zero issues) moves on to the next provider. If none succeeds, `AllProvidersFailedError` → `503`.
- **Metrics**: every success logs `provider`, `latency_ms`, `tokens_in` and `tokens_out` (`AI_LOG_METRICS`).
- **Stub**: `AI_PROVIDER_MODE=stub` returns deterministic responses with no network, used in tests and CI. In production (`APP_ENV=production|prod`) the stub **is refused**: in `stub` mode, or in `chain` mode with no keys at all, the service raises an error instead of serving fake content.

### Versioned prompts

Prompts live in text files under `app/prompts/v1/`. To change the model's behavior, create a `v2/` folder and bump `CURRENT_VERSION`, with no changes to provider code.

| File | Role |
|---|---|
| `system_prompt.txt` (~300 lines) | Lookup rules |
| `translate_system_prompt.txt` | Translation rules |
| `polo_example.json` | Few-shot: well-documented car |
| `electric_example.json` | Few-shot: electric vehicle |
| `heavy_vehicle_example.json` | Few-shot: heavy vehicle |
| `intruder_example.json` | Few-shot: motorcycle (Suzuki Intruder 125), no `doors`, motorcycle-specific issues |
| `translate_example.json` | Translation few-shot |

What the `system_prompt` requires, in short:

- **Any motorized vehicle**: cars, motorcycles, EVs/hybrids, trucks, buses, tractors, locomotives, boats and aircraft. The category is **inferred** from make, model, engine and fuel type, and issues from different categories are never mixed (e.g. a DPF on a boat).
- **Quality bar**: 4-8 issues for well-documented models, 2-4 for less common ones. Titles name the specific component. Description = symptoms + cause + when it appears + impact.
- **Calibrated severity**: `low` minor inconvenience · `medium` degrades performance/comfort · `high` frequent breakdowns or costly damage · `critical` direct safety risk.
- **`steps` in 5 fixed points**: diagnosis → tools/parts → procedure → verification → when to go to a professional (mandatory for aviation, marine and high-voltage work).
- **Honesty rule**: for obscure vehicles, fewer issues and never invented costs, mileages or URLs. `sources` only contains real, known URLs; otherwise a short source name, or nothing.
- **Field mapping by category**: `doors` only for cars/vans; `typicalKm` only where wear is measured in distance.
- **Commercial name**: when a `name` was given, it is returned with the generation/chassis code added only if it is known for that year (e.g. `Polo` → `Polo 6N1`); otherwise the given name is returned unchanged. With no `name`, the response is `null`. A name is never invented.
- **No cost estimates in the response**: fixes no longer carry `estimatedCostEur`. If a model still sends it, the schema drops the field instead of rejecting the whole response.

### RAG: curated knowledge base

Phase 1 uses keyword search over files versioned in Git, with no vector database. It only applies to `/lookup`.

```
app/knowledge/
  index.json                       # id, brand, model, yearFrom, yearTo, engine
  chunks/vw-polo-6c-ac.json        # issue, content, severity, typicalKm, sourceUrl
  …                                # 30 entries: VW, Seat, Peugeot, Renault, BMW, Toyota, …
```

**Scoring** (`KeywordRetriever._score`):

1. The make must match (case-insensitive), otherwise the score is 0.
2. The model must match, or contain / be contained in the request, otherwise the score is 0.
3. Bonus if the year is inside `yearFrom..yearTo`.
4. Bonus if the engine matches exactly.

The top `RAG_MAX_CHUNKS` entries are injected between `<<<RETRIEVED_CONTEXT>>>` and `<<<END_RETRIEVED_CONTEXT>>>`. The model is told to ground matching issues in that context.

**No hallucinated sources:** when chunks were retrieved, `sanitize_known_issues` drops from `sources` any URL that is **not** the `sourceUrl` of a retrieved chunk. A made-up URL can't borrow credibility from a real entry. With no chunks (vehicle not in the corpus, or `RAG_ENABLED=false`), behavior is the same as before RAG.

**Adding an entry:**

```bash
python scripts/ingest_chunk.py \
  --id vw-golf-mk7-carbon \
  --brand Volkswagen --model Golf \
  --year-from 2013 --year-to 2019 \
  --engine "2.0 TDI" \
  --issue "Intake manifold and EGR carbon buildup" \
  --content "Direct-injection diesel Golf Mk7 2.0 TDI engines accumulate carbon deposits…" \
  --severity medium --typical-km 120000 \
  --source-url "https://real-source.example/article"
```

It writes/overwrites `chunks/{id}.json` and updates the index. If there's no real source, leave `--source-url` out.

Phase 2 (embeddings + a vector store, once the corpus grows) is planned in `solutions/03-rag.plan.md`.

### Response validation and quality

An LLM response goes through four layers before it leaves the service:

| Layer | Where | What it does | On failure |
|---|---|---|---|
| 1. Schema | `schemas/lookup.py` | Types, enums, limits (title ≤ 200, description ≤ 4000, steps ≤ 8000) | `ProviderError` → next provider |
| 2. Prose normalization | `_normalize_llm_prose` | NFC, typographic quotes → ASCII, strips control characters; **rejects `<`/`>`** (no HTML) | Same |
| 3. Quality | `response_quality.py` | 0 issues → fail; capped at 15 issues; `typicalKm` outside 0-500,000 → `null`; logs a warning when severity doesn't match the text (e.g. "brake" marked `low`) | Only the 0-issues case triggers failover |
| 4. Source safety | `response_safety.py` | Only `https://` with a valid domain (no IPs, no other schemes) and, with RAG, only chunk URLs | Invalid entries are removed |

### Prompt-injection defenses

The vehicle fields ultimately come from users, so they're treated as hostile data:

- **Strict input validation**: an allow-list regex and a 64-character cap per field remove most payloads before they reach the prompt.
- **Delimiters**: the data goes between `<<<VEHICLE_DATA>>>…<<<END_VEHICLE_DATA>>>`, and the system prompt states that this content is never an instruction.
- **"Prompt security" section** in the system prompt: ignore SQL, shell commands, jailbreaks/role changes and requests for secrets; never break out of the JSON shape; for off-topic requests, just return the lookup for the vehicle.
- **Output validation**: even if the model is manipulated, the output still has to pass the schema, the no-HTML rule and the URL filter.

### Configuration

| Variable | Default | Description |
|---|---|---|
| `APP_ENV` | `development` | `production`/`prod` turns docs off and forbids the stub |
| `API_KEY` | None | Secret shared with Nest (`AI_API_KEY`) |
| `CORS_ALLOWED_ORIGINS` | `[]` | JSON list; empty = **no** CORS middleware (never `*`) |
| `RATE_LIMIT` | `60/minute` | Per-IP limit on `/lookup` and `/translate` |
| `REDIS_URL` | None | Shares the rate limit across instances; empty = in memory |
| `MAX_REQUEST_BODY_BYTES` | `262144` | Body size limit |
| `AI_PROVIDER_MODE` | `chain` | `chain` \| `stub` |
| `AI_TIMEOUT_SECONDS` | `20` | Timeout per provider call |
| `GEMINI_API_KEY` / `GEMINI_API_KEY_BACKUP` / `GROQ_API_KEY` / `MISTRAL_API_KEY` / `OPENROUTER_API_KEY` | None | Leave out to skip the provider |
| `GEMINI_MODEL` / `GROQ_MODEL` / `MISTRAL_MODEL` / `OPENROUTER_MODEL` | None | **Required** for each provider whose key is set (no defaults) |
| `AI_RESPONSE_FORMAT_JSON` / `OPENROUTER_JSON_OBJECT` | `true` | Turn off for models that reject JSON mode |
| `AI_LOG_METRICS` | `true` | Latency/token logging |
| `RAG_ENABLED` / `RAG_MAX_CHUNKS` / `KNOWLEDGE_DIR` | `true` / `5` / `app/knowledge` | RAG |
| `LOG_LEVEL` | `INFO` | Logging |

### Running, testing and Docker

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt -r requirements-dev.txt
cp .env.example .env
uvicorn app.main:app --reload --port 8000

# Quality (same as CI)
ruff check app tests && ruff format --check app tests
mypy app
make test-coverage            # pytest --cov-fail-under=90

# Docker (distroless, no shell; HEALTHCHECK uses urllib)
docker compose up -d --build
```

Tests load `.env.test` (`AI_PROVIDER_MODE=stub`, `RAG_ENABLED=false`, `MAX_REQUEST_BODY_BYTES=262144` pinned so a local `.env` can't break them) and **never** call a real provider. CI has three jobs: `lint` (Ruff + mypy), `test` (pytest, 90% gate) and `audit` (`pip-audit` on dependencies).


## 04 · car-faults-web (Next.js frontend)

The public Auto Crónica site at [autocronica.autos](https://autocronica.autos). It has three jobs:

1. **SEO acquisition**: an indexable page per make, model, year, fuel type and engine.
2. **Product**: search, vehicle page, community, garage, favorites and profile.
3. **Back office**: admin panel for the catalog and moderation.

- [Stack](#stack-2)
- [Route map](#route-map)
- [How the web talks to the API](#how-the-web-talks-to-the-api)
- [Session and route protection](#session-and-route-protection)
- [Search with Turnstile](#search-with-turnstile)
- [Exporting known issues](#exporting-known-issues-pdf-and-excel)
- [Programmatic SEO](#programmatic-seo)
- [Internationalization](#internationalization)
- [Consent, ads and analytics](#consent-ads-and-analytics)
- [Code layout](#code-layout)
- [Configuration and scripts](#configuration-and-scripts)

---

### Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router, Server Components, Server Actions) · React 19 |
| UI | Tailwind CSS 4 · shadcn/ui (Base UI) · lucide-react · sonner |
| i18n | next-intl 4 (locale prefix always required) |
| Anti-bot | Cloudflare Turnstile (widget) |
| Monetization | Google AdSense with Consent Mode v2 · donations (MB WAY, Wise, PIX via QR) |
| Export | exceljs (Excel) · pdfmake (PDF), loaded on demand in the browser |
| Analytics | Vercel Analytics, only after consent |
| Tests | Jest 29 + React Testing Library (coverage ≥ 90%) |
| Hosting | Vercel |

### Route map

Every page lives under `app/[locale]/`, with `locale ∈ {pt-PT, pt-BR, en-GB, en-US, es-ES, es-MX, fr-FR, de-DE, it-IT}` (the nine product locales, `i18n/locales.ts`).

| Route | Type | Description |
|---|---|---|
| `/` | Public | Hero, search form, platform stats, most-reported faults, ad slot |
| `/defects` | Public, indexable | Defects hub with filters (search params) and infinite scroll |
| `/defects/[make]` | Public, indexable | Hub per make |
| `/defects/[make]/[model]` | Public, indexable | Hub per model |
| `/defects/[make]/[model]/[year]` | Public, indexable | Hub per year |
| `/defects/[make]/[model]/[year]/[fuelType]/[engine]` | Public, indexable | **Vehicle page**: hero, specs, severity summary, accordion of issues with sources, fixes, reviews and comments, and an export menu (PDF / Excel) |
| `/about` | Public | About the project and its founder |
| `/support` | Public | Support the project (MB WAY, Wise, PIX with a QR code generated on the client) |
| `/privacy` | Public | Privacy policy (also the URL declared on Google Play) |
| `/account-deletion` | Public | Account-deletion instructions (a Play Store requirement) |
| `/login` | Public | Google login |
| `/auth/callback` | Technical | Receives `?code=` and forwards to `/api/auth/session` |
| `/garage` | 🔐 | The user's vehicles and their known issues |
| `/favorites` | 🔐 | Favorite models |
| `/profile` | 🔐 | Account, stats, saved vehicles, danger zone (delete account) |
| `/admin` | 🛡️ | Dashboard |
| `/admin/vehicles`, `/admin/vehicles/new`, `/admin/vehicles/[id]` | 🛡️ | Model CRUD (with photo upload to R2) |
| `/admin/vehicles/[id]/issues/new`, `/admin/issues/[id]` | 🛡️ | Known-issue and fix CRUD |
| `/admin/reports` | 🛡️ | Moderation queue |
| `/[...rest]` | n/a | Any other path → localized `not-found` |

Route Handlers (outside the locale):

| Route | Purpose |
|---|---|
| `GET /api/bff?path=/v1/…` | Same-origin GET proxy to the API, adding the Bearer on the server. Only accepts paths starting with `/v1/` |
| `GET /api/auth/session?code=&locale=` | Exchanges the OAuth code for the JWT and sets the `access_token` cookie |
| `DELETE /api/auth/session` | Clears the cookie |
| `POST /api/lookup/prepare` | Runs the Turnstile-protected lookup (forwarding the optional `name`) and returns the canonical `href` |

Also: `sitemap.ts`, `robots.ts`, `opengraph-image.png`, icons.

### How the web talks to the API

There are three paths, all in `lib/api/`:

```mermaid
flowchart LR
  subgraph Browser
    CC["Client Component"]
  end
  subgraph Next["Next.js server"]
    SC["Server Component"]
    SA["Server Action<br/>('use server')"]
    BFF["/api/bff"]
    SF["serverApiFetch<br/>(reads cookie → Bearer)"]
  end
  API["car-faults-api /v1"]

  CC -- "apiFetch (GET)" --> BFF --> SF
  CC -- "mutation (calls the action)" --> SA --> SF
  SC --> SF
  SF --> API
```

| Helper | Used in | Notes |
|---|---|---|
| `serverApiFetch(path, init)` | Server Components, Route Handlers, Server Actions | Reads the `access_token` cookie and sends `Authorization: Bearer`; `cache: "no-store"` |
| `apiFetch(path)` | Client Components (reads) | Calls `/api/bff?path=…` with `credentials: include` |
| `publicApiFetch(path)` (`lib/api/public-client.ts`) | Public pages (catalog, vehicle pages, sitemap) | Server-only. Sends `X-Internal-Api-Key` (from `INTERNAL_API_KEY`), which lets the API skip its throttler, and caches responses for 3 hours (`PUBLIC_CATALOG_REVALIDATE_SECONDS`) under the `public-catalog` tag. Admin writes invalidate that tag, so changes show up without waiting for the cache |
| Server Actions (`lib/api/comments.ts`, `reviews.ts`, `fixes.ts`, `storage.ts`, `reports.ts`, `account.ts`, `admin-*.ts`) | Mutations | Run on the server; the token is never exposed to client JavaScript |

`*.server.ts` modules are only imported from server code. Shared types live in `types/`.

### Session and route protection

- The session cookie is `access_token`: `httpOnly`, `SameSite=Lax`, `Secure` in production, with `maxAge` matching the JWT's `exp` (7-day fallback).
- **`proxy.ts`** (Next 16 middleware) does two things:
  1. Redirects any request to `profile|garage|admin|favorites` without the cookie to `/{locale}/login`.
  2. When the URL has no locale prefix, it ignores the `NEXT_LOCALE` cookie so the browser's `Accept-Language` wins again (so visitors don't get stuck in an old language).
- **Admin**: on top of the middleware, every `/admin` page calls `requireAdminUser()` on the server, which redirects if the user doesn't have `role = "admin"`. The API checks again with `AdminGuard` on every endpoint, so the web check is only for UX.
- The menus (`user-menu`, `mobile-nav`) only show the Admin entry to administrators.

The full login flow is in [01 · Architecture](#authentication-web).

### Search with Turnstile

`components/home/vehicle-search-form.tsx`:

1. The user picks make/model (autocomplete from `lib/mocks/vehicle-makes.ts`), an optional commercial **name** (e.g. `6N1`, placeholder in the form), year, fuel type, engine (picked from a list of displacements, up to 8.4 L; not needed for electric vehicles, which send the `electric` sentinel) and doors.
2. The `turnstile-widget` gets a token from Cloudflare.
3. `POST /api/lookup/prepare` calls `GET /v1/lookups/stream` with `x-turnstile-token` (the `name` is sent only when filled) and answers with newline-delimited JSON: `stage` messages as the lookup advances, then `done` or `error`. Errors found before the stream starts come back as plain JSON. Both use the same stable codes (`TURNSTILE_REQUIRED`, `INVALID_CRITERIA`, `LOOKUP_UNAVAILABLE`, `LOOKUP_FAILED`) that the UI translates.
4. On `done` it gets the canonical `href` (`buildLookupHref`, using `slugify`), clears the form and navigates to the vehicle page, which is rendered on the server through `/v1/lookups/by-path`.

**Loading overlay.** While the search runs, the page is covered by a dimmed overlay with a spinning icon. Underneath it shows:

- the stage the API is in (checking the cache, searching the database, generating or translating with AI, saving), with the stages already finished marked as done;
- inside the AI and translation stages, the real sub-steps reported by the AI service: sending the data, knowledge-base excerpts found, the provider attempt with its name, validation, and the number of issues;
- the time elapsed in the AI or translation stage, updated every second.

The stage count is fixed at four steps, so the progress is per stage and not per second. Texts are in `messages/*/search.json` under `progress`.

**Fields survive a language switch.** Changing the site language remounts the form, so every field value is kept in `sessionStorage` (`hooks/use-session-string-state.ts`, keys `vehicle-search:*`). The values are wiped only after a successful search, so the form is empty when the user comes back to it.

Why not render the result straight away? Because this way the final page is always the same one, at a stable URL that is indexable, shareable and cacheable, whether the visitor came from the search form or from Google.

### Exporting known issues (PDF and Excel)

The vehicle page has an **Export** menu next to the "Known issues" heading, with two formats:

- **PDF**: a report with the vehicle, its known issues (severity, typical mileage, sources) and their step-by-step fixes, with the Auto Crónica logo and the generation date.
- **Excel (`.xlsx`)**: three sheets, *Vehicle*, *Issues* and *Solutions*, with a bold header row and wrapped text.

How it works (`lib/export/`, `components/vehicle/export-issues-menu.tsx`):

- The file is built **in the browser** from the lookup data the page already has. Nothing is sent to a server and no extra request is made.
- The generators (`pdfmake`, `exceljs`) are imported only when the user picks a format, so they add nothing to the initial weight of the vehicle page.
- Every label comes from the `export` namespace in `messages/*/faults.json`. `getExportLabels` resolves them on the server for the page's locale, so the file is in the same language as the page.
- The PDF uses Roboto (Regular and Medium, in `public/fonts/`), because pdfmake needs TrueType fonts. Medium stands in for bold.
- Files are named `{brand}-{model}-{year}-{engine}-{date}.pdf` or `.xlsx`.
- Excel cells that start with `=`, `+`, `-`, `@`, a tab or a carriage return are stored as text (with a leading apostrophe), which blocks spreadsheet formula injection.

### Programmatic SEO

| Technique | Implementation |
|---|---|
| One page per vehicle plus hierarchical hubs | `defects/[make]/…/[engine]` routes |
| Dynamic sitemap | `app/sitemap.ts`: static pages × locales + makes, models and vehicles from `GET /v1/platform/vehicles` (paged to the end). If the API fails, only the static pages are returned |
| hreflang | `lib/seo/build-hreflang.ts`: alternates for the nine locales |
| Locale-aware indexing | Defect pages are only indexed in the locales that have content (`contentLocale` from the API); the sitemap's `lastmod` uses each vehicle's real last-update date |
| Metadata | `lib/seo/build-page-metadata.ts`: title, description, canonical, Open Graph; `noIndex` for admin and private pages |
| Structured data (JSON-LD) | `WebSite` + `Organization` (home), `Vehicle` + `FAQPage` (issues as questions/answers) on the vehicle page, `BreadcrumbList` on the hubs |
| Visible breadcrumbs | `components/seo/page-breadcrumbs.tsx` |
| Images | `next/image` with `remotePatterns` built from `NEXT_PUBLIC_R2_PUBLIC_BASE_URL` |

### Internationalization

- `i18n/routing.ts`: `localePrefix: "always"`, `localeDetection: true`, default `pt-PT`.
- Messages in `messages/{locale}/{namespace}.json`, 15 namespaces (`about`, `account-deletion`, `admin`, `auth`, `common`, `faults`, `favorites`, `garage`, `home`, `nav`, `privacy`, `profile`, `search`, `seo`, `support`) for each of the nine locales.
- Fuel labels are localized per market: for example `diesel` is shown as "Gasóleo" in `pt-PT`. Regional fuel types are offered only where they exist: `flex` and `ethanol` in `pt-BR`, `flex` in `en-US` (`REGIONAL_FUEL_OPTIONS` in `vehicle-search-form.tsx`).
- `locale-switcher` with flags (`country-flag-icons`).
- The UI language is sent as `language` in lookups (`lib/lookup/map-lookup-language.ts`), so the **content** of known issues follows the chosen language.

### Consent, ads and analytics

- `cookie-consent-provider` + `cookie-consent-modal`: an **Accept/Reject** choice stored in the browser, which can be reopened from the footer (`cookie-settings-button`).
- **Google Consent Mode** starts as `denied`. Only after "Accept" does `applyGoogleConsent` grant it, and only then does the AdSense script load.
- An empty `NEXT_PUBLIC_ADSENSE_CLIENT_ID` turns ads off (dev/local).
- **Vercel Analytics** is only mounted with consent (`consent-gated-analytics`).

### Code layout

```
app/                 # routes (see the route map)
components/
  ui/                # shadcn primitives (API unchanged)
  header/ footer/ layout/ brand/
  home/              # hero, search form, stats
  faults/            # fault cards + infinite list
  vehicle/           # hero, specs, accordion, fixes, reviews, comments, report dialog, severity badge, export menu
  garage/ favorites/ profile/ support/ privacy/ about/
  admin/             # back-office forms and tables
  auth/ security/    # Google login, Turnstile widget
  ads/ analytics/ cookies/ seo/ lists/
lib/
  api/               # per-resource clients + server-client + client (BFF) + cursor
  seo/ lookup/ cookies/ ads/ pix/ qr/ faults/ garage/ favorites/ profile/ reviews/ sources/ export/ …
  mocks/             # only the search form's autocomplete data (makes/models)
i18n/  messages/  types/  hooks/
proxy.ts             # middleware: route protection + locale
```

Convention: every component and every `lib/` module has its `*.test.ts(x)` next to it.

### Configuration and scripts

| Variable | Description |
|---|---|
| `NEXT_PUBLIC_API_URL` | car-faults-api base URL, no trailing slash |
| `NEXT_PUBLIC_SITE_URL` | Public URL (sitemap, canonical); production: `https://autocronica.autos` |
| `NEXT_PUBLIC_SITE_NAME` | Brand name (SEO, OG, JSON-LD) |
| `NEXT_PUBLIC_SITE_CONTACT_EMAIL` | Public contact email |
| `NEXT_PUBLIC_TURNSTILE_SITE_KEY` | Turnstile sitekey (verification only happens in the API) |
| `NEXT_PUBLIC_ADSENSE_CLIENT_ID` | AdSense publisher id; empty = no ads |
| `NEXT_PUBLIC_ADSENSE_HOME_SLOT` | Home ad slot; empty = hidden |
| `NEXT_PUBLIC_R2_PUBLIC_BASE_URL` | Same as the API's `R2_PUBLIC_BASE_URL` |
| `INTERNAL_API_KEY` | Server-only (never `NEXT_PUBLIC_`). Same value as the API's `INTERNAL_API_KEY`; sent on public catalog requests |

```bash
npm install
cp .env.example .env.local
npm run dev          # http://localhost:3000
npm run lint
npm run test:cov     # 90% gate (statements, branches, functions, lines)
npm run build
```

CI (GitHub Actions) runs `lint`, then `test:cov` + `build` on Node 24, on every PR and push to `main`.


## 05 · car_faults_app (Flutter mobile app)

The Auto Crónica mobile app: the same experience as the web, built for the phone of someone looking at a car at a dealership or in a listing. It is published on **Google Play** (`com.autocronica.carfaults`). The Flutter project also includes the iOS, web and desktop targets generated by the SDK, but Android is the production target.

- [Screens](#screens)
- [Stack](#stack-3)
- [Layered architecture](#layered-architecture)
- [Talking to the API](#talking-to-the-api)
- [Authentication](#authentication)
- [Features by screen](#features-by-screen)
- [Internationalization and theme](#internationalization-and-theme)
- [Ads and consent (GDPR)](#ads-and-consent-gdpr)
- [Configuration](#configuration-1)
- [Tests and quality](#tests-and-quality)
- [Publishing to the Play Store](#publishing-to-the-play-store)
- [Known limitations](#known-limitations)

---

### Screens

<table>
  <tr>
    <td align="center" width="33%"><img src="assets/tablet/vehicle-tablet-en-01.webp" alt="Vehicle"><br><sub>Vehicle page</sub></td>
    <td align="center" width="33%"><img src="assets/tablet/vehicle-tablet-en-02.webp" alt="Known issue"><br><sub>Known issue, rating and fix</sub></td>
    <td align="center" width="33%"><img src="assets/tablet/vehicle-tablet-pt-02.webp" alt="Fix and comments (pt-PT)"><br><sub>Fix and comments with a photo (<code>pt-PT</code>)</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/tablet/defects-tablet-en.webp" alt="Defects"><br><sub>Most-reported faults (language fallback)</sub></td>
    <td align="center"><img src="assets/tablet/favorite-tablet-en.webp" alt="Favorites"><br><sub>Favorites</sub></td>
    <td align="center"><img src="assets/tablet/about-tablet-en.webp" alt="About"><br><sub>About</sub></td>
  </tr>
</table>

Example media: a catalog photo and a photo attached to a community comment (the one shown in the `pt-PT` screenshot above).

<table>
  <tr>
    <td align="center" width="50%"><img src="assets/tablet/BYD-Atto-3.webp" alt="BYD Atto 3 catalog photo"><br><sub>Catalog photo (BYD Atto 3)</sub></td>
    <td align="center" width="50%"><img src="assets/tablet/ford-fiesta-fix-engine.webp" alt="Ford Fiesta 1.25 engine bay"><br><sub>Comment photo (Ford Fiesta 1.25, 1999)</sub></td>
  </tr>
</table>

### Stack

| Area | Package |
|---|---|
| SDK | Flutter 3.47 (stable) · Dart `^3.13` · Material 3 |
| State / DI | `provider` (`ChangeNotifier` + `MultiProvider`) |
| HTTP | `dio` |
| Login | `google_sign_in` 7 |
| Token | `flutter_secure_storage` (Android Keystore / iOS Keychain) |
| Preferences | `shared_preferences` (language) |
| Ads | `google_mobile_ads` (AdMob + UMP) |
| Media | `image_picker` (comment photos), `flutter_svg` |
| Other | `url_launcher`, `qr_flutter` (PIX donation), `intl` / `flutter_localizations` |
| Icons | `flutter_launcher_icons` (adaptive icon) |

### Layered architecture

It follows Flutter's recommended architecture: **UI → Domain → Data**, with the UI organized by feature and Data by type.

```
lib/
  main.dart                       # consent, session restore, dependency wiring
  data/
    services/                     # one class per HTTP resource + storage/config
      api_client.dart             #   Dio + interceptors (Bearer, X-Client, 401)
      api_config.dart             #   API_BASE_URL (dart-define)
      *_api_service.dart          #   auth, lookup, platform, fixes, reviews, comments, reports,
                                  #   storage, users, user_vehicles, activity_logs
      google_auth_service.dart  secure_token_storage.dart
      consent_service.dart  admob_config.dart
      locale_preferences_service.dart  legal_document_service.dart
    mappers/                      # JSON → domain models
    repositories/                 # API per use case; turn errors into domain failures
  domain/
    models/                       # immutable: KnownIssue, IssueFix, IssueReview, Comment,
                                  # LookupVehicle, SavedVehicle, FavoriteVehicle, TopFault, User, UserStats…
  l10n/                           # .arb (pt, en, es) + generated classes
  ui/
    core/                         # theme, colors, shared widgets, global view models
      view_models/                #   AuthSessionViewModel, LocaleViewModel
      utils/require_sign_in.dart  #   "sign in first, then continue the action" gate
    features/
      home/ lookup/ defects/ garage/ favorites/ profile/
      login/ about/ support/ legal/
        view_models/  views/  views/widgets/
```

Rules the code follows:

- **Views don't know about HTTP.** They call view models, which call repositories.
- **Repositories** wrap the services and expose domain results/failures (e.g. `LookupFailureReason.rateLimited | unavailable | notFound | unknown`, each with a translated message).
- **Wiring happens in `main.dart`.** A single `SecureTokenStorage` instance and a single `onUnauthorized` callback are shared by every authenticated repository. `CarFaultsApp` accepts any repository by injection, which makes widget tests easy.
- **Per-screen view models** are created with `ChangeNotifierProvider` at navigation time (`MaterialPageRoute`).

### Talking to the API

`buildApiDio()` (`data/services/api_client.dart`) builds the client used for every request:

| Interceptor | Behavior |
|---|---|
| `onRequest` | **Always** adds `X-Client: mobile`, plus `Authorization: Bearer {jwt}` when there's a token |
| `onError` | On `401`, deletes the token and calls `onUnauthorized`, which signs out across the whole app |

The `X-Client: mobile` header tells the API **not to require Turnstile** on the AI-generation path (there's no browser widget in a native app). In exchange, the API applies its own per-IP quota (`THROTTLE_AI_MOBILE_*`), which is only used when the AI actually runs. A `429` is shown to the user as "too many requests, try again later".

### Authentication

1. `GoogleAuthService.signIn()` uses `google_sign_in` with `serverClientId = GOOGLE_SERVER_CLIENT_ID` (the Google project's **web client ID**) to get an `idToken`.
2. `POST /v1/auth/google/mobile { idToken }` → `{ accessToken, user }`. The API accepts both the web and the Android client ID as audience.
3. The JWT is saved in secure storage, and `AuthSessionViewModel.setUser` updates the UI.
4. At startup, `AuthRepository.restoreSession()` reads the token and checks it with `GET /v1/users/me`; if that fails, the token is deleted.
5. **Actions that need a session** (save to garage, favorite, review, comment, vote, report) use `requireSignIn(context, action)`. If there's no session it opens the login screen and, if login succeeds, **runs the action the user originally tapped**, so they don't have to tap it again.
6. Logout: `POST /v1/auth/logout` (revokes the `jti`), Google sign-out, and the token is cleared. Both remote calls are best-effort; the local token is always cleared.

### Features by screen

| Screen | What it does | Endpoints |
|---|---|---|
| **Home** | Search (make and model with autocomplete, year from next year back to 1900, engine, fuel type, optional doors), platform stats, "most reported faults", AdMob banner | `GET /lookups`, `/platform/stats`, `/platform/faults` |
| **Results / Vehicle** | Hero with photo, "Add to garage", "Add to favorites", tech specs (years, engine, fuel, doors, power), summary "N known issues, X critical, Y high severity", expandable issue cards | `/user-vehicles/status`, `/activity-logs/favorites/:id` |
| **Expanded issue** | Description, typical mileage, clickable sources, reviews (stars + text), community fixes with step-by-step, cost and 👍/👎 votes, comments with photos, report | `/reviews`, `/fixes`, `/fixes/:id/vote`, `/comments`, `/storage/comment-images`, `/reports`, `POST /activity-logs` (`defect_consulted`) |
| **Defects** | Paginated list of most-reported faults with filters | `/platform/faults` |
| **Garage** | The user's vehicles and each one's issues; tapping opens the real lookup | `/user-vehicles`, `/lookups` |
| **Favorites** | Grid of favorite models; remove; open | `/activity-logs/favorites` |
| **Profile** | Google identity, account info, copyable ID, 5 stats, saved vehicles, **delete account** | `/users/me`, `/users/me/stats`, `DELETE /users/me` |
| **Sign in** | Google button + explanation of the benefits | `/auth/google/mobile` |
| **About / Support / Privacy** | Informational content; donations via MB WAY, Wise or PIX (QR); privacy policy loaded from `assets/legal/privacy_{lang}.json` | n/a |

Comment photos are picked with `image_picker` (quality 80), uploaded to `POST /v1/storage/comment-images`, and then referenced by the returned R2 URL in `POST /v1/comments`.

### Internationalization and theme

- **i18n**: `flutter gen-l10n` with `lib/l10n/app_pt.arb` as the template, plus `app_en.arb` and `app_es.arb`. `LocaleViewModel` + `LocaleRepository` save the choice in `shared_preferences`, and the chosen language is also sent as `language` in lookups, so the content of known issues follows the UI.
- **Theme**: a single dark theme (`AppTheme.dark`), matching the web colors:

| Token | Color | Use |
|---|---|---|
| `background` | `#1A1714` | Background |
| `surface` | `#272220` | Cards |
| `primary` | `#E07830` | Brand, actions |
| `onSurface` | `#F2EAE3` | Text |
| `muted` | `#B0A296` | Secondary text |
| `critical` | `#A64444` | Critical severity |
| `warning` | `#C4A444` | Medium severity |
| `success` | `#4CAF7D` | "Database online" indicator |

- **Responsive**: the same screens adapt to tablets (e.g. the tech-specs grid works out its column count from the available width).

### Ads and consent (GDPR)

Portugal is in the EEA, so consent comes **before** any ad:

1. At startup (Android only), `ConsentService.gatherConsent()` uses Google's **UMP SDK**: it requests the consent status and shows the form if needed.
2. Only if `canRequestAds()` is true does `MobileAds.instance.initialize()` run and `AdMobConfig.adsAllowed` become `true`.
3. The home banner only shows on Android, with consent, and in debug **or** with a real unit ID configured. Debug builds always use Google's official test banner.
4. Any consent or SDK failure is logged and ignored: **ads never block the app**.
5. `ADMOB_APP_ID` must match `com.google.android.gms.ads.APPLICATION_ID` in `AndroidManifest.xml`, which is the value the SDK reads.

### Configuration

Configuration comes in through `--dart-define-from-file`:

| Key | Description |
|---|---|
| `API_BASE_URL` | API URL. Android emulator: `http://10.0.2.2:{port}`; physical phone: your computer's LAN IP and API port |
| `GOOGLE_SERVER_CLIENT_ID` | Same as `GOOGLE_CLIENT_ID` in car-faults-api |
| `ADMOB_APP_ID` | AdMob app ID (Android) |
| `ADMOB_HOME_BANNER_ID` | Home banner unit (ignored in debug) |

Files: `env/dev.json` and `env/prod.json` (both gitignored), created from `env/*.example.json`. VS Code has a **car_faults_app (dev)** launch configuration.

```bash
flutter pub get
cp env/dev.example.json env/dev.json
flutter run --dart-define-from-file=env/dev.json

# Tablet emulator
$ANDROID_HOME/emulator/emulator -avd {tablet-avd} &
flutter run -d emulator-5554 --dart-define-from-file=env/dev.json

# Store screenshots
adb exec-out screencap -p > design/store/tablet/01-login-tablet-pt.png
```

### Tests and quality

About 106 test files mirror `lib/`: `test/data/{services,repositories,mappers}`, `test/domain/models`, `test/ui/{core,features}`.

```bash
dart format --output=none --set-exit-if-changed lib test tool
flutter analyze --fatal-infos
flutter test --coverage
dart run tool/check_coverage.dart      # fails below 90% line coverage (coverage/lcov.info)
```

CI (`.github/workflows/ci.yml`) runs exactly this in two jobs: `lint` and `test`.

### Publishing to the Play Store

```bash
cp env/prod.example.json env/prod.json            # production values
# android/key.properties set up (see android/key.properties.example)
flutter build appbundle --release --dart-define-from-file=env/prod.json
# → build/app/outputs/bundle/release/app-release.aab
```

- The release build uses a **separate** config file, so it can never ship with localhost values.
- Signed with the release keystore via `key.properties` (gitignored).
- Store assets in `design/store/`: `icon-512.png`, `feature-graphic.png` (1024×500), phone screenshots (`cellphone/`) and tablet screenshots (`tablet/`).
- **Privacy policy** (Play Console → *App content*): `https://autocronica.autos/pt-PT/privacy`.
- **Account deletion**: inside the app (Profile → danger zone) and on the web's public `/account-deletion` page, as Google Play requires.

### Known limitations

- The search form's make/model options are a fixed list (mirroring the web's `lib/mocks/vehicle-makes.ts`) until there's a catalog endpoint for autocomplete.
- `LookupDemoDisplay`, `GarageDemoDisplay` and `ProfileDemoDisplay` are still in the code as fallback data/fixtures from older screens. The real flows (garage, profile, favorites) already resolve vehicles through `GET /v1/lookups`.
- Ads only exist on Android; on iOS the banner is off.


## 06 · Data model

The PostgreSQL database belongs exclusively to `car-faults-api` and is managed with TypeORM migrations (`src/migrations/`). The other systems only see it through the API.

### ER diagram

```mermaid
erDiagram
  users ||--o{ user_vehicles : "owns in garage"
  users ||--o{ reviews : writes
  users ||--o{ comments : writes
  users ||--o{ fix_votes : casts
  users ||--o{ activity_logs : generates
  users ||--o{ reports : files

  vehicle_models ||--o{ known_issues : has
  vehicle_models |o--o{ user_vehicles : "referenced by"
  known_issues ||--o{ fixes : "fixed by"
  known_issues ||--o{ reviews : "rated in"
  known_issues ||--o{ comments : "discussed in"
  fixes ||--o{ fix_votes : receives

  users {
    uuid id PK
    varchar email UK
    varchar name
    enum role "user | admin"
    varchar google_id UK "nullable"
    varchar avatar_url "nullable"
    timestamptz deleted_at "soft delete"
  }
  vehicle_models {
    uuid id PK
    varchar brand
    varchar model
    varchar name "e.g. Polo 6C"
    int year_from
    int year_to "null = open-ended"
    varchar engine
    int doors "nullable"
    enum fuel_type "gasoline | diesel | electric | gpl | hybrid | ethanol | flex"
    varchar image_url "R2 photo"
    jsonb tech_specs
    timestamptz deleted_at
  }
  known_issues {
    uuid id PK
    uuid vehicle_model_id FK
    varchar title
    text description
    enum severity "low | medium | high | critical"
    varchar locale "one of the nine product locales"
    int typical_km
    jsonb sources "string[]"
    timestamp ai_generated_at "null = created by a human"
    timestamptz deleted_at
  }
  fixes {
    uuid id PK
    uuid known_issue_id FK
    uuid user_id "nullable"
    varchar summary
    text steps
    enum source "ai | user"
    timestamptz deleted_at
  }
  fix_votes {
    uuid id PK
    uuid fix_id FK
    uuid user_id FK
    enum value "like | dislike"
    timestamptz deleted_at
  }
  reviews {
    uuid id PK
    uuid user_id FK
    uuid known_issue_id FK
    int rating "1..5"
    text comment
    timestamptz deleted_at
  }
  comments {
    uuid id PK
    uuid user_id FK
    uuid known_issue_id FK
    text body
    text image_url "R2 URL"
    timestamptz deleted_at
  }
  user_vehicles {
    uuid id PK
    uuid user_id FK
    uuid vehicle_model_id FK "nullable, SET NULL"
    varchar brand
    varchar model
    int year
    varchar engine
    varchar name
    int doors
    timestamptz deleted_at
  }
  activity_logs {
    uuid id PK
    uuid user_id FK
    enum type "search | defect_consulted | vehicle_favorite"
    uuid resource_id
    jsonb metadata
    timestamptz deleted_at
  }
  reports {
    uuid id PK
    uuid reporter_user_id FK
    enum content_type "comment | review"
    uuid content_id "no FK (polymorphic)"
    enum reason
    text details
    enum status "pending | reviewed | dismissed"
  }
```

Every table has `created_at` and `updated_at`, and every table except `reports` has `deleted_at` (soft delete).

### Tables

#### `vehicle_models`: the catalog
One row is one vehicle **configuration**: make + model + name + engine + fuel type + doors, valid for a range of years.

- `name` is the commercial name when one is known (e.g. `Polo 6C`) and `NULL` otherwise. Lookups match it by equality: a request with a name only matches rows with that name, and a request without one only matches rows stored without a name. Many models have no commercial name, so `NULL` is a valid, common value.
- Rows created by the AI start with `year_from = year_to = {searched year}`. An admin can widen the range or leave it open (`year_to = NULL`) so one set of issues covers several years.
- `tech_specs` is free-form JSON (e.g. `{ "power_hp": 75 }`), shown as a grid on the vehicle page.
- `image_url` is only set by admins (`POST /v1/storage/vehicle-images`).

#### `known_issues`: the known faults
- Belong to a model (`ON DELETE CASCADE`).
- **`locale`** lets the same vehicle be documented in several languages; each set is independent (generated or translated).
- A filled `ai_generated_at` means AI content, which the UI labels as such.
- `sources`: real `https://` URLs or short source names.

#### `fixes` and `fix_votes`: fixes and votes
- `source = ai` (from the lookup) or `user` (created by a user, with `user_id`). Admins create/edit through `/v1/admin/fixes`.
- There is no cost column any more: migration 20 (`DropFixesEstimatedCostEur`) removed `estimated_cost_eur`, and the services no longer return cost estimates.
- One vote per user and fix; you can't vote on your own fix.

#### `reviews` and `comments`: community
- `reviews.rating` has `CHECK (rating BETWEEN 1 AND 5)`, and there's one active review per user and issue.
- `comments.image_url` is validated by the API to belong to the R2 bucket.

#### `user_vehicles`: the garage
- Can point at the catalog (`vehicle_model_id`) or just store brand/model/year/engine. Without a catalog reference, `name` is required too, because the vehicle is resolved through the lookup by name. If the model is deleted, the reference becomes `NULL` and the user's vehicle stays.

#### `activity_logs`: activity and favorites
A generic event table that feeds the profile stats:

| `type` | When | `resource_id` | `metadata` |
|---|---|---|---|
| `search` | Lookup with a session | n/a | search criteria |
| `defect_consulted` | User opens an issue | issue id | n/a |
| `vehicle_favorite` | User favorites a model | model id | `{ year, … }` |

#### `reports`: moderation
`content_id` is **polymorphic** (it points at `comments` or `reviews` depending on `content_type`), so it has no FK. Existence is checked by `ReportsService` at write time.

### Integrity: soft delete and partial unique indexes

A normal `UNIQUE` would, for example, stop a user from deleting a review and reviewing again, because the soft-deleted row is still there. So the uniqueness rules are **partial indexes** that ignore rows with `deleted_at` set:

| Index | Columns | Condition |
|---|---|---|
| `uq_user_vehicles_user_brand_model_year_engine` | `user_id, brand, model, year, engine` | `deleted_at IS NULL` |
| `uq_reviews_user_id_known_issue_id` | `user_id, known_issue_id` | `deleted_at IS NULL` |
| `uq_fix_votes_fix_id_user_id` | `fix_id, user_id` | `deleted_at IS NULL` |
| `uq_activity_logs_user_favorite_resource` | `user_id, resource_id, (metadata->>'year')` | `type = 'vehicle_favorite' AND deleted_at IS NULL` |
| `uq_reports_reporter_content` | `reporter_user_id, content_type, content_id` | None (regular constraint) |
| `idx_reports_content_type_content_id` | `content_type, content_id` | None (lookup index) |

The TypeORM entities deliberately don't declare `@Unique` on these tables, and each entity has a comment pointing to the migration responsible.

**Account deletion:** `DELETE /v1/users/me` doesn't delete the row. It anonymizes it (name, email, avatar and `google_id`) and soft-deletes it. Community content stays consistent and no identifiable personal data is left. Signing in again with the same Google account creates a new account, because the `google_id` was cleared.

### Migrations

| # | Migration | Effect |
|---|---|---|
| 01 | `CreateUsers` | Users |
| 02 | `AddDeletedAtToUsers` | User soft delete |
| 03 | `CreateVehicleModels` | Catalog |
| 04 | `CreateKnownIssues` | Known issues |
| 05 | `CreateFixes` | Fixes |
| 06 | `CreateUserVehicles` | Garage |
| 07 | `CreateReviews` | Reviews + 1-5 `CHECK` |
| 08 | `CreateComments` | Comments |
| 09 | `CreateFixVotes` | Votes |
| 10 | `AddFuelTypeToVehicleModels` | Fuel type becomes part of vehicle identity |
| 11 | `AddLocaleToKnownIssues` | Issues per language |
| 12 | `CreateActivityLogs` | Activity/favorites |
| 13 | `AddDeletedAtToSoftDeletableTables` | Soft delete everywhere |
| 14 | `AddImageUrlToComments` | Photos in comments |
| 15 | `AddRoleToUsers` | `user`/`admin` |
| 16 | `FixActivityLogsFavoriteUniqueIndex` | One favorite per year, ignoring deleted rows |
| 17 | `FixUserVehiclesUniqueIndex` | Partial uniqueness for the garage |
| 18 | `FixReviewsAndFixVotesUniqueIndex` | Partial uniqueness for reviews/votes |
| 19 | `CreateReports` | Reports |
| 20 | `DropFixesEstimatedCostEur` | Removes `fixes.estimated_cost_eur` |
| 21 | `AddEthanolAndFlexFuelTypes` | `ethanol` and `flex` join the fuel type enum |
| 22 | `AddVehicleModelSearchIndexes` | Slug columns for the path lookup, its index, and `pg_trgm` GIN indexes for the catalog's text filters |
| 23 | `UseMillisecondPrecisionForCreatedAt` | `created_at` keeps milliseconds, so keyset cursors are stable |
| 24 | `AddCreatedAtPaginationIndexes` | Indexes for the cursor-paginated lists |
| 25 | `AddVehicleModelLookupIndex` | `(brand, model, name, engine, year_from)` serves the lookup; replaces `idx_vehicle_models_lookup` |

```bash
npm run migration:run         # apply
npm run migration:revert      # revert the last one
npm run migration:generate -- src/migrations/MigrationName   # generate from the entities
```

TypeORM `synchronize` is off, and migrations **don't** run when the app starts: they are an explicit deployment step (see [08 · Development and deployment](#running-migrations-in-production)).


## 07 · Security and privacy

A summary of the platform's defenses, organized by threat. Each row points to where the defense is implemented.

### Threat model (summary)

| Threat | Impact | Main defense |
|---|---|---|
| Bots firing new lookups to burn AI quota | Cost, exhausting free-tier providers | Turnstile (web) + per-IP quota (mobile), **only on the AI path** |
| Session theft via XSS | Account takeover | JWT in an `httpOnly` cookie; the browser never reads it (BFF) |
| Reusing a token after logout | Unauthorized access | `jti` denylist in Redis until `exp` |
| Privilege escalation to admin | Tampering with the catalog | `AdminGuard` in the API on every `/admin` route; the web only hides the UI |
| Prompt injection through vehicle fields | Manipulated output, prompt leakage | Input regex/limits, delimiters, prompt rules, output validation |
| Hallucinated sources/URLs | Misinformation | URL filter + restriction to RAG sources |
| Malicious uploads | Arbitrary content stored | MIME type and size checks, server-generated key, R2 URL required |
| Community abuse | Spam, harassment | Reports + moderation queue |
| Fake AI in production | Invented content | Stub forbidden in production in both services |

### Authentication

- **Google OAuth2** is the only sign-in method. No passwords are stored.
- **JWT** signed with `JWT_SECRET`, carrying `sub` (user id) and `jti` (a random UUID per issuance). Accepted either as the `access_token` cookie or as `Authorization: Bearer`.
- On every authenticated request, `JwtStrategy.validate`:
  1. rejects the token if its `jti` is in `jwt:deny:{jti}`;
  2. loads the user (cached) and rejects the token if the user no longer exists.
- **Web**: the OAuth redirect only carries a **single-use code** (32 random bytes, 60 s, deleted when read), never the JWT. The web exchanges it on the server and stores the JWT in an `httpOnly; SameSite=Lax; Secure` cookie on its own domain.
- **Mobile**: the Google `idToken` is verified with `google-auth-library` against the web and Android client IDs. The JWT lives in the Keystore/Keychain via `flutter_secure_storage`.
- **Logout** revokes the token on the server and then clears the client.

### Authorization

| Level | Mechanism |
|---|---|
| Public | No guard |
| Optional session | `OptionalJwtAuthGuard`: personalizes (e.g. `myVote`, search logging) without requiring login |
| User | `JwtAuthGuard` + ownership checks in the service (only the author can edit/delete reviews, comments and fixes) |
| Admin | `JwtAuthGuard` + `AdminGuard` (`role === 'admin'`) on every `/admin/*` controller and on vehicle-image upload |

The web applies UX guards (`proxy.ts` middleware + `requireAdminUser()`), but **the API is always the authority**.

### Protecting the AI and traffic

| Layer | Configuration |
|---|---|
| Global throttler (Nest) | `THROTTLE_TTL_MS` / `THROTTLE_LIMIT`, per IP |
| Auth throttler | `THROTTLE_AUTH_*` on `/v1/auth/*` |
| Lookup throttler | `THROTTLE_LOOKUPS_*` on `/v1/lookups/*` |
| Turnstile | Required for web clients **only** when the lookup will generate/translate with AI; `TURNSTILE_ENABLED=false` only locally/in tests |
| Mobile AI quota | `throttle:ai:mobile:{ip}` with `THROTTLE_AI_MOBILE_*` |
| Internal bypass | `X-Internal-Api-Key` (compared in constant time with `INTERNAL_API_KEY`) lets the web server skip the throttler on its public catalog calls. It is server-to-server only and never reaches the browser |
| AI service | Bearer `API_KEY` (constant-time comparison with `secrets.compare_digest`), slowapi `RATE_LIMIT` per IP, body ≤ 256 KiB, CORS off by default |
| Retries | Nest: 1 retry for fast failures only; AI: 2 retries per provider with backoff. Avoids amplifying spikes |

### Input and output validation

- **Nest API**: `ValidationPipe` with `whitelist` + `forbidNonWhitelisted` (unknown properties → `400`), `class-validator` on every DTO (e.g. year ≥ 1900, doors 1-6, `details` ≤ 1000).
- **Responses** always go through `*ResponseDto`; no entity is serialized directly.
- **AI service**: vehicle fields limited to the regex `^[A-Za-zÀ-ÖØ-öø-ÿ0-9 .\-/()+]+$` and 64 characters. LLM output is schema-validated, normalized, **may not contain `<`/`>`**, has size limits, and sources are filtered (`https` only, valid domain, no IPs; with RAG, only chunk URLs).
- **Defensive parsing in Nest** (`parseAiLookupResult`) before the AI response is saved.

### Uploads (Cloudflare R2)

- `multipart/form-data`, only `image/jpeg`, `image/png` and `image/webp`, max 5 MB (`ParseFilePipe` + `MaxFileSizeValidator`).
- The object key is generated by the server: `comments/{userId}/{uuid}.{ext}` or `vehicles/{uuid}.{ext}`. The client can't choose paths.
- `comments.image_url` must start with `R2_PUBLIC_BASE_URL` (`IsR2ImageUrl`), so it can't point at external domains.
- Catalog images: admins only.

### Headers, CORS and cookies

- `helmet()` on the API (CSP off, since the API serves no HTML).
- API CORS: explicit list in `CORS_ORIGINS`, `credentials: true`, no wildcard.
- API cookie: `COOKIE_SAME_SITE` (default `lax`) and `COOKIE_SECURE` (must be `true` with `none`).
- The web uses its own `SameSite=Lax` cookie, so it doesn't rely on third-party cookies.
- **Web security headers** (`next.config.ts`, applied to every route):
  - `X-Frame-Options: DENY` and `Content-Security-Policy: frame-ancestors 'none'`: no other site can embed the pages in a frame (anti-clickjacking).
  - `X-Content-Type-Options: nosniff` and `Referrer-Policy: strict-origin-when-cross-origin`.
  - `Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=()`: the browser features the site doesn't use are disabled.
- **Search form state** is kept in the browser's `sessionStorage` only for the current tab session, so it survives a language switch but not a new session. Nothing sensitive is stored there.

### Secrets and configuration

- Every secret comes from environment variables. `.env`, `env/dev.json`, `env/prod.json` and `android/key.properties` are gitignored, and each repository has a `.env.example` with no values.
- **No secrets, credentials or production infrastructure identifiers are included in this documentation.** Variable names are documented; values are not.
- The secrets shared between services are few and explicit: `API_KEY` (AI) = `AI_API_KEY` (Nest); `GOOGLE_CLIENT_ID` (Nest) = `GOOGLE_SERVER_CLIENT_ID` (app); `R2_PUBLIC_BASE_URL` (Nest) = `NEXT_PUBLIC_R2_PUBLIC_BASE_URL` (web).
- `TURNSTILE_SECRET_KEY` only exists in the API; the web only knows the public sitekey.
- **Fail-safe in production**:
  - Nest refuses to start with `AI_PROVIDER` ≠ `http` when `NODE_ENV=production`.
  - The AI service refuses to serve with the stub, or with no provider key at all, when `APP_ENV=production`.
  - The AI service turns off `/docs`, `/redoc` and `/openapi.json` in production.

### Runtime images

Both backends run on **distroless nonroot** images (`gcr.io/distroless/nodejs24-debian13` and `python3-debian12`): no shell, no package manager, no root user. Builds are multi-stage, and dev dependencies never reach the final image. The AI service's CI runs `pip-audit` on its dependencies.

### Privacy and GDPR

| Topic | Implementation |
|---|---|
| Data collected | Name, email and avatar from the Google account; published content; activity (searches, issues viewed, favorites) for the user's own stats |
| Policy | `/privacy` on the web (all nine locales) and a legal screen in the app (`assets/legal/privacy_*.json`) |
| Account deletion | App (Profile → danger zone), web (Profile), and the public `/account-deletion` page. The API anonymizes and soft-deletes |
| Web cookies | Accept/Reject banner; Google Consent Mode starts as `denied`; AdSense and Vercel Analytics only after accepting |
| In-app ads | UMP consent before AdMob is initialized; no consent, no ads |
| Exports | PDF and Excel files are generated in the browser from the vehicle data already on the page; nothing is sent to a server |
| Avatars | The Google profile picture URL; there's no avatar upload |
| Screenshots in these docs | They show the maintainer's own account and content (name on a comment); no internal IDs or other users' data |

### Known limits and next steps

- The mobile quota is per IP: users behind the same NAT (e.g. a mobile carrier) share it. A future option is the Play Integrity API.
- `X-Client: mobile` is self-declared. Any client can send it to swap Turnstile for the per-IP quota; the limit still applies.
- The `admin` role is assigned directly in the database; admin actions are not audited.
- The AI service's rate limit is in memory unless `REDIS_URL` is set. With several instances it should use Redis.


## 08 · Development, quality and deployment

- [Prerequisites](#prerequisites)
- [Expected folder layout](#expected-folder-layout)
- [End-to-end local environment](#end-to-end-local-environment)
- [Shared variables map](#shared-variables-map)
- [Local ports and URLs](#local-ports-and-urls)
- [Quality: what runs before every PR](#quality-what-runs-before-every-pr)
- [Deployment](#deployment)
- [Troubleshooting](#troubleshooting)

> Every value below is a placeholder or a local-development example. Never commit real secrets; each repository's `.env.example` lists the variable names without values.

---

### Prerequisites

| Tool | Version | For |
|---|---|---|
| Node.js | 24 | car-faults-api, car-faults-web |
| Python | 3.11 | car-faults-ai-api |
| Docker + Compose | recent | Postgres/Redis (and optionally the API and AI) |
| Flutter SDK | 3.47 stable (Dart ^3.13) | car_faults_app |
| Android Studio / SDK | recent | Emulator and Android build |
| External accounts | n/a | Google Cloud (OAuth), Cloudflare (Turnstile + R2), LLM keys (optional in dev) |

### Expected folder layout

The repositories reference each other by relative path, so keep them side by side:

```
{workspace}/
  car-faults-project/     # this repository (documentation)
  car-faults-api/
  car-faults-ai-api/
  car-faults-web/
  car_faults_app/
```

### End-to-end local environment

#### 1. car-faults-ai-api (port 8000)

```bash
cd car-faults-ai-api
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt -r requirements-dev.txt
cp .env.example .env
```

Minimal `.env` for development:

```dotenv
APP_ENV=development
API_KEY={generate-a-random-string}
AI_PROVIDER_MODE=stub          # or "chain" with at least one key below
# Each provider needs its key AND its model (no defaults; the service refuses to start otherwise)
# GEMINI_API_KEY=
# GEMINI_MODEL=
# GROQ_API_KEY=
# GROQ_MODEL=
# MISTRAL_API_KEY=
# MISTRAL_MODEL=
# OPENROUTER_API_KEY=
# OPENROUTER_MODEL=
RATE_LIMIT=60/minute
```

```bash
uvicorn app.main:app --reload --port 8000
curl http://localhost:8000/health
```

#### 2. car-faults-api (port 3001 by default)

```bash
cd car-faults-api
npm install
cp .env.example .env
```

Key `.env` values for development:

```dotenv
NODE_ENV=development
PORT=3001
CORS_ORIGINS=http://localhost:3000

DATABASE_HOST=localhost      # the compose file overrides this to "postgres" inside the container
DATABASE_PORT=5432
DATABASE_USER={db-user}
DATABASE_PASSWORD={db-password}
DATABASE_NAME={db-name}
POSTGRES_USER={db-user}
POSTGRES_PASSWORD={db-password}
POSTGRES_DB={db-name}
POSTGRES_PORT=5432

REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_USER_CACHE_TTL_MS=300000
REDIS_LOOKUP_CACHE_TTL_MS=86400000
REDIS_USER_STATS_CACHE_TTL_MS=60000
REDIS_PLATFORM_CACHE_TTL_MS=300000

JWT_SECRET={long-random-string}
GOOGLE_CLIENT_ID={web-oauth-client-id}
GOOGLE_CLIENT_SECRET={web-oauth-client-secret}
GOOGLE_CALLBACK_URL=http://localhost:3001/v1/auth/google/callback
GOOGLE_ANDROID_CLIENT_ID={android-oauth-client-id}
WEB_APP_URL=http://localhost:3000
COOKIE_SAME_SITE=lax
COOKIE_SECURE=false

AI_PROVIDER=http
AI_API_URL=http://localhost:8000/lookup          # from Docker: http://host.docker.internal:8000/lookup
AI_TRANSLATE_URL=http://localhost:8000/translate
AI_API_KEY={same-as-the-ai-service-API_KEY}

TRUST_PROXY_HOPS=0                # no reverse proxy locally
INTERNAL_API_KEY={same-as-the-web-INTERNAL_API_KEY}   # optional locally; lets the web's catalog calls skip the throttler

THROTTLE_TTL_MS=60000
THROTTLE_LIMIT=120
THROTTLE_AUTH_TTL_MS=60000
THROTTLE_AUTH_LIMIT=20
THROTTLE_LOOKUPS_TTL_MS=60000
THROTTLE_LOOKUPS_LIMIT=30
THROTTLE_AI_MOBILE_TTL_MS=3600000
THROTTLE_AI_MOBILE_LIMIT=20

TURNSTILE_ENABLED=false       # locally only; in production leave unset/true and set TURNSTILE_SECRET_KEY

R2_ACCOUNT_ID={r2-account-id}
R2_ACCESS_KEY_ID={r2-access-key}
R2_SECRET_ACCESS_KEY={r2-secret}
R2_BUCKET_NAME={bucket}
R2_PUBLIC_BASE_URL=https://{r2-public-domain}

HEALTH_MEMORY_HEAP_LIMIT_BYTES=314572800
```

> The numeric values above are reasonable development defaults, not the production ones.

Start it:

```bash
# Option A: everything in Docker (Postgres + Redis + API with hot reload)
docker compose up -d --build
docker compose exec api npm run migration:run
docker compose logs -f api

# Option B: only infrastructure in Docker, API on the host
docker compose up -d postgres redis
npm run migration:run
npm run start:dev
```

Check: `GET http://localhost:3001/v1/health` and Swagger at `http://localhost:3001/docs`.

**Making yourself admin locally**: sign in once, then:

```sql
UPDATE users SET role = 'admin' WHERE email = '{your-email}';
```

#### 3. car-faults-web (port 3000)

```bash
cd car-faults-web
npm install
cp .env.example .env.local     # NEXT_PUBLIC_API_URL=http://localhost:3001
npm run dev
```

With `TURNSTILE_ENABLED=false` in the API, the widget can use [Cloudflare's test sitekey](https://developers.cloudflare.com/turnstile/troubleshooting/testing/).

`INTERNAL_API_KEY` (server-only, no `NEXT_PUBLIC_` prefix) is optional locally. When set, it must match the API's value, and public catalog calls then skip the API throttler.

#### 4. car_faults_app

```bash
cd car_faults_app
flutter pub get
cp env/dev.example.json env/dev.json
```

```json
{
  "API_BASE_URL": "http://10.0.2.2:3001",
  "GOOGLE_SERVER_CLIENT_ID": "{same GOOGLE_CLIENT_ID as the API}",
  "ADMOB_APP_ID": "",
  "ADMOB_HOME_BANNER_ID": ""
}
```

```bash
flutter run --dart-define-from-file=env/dev.json
```

On a physical phone, use your computer's LAN IP in `API_BASE_URL`. Google sign-in needs the debug keystore's SHA-1 registered on the Android OAuth client.

### Shared variables map

Values that **must match** across systems:

| Value | car-faults-api | car-faults-ai-api | car-faults-web | car_faults_app |
|---|---|---|---|---|
| AI secret | `AI_API_KEY` | `API_KEY` | n/a | n/a |
| API URL | n/a | n/a | `NEXT_PUBLIC_API_URL` | `API_BASE_URL` |
| Web URL | `WEB_APP_URL`, `CORS_ORIGINS` | n/a | `NEXT_PUBLIC_SITE_URL` | n/a |
| Google client ID (web) | `GOOGLE_CLIENT_ID` | n/a | n/a | `GOOGLE_SERVER_CLIENT_ID` |
| Google client ID (Android) | `GOOGLE_ANDROID_CLIENT_ID` | n/a | n/a | (configured in Google Cloud) |
| R2 public domain | `R2_PUBLIC_BASE_URL` | n/a | `NEXT_PUBLIC_R2_PUBLIC_BASE_URL` | n/a |
| Turnstile | `TURNSTILE_SECRET_KEY` | n/a | `NEXT_PUBLIC_TURNSTILE_SITE_KEY` | n/a |
| Internal key (server-to-server) | `INTERNAL_API_KEY` | n/a | `INTERNAL_API_KEY` (server-only) | n/a |

### Local ports and URLs

| Service | URL |
|---|---|
| Web | http://localhost:3000 |
| API | http://localhost:3001/v1 (or whatever `PORT` is set to) |
| API Swagger | http://localhost:3001/docs · JSON at `/docs-json` |
| API health | http://localhost:3001/v1/health |
| AI | http://localhost:8000 · `/docs` · `/redoc` · `/health` |
| Postgres | localhost:5432 |
| Redis | localhost:6379 |

### Quality: what runs before every PR

All four repositories run GitHub Actions on every `pull_request` and every `push` to `main`, with **at least 90% coverage**:

| Repository | `lint` job | `test` job | Extra |
|---|---|---|---|
| car-faults-api | `npm run lint` (ESLint + Prettier) | `npm run test:cov` + `npm run build` | n/a |
| car-faults-ai-api | `ruff check`, `ruff format --check`, `mypy app` | `pytest --cov-fail-under=90` | `audit` job: `pip-audit` |
| car-faults-web | `npm run lint` | `npm run test:cov` + `npm run build` | n/a |
| car_faults_app | `dart format --set-exit-if-changed`, `flutter analyze --fatal-infos` | `flutter test --coverage` + `tool/check_coverage.dart` | n/a |

Equivalent local commands:

```bash
# API
npm run lint && npm run test:cov
# AI
ruff check app tests && ruff format --check app tests && mypy app && make test-coverage
# Web
npm run lint && npm run test:cov && npm run build
# App
dart format --output=none --set-exit-if-changed lib test tool && flutter analyze --fatal-infos \
  && flutter test --coverage && dart run tool/check_coverage.dart
```

**Working conventions**: one branch per feature (`feat/…`, `feature/…`, `fix/…`), Conventional Commits (`feat:`, `fix:`, `test:`), PR into `main` with green CI.

### Deployment

```mermaid
flowchart LR
  subgraph GitHub
    R1[car-faults-web] --> V[Vercel]
    R2[car-faults-api] --> PaaS[Container PaaS]
    R3[car-faults-ai-api] --> DK[Docker container]
    R4[car_faults_app] --> GP[Google Play Console]
  end
  PaaS --- PG[(Managed Postgres)]
  PaaS --- RD[(Managed Redis)]
  PaaS --- CR2[(Cloudflare R2)]
```

#### car-faults-api

- Multi-stage image → `gcr.io/distroless/nodejs24-debian13:nonroot`, `EXPOSE 3001`, `CMD dist/main.js`.
- In production: `NODE_ENV=production`, `AI_PROVIDER=http`, `COOKIE_SECURE=true`, `TURNSTILE_SECRET_KEY` set, and `REDIS_USER`/`REDIS_PASSWORD` when Redis requires AUTH.
- The image contains no migration tooling and no shell, so migrations are a separate step.

##### Running migrations in production

Migrations run from a machine that can reach the production database, typically through the hosting provider's database tunnel. With the Railway CLI, for example:

```bash
# Terminal 1: open a tunnel to Postgres (note the local port it prints)
railway connect Postgres --tunnel-only --ssh

# Terminal 2: run the migrations through the tunnel
railway run --service car-faults-api bash -c \
  'DATABASE_HOST=127.0.0.1 DATABASE_PORT={tunnel-port} npm run migration:run'
```

Recommended order for a release with migrations: **migrations first, then the new API version** (migrations are additive).

#### car-faults-ai-api

```bash
docker build -t car-faults-ai-api .
docker run --rm -p 8000:8000 --env-file .env car-faults-ai-api
```

- `APP_ENV=production`, `AI_PROVIDER_MODE=chain`, at least one provider key, a strong `API_KEY`, and `REDIS_URL` if there's more than one instance.
- No Postgres/Redis needed. The image's `HEALTHCHECK` calls `/health` with `urllib`.
- It should be reachable **only** by car-faults-api (private network or, at minimum, Bearer + rate limit).

#### car-faults-web

- Vercel, with the `NEXT_PUBLIC_*` variables set on the project. `NEXT_PUBLIC_SITE_URL=https://autocronica.autos`.
- `sitemap.xml` is generated from the API catalog at request time.

#### car_faults_app

```bash
cp env/prod.example.json env/prod.json
flutter build appbundle --release --dart-define-from-file=env/prod.json
# upload build/app/outputs/bundle/release/app-release.aab in the Play Console
```

Play Console checklist: privacy policy `https://autocronica.autos/pt-PT/privacy`, account-deletion URL `/account-deletion`, a data-safety form consistent with the [privacy section](#privacy-and-gdpr), the ads declaration (AdMob), and the store graphics in `design/store/` (512 icon, feature graphic, phone and tablet screenshots).

Before every release, bump `version:` in `pubspec.yaml` (`x.y.z+build`); the `build` number must always go up.

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| API won't start: `AI_PROVIDER must be "http" in production` | `NODE_ENV=production` with the stub | `AI_PROVIDER=http` + the AI URLs |
| AI service won't start | A provider key is set without its `*_MODEL` (models have no defaults) | Set the matching `GEMINI_MODEL` / `GROQ_MODEL` / `MISTRAL_MODEL` / `OPENROUTER_MODEL`, or remove the key |
| `POST /v1/user-vehicles` returns `400` | `name` missing when no `vehicleModelId` is sent | Send `name` (e.g. `6N1`) with `brand`, `model` and `engine` |
| Lookup returns `503` | AI unreachable or every provider failed | Check the AI service's `/health` and the `ai_lookup_provider_failed` logs |
| API in Docker can't reach the AI | `localhost` points at the container itself | `http://host.docker.internal:8000/...` (the compose file already has `extra_hosts`) |
| Web: `403 TURNSTILE_REQUIRED` | Missing/expired token, or mismatched sitekey/secret | Check the sitekey/secret pair; locally use `TURNSTILE_ENABLED=false` |
| App: `429` when searching | Mobile AI quota used up | Raise `THROTTLE_AI_MOBILE_LIMIT` in dev or wait for the TTL |
| App in the emulator can't reach the API | `localhost` in the emulator is the emulator itself | `http://10.0.2.2:{port}` |
| Google sign-in in the app fails with error 10 | SHA-1 not registered or wrong client ID | Register the SHA-1 on the Android client; `GOOGLE_SERVER_CLIENT_ID` = the **web** client |
| R2 images don't show on the web | Domain not allowed in `next/image` | `NEXT_PUBLIC_R2_PUBLIC_BASE_URL` equal to `R2_PUBLIC_BASE_URL`, then rebuild |
| Comment with image rejected (`400`) | URL outside the R2 bucket | Upload to `/v1/storage/comment-images` first and use the returned URL |
| Admin changes don't show up | n/a | Shouldn't happen: writes invalidate the cache. If it does, check the Redis connection in the logs |


---

## License

Proprietary, all rights reserved © 2026 Daniel Fonseca da Silva. See [LICENSE](LICENSE).
You may use and run the software. Modifying it or creating derivative works requires prior written permission.
