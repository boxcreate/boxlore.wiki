# Data & Storage Contracts

**boxlore** adheres to strict data ownership contracts and immutable storage identifiers to guarantee data integrity across updates, background WorkManager executions, and user-initiated backups.

---

## Storage Architecture Overview

All user state and metadata reside in structured on-device storage layers:

```mermaid
flowchart TB
    subgraph Storage_Layers ["Local Device Storage"]
        RoomMain["Room DB: boxlore_database (v36)<br/>Shows, Episodes, Folders, Queue, History"]
        RoomRanking["Room DB: adaptive_ranking_database (v1)<br/>LinUCB Model Weights, Exposures, Taste Facets"]
        DataStore["Jetpack DataStore: user_preferences<br/>App Preferences, Playback Controls, UI Config"]
        SharedPrefs["SharedPreferences: boxlore_*<br/>Cache Flags, Widget Snapshots, Auto Art"]
        DiskMedia["App-Specific Internal Disk Cache<br/>Downloaded Audio, Synced Transcripts, Chapters"]
    end
```

---

## 1. Main Room Database (`boxlore_database`)

The primary relational store is managed by `BoxLoreDatabase` in `:core:database`.

* **Database File:** `boxlore_database` (automatically renamed from legacy `boxcast_database` on application launch if detected).
* **Current Schema Version:** `36`.
* **Exported Schema:** Active schemas are committed under `core/database/schemas/`.

### Core Entities & Relationships

| Entity | Primary Key | Description & Key Fields |
| :--- | :--- | :--- |
| `PodcastEntity` | `id: String` | Subscribed and cached podcasts. Contains `title`, `author`, `feedUrl`, `imageUrl`, `subscribed`, `customGenre: String?`, and `customGenreIcon: String?`. |
| `FolderEntity` | `id: String` (UUID) | User subscription folders. Contains `name`, `icon: String?`, `displaySize: String` (`COMPACT`, `FEATURED`, `SHELF`), `linkedGenre: String?`, `showPodcastGrid: Boolean`, and `createdAt: Long`. |
| `PodcastFolderCrossRef` | `(folderId, podcastId)` | Many-to-many junction between folders and podcasts. Configured with `ForeignKey.CASCADE` on `folderId` so deleting a folder cleanly deletes references without removing the underlying podcasts. |
| `ListeningHistoryEntity` | `episodeId: String` | Playback history log. Tracks `podcastId`, `lastPlayedAt: Long`, `playbackPositionMs: Long`, `durationMs: Long`, and `completed: Boolean`. |
| `QueueItem` | `id: String` | Active playback queue. Tracks `episodeId`, `podcastId`, `position: Int`, and insertion source (`MANUAL`, `SMART_QUEUE`, `REFILL`). |
| `DownloadedEpisodeEntity`| `episodeId: String` | Offline media tracking. Contains `localFilePath`, `totalBytes`, `downloadedBytes`, `downloadStatus`, and timestamps. |
| `RssEpisodeEntity` | `id: String` | Cached episodes from direct RSS/Atom feeds with `rss:` prefix IDs. |
| `EpisodeSupplementEntity`| `podcastId: String` | Supplementary episodes ingested from direct RSS feeds for shows whose directory listing is missing episodes. |

### Migration Invariants

Migrations are strictly sequential: `MIGRATION_12_13` through `MIGRATION_35_36`.
* Migration `32 -> 33`: Introduced custom podcast genres and custom icons (`customGenre`, `customGenreIcon`).
* Migration `33 -> 34`: Introduced `FolderEntity` and `PodcastFolderCrossRef`.
* Migration `34 -> 35`: Added manual display ordering index to `PodcastFolderCrossRef`.
* Migration `35 -> 36`: Added `showPodcastGrid` and adaptive sizing properties to `FolderEntity`.

---

## 2. Adaptive Ranking Database (`adaptive_ranking_database`)

Owned strictly by `:core:ranking`. Completely isolated from the main catalog database.

* **Database File:** `adaptive_ranking_database`.
* **Current Schema Version:** `1`.
* **Entities:**
  * `AdaptiveModelEntity`: Stores serializable covariance matrices ($A$, $A^{-1}$) and feature weight vectors ($b$, $\theta$) for the contextual bandit algorithm.
  * `PreferenceFacetEntity`: Records exponential-decay taste meters across three categorical dimensions: `SHOW`, `GENRE`, and `PUBLISHER`.
  * `RankingExposureEntity`: Logs candidate impression snapshots for reward attribution when user interactions occur.

---

## 3. Jetpack DataStore (`user_preferences`)

The primary configuration repository is `UserPreferencesRepository` in `:core:prefs`.

