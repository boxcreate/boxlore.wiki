# Catalog Sync & Ingestion

Two jobs in this repository keep boxlore's catalog and alerts fresh. **Catalog sync** (`scripts/sync/`) refreshes charts, imports shows and episodes, and builds the vectors behind search by idea and recommendations. **Check New Episodes** (a GitHub Actions workflow) sends new-episode alerts for shows people follow.

The repository's [scripts/README.md](https://github.com/boxcreate/boxlore/blob/master/scripts/README.md) is the source of truth for both. This page summarises it.

---

## Overview

```mermaid
flowchart TB
    subgraph Private_Runner ["Catalog sync (private runner, outside GitHub Actions)"]
        Pipeline["Staged pipeline<br/>scripts/sync/01–07"]
        Turso["Turso (catalog database)"]
        Embedder["Embedding provider<br/>bge (default) or qwen"]
        Qdrant["Qdrant (episode and show vectors)"]

        Pipeline <--> Turso
        Pipeline --> Embedder
        Embedder --> Qdrant
    end

    subgraph GitHub_Actions ["GitHub Actions"]
        EpisodeCheck["new-episode-check.yml (every 30 min)<br/>scripts/check-new-episodes.js"]
        RTDB["Firebase Realtime Database<br/>tracked_podcasts/{podcastIndexId}"]
        FCM["Firebase Cloud Messaging<br/>topic new_ep_{id}"]

        EpisodeCheck <--> RTDB
        EpisodeCheck --> FCM
    end

    API["boxlore API (private)"]
    App["boxlore app"]

    Turso -.-> API
    Qdrant -.-> API
    API -.->|"candidates, search results"| App
    FCM --> App
```

> [!IMPORTANT]
> Catalog sync does **not** run on GitHub Actions; the old `sync-pi-data` workflow was removed. Pushing code does not deploy it. Changes to `scripts/sync/` or `scripts/package.json` need a separate deployment to the runner.

---

## 1. Staged catalog pipeline

The pipeline runs in stages. Countries, tiers, check cadence, the embedding provider and budgets are set in `scripts/sync/lib/config.js`.

| Stage | Script | What it does |
| :--- | :--- | :--- |
| **01** | `01-refresh-charts.js` | Refreshes Apple Podcasts top charts for the configured storefronts |
| **02** | `02-import-podcasts.js` | Imports new chart shows and resolves their feeds through the Podcast Index API |
| **03** | `03-sync-episodes.js` | Finds new episodes for tracked shows and adds their IDs to the tip queue (`ep_vec_tip_queue`) |
| **04** | `04-vectorize-episodes.js` | Embeds episode text and writes vectors, draining the tip queue first |
| **05** | `05-vectorize-shows.js` | Embeds one vector per show for chart shows that need one |
| **06** | `06-cleanup-non-chart.js` | Removes shows that have been off every chart for a grace period, then trims each show's episode vectors to its cap |
| **07** | `07-record-stats.js` | Records pipeline and database statistics |

**Storefronts:** US, India, UK and France are checked on the core cadence. Germany, the Netherlands, Singapore, Spain, Brazil, Russia and Indonesia are checked less often.

---

## 2. Vectors and search

* **Embedding providers:** `scripts/sync/lib/embedder.js` supports `bge` (the default) and `qwen`. Description text is cleaned before embedding (`lib/text.js`).
* **Tip-first queue:** stage 3 writes fresh episode IDs to `ep_vec_tip_queue`, and stage 4 drains that lane before any backfill, so new episodes reach search sooner.
* **Episode caps:** `lib/episode-caps.js` keeps the number of episode vectors per show bounded, per storefront.
* **Clean payloads:** `lib/scalars.js` strips non-scalar values before writing to Qdrant or Turso.

---

## 3. Database paging and index rules

* **Always page large reads.** Wide `SELECT` queries go through `fetchAllPaged` (`lib/turso-page.js`) or country and category pages, to avoid `RESPONSE_TOO_LARGE` errors.
* **Keep the chart index.** `charts.itunes_id` is `TEXT`. Casting it to `INTEGER` disables the index and inflates rows read. Use `c.itunes_id = CAST(p.itunes_id AS TEXT)`, `lib/chart-countries.js`, or page by `id` and normalise IDs in JavaScript.
* **Respect Podcast Index limits.** `lib/podcast-index.js` keeps the Retry-After and global cooldown failsafes.

---

## 4. New-episode alerts (GitHub Actions)

Alerts run separately from catalog sync.

* **Workflow:** `.github/workflows/new-episode-check.yml`, roughly every 30 minutes.
* **Script:** `scripts/check-new-episodes.js` with `check-new-episodes-lib.js`.
* **Registration:** when you turn on notifications for a show, the app writes `title`, `imageUrl` and an optional HTTPS `feedUrl` to Firebase Realtime Database at `tracked_podcasts/{podcastIndexId}`. Other fields are rejected.
* **Checking feeds:** for a show with a tracked feed URL, the checker reads the whole feed, up to a 25 MB cap, because some feeds list the newest episode last. Other shows are checked through the Podcast Index API.
* **State:** the last-notified state is committed to `scripts/data/episode-tracker.json`.
* **Delivery:** a new release is sent to the show's FCM topic, for example `new_ep_<id>`. Background auto-download discovery is off by default and needs separate consent.
* **Private feeds:** feed URLs stay in the Realtime Database and in push payloads, and the weekly backup workflow publishes them. This shared checker isn't suitable for private or premium feeds, so keep notifications off for those.
