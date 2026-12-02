# AI Legal Ethics & Responsibilities Tracker

Bilingual (**Português / English**) executive legal-compliance explorer, analytics dashboard, jurisdictional comparator, and legislative monitor built on the **IAPP AI Legal Ethics and Responsibilities Tracker (Updated October 2026)** baseline (**119 global records**).

> **Disclaimer:** This is an informational reference tool and does not constitute legal advice.

---

## Key Features

### 1. Explorer & Jurisdictional Comparator
- **Bilingual Full-Text Search (`PT` / `EN`):** Searches across resource titles, issuing bodies, countries, subdivisions, risks, and practical recommendations.
- **Quick Scopes & Structured Filters:** Filter by quick scope (`All`, `Non-US`, `US`, `Europe / EU`, `Legislation & Bills`), region, country, subdivision, issuer category (6 categories), normative status (5 statuses), risk code (15 normalized risk codes + `N/A`), and year, with multiple sort options.
- **Resource Cards:** Expand/collapse practical recommendations per card or globally, click risk chips to filter directly, and view `isMachineTranslated` notices for non-English source instruments that were machine-translated in the IAPP dataset.
- **Side-by-Side Comparator (up to 3 records):** Compare jurisdictions, issuing bodies, normative status/dates, identified risks (highlighting shared risks), and full recommendations, with a `PT + EN` bilingual toggle and one-click **Markdown table** copy to clipboard.

### 2. Analytics Dashboard
- **Interactive Slice Controls & KPI Strip:** Slice the corpus by scope, region, normative status, and issuer category with dynamically updated KPIs.
- **Methodological Caveats Banner:** Collapsible banner documenting U.S. sub-national reporting granularity versus non-U.S. coverage, as well as records listed without explicit risk tags (`risks: []` / `N/A` in the original IAPP source).
- **Interactive Visualizations:**
  - **Geographic & Sub-National Distribution:** Global country breakdown (with optional U.S. exclusion toggle) and U.S. state/federal breakdown.
  - **Chronological Trend Analysis:** Time-series breakdown stackable by normative status or issuer category.
  - **Risk Incidence Ranking:** Distribution across all 15 normalized risk codes plus explicit `N/A` entries.
  - **Regulatory Heatmap Matrix:** Cross-tabulation by region, country, or U.S. state.
- **Drill-Down Drawer:** Click any chart bar, series, or heatmap cell to inspect matching records in a slide-over drawer and jump straight to the **Explorer** with the slice filters preserved.

### 3. Legislative Monitor & Data Governance
- **Legislative Watchlist:** Track `Pending Bills`, `All Bills`, or `All Records` with instant search and status updates.
- **Bilingual Normative Editor:** Create new `PT`/`EN` entries or update existing records (status, display dates, risks, and recommendations).
- **Local Persistence, Backup & Audit Log:** Automatically persists edits in browser `localStorage` (`ai_legal_ethics_tracker_v1`, `ai_legal_ethics_tracker_lang_v1`, `ai_legal_ethics_audit_v1`), logs up to 200 `created` / `updated` / `imported` / `reset` events, supports schema-validated JSON backup import/export, and allows resetting back to the 119-record baseline.
- **Optional Gemini Search Grounding Verification:** When served via the Express backend (`server.ts`) with a configured `GEMINI_API_KEY`, queries `gemini-2.5-flash` with Google Search grounding (`POST /api/legislative-check`) to verify current legislative/regulatory status, list grounded web sources, and load bilingual update proposals into the editor. Gracefully disables itself in static or offline `file://` environments.

### 4. Portable Offline HTML Export & Single-File Build
- **In-App Offline Snapshot:** The header **Export Offline HTML** action generates a self-contained, zero-dependency HTML file (`rastreador-etica-juridica-ia-offline.html` in PT or `ai-legal-ethics-tracker-offline.html` in EN) using classic `<script>` tags for direct `file://` execution in Chrome, Microsoft Edge, and Safari.
- **Single-File Production Bundle:** `vite.config.ts` combines `vite-plugin-singlefile` with a custom `ensureClassicOfflineScript` post-build plugin to produce a classic IIFE `dist/index.html` without `type="module"` or `crossorigin` attributes.