* **Store Location:** `Context.userPreferencesDataStore` with file name `user_preferences`.
* **Managed Preferences:**
  * Visual styling: `themeBrand`, `themeConfig`, `surfaceStyle`, `useDynamicColor`, `fontRoundness`.
  * Navigation: `openAppTo`, `subscriptionsTabStyle` (`TOP_HEADER` vs `BOTTOM_FLOATING`), `subscriptionsDefaultTab`.
  * Audio controls: `skipBeginningMs`, `skipEndingMs`, `seekBackwardMs`, `seekForwardMs`, `sameShowQueueOnly`.
  * Downloads: `smartDownloadsEnabled`, `smartDownloadsMaxEpisodes`, `smartDownloadsStorageBudget`, `smartDownloadsWifiOnly`.

---

## 4. SharedPreferences File Allocations

Shared preferences files remain stable to avoid invalidating legacy installations:

| Filename | Responsible Component | Purpose |
| :--- | :--- | :--- |
| `boxlore_prefs` | `BoxcastPrefs` | Fast-access key-value flags (migrated from `boxcast_prefs`). |
| `boxlore_theme_fast_cache` | `UserPreferencesRepository` | Pre-Compose startup cache for zero-flicker theme initialization. |
| `boxlore_analytics_prefs` | `AnalyticsHelper` | Consent states and client UUID. |
| `boxlore_player` | `PlaybackRepository` | Active track position, player UI collapse states, and sleep timer. |
| `android_auto_artwork_sources` | `AutoArtworkSourceStore` | URI lookup map for Android Auto collage providers. |
| `boxlore_now_playing_widget` | `NowPlayingWidgetSnapshotStore` | Serialized JSON snapshot for Now Playing home widget. |
| `boxlore_library_widget` | `LibraryWidgetSnapshotStore` | Serialized JSON snapshot for Library/Subscriptions widgets. |
| `boxlore_api_config` | `BoxLoreAppRoot` | Base API URLs and public client key configuration. |
| `boxlore_referrer_prefs` | `InstallReferrerManager` | First-install attribution parameters. |

The `PrefsFileMigrator` utility automatically migrates old `boxcast_*` preference files into modern `boxlore_*` files upon startup.

---

## 5. Episode & Feed Identifier Schemes

1. **Catalog Podcasts:** Positive numeric ID strings (e.g., `"12345"`).
2. **Custom RSS Podcasts:** URLs hashed with a persistent prefix: `rss:<url>`.
3. **RSS Episodes:** Stable negative 64-bit integer IDs computed from feed item GUIDs: `-1234567890`.
4. **Episode Supplements:** Missing episodes discovered via direct RSS parsing retain the parent show's positive `podcastId`, while receiving negative supplement IDs.

---

## 6. Library Backup JSON Schema (Version 6)

The full backup engine (`LibraryBackupManager`) produces and consumes a structured JSON payload:

```json
{
  "version": 6,
  "subscriptions": [
    {
      "id": "1049281",
      "title": "Android Developers Backstage",
      "author": "Android Developers",
      "feedUrl": "https://feeds.feedburner.com/AndroidDevelopersBackstage",
      "imageUrl": "https://example.com/art.jpg",
      "subscribed": true,
      "customGenre": "Tech Engineering",
      "customGenreIcon": "tech"
    }
  ],
  "folders": [
    {
      "id": "e4b1c2a0-9c2b-4b2a-8d1e-5f8a7b6c5d4e",
      "name": "Mobile Dev",
      "icon": "code",
      "displaySize": "FEATURED",
      "linkedGenre": "Tech Engineering",
      "showPodcastGrid": true,
      "createdAt": 1725800000000,
      "podcastIds": ["1049281"]
    }
  ],
  "history": [
    {
      "episodeId": "987654321",
      "podcastId": "1049281",
      "lastPlayedAt": 1725810000000,
      "playbackPositionMs": 842000,
      "durationMs": 1820000,
      "completed": false
    }
  ],
  "globalPreferences": {
    "themeConfig": "FOLLOW_SYSTEM",
    "useDynamicColor": true,
    "subscriptionsTabStyle": "TOP_HEADER",
    "smartDownloadsEnabled": true,
    "smartDownloadsMaxEpisodes": 5
  },
  "adaptiveRanking": {
    "modelWeights": [0.12, 0.45, -0.08, 0.72],
    "tasteFacets": [
      { "facetType": "GENRE", "facetValue": "Technology", "affinityScore": 0.85 }
    ]
  },
  "directFeedOptIns": [
    {
      "podcastId": "1049281",
      "feedUrl": "https://feeds.feedburner.com/AndroidDevelopersBackstage"
    }
  ]
}
```
