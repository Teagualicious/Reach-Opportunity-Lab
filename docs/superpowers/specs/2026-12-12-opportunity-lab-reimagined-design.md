# Opportunity Lab, reimagined: design proposal

**Status:** Proposed. Awaiting owner approval. Nothing in this document is built or decided.
**Date:** 2026-12-12
**Visuals:** design canvas "Opportunity Lab reimagined: call sheet concept", https://claude.ai/artifact/MHrWBCRAwnHQQhte8Kytxu (private to the owner). The canvas is the reference for layout and wording of all seven screens.

This document covers the analysis of the current app, the reimagined concept, the scope of a real-data Charlotte prototype, the path to North Carolina and then nationwide, and the testing that is actually required. The task-level build plan is written after this design is approved.

## 1. Why rebuild

The owner asked to reimagine the concept from the ground up, deliver a working prototype on real data for the full Charlotte / North Carolina market, and then expand nationwide.

### What the audit found

The audit covered the code, the running app at 1440×900 and 393×852, the documentation and history, and live probes of public data sources.

**Works, and worth carrying forward**

- The brief sequence: why now, lead with, decision maker, next step.
- The contact status taxonomy (verified, likely, generic, missing, suppressed) and the rule that a suppressed contact has no Call or Email.
- Pure domain logic kept apart from React and MapLibre; fail-fast data loading; string ZIP ids.
- The MapLibre feature-state choropleth technique (one source, diffed state writes).
- Honest labelling of synthetic data, and the client/internal separation.
- Small tested helpers: `geometryBounds`, `useViewportMode`.

**Does not work**

- Every number is synthetic. Scores, households, income and categories are a hash of the ZIP string; dollars are households × ~1.8; the seven regions all score 70 or 71.
- The data grain is one record per ZIP. There is no business, account, product or date. An "account" is one of 24 names chosen by list position, so the same business is an existing account on one tab and a prospect on another.
- A seller reaches a name and phone in two clicks but never gets a checkable reason or something to say. Nothing can be logged, snoozed or corrected.
- The app opens on the leadership map. The seller queue is gated behind a region and county drill-down, and the map takes 54% of the screen to show one polygon.
- Most type is 7 to 9px. Guide cards permanently occupy the working rail.
- The stated first priorities (Account Whitespace, Retention) need a private book of accounts that has never been delivered, so nothing real can stand behind them.
- Single-file offline delivery costs about 1,000 lines plus a workflow, blocks tiles and authentication, and cannot carry real data under the project's own rules.
- Documentation is about half of all line churn, duplicated across eleven files and stale at the top. The fourteen-week board has 89 of 118 open cards blocked on approvals outside the project.

### What real data is proven available

Pulled and measured from this development environment:

| Data | What it gives | Measured |
|---|---|---|
| Overture Maps Places (open, monthly) | Real businesses: name, category, address, coordinates, phone, website | 194,709 points in the 22-county Charlotte market; about 133,000 high-confidence. 454,000 usable in NC; 13.8 million in the US |
| Category mapping | Advertiser verticals from Overture's taxonomy | 39 ordered rules cover 96.7%. Mecklenburg: 4,053 home services, 6,913 healthcare practices, 1,339 legal, 417 auto dealers |
| Census ACS 2020–2024 by ZIP area | Households, income, home ownership, age, with margins of error | 207 ZIP areas in the Charlotte market, 853 in NC, 33,791 in the US |
| Protomaps basemap (OpenStreetMap) | Street-level vector basemap as one static file | 254 MB for the Charlotte market |

