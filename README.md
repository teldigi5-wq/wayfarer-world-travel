<div align="center">

# Wayfarer

### A worldwide travel planner that never invents a price

**Discover → AI Journey Studio → Arrival Companion → My Journeys**

[![Checks](https://github.com/teldigi5-wq/wayfarer-world-travel/actions/workflows/checks.yml/badge.svg)](https://github.com/teldigi5-wq/wayfarer-world-travel/actions/workflows/checks.yml)
![Node](https://img.shields.io/badge/Node.js-24-339933?logo=nodedotjs&logoColor=white)
![Vanilla JS](https://img.shields.io/badge/frontend-vanilla_ES_modules-F7DF1E?logo=javascript&logoColor=black)
![Vercel](https://img.shields.io/badge/deployed_on-Vercel-000000?logo=vercel&logoColor=white)
![Cost](https://img.shields.io/badge/baseline_cost-%240-success)

**[Live site](https://wayfarer-world-travel.vercel.app/)** · [Architecture](#architecture) · [Getting started](#getting-started) · [Challenges](#engineering-challenges-and-how-we-solved-them) · [Roadmap](#roadmap)

</div>

<p align="center">
  <a href="https://wayfarer-world-travel.vercel.app/"><img src="docs/images/wayfarer-home.jpg" width="900" alt="Wayfarer home page: a cinematic alpine-lake hero with the headline 'Go somewhere that stays with you' and Discover, Journey Studio, Arrival and Journeys navigation" /></a>
</p>

---

## Overview

Wayfarer is a premium, accessible travel-planning experience with a **free static baseline** and optional, credential-gated provider integrations. The public site never needs a paid API, and real-time fares, hotel availability, visas, menus and transit schedules are **never invented**.

| Experience | What it does |
|---|---|
| **Discover** | 250 countries and territories with autocomplete, sourced city points and landmarks, and an airport catalogue covering 233 country codes |
| **AI Journey Studio** | Six local, deterministic assistants coordinate destination data, flight handoff, nearby hotel discovery and budgets |
| **Arrival Companion** | Practical arrival checklists and journeys |
| **My Journeys** | Up to 20 trips saved locally in the browser, with no account and no server database |
| **Travel prices (private beta)** | Server-only SerpApi Google Flights and Hotels searches, off by default |
| **AI beta (disabled by default)** | Three Groq-backed n8n agents for guidance. They never produce authoritative prices. |

## Architecture

```mermaid
flowchart LR
    subgraph Browser["Browser (static, no build step)"]
        UI[index.html + ES modules<br/>planner · app · motion · experience layer]
        LS[(localStorage<br/>saved journeys)]
        DATA[data.json · airports<br/>sourced, licensed datasets]
    end

    subgraph Vercel["Vercel"]
        STATIC[Reviewed public assets only<br/>stage-public-assets.mjs]
        API[Serverless API<br/>explore · intelligence · travel-offers · ai-plan]
    end

    SERP[[SerpApi<br/>Google Flights / Hotels]]
    N8N[[n8n + Groq agents]]
    OSM[[OpenStreetMap / Google Maps<br/>outbound links]]
    GH[[GitHub Actions<br/>daily OurAirports refresh]]

    UI --> DATA
    UI --> LS
    UI -->|beta token| API
    STATIC --> UI
    API -->|bounded stream · no redirects| SERP
    API -->|bounded stream · no redirects| N8N
    UI --> OSM
    GH -->|PR with refreshed airports| DATA
```

**Data freshness model.** Static reference data (countries, landmarks, airports) is versioned with the repository and refreshed daily from public-domain OurAirports through a PR. Live prices are fetched **on demand only**, each tagged with a check timestamp and supplier mode, and are explicitly labelled `not_connected`, `needs_details`, `search_results`, `no_results`, `quota_exceeded` or `unavailable`.

## Tech stack

| Area | Technology |
|---|---|
| Frontend | Vanilla HTML, CSS and ES modules, with a WCAG AA-checked design system |
| API | Vercel serverless functions (Node.js 24) |
| Data | ODbL country database, Wikidata (CC0) coordinates, OurAirports (public domain) |
| Integrations | SerpApi (Google Flights and Hotels), n8n + Groq (optional) |
| Quality | `node:test`, Lighthouse CI baselines, responsive browser end-to-end tests, an API benchmark suite |
| Delivery | GitHub Actions, Vercel, with an exact-deployment HTTP exposure gate |

## Getting started

Requires **Node.js 24**. No package install, API key or build step is needed for the baseline planner.

```sh
npm start            # http://127.0.0.1:4173
npm run check        # syntax check across modules
npm test             # unit and data-integrity tests
npm run build        # stage reviewed public assets only
```

Serve the files over HTTP. Opening `index.html` directly does not support the data request. `server.mjs` is a local preview helper, not a production server.

### Optional: travel-price beta (Vercel Preview only)

```env
SERPAPI_API_KEY=<Vercel Sensitive variable>
WAYFARER_AI_BETA_TOKEN=<unique random beta access code>
WAYFARER_TRAVEL_ENABLED=true
```

`WAYFARER_TRAVEL_ENABLED` defaults to off. Each click makes at most two SerpApi calls (one for flights, one for hotels), and provider keys never reach the browser. See [`n8n/README.md`](n8n/README.md) for the AI beta.

## Engineering challenges and how we solved them

| # | Challenge | How we solved it |
|---|---|---|
| 1 | **Project source was publicly downloadable from the deployed site** (README, internal modules, tests) | The deploy now publishes **only a reviewed manifest of browser assets** (`static-asset-manifest.mjs`), enforced by a denylist and a test that fails if any internal file is exposed. A production HTTP exposure audit checks the live site. |
| 2 | **A staging deploy unexpectedly took a production domain** | Unsafe staging was frozen immediately (hotfix #101). Staged deployments now verify their identity and alias isolation, CLI token identity is fail-closed, and aliases are audited even after a failed staging attempt. |
| 3 | **Third-party APIs as an attack surface:** unbounded bodies, redirects, malformed coordinates | Every provider call has bounded streamed responses and **forbids redirects**. Coordinates and source links are validated, and upstream errors are sanitised before reaching the client. |
| 4 | **Anonymous API abuse and cost exposure** | Public discovery and intelligence traffic is bounded and rate-limited **before** any external call. Travel search requires a beta token and an explicit enable flag. |
| 5 | **The Vercel edge cached failures** | Rejected requests and provider failures are marked non-cacheable. |
| 6 | **Slow mobile start and heavy hero imagery** | A fidelity-checked WebP hero with JPEG fallback, cached locale display names, and Lighthouse CI baselines for mobile, tablet and desktop that surface long tasks. |
| 7 | **Low-contrast "premium" panels** | A dedicated `legibility-system.css` with WCAG AA colour pairs and correct heading semantics, plus visible focus states and reduced-motion support. |
| 8 | **Retired supplier API** (Amadeus Self-Service) | Replaced with a server-only SerpApi adapter behind the same honest result-state contract. |

## Branches and development workflow

| Prefix | Purpose |
|---|---|
| `main` | Production. Merges require the `checks` workflow, and changes are verified on Preview first. |
| `feat/*` | New experiences and integrations |
| `fix/*`, `hotfix/*` | Bug fixes, including the release freeze |
| `security/*` | API bounding, source-exposure and deployment-identity gates |
| `perf/*`, `test/*` | Lighthouse, benchmarks and responsive end-to-end tests |
| `automation/*`, `chore/*`, `docs/*`, `release/*` | Airport refresh bot, maintenance, documentation, releases |

## Roadmap

**Done**
- [x] Premium cinematic frontend deployed to production
- [x] 250-country planner, airport catalogue with daily refresh, six deterministic assistants
- [x] SerpApi flight and hotel beta with honest result states
- [x] Source-exposure lockdown and deployment-identity gates
- [x] Lighthouse, API benchmark and responsive end-to-end suites

**Next**
- [ ] Generate and publish the full `airports-index.json`
- [ ] Multi-room hotel shopping and a unified AI plan recomputed from final repriced offers
- [ ] Destination-wide food and public-transport pricing from authenticated providers

**Later**
- [ ] Optional accounts with encrypted cloud sync for journeys
- [ ] Booking partner integrations with clear affiliate disclosure

## Sources and licenses

- **Countries:** [mledoze/countries](https://github.com/mledoze/countries), [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Adaptations in `data.json` remain under ODbL.
- **City and landmark coordinates:** Wikimedia REST summaries and Wikidata IDs ([CC0](https://www.wikidata.org/wiki/Wikidata:Licensing)). No Wikipedia prose or photos are copied.
- **Airports:** [OurAirports](https://ourairports.com/data/) (public domain, no accuracy warranty).
- **Maps:** outbound [OpenStreetMap](https://www.openstreetmap.org/copyright) and Google Maps URLs only. No tiles or geocoding are hosted.
- **Travel requirements:** links to [IATA Travel Centre](https://www.iata.org/en/travel-centre/) and official advice. The checklists are not legal or medical advice.

## Privacy and security

No accounts, analytics, server database or trackers. Saved trips stay in this browser's local storage (up to 20) and can be cleared. No passport data is requested. External searches send only destination, origin, dates and party size to the provider you choose. `vercel.json` applies a CSP and security headers.

## License

Source code: [MIT](LICENSE) © 2026 Poojana Kaveesh Sellahewa. Datasets keep their own licenses, listed under [Sources and licenses](#sources-and-licenses) (for example, adaptations of the countries data in `data.json` remain under ODbL 1.0).

---

Built by [Poojana Kaveesh Sellahewa](https://poojana-portfolio.vercel.app/)
