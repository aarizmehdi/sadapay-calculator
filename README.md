# SadaPay Calculator

Cross-border USD/PKR fee, Federal Board of Revenue (FBR) withholding tax, and traditional bank comparison calculator for Pakistani digital cardholders.

**Live Product:** [https://sadapay-calculator.vercel.app](https://sadapay-calculator.vercel.app)  
**Source Repository:** [https://github.com/aarizmehdi/sadapay-calculator](https://github.com/aarizmehdi/sadapay-calculator)  
**Author:** [Aariz Mehdi](https://aarizm.dev)  
**License:** MIT (declared in repository documentation; no standalone `LICENSE` file is currently present in the repository root)

> **Disclaimer:** Independent open-source project by Aariz Mehdi. Not affiliated with SadaPay. Exchange rates, fees, and tax outputs are indicative estimates only.

---

## What It Is

### Plain Overview

When you pay for a USD-denominated service or purchase in Pakistan using a PKR card, the amount deducted from your account is significantly higher than `USD × interbank rate`. Card issuers apply international transaction fees, banks apply FX markups and network charges, and the Federal Board of Revenue (FBR) levies withholding tax (WHT) on the gross total (base amount plus fees), with different rates for tax filers and non-filers.

SadaPay Calculator answers two practical questions in seconds:

1. **How much PKR will actually be deducted?** Enter a USD charge (or switch to `PKR → USD` to see how much USD a PKR budget covers) and choose Filer or Non-Filer to see the itemized base amount, international transaction fee, WHT, and total payable PKR.
2. **How much does SadaPay save compared to a traditional bank?** View the estimated savings against traditional Pakistani banks using SadaPay's published up-to-10% cross-border cost benchmark, and copy the summary in one click.

### Technical Overview

SadaPay Calculator is a Next.js 16 (App Router) and TypeScript web application built around a stateless client-side calculation engine (`src/lib/calculations.ts`) paired with a lightweight server-side Route Handler (`src/app/api/rate/route.ts`).

- **FX Rate Resolution:** On mount, the client checks a 1-hour `localStorage` cache (`sadapay-last-rate`), then requests `/api/rate`, which sequentially queries `open.er-api.com` and `api.frankfurter.app` server-side with 5-second timeouts to avoid browser CORS errors and client network restrictions, falling back to `279.50` PKR/USD if all upstream requests fail. Users can override the rate inline at any time.
- **Calculation Pipeline:** All conversion, fee, WHT, and savings math runs deterministically in browser memory using constants in `src/lib/constants.ts`. No user amounts are transmitted to the server or persisted in a database.

---

## Who It Is For and the Problem It Solves

### Target Audience

- **Pakistani freelancers and remote workers** paying for international software subscriptions, cloud tools, and USD invoices.
- **Individual cardholders and online shoppers** comparing real landed PKR costs on SadaPay against traditional Pakistani bank debit or credit cards.
- **Founders and finance teams** estimating net PKR cash outflow for international SaaS expenses under filer vs. non-filer tax statuses.

### The Problem

1. **Headline FX converters understate card debits:** Standard currency converters multiply the USD price by the mid-market rate and omit SadaPay's 6% international transaction fee (plus a flat Rs. 55 surcharge on transactions at or below Rs. 800).
2. **WHT compounds on top of fees:** FBR withholding tax (5% for filers, 10% for non-filers) is applied to the gross amount (`Base PKR + Applicable Fees`), not solely the base converted amount.
3. **Bank cost comparisons require manual spreadsheets:** Traditional Pakistani banks charge higher cross-border costs (modeled at 7% bank markup plus 3% network fee, matching SadaPay's published 10% statement) on top of the same WHT rules, making quick mental comparison error-prone.

---

## How It Works

### Step-by-Step Execution

1. **Resolve the USD/PKR exchange rate:** `CalculatorCard` triggers `fetchExchangeRate()` on mount. It checks browser `localStorage` for a cached rate younger than 1 hour, queries `GET /api/rate` if expired or missing, or applies the fallback rate (`279.50` PKR/USD). Clicking the edit icon in `FXRateBanner` activates a manual rate override that supersedes the fetched rate immediately.
2. **Select conversion direction:** Toggle between `USD → PKR` (default) and `PKR → USD`. In `PKR → USD` mode, the entered PKR budget is divided by `effectiveRate` to derive the equivalent `usdAmount`.
3. **Enter amount and tax status:** Type a positive decimal amount into `AmountInput` and select `Filer` (5% WHT) or `Non-Filer` (10% WHT) in `FilerToggle`.
4. **Compute itemized totals:** `calculateBreakdown(usdAmount, effectiveRate, filerStatus)` computes identical `basePkr` values for both SadaPay and traditional banks, applies each provider's fee rules, calculates WHT on each provider's gross amount, and derives `savings = bankTotal - sadapayTotal`.
5. **Inspect and export:** Results render in a responsive two-column grid (`FeeBreakdown` and `BankComparison`), with a one-click `Copy Results` button writing a formatted summary to the clipboard.

### Verified Fee and Tax Logic

> **Tax and Fee Assumption Date Stamp:** Hardcoded parameters in `src/lib/constants.ts` and `src/lib/calculations.ts` reflect the **July to December 2026 SadaPay Schedule of Charges** research documented in the repository on **2026-07-03**, together with FBR withholding tax slabs (`5%` filer, `10%` non-filer). These values are static code constants and are not dynamically fetched from SadaPay or FBR.

#### Constants (`src/lib/constants.ts`)

| Constant | Code Value | Meaning |
| :--- | :--- | :--- |
| `INTNL_FEE_RATE` | `0.06` | SadaPay 6% international transaction fee |
| `INTNL_FEE_FLAT` | `55` | SadaPay Rs. 55 flat surcharge when `basePkr <= 800` |
| `INTNL_FEE_THRESHOLD` | `800` | PKR threshold (`<= 800`) for applying `INTNL_FEE_FLAT` |
| `BANK_MARKUP_RATE` | `0.07` | Traditional bank estimated FX markup (7%) |
| `NETWORK_FEE_RATE` | `0.03` | Traditional bank estimated network fee (3%) |
| `WHT_FILER` | `0.05` | FBR Withholding Tax for tax filers (5%) |
| `WHT_NONFILER` | `0.10` | FBR Withholding Tax for non-filers (10%) |
| `FALLBACK_RATE` | `279.50` | Hardcoded fallback USD/PKR rate (`exchange-rate.ts` and `route.ts`) |

#### Exact Formulas (`src/lib/calculations.ts`)

Both SadaPay and Traditional Bank columns start from the same interbank baseline:

```text
effectiveRate = manualRate ? parseFloat(manualRate) : rateResult.rate
usdAmount     = mode === 'usd-to-pkr' ? inputAmount : inputAmount / effectiveRate
basePkr       = usdAmount * effectiveRate
whtRate       = filerStatus === 'filer' ? 0.05 : 0.10

SadaPay:
  sadapayFee   = basePkr <= 800 ? 55 + (basePkr * 0.06) : basePkr * 0.06
  sadapayGross = basePkr + sadapayFee
  sadapayWht   = sadapayGross * whtRate
  sadapayTotal = sadapayGross + sadapayWht

Traditional Bank (modeled per SadaPay's published 10% statement):
  bankMarkup   = basePkr * 0.07
  networkFee   = basePkr * 0.03
  bankGross    = basePkr + bankMarkup + networkFee
  bankWht      = bankGross * whtRate
  bankTotal    = bankGross + bankWht

Savings:
  savings      = bankTotal - sadapayTotal
```

**Note on code comments vs. runtime behavior:** JSDoc comments in `src/lib/calculations.ts` and `src/lib/types.ts` mention `3.5%` bank markup and `1.5%` network fee, and the comment in `src/lib/constants.ts` mentions "under Rs. 800". At runtime, `calculateBreakdown()` executes `BANK_MARKUP_RATE = 0.07` (7%), `NETWORK_FEE_RATE = 0.03` (3%), and `pkrAmount <= 800` (inclusive of Rs. 800).

#### Worked Example (`$100.00 USD` at `279.50 PKR/USD`, `Filer`)

| Line Item | SadaPay | Traditional Bank Model |
| :--- | :--- | :--- |
| Base Amount (`100 * 279.50`) | `27,950.00 PKR` | `27,950.00 PKR` |
| International / Cross-Border Fees | `1,677.00 PKR` (6%) | `2,795.00 PKR` (7% markup + 3% network) |
| Gross Taxable Subtotal | `29,627.00 PKR` | `30,745.00 PKR` |
| FBR Withholding Tax (`5%` of gross) | `1,481.35 PKR` | `1,537.25 PKR` |
| **Total Payable** | **`31,108.35 PKR`** | **`32,282.25 PKR`** |
| **Net Savings with SadaPay** | **`1,173.90 PKR`** | |

*(Displayed PKR values in the UI are rounded to whole rupees via `Intl.NumberFormat('en-PK', { style: 'currency', currency: 'PKR', maximumFractionDigits: 0 })`.)*

---

## Features

### Conversion and Exchange Rate Engine

- **Bidirectional Conversion Modes:** Toggle between `USD → PKR` and `PKR → USD` inside `CalculatorCard.tsx`, dynamically updating input labels (`USD Amount` / `PKR Amount`), currency prefixes (`$` / `Rs.`), and live conversion summary readouts.
- **Server-Side FX Proxy (`/api/rate`):** Fetches live USD/PKR rates on the server from `open.er-api.com` with automatic failover to `api.frankfurter.app`.
- **Client `localStorage` Caching:** Caches the retrieved rate in `sadapay-last-rate` with a 1-hour (`3,600,000 ms`) TTL and displays a `(cached)` badge in `FXRateBanner.tsx`.
- **Hardcoded Fallback & Error State:** Reverts to `279.50` PKR/USD and shows a `(fallback rate)` warning prompt if `/api/rate` fails or times out on the client.
- **Manual Rate Override:** Inline edit control in `FXRateBanner.tsx` lets users set a custom exchange rate and immediately recalculate all totals.

### Fee, Tax, and Bank Comparison Engine

- **Tiered International Transaction Fee:** Applies `6%` on base amounts above `Rs. 800`, and `Rs. 55 + 6%` on base amounts at or below `Rs. 800`.
- **Filer / Non-Filer WHT Toggle:** Segmented control (`FilerToggle.tsx`) switches FBR WHT between `5%` and `10%`, computed on gross `(Base PKR + Applicable Fees)`.
- **Bank Comparison & Savings Badge:** Displays SadaPay's published 10% traditional bank cross-border cost notice and highlights calculated PKR savings (`bankTotal - sadapayTotal`) in `BankComparison.tsx`.

### UI, Export, and Discoverability

- **One-Click Clipboard Copy:** `Copy Results` button exports USD amount, exchange rate, SadaPay total, bank total, and savings to the clipboard with a 2-second confirmation state.
- **GSAP Animations:** Row reveal transitions (`opacity`, `y`) in `FeeBreakdown.tsx` and badge reveal plus subtle green `textShadow` pulse in `BankComparison.tsx`.
- **Responsive Layout & Brand Palette:** Tailwind CSS v4 theme tokens (`#072333` navy, `#0a2e42` light navy, `#00b4d8` accent, `Inter` font) with a `grid-cols-1 md:grid-cols-2` layout that stacks vertically below `768px`.
- **SEO & Web App Metadata:** Includes Schema.org `WebApplication` JSON-LD, OpenGraph/Twitter meta tags, `public/site.webmanifest` PWA manifest, `robots.txt` (`/api/` disallowed), and `sitemap.xml`.

---

## Architecture

SadaPay Calculator uses a two-tier Next.js App Router architecture: a static shell plus client-side interactive calculator paired with one dynamic server route handler (`/api/rate`).

```mermaid
flowchart TD
    User["User Browser"] --> Page["src/app/page.tsx (App Shell)"]
    Page --> Card["CalculatorCard.tsx (Client State)"]

    Card --> Banner["FXRateBanner.tsx"]
    Card --> Input["AmountInput.tsx"]
    Card --> Toggle["FilerToggle.tsx"]
    Card --> FeePanel["FeeBreakdown.tsx"]
    Card --> BankPanel["BankComparison.tsx"]

    Card --> Calc["src/lib/calculations.ts + constants.ts"]
    Banner --> RateLib["src/lib/exchange-rate.ts"]
    RateLib --> LocalStorage["Browser localStorage (sadapay-last-rate, 1h TTL)"]
    RateLib -->|"GET /api/rate (8s timeout)"| ApiRoute["src/app/api/rate/route.ts"]

    ApiRoute -->|"1st try (5s timeout)"| OpenER["open.er-api.com/v6/latest/USD"]
    ApiRoute -->|"2nd try (5s timeout)"| Frankfurter["api.frankfurter.app/latest?from=USD&to=PKR"]
    ApiRoute -->|"All failed"| ServerFallback["Hardcoded 279.50 Fallback"]
```

### Module Responsibilities

| File | Responsibility |
| :--- | :--- |
| `src/app/layout.tsx` | Root HTML shell, Google `Inter` font, SEO/OpenGraph/Twitter metadata, Schema.org JSON-LD, Google Analytics (`gtag.js`) |
| `src/app/page.tsx` | Top header with GitHub repository link, main container hosting `CalculatorCard`, footer attribution and disclaimer |
| `src/app/globals.css` | Tailwind CSS v4 import and `@theme inline` custom color/font variables |
| `src/app/api/rate/route.ts` | Server-side FX proxy querying `open.er-api.com` and `api.frankfurter.app` with HTML/type validation and `279.50` fallback |
| `src/components/CalculatorCard.tsx` | Primary state container (`mode`, `inputAmount`, `filerStatus`, `rateResult`, `manualRate`, `copied`), `USD ↔ PKR` derivation, and clipboard formatter |
| `src/components/FXRateBanner.tsx` | Loading skeleton, live/cached/fallback rate indicator, timestamp, and inline manual rate input |
| `src/components/AmountInput.tsx` | Sanitized decimal text input (`[0-9.]`) supporting dynamic currency label and prefix |
| `src/components/FilerToggle.tsx` | Accessible segmented toggle (`aria-pressed`) for `filer` vs. `non-filer` |
| `src/components/FeeBreakdown.tsx` | SadaPay itemized breakdown (`Base Amount`, `International Fee`, `Withholding Tax`, `Total Payable`) with GSAP row entrance |
| `src/components/BankComparison.tsx` | Traditional bank 10% cost notice and GSAP-animated savings badge |
| `src/lib/calculations.ts` | Pure functions `calculateBreakdown()`, `formatPKR()`, and `formatUSD()` |
| `src/lib/constants.ts` | Fee rates, threshold, bank markup/network rates, and WHT percentages |
| `src/lib/exchange-rate.ts` | Client-side rate loader (`localStorage` cache, `/api/rate` fetch, hardcoded `279.50` fallback) |
| `src/lib/types.ts` | TypeScript interfaces (`FilerStatus`, `CalculationResult`) |

---

## Tech Stack

Versions verified directly from `package.json` and `package-lock.json`:

| Layer | Technology | Declared (`package.json`) | Resolved (`package-lock.json`) | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| Framework | Next.js (App Router) | `16.2.10` | `16.2.10` | SSR/static routing, metadata, and `/api/rate` Route Handler |
| UI Runtime | React & React DOM | `19.2.4` | `19.2.4` | Component rendering and interactive client state |
| Language | TypeScript | `^5` | `5.9.3` | Strict static typing (`strict: true`, `@/*` path alias) |
| Styling | Tailwind CSS & `@tailwindcss/postcss` | `^4` | `4.3.2` | Utility styling and `@theme inline` design tokens |
| Animations | GSAP | `^3.15.0` | `3.15.0` | Row entrance and savings badge pulse animations |
| Linting | ESLint & `eslint-config-next` | `^9` / `16.2.10` | `9.39.4` / `16.2.10` | Core Web Vitals and TypeScript lint rules |
| Type Definitions | `@types/node`, `@types/react`, `@types/react-dom` | `^20`, `^19`, `^19` | `20.19.43`, `19.2.17`, `19.2.3` | Node and React 19 type declarations |
| Hosting | Vercel | N/A | N/A | Production deployment at `sadapay-calculator.vercel.app` |

---

## Repository Structure

```text
sadapay-calculator/
├── eslint.config.mjs              # ESLint 9 flat config (Next Core Web Vitals + TypeScript)
├── next.config.ts                 # Next.js configuration (default options)
├── package.json                   # Project manifest and npm scripts
├── package-lock.json              # Exact dependency lockfile (Node >= 20.9.0 for Next 16.2.10)
├── postcss.config.mjs             # PostCSS setup with @tailwindcss/postcss
├── tsconfig.json                  # TypeScript strict config with @/* -> ./src/* alias
├── README.md                      # Project documentation
├── public/
│   ├── favicon.svg                # Navy #072333 "S" SVG icon
│   ├── site.webmanifest           # PWA standalone manifest
│   └── *.svg                      # Standard Next.js template SVGs (file, globe, next, vercel, window)
└── src/
    ├── app/
    │   ├── api/
    │   │   └── rate/
    │   │       └── route.ts       # GET /api/rate FX proxy endpoint
    │   ├── favicon.ico            # Legacy ICO favicon
    │   ├── globals.css            # Tailwind v4 theme tokens and base body styles
    │   ├── layout.tsx             # Root layout, SEO metadata, JSON-LD, Google Analytics
    │   ├── page.tsx               # Home page shell (header, main calculator, footer)
    │   ├── robots.ts              # /robots.txt generator (allows /, disallows /api/)
    │   └── sitemap.ts             # /sitemap.xml generator
    ├── components/
    │   ├── AmountInput.tsx        # Numeric currency input
    │   ├── BankComparison.tsx     # Traditional bank comparison and savings card
    │   ├── CalculatorCard.tsx     # Main calculator orchestrator and copy-to-clipboard handler
    │   ├── FXRateBanner.tsx       # Exchange rate display, status indicator, manual override
    │   ├── FeeBreakdown.tsx       # SadaPay itemized fee and WHT breakdown
    │   └── FilerToggle.tsx        # Filer / Non-Filer segmented control
    └── lib/
        ├── calculations.ts        # Fee, WHT, savings math and currency formatters
        ├── constants.ts           # Static SadaPay, bank, and FBR rate constants
        ├── exchange-rate.ts       # Client cache + /api/rate client + fallback handler
        └── types.ts               # FilerStatus and CalculationResult types
```

---

## API Reference

### `GET /api/rate`

Implemented in `src/app/api/rate/route.ts`. Fetches the current `USD → PKR` exchange rate server-side without accepting query parameters or request bodies.

#### Upstream Resolution Order

1. `https://open.er-api.com/v6/latest/USD` (5-second timeout via `AbortSignal.timeout(5000)`)
2. `https://api.frankfurter.app/latest?from=USD&to=PKR` (5-second timeout via `AbortSignal.timeout(5000)`)
3. Hardcoded fallback (`279.50`)

Each upstream response must return HTTP `2xx`, not start with `<` (rejecting HTML block or error pages), parse as valid JSON, and contain a positive numeric `data.rates.PKR`.

#### Responses (`200 OK`, `application/json`)

Upstream provider succeeded:

```json
{
  "rate": 279.5,
  "source": "open.er-api"
}
```

*(Where `"source"` is `"open.er-api"` or `"frankfurter"`.)*

Both upstream providers failed or timed out:

```json
{
  "rate": 279.5,
  "source": "fallback"
}
```

### Metadata Routes

| Route | File | Output |
| :--- | :--- | :--- |
| `GET /robots.txt` | `src/app/robots.ts` | Allows `/`, disallows `/api/`, links `https://sadapay-calculator.vercel.app/sitemap.xml` |
| `GET /sitemap.xml` | `src/app/sitemap.ts` | XML sitemap referencing `https://sadapay-calculator.vercel.app` (plus `/builds` and `/agents`; see [Limitations](#limitations)) |

---

## Data Flow

```mermaid
sequenceDiagram
    participant U as User
    participant C as CalculatorCard
    participant L as localStorage
    participant E as exchange-rate.ts
    participant R as GET /api/rate
    participant FX as Upstream FX APIs

    C->>E: fetchExchangeRate() on mount
    E->>L: Read "sadapay-last-rate"
    alt Cached entry < 1 hour old
        L-->>E: Return cached rate
        E-->>C: { rate, timestamp, source: "cache" }
    else Cache miss or expired
        E->>R: fetch("/api/rate") [8s timeout]
        R->>FX: open.er-api.com then frankfurter.app [5s each]
        alt Upstream returns valid PKR rate
            FX-->>R: JSON { rates: { PKR } }
            R-->>E: 200 { rate, source }
            E->>L: Save { rate, timestamp }
            E-->>C: { rate, timestamp, source: "api" }
        else Client fetch fails or times out
            E-->>C: { rate: 279.50, timestamp, source: "fallback" }
        end
    end
    U->>C: Set mode, amount, filer status, or manual rate
    C->>C: calculateBreakdown(usdAmount, effectiveRate, filerStatus)
    C-->>U: Render FeeBreakdown, BankComparison, and Copy Results
```

### Key State Transitions in `CalculatorCard.tsx`

- **Effective rate precedence:** Whenever `manualRate` is non-empty, `parseFloat(manualRate)` overrides `rateResult.rate`.
- **Zero/empty guard:** Calculations only run when `usdAmount > 0 && effectiveRate > 0`; otherwise `result` is `null` and prompt placeholders render.
- **Reverse mode derivation:** In `pkr-to-usd` mode, `usdAmount` is computed as `inputAmount / effectiveRate`, then passed into the identical `calculateBreakdown()` pipeline so `basePkr` reconciles back to the entered PKR value.

---

## Getting Started

### Prerequisites

- **Node.js:** `>= 20.9.0` (required by `next@16.2.10` in `package-lock.json`)
- **npm:** Included with Node.js (`package-lock.json` uses lockfile v3)

### Local Setup

```bash
git clone https://github.com/aarizmehdi/sadapay-calculator.git
cd sadapay-calculator
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Available Scripts (`package.json`)

| Command | Underlying Script | Purpose |
| :--- | :--- | :--- |
| `npm run dev` | `next dev` | Starts local Next.js development server |
| `npm run build` | `next build` | Compiles production application bundle |
| `npm run start` | `next start` | Runs the compiled production Next.js server |
| `npm run lint` | `eslint` | Runs ESLint (`eslint-config-next` Core Web Vitals + TypeScript) |

---

## Environment Variables

No environment variables are required to develop, build, or run SadaPay Calculator. A full repository scan shows zero `process.env` references in `src/` or `next.config.ts`.

| Variable Name | Required | Notes |
| :--- | :--- | :--- |
| *(None)* | No | All FX endpoints (`open.er-api.com`, `api.frankfurter.app`) are unauthenticated public endpoints, and fee constants live in `src/lib/constants.ts`. Google Analytics (`gtag.js`) is configured directly in `src/app/layout.tsx`. |

---

## Deployment

The production application is deployed on Vercel at [https://sadapay-calculator.vercel.app](https://sadapay-calculator.vercel.app) (referenced as `SITE_URL` in `src/app/layout.tsx`, `src/app/robots.ts`, and `src/app/sitemap.ts`).

- **Build command:** `npm run build`
- **Start / runtime:** Standard Next.js App Router runtime supporting static page rendering (`/`) and serverless Route Handler execution (`/api/rate`).
- **Repository CI/CD note:** Per existing repository documentation, pushes to `main` trigger Vercel deployments via GitHub integration. No `vercel.json` or `.github/workflows/` files are checked into the repository.

---

## Security and Privacy

- **Stateless Financial Inputs:** User-entered USD/PKR amounts and filer/non-filer selections remain exclusively in browser React state and are never sent to `/api/rate` or any backend database.
- **Minimal Browser Storage:** Only the latest USD/PKR exchange rate and timestamp (`{ rate, timestamp }`) are stored in `localStorage` under `sadapay-last-rate` with a 1-hour expiry (`3,600,000 ms`).
- **Isolated Server FX Proxy:** `GET /api/rate` accepts no user inputs, sends no client cookies or headers to external FX providers, enforces a 5-second timeout (`AbortSignal.timeout(5000)`), rejects HTML responses (`text.startsWith('<')`), and validates positive numeric `rates.PKR` values.
- **No Secrets or Auth Surface:** The codebase contains no user accounts, databases, API keys, or secret environment variables.
- **Analytics Disclosure:** `src/app/layout.tsx` embeds Google Analytics (`gtag.js`, loaded with `strategy="afterInteractive"`), which sends standard browser usage telemetry to Google when loaded in a browser.

---

## Limitations

Every limitation below is directly observable in the current source files:

1. **Static Fee and Tax Constants:** Fee rates (`6%`, `Rs. 55` at `<= Rs. 800`), bank cost estimates (`7%` + `3%`), and FBR WHT rates (`5%` filer, `10%` non-filer) are hardcoded in `src/lib/constants.ts` (July to December 2026 baseline) and do not dynamically sync with SadaPay or FBR policy changes.
2. **Estimated Traditional Bank Model & Partial UI Itemization:** Traditional bank comparisons use SadaPay's published up-to-10% cross-border cost claim (`7%` markup + `3%` network fee) on the same interbank rate rather than live spreads from individual Pakistani banks. In addition, `BankComparison.tsx` displays only the 10% statement notice and final `You Save` badge rather than itemizing `bankMarkup`, `networkFee`, `bankWht`, and `bankTotal` on screen (though `bankTotal` is computed and included in `Copy Results`).
3. **Server Fallback Caching Edge Case:** When both upstream FX APIs fail inside `/api/rate`, the route returns HTTP `200` with `{ rate: 279.5, source: "fallback" }`. Because `fetchExchangeRate()` in `src/lib/exchange-rate.ts` checks only `typeof data.rate === 'number' && data.rate > 0` without inspecting `data.source === 'fallback'`, the client caches `279.50` in `localStorage` for 1 hour as `source: 'api'` and does not trigger the fallback warning banner.
4. **No Manual Cache Refresh Control:** Once a rate is cached in `localStorage`, there is no button in `FXRateBanner.tsx` to force a fresh fetch before the 1-hour TTL expires (users must use manual override or clear browser storage).
5. **Input and Clipboard Formatting Quirks:**
   - In `AmountInput.tsx`, React stores parsed `number` state on every change event, which immediately strips trailing decimal points (such as typing `10.`) during input.
   - In `FXRateBanner.tsx`, the manual rate input does not strip non-numeric characters; entering invalid text causes `parseFloat(manualRate)` to return `NaN` and hides calculation results until fixed or cleared.
   - In `CalculatorCard.tsx`, `handleCopy()` interpolates raw `result.usdAmount` (`$${result.usdAmount}`) without `formatUSD()`, producing unrounded decimals in `PKR → USD` mode.
6. **Minor UI, Metadata, and Documentation Gaps:**
   - `FeeBreakdown.tsx` displays a static `6%` Schedule of Charges subtext label even when `basePkr <= 800` and the `Rs. 55` flat surcharge is included in the calculated fee total.
   - `src/app/layout.tsx` references `/og-image.png` for OpenGraph and Twitter cards, but `public/og-image.png` does not exist in `public/`.
   - `src/app/sitemap.ts` lists `/builds` and `/agents` routes that do not exist in `src/app/`.
   - JSDoc comments in `src/lib/calculations.ts` and `src/lib/types.ts` reference outdated `3.5%` / `1.5%` bank rates, while runtime execution uses `0.07` / `0.03` from `src/lib/constants.ts`.
   - No standalone `LICENSE` file exists in the repository root despite the MIT license declaration in documentation.
7. **No Automated Test Suite:** `package.json` and `src/` currently contain no unit, integration, or end-to-end test files.

---

## Roadmap (Planned)

The following items are **planned** engineering improvements directly tied to current codebase gaps:

- **Planned:** Itemize traditional bank breakdown rows (`bankMarkup`, `networkFee`, `bankWht`, `bankTotal`, already calculated in `src/lib/calculations.ts`) in `BankComparison.tsx`.
- **Planned:** Propagate `data.source === 'fallback'` from `/api/rate` through `fetchExchangeRate()` so upstream outages do not write the `279.50` fallback into `localStorage` and consistently display the fallback notice.
- **Planned:** Add an explicit cache-bust/refresh button in `FXRateBanner.tsx`, numeric input sanitization for manual rates, string-backed decimal buffering in `AmountInput.tsx`, and `formatUSD()` formatting inside `Copy Results`.
- **Planned:** Add unit tests covering `calculateBreakdown()` boundary conditions (`<= Rs. 800`, `PKR → USD` reverse math, filer/non-filer WHT), align stale code comments, add `public/og-image.png`, remove non-existent `/builds` and `/agents` entries from `src/app/sitemap.ts`, and include a root `LICENSE` file.

---

## Contributing

Contributions are welcome via pull requests:

1. Fork [https://github.com/aarizmehdi/sadapay-calculator](https://github.com/aarizmehdi/sadapay-calculator).
2. Create a feature or fix branch (`git checkout -b fix/your-change`).
3. Install dependencies (`npm install`) and verify code quality before opening a pull request:
   - `npm run lint`
   - `npm run build`
4. Open a pull request describing the change and citing official SadaPay Schedule of Charges or FBR circulars if modifying fee or tax constants in `src/lib/constants.ts`.

## License

MIT (as declared in repository documentation; no standalone `LICENSE` file is currently committed in the root directory).

## Author

**Aariz Mehdi**  
Website: [https://aarizm.dev](https://aarizm.dev)  
GitHub: [https://github.com/aarizmehdi](https://github.com/aarizmehdi)