---

## Dataset

The initial 119-record baseline (`INITIAL_TRACKER_ENTRIES` in `src/data/index.ts`) is organized into three JSON batches:

| File | Scope | Records |
| --- | --- | ---: |
| `src/data/lote-1-nao-eua.json` | Non-U.S. jurisdictions | 48 |
| `src/data/lote-2-eua-parte1.json` | United States (Part 1) | 34 |
| `src/data/lote-3-eua-parte2.json` | United States (Part 2) | 37 |
| **Total** | **Global baseline** | **119** |

---

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite 8, Tailwind CSS v4 (`@tailwindcss/vite`), Lucide React, Motion
- **Backend (Dev & Optional AI Grounding):** Node.js, Express 4, `tsx`, `dotenv`, `@google/genai`
- **Packaging:** `vite-plugin-singlefile`

---

## Getting Started

### Prerequisites
- Node.js (v20+ recommended) or [Bun](https://bun.sh/) (`bun.lock` is included)

### Installation

```bash
npm install
# or
bun install
```

### Environment Variables

Copy `.env.example` to `.env` if you want to enable the optional Gemini legislative verification endpoint:

```bash
cp .env.example .env
```

| Variable | Required | Description |
| --- | --- | --- |
| `GEMINI_API_KEY` | Optional | Enables `POST /api/legislative-check` (`gemini-2.5-flash` with Google Search grounding) |
| `APP_URL` | Optional | Hosted application URL |
| `PORT` | Optional | Express server port (defaults to `3000`) |
| `DISABLE_HMR` | Optional | Set to `true` to disable Vite HMR and file watching |

### Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the Express + Vite development server on `http://localhost:3000` |
| `npm run build` | Builds the single-file production bundle into `dist/index.html` |
| `npm run start` | Runs `server.ts` (set `NODE_ENV=production` to serve `dist/`) |
| `npm run preview` | Previews the built Vite output locally |
| `npm run lint` | Runs TypeScript type checking (`tsc --noEmit`) |
| `npm run clean` | Removes `dist` and `server.js` build artifacts |

---

## Project Structure

```text
.
├── .env.example
├── index.html
├── metadata.json
├── package.json
├── server.ts                          # Express server + Gemini Search Grounding API
├── tsconfig.json
├── vite.config.ts                     # Vite + single-file classic offline IIFE build
├── public/assets/aistudio/            # Source batch JSON snapshots
└── src/
    ├── App.tsx                        # Main shell, tab routing, comparator & toast state
    ├── main.tsx
    ├── index.css
    ├── components/
    │   ├── Header.tsx                 # Top bar, offline HTML export, PT/EN toggle, tabs
    │   ├── Footer.tsx                 # Attribution and dataset integrity badge
    │   ├── ExplorerView.tsx           # Tab 1: KPIs, filters, expandable resource cards
    │   ├── FilterBar.tsx
    │   ├── KpiStrip.tsx
    │   ├── ResourceCard.tsx
    │   ├── CompareDock.tsx
    │   ├── ComparatorModal.tsx        # Side-by-side 3-record comparator + Markdown export
    │   ├── analytics/                 # Tab 2: Geographic, chronological, risk & heatmap charts
    │   └── monitor/                   # Tab 3: Watchlist, editor modal, Gemini panel & audit log
    ├── data/                          # 119-record IAPP Oct 2026 baseline (3 JSON batches)
    ├── hooks/
    │   └── useTrackerStore.ts         # Shared state, localStorage persistence & audit trail
    ├── i18n/                          # Bilingual PT/EN UI and taxonomy translations
    ├── types/
    │   └── tracker.ts                 # Core TypeScript domain models
    └── utils/
        ├── analyticsData.ts           # Aggregation and drill-down helpers
        ├── offlineExport.ts           # Standalone file:// HTML generator & safety checks
        ├── offlineHtml/               # Embedded CSS/JS for offline HTML snapshots
        ├── trackerBackup.ts           # Baseline diffing and JSON backup validation
        └── trackerFilters.ts          # Search, filtering, sorting & Markdown export
```

---

## Attribution

Data baseline sourced from the **IAPP AI Legal Ethics and Responsibilities Tracker (Updated October 2026)**.