Feasible but not yet run (hosts are blocked in the development container; they run in CI or on the owner's machine): a one-request-per-site scan for advertising tags, SBA loan and building-permit triggers, Census business counts, FCC footprint data.

Not available publicly: who is a Spectrum Reach customer, what any business spends, TV ad occurrence, bulk ad-library data, named decision makers, ad-zone boundaries.

### The central tension

Real public data on its own supports market context and prospecting, which is the lane the product direction marks secondary. The first two priorities, growing and keeping existing accounts, need the seller's own book, and that book may not enter Git.

## 2. The concept

**A weekly call sheet built from the seller's own book, on top of the real public business universe.**

The join happens on the seller's device. The public data package says nothing about who is a customer. The seller pastes a list of account names; matching runs in the browser; the book is stored only in that browser. This keeps Account Whitespace and Retention first, uses only real data, and puts no private data in Git or on a server.

### Principles

1. **Queue first, map as evidence.** The home screen is a ranked list from the seller's book. The map appears where it is the best evidence: a business's locations against the area around them.
2. **Every line has a receipt.** Each fact shows its class (Observed, Your book, Assumed), its source and its date.
3. **No scores and no dollar figures.** Order is rule-based and stated in words under the list. Modelled dollars are not shown until they are calibrated against outcomes.
4. **Nothing is invented about a real business.** No fabricated customer status, spend, or decision maker. Named contacts come only from the seller's book; the public main line is labelled as a public listing.
5. **The reward is something to bring.** One click from a brief to a client-safe one-page leave-behind.
6. **Never pad.** If seven accounts have a reason this week, the sheet shows seven.

### Surfaces

| Surface | Purpose | Primary user |
|---|---|---|
| **Sheet** (home) | Up to ten accounts for the week, each with one reason that can be checked. The brief for the selected row sits open beside the list. | Seller |
| **Brief** | Why now, lead with (one line the seller can rewrite), ask for, what is around them, what to bring, outcome after the call. Works for any business; one that is not in the book shows public facts only and "Ownership unknown: check CRM". | Seller |
| **Footprint** | Opened from a brief. The account's locations, the ZIP areas around them, other listings in its category, and (once a zone table exists) the zones it buys. | Seller |
| **Leave-behind** | Client-safe one-pager built from public facts only, through a separate render path. | Client, via seller |
| **Your book** | Paste and match; which reasons the book turns on; export an encrypted copy; wipe. | Seller |
| **Market** (secondary) | Open listings by category and county, with a map of one category against a relevant Census measure. Counts only; never labelled penetration. Any listing opens a brief. | Seller, market lead |

Expanded (1440×900) and compact (393×852) layouts both apply, through the existing 900px viewport contract.

**The book import.** Input is a pasted column or a CSV with a header row, one row per account. If a file has several rows for one account (one per flight), rows collapse by name and keep the latest flight end. Recognised columns, all optional except the name: name, phone, website, city, ZIP, products, zones, flight end, contact name, contact phone. With names only, matching is by exact unique name plus the pick list, and flight dates and products are added per row when a reason asks for them. What a real export actually contains is the first open question for the owner (section 8).

**The leave-behind contains:** the business name and date; its locations as a numbered list and pins on a small map; households, owner-occupied households (or the measure that fits the category) and the count of ZIP areas centred within the assumed radius; a table of the ZIP areas with the most of that measure, with median income and its margin; and a sources line. Nothing else.

### Reasons and order

| Reason | Lane | Fires when | Needs |
|---|---|---|---|
| Renewal | KEEP | Flight ends within 45 days | Flight end date in the book |
| Account changed | KEEP | A location is marked closed, or its site fails two scans in a row | Listings; site scan |
| New location | GROW | The account has a listing not present in the two prior releases | Three archived monthly releases |
| Digital elsewhere | GROW | Advertising tags found on its site and the book lists no digital product | Site scan that has passed its accuracy check; products in the book |
| Outside zones bought | GROW | A location sits outside the zones the account buys | Zone-to-ZIP table; zones in the book |
| Season | GROW | The category's planning month, from an owner-kept calendar | Category-by-month table |

A missing product answer is asked on the row ("Does this account buy digital with you?") rather than assumed. An absent tag never forms a reason.

Order, stated under the list: deadlines inside 14 days; accounts that changed; new evidence this cycle; later renewals and season. One row per account. The list is fixed for the week and recomputed on Monday or on re-import. A dismissal holds until the underlying fact changes. The thresholds are starting values, not validated ones.

When more accounts qualify than fit, the tie-break inside a tier is: soonest date first (deadline date, or evidence date), then the account shown least recently, then name. Season can add at most three rows a week. These are the builder's calls; they are a product decision in practice and are open to the owner.

After a call the seller records one outcome (Reached, Meeting set, Proposal, Not now) and can copy a plain-text call note for the CRM. Outcome counts by reason, with no business names, can be exported; they are the evidence for whether each reason earns its place.

### What the product refuses to show

Any score, index or grade; any dollar figure; customer or prospect status the seller did not enter; an invented or "verified" decision maker; Call or Email for a suppressed business; "spending on" claims (only "tag installed, seen on date"); "opened" or "closed" as dated events (only "first seen in" or "marked closed in" a named release); any Census value that is missing or whose margin exceeds a third of the estimate; reach, coverage or audience claims; competitor names or advertising activity on a client page.

## 3. Approaches considered

| | Approach | Trade-off |
|---|---|---|
| **A (recommended)** | Call sheet from a local-only book, over the public universe; Market as a secondary screen | Keeps growth and retention first with real data and no private data in Git. Depends on sellers being allowed to paste account names into a browser tool, and on a thin first week of signals. |
| B | Market-first map on real data (the current concept made real) | Fastest and most demonstrable. But a Census choropleth with business dots is a commodity, it is the prospecting lane the product direction demoted, and it overlaps the in-house New Business tool. |
| C | Wait for internal account data, build the methodology first | The only route to validated whitespace and churn models. Blocked on approvals nobody on the project controls; nothing ships meanwhile. |

Three independent concepts were drafted from different lenses and scored by a skeptical seller, a sponsor and an engineer. All three chose the call-sheet chassis. Their strongest objections are folded in: weekly rather than daily; strict match tiers; a site-scan accuracy check before any reason depends on it; an "account changed" reason at the top; outcome capture; and a measured first week before screens are polished.

A brings B's visible value with it as the Market screen, without making it the home screen. C is not abandoned: section 7 states what would validate the methodology and what must be requested.

## 4. Architecture

```
pipeline/ (Python + DuckDB; run in CI or by the owner)
  market file (county list)  ->  Overture pull, filters, vertical rules,
                                 location-to-business roll-up
  ACS by ZIP area            ->  ZIP-area facts with margins
  suppression list           ->  phones and emails stripped before packaging
  release archive            ->  monthly diffs (first seen, marked closed)
        |
        v
data package, per market (NOT in Git): manifest with sources, dates and
checksums; name index; per-ZIP shards; ZIP-area facts and geometry;
basemap PMTiles
        |
        v
app (Vite + React + strict TypeScript + MapLibre + PMTiles)
  domain/   pure: match tiers, reason engine, ordering, suppression,
            ring households, client-safe leave-behind model
  data/     package loader; book store (IndexedDB)
  features/ sheet, brief, footprint, leave-behind, book, market
```

- **Stack:** unchanged (Vite, React, strict TypeScript, MapLibre, Vitest, CSS variables). Added: PMTiles, and a small Python + DuckDB pipeline.
- **Privacy by construction:** the app makes GET requests only. The book never appears in a URL. Matching runs in a Web Worker against the downloaded name index. A browser smoke test fails on any non-GET request or any book string in a URL.
- **Data modes stay explicit:** *Sample* (a synthetic fixture package and sample book, safe for Git, CI and screenshots, with a visible chip) and *Real* (the real package plus the seller's own book). They are never mixed.
- **Match tiers:** automatic only on phone or web domain, or on an exact unique name with city or ZIP. Everything else waits for the seller to pick. The match basis is shown on every brief. Agency-prefixed names ("Agency / Advertiser") are split before matching.
- **Roll-up:** locations group into one business by web domain, then name plus phone, with a group-size cap and a chain flag so shared corporate domains do not merge separate buyers.
- **ZIP areas:** businesses are assigned by point-in-polygon, not by postcode string. Ring figures use whole ZIP areas whose centre falls inside the radius, and say so.
- **Where the pipeline runs:** on the owner's machine or a private runner, writing to the private store. This public repository's CI only ever sees the synthetic fixture; the suppression list, the real package and seller corrections never pass through it.
- **Existing code:** tag the current `main` as `v1-ohio-demo`, then replace `src/`. Carry forward the items listed under "Works" in section 1. Remove the offline single-file pipeline, the Ohio data, the three workspaces, the synthetic generators and the tests that pin them.

## 5. Scope

### Stage 1: Charlotte prototype on real data

In:

- Data package for the full Charlotte market: 22 counties, 18 in North Carolina and 4 in South Carolina, built from a county-list file. The app loads this one market. (Reading of the brief: "full Charlotte/NC market" means all of the Charlotte, North Carolina market. Statewide NC is Stage 3 and is the same pipeline with more market files.)
- Release archiving from the first pipeline run. Overture keeps only two releases online, so every month not archived is lost, and New location cannot turn on until three are on file.
- Sheet, Brief, Footprint, Leave-behind, Your book, Market, in expanded and compact layouts.
- Reasons that need no unbuilt signal: Renewal, Account changed (listing part), Season. New location turns on once three releases are archived.
- Outcome capture, snooze, dismiss, fix a fact, copy call note, counts-only export.
- Visual language: the house internal-tool look (white modules under Bright Blue bands, Barlow, plain numerals, 12px type floor).

Gated, built only if the gate passes:

- Site tag scan and the Digital elsewhere reason. Gate: scan 500 Mecklenburg home-services sites; the owner hand-checks 50 where the scan reports a tag. Proposed bar: at least 45 of 50 confirmed. "Not found" is never used as a reason, so only false positives are gated.
- Outside zones bought. Gate: the owner supplies a zone-to-ZIP table.

When an outside input has not arrived, the feature stays visibly off and says what it needs. Two defaults ship so the first sheet is not empty: a draft Season calendar for the main categories, labelled Assumed and off until the owner reviews it; and default exclusions (worship, landmarks, geographic features, government, and sensitive health categories) until the owner decides otherwise. The suppression mechanism is real from day one, keyed on phone and web domain, with an empty list until one is supplied.

Out:

- Prospect queues, lookalike lists, any ranked list of businesses not in the book.
- Scores, dollars, modelled budgets.
- Named decision-maker enrichment and any paid provider.
- Server-side book, sync between devices, CRM integration, manager views.
- Client Campaign Planner and simulations.
- Single-file offline delivery.
- LLM-written narrative; reasons and lead-with lines are templates the seller can rewrite.

### Stage 2: pilot

One to three sellers for four weeks. Decided in advance: the measure (return in week three; meetings set per seller-week against their own baseline) and the result that stops the project.

### Stage 3: North Carolina

The same pipeline with the other NC market files, and a market switcher that picks a package.

### Stage 4: nationwide

One job emits a package per market (about 210). ZIP-area polygons move to PMTiles; the basemap becomes per-market extracts. The site scan runs market by market as sellers onboard. Chains get a national roll-up. Refresh monthly; archive every release, because Overture keeps only two online.

## 6. Testing: only what is required

One check per piece of non-trivial logic, plus one real-browser smoke per release. No tests for layout, generators or trivial code.

| Check | Guards |
|---|---|
| Package validator (in the pipeline) | Schema, source and date stamps, row counts, vertical-rule coverage, no contact fields on suppressed businesses |
| Roll-up | Shared-domain cap, chain flag, on a fixture |
| Match tiers | Phone or domain auto-match; name-only goes to pick; agency prefix |
| Reason engine and order | Each reason fires only on its evidence; same inputs give the same sheet; freshness windows; never pads |
| Suppression | No number, Call or Email for a suppressed business |
| Ring households | Whole ZIP areas by centre; no value shown when the margin is too wide |
| Client-safe leave-behind | The render model contains no book fact, reason, tag or contact |
| Tag rules (only if the scan ships) | Detection on fixture pages; two-in-a-row rule |
| Browser smoke, 1440×900 and 393×852 | Paste fixture book, sheet, brief, leave-behind; fails on any non-GET request or book string in a URL |

`npm run typecheck`, `npm run test` and `npm run build` stay as the completion gate.

## 7. Methodology and validation: what can honestly be claimed

- **Now:** real market counts by category and geography; real household context; checkable reasons on real accounts. None of it is validated against outcomes, and the product says so.
- **Checkable now on public data:** Overture counts by category and county against Census and QCEW establishment counts. This is the first test before a second market.
- **From the pilot:** which reasons lead to calls and meetings, as counts.
- **Needs governed internal data:** churn risk and whitespace models. The minimum request is about 24 months of account-level flight start, end and product, used for a backtest in a governed environment. Until then "churn risk" is a flight-end date and is described that way.

## 8. Decisions needed from the owner

0. **What a real account export contains** (columns, one row per account or per flight). This sets the importer and which reasons work in week one.
1. **Approach A**, with the call sheet as the home screen and Market as a secondary screen.
2. **Local-only book.** Are sellers permitted to paste account names into a browser tool that sends nothing to a server?
3. **Where the real-data prototype runs.** This repository is public and deploys to public GitHub Pages, so real business data cannot ship from it. Recommended: Cloudflare Pages with the data package in R2 behind login. Alternative for the first weeks: local only, with the package in a git-ignored folder.
4. **Market definition.** The 22-county list as an owner-maintained market file, labelled as such until the licensed definition is confirmed.
5. **Retire:** single-file offline delivery and the `offline:all` rule; the three-workspace shell; the Client Campaign Planner; the Ohio data. Each needs a decision-log entry.
6. **Documentation.** Reduce to README, CLAUDE.md, STATUS.md (with the decision log), DATA.md (source registry) and METHODOLOGY.md; archive the rest.
7. **Site tag scan.** Approve the 500-site accuracy check, and the principle of one polite request per business site per month.
8. **Visual direction** as shown on the canvas.

## 9. Requests to people outside the build

- Zone-to-ZIP table for the Charlotte market.
- What the in-house New Business tool does, and where a handoff should land.
- Which paid data is already licensed (TV occurrence, local ad-spend, firmographics).
- A do-not-contact list, if one exists.
- A category-by-month planning calendar from the sales team.
- Categories to exclude from any view (for example sensitive health, worship, government).

## 10. Risks

- **Thin first week.** With names only, few reasons fire. The honest answer is flight dates in the book and the Season calendar; the sheet says what is off and why.
- **Match quality.** Billing and agency names differ from listings. Measured in the first week on one real list; if a fifth land in "pick", onboarding needs work before anything else.
- **Listing noise.** Stale and duplicate rows survive filters. Two-release rules, a junk list and "Fix a fact" reduce it; one visibly wrong fact still costs trust.
- **A tag is not spend.** Wording stays "installed, seen on date", with a link to check.
- **Overlap.** Market and any brief for a business outside the book sit close to the New Business tool. No prospect ranking is built, and ownership is always "check CRM".
- **Storage.** Browser storage on managed laptops and phones can be cleared; an encrypted export is the backup.
- **One maintainer.** A monthly pipeline, schema changes upstream and a site scan are standing work that multiplies with markets.

## 11. Left to the builder

File layout inside `src/`; component boundaries; the exact shard format and index structure; CSS organisation under the token layer; pipeline module layout; fixture contents; the wording of templates beyond the examples on the canvas.

## Appendix A: reference data from the audit

These definitions reproduce the counts in section 1. The working files behind them were scratch files and are not in the repository; the pipeline rebuilds them.

**Charlotte market (22 counties, owner-maintained list, 2016 public county list, licensed definition unconfirmed).** North Carolina: Alexander, Anson, Ashe, Avery, Burke, Cabarrus, Caldwell, Catawba, Cleveland, Gaston, Iredell, Lincoln, Mecklenburg, Richmond, Rowan, Stanly, Union, Watauga. South Carolina: Chester, Chesterfield, Lancaster, York.

**Listings source and filter.** Overture Maps Places release 2026-11-18.0, read from the public S3 bucket with DuckDB, clipped to county polygons. "Usable" means confidence 0.7 or higher, not marked permanently closed, and not in an excluded category.

**Demographics source.** Census ACS 2020–2024 five-year estimates by ZIP area (ZCTA), with margins of error. The audit read a third-party mirror; values must be spot-checked against the official Census API before any external use.

**Vertical rules.** Ordered; the first rule that matches any level of a listing's Overture taxonomy path wins. Reviewed by nobody in sales yet.

| # | Overture taxonomy key | Vertical |
|---|---|---|
| 1 | `auto_dealer` | Automotive - Dealers (Tier 3) |
| 2 | `vehicle_dealer` | Automotive - Powersports/RV/Boat/Truck dealers |
| 3 | `vehicle_service` | Automotive - Service & Aftermarket |
| 4 | `vehicle_parts_store` | Automotive - Service & Aftermarket |
| 5 | `home_service` | Home Services |
| 6 | `building_or_construction_service` | Home Services |
| 7 | `furniture_store` | Retail - Furniture & Home |
| 8 | `hardware_home_and_garden_store` | Retail - Home Improvement & Garden |
| 9 | `legal_service` | Legal |
| 10 | `dental_clinic` | Healthcare - Dental |
| 11 | `hospital` | Healthcare - Hospitals & Systems |
| 12 | `health_care` | Healthcare - Practices & Clinics |
| 13 | `restaurant` | Restaurants - Full service |
| 14 | `casual_eatery` | Restaurants - QSR & Casual |
| 15 | `food_and_drink` | Restaurants - Bars, Coffee, Other F&B |
| 16 | `financial_service` | Financial - Banks, Credit Unions, Insurance, Lending |
| 17 | `real_estate_service` | Real Estate |
| 18 | `housing_or_property_service` | Real Estate |
| 19 | `food_and_beverage_store` | Retail - Grocery & Specialty Food |
| 20 | `convenience_store` | Retail - Convenience & Fuel |
| 21 | `fueling_station` | Retail - Convenience & Fuel |
| 22 | `fashion_and_apparel_store` | Retail - Apparel & Jewelry |
| 23 | `shopping` | Retail - Other |
| 24 | `education` | Education |
| 25 | `lodging` | Travel, Tourism & Lodging |
| 26 | `travel_service` | Travel, Tourism & Lodging |
| 27 | `arts_and_entertainment` | Entertainment & Attractions |
| 28 | `sport_or_fitness_facility` | Fitness & Recreation |
| 29 | `sports_and_recreation` | Fitness & Recreation |
| 30 | `personal_or_beauty_service` | Beauty & Personal Care |
| 31 | `wellness_service` | Beauty & Personal Care |
| 32 | `animal_or_pet_service` | Pet Services |
| 33 | `place_of_worship` | EXCLUDE - Worship |
| 34 | `religious_organization` | EXCLUDE - Worship |
| 35 | `cultural_and_historic` | EXCLUDE - Landmarks |
| 36 | `geographic_entities` | EXCLUDE - Geography |
| 37 | `community_and_government` | Government, Civic & Nonprofit |
| 38 | `b2b_service` | B2B / Industrial (low TV fit) |
| 39 | `services_and_business` | Professional & Other Services |
| 40 | `travel_and_transportation` | Transportation & Other |
| 41 | `lifestyle_services` | Beauty & Personal Care |
