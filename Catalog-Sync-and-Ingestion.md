# Catalog Sync & Ingestion

The **boxlore** catalog ingestion and search vectorization infrastructure is engineered to process hundreds of thousands of podcast feeds, compute semantic embeddings, and distribute fresh releases to mobile clients efficiently.

---

## Architecture Overview

```mermaid
flowchart TB
    subgraph Dedicated_VPS ["Dedicated Sync Infrastructure (Netcup VPS)"]
        Cron["Systemd Timer / run-sync.sh"]
        Pipeline["Staged Pipeline (01–07 Scripts)<br/>/opt/boxlore-sync/repo/scripts/sync/"]
        Turso["Local Turso Edge SQLite<br/>/opt/boxlore-stack (sqld)"]
        Qdrant["Local Qdrant Vector DB<br/>/opt/boxlore-stack (qdrant)"]
        Embedder["Local BGE / Qwen Embedding Models"]

        Cron --> Pipeline
        Pipeline <--> Turso
        Pipeline --> Embedder
        Embedder --> Qdrant
    end

    subgraph GitHub_Actions ["Lightweight GitHub Actions Runner"]
        EpisodeCheck["new-episode-check.yml (~30 min cron)<br/>scripts/check-new-episodes.js"]
        RTDB["Firebase Realtime Database<br/>tracked_podcasts/{podcastIndexId}"]
        FCM["Firebase Cloud Messaging (FCM)"]

        EpisodeCheck <--> RTDB
        EpisodeCheck --> FCM
    end

    subgraph Client ["Android Client (boxlore)"]
        App["boxlore App"]
    end

    FCM --> App
    Turso -.->|Stateless Feeds| App
    Qdrant -.->|Semantic Search Hits| App
```

> [!IMPORTANT]
> **Execution Environment Notice:**  
> The catalog data pipeline **does not** run on GitHub Actions (the historical `sync-pi-data.yml` workflow has been permanently sunset). The live catalog and vectorization jobs execute exclusively on the dedicated Netcup VPS runner at `/opt/boxlore-sync/`.

---

## 1. Staged Catalog Pipeline (`01`–`07`)

The primary catalog ingestion suite runs on a systemd timer on the VPS. It executes sequentially through 7 discrete stages:

| Stage | Script | Purpose & Operations |
| :--- | :--- | :--- |
| **01** | `01-refresh-charts.js` | Scrapes Apple Podcasts top charts across configured country storefronts (US, UK, IN, FR, DE, CA, AU, JP, etc.). Records iTunes rankings. |
| **02** | `02-import-podcasts.js` | Ingests new shows discovered from charts into Turso SQLite. Queries the Podcast Index API to resolve feeds and publisher metadata. |
| **03** | `03-sync-episodes.js` | Discovers newly published episodes for tracked shows. Enqueues fresh episode IDs into the durable tip queue (`ep_vec_tip_queue`) for vectorization. |
| **04** | `04-vectorize.js` | Extracts clean textual descriptions, formats semantic context, generates vector embeddings, and writes payloads to Qdrant. Drains the tip queue first. |
| **05** | `05-cleanup.js` | Prunes stale records and enforces per-storefront episode vector caps (`scripts/sync/lib/episode-caps.js`) to keep index sizes bounded. |
| **06** | `06-curate-daily.js` | Evaluates news candidates and synthesizes the candidate pool for the daily regional audio briefing. |
| **07** | `07-record-stats.js` | Computes pipeline telemetry, vector counts, database row metrics, and records execution summaries. |

---

## 2. Vectorization & Search Space (Qdrant)

Semantic topic discovery (concept matching on the Explore screen) is powered by **Qdrant**:

1. **Embedding Models:**  
   The VPS hosts an on-premise embedding service utilizing `bge` (BAAI General Embedding) or `qwen` models. Text descriptions are sanitized, stripped of HTML/markdown tags, and normalized before vector generation.
2. **Tip-First Priority Queue:**  
   To minimize latency between an episode being published and its appearance in semantic search, stage 3 writes fresh episode IDs to `ep_vec_tip_queue` in Turso. Stage 4 drains this tip lane first before processing historical backfills.
3. **Payload Sanitization:**  
   Before vectors and metadata payloads are persisted to Qdrant, non-scalar types are stripped (`scripts/sync/lib/scalars.js`) to guarantee strict JSON serialization compatibility.

---

## 3. Database Paging & Index Rules (Turso)

The sync pipeline connects to Turso (distributed SQLite):

* **Paged Queries (`fetchAllPaged`):**  
  To prevent HTTP `RESPONSE_TOO_LARGE` errors, wide `SELECT` queries are strictly paged in batches across primary keys (`scripts/sync/lib/turso-page.js`).
* **Index Integrity Rules:**  
  In the Turso schema, `c.itunes_id` in the charts table is stored as `TEXT`. Scripts must **never** join or filter using `CAST(c.itunes_id AS INTEGER)` because casting disables SQLite index utilization and causes massive CPU/IO spikes. Normalization is always performed in memory or with `c.itunes_id = CAST(p.itunes_id AS TEXT)`.

---

## 4. Real-Time Episode Notifications (GitHub Actions)

While catalog synchronization runs on the VPS, user-facing episode alert checks run via GitHub Actions:

* **Workflow:** `.github/workflows/new-episode-check.yml` (runs on a 30-minute cron).
* **Execution Script:** `scripts/check-new-episodes.js`.
* **Registration Flow:**  
  When a user enables notifications for a podcast in **boxlore**, the client writes the show's `podcastIndexId`, `title`, and optional HTTPS `feedUrl` to Firebase Realtime Database at `tracked_podcasts/{podcastIndexId}`.
* **Bounded Polling:**  
  For shows with direct RSS feeds, the checker downloads only the first **2 MB** of the feed—stopping as soon as the first complete `<item>` tag is encountered. This prevents downloading massive 20+ MB feeds every 30 minutes.
* **Notification Dispatch:**  
  When an episode GUID differs from the baseline in `scripts/data/episode-tracker.json`, an FCM push message is dispatched directly to subscribers' devices to trigger local notification display and background auto-downloads.
