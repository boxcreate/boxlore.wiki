# Data & Storage Contracts

Your library lives on your phone. This page lists where boxlore stores it, which names must never change, and what a backup contains. The repository's [ARCHITECTURE.md](https://github.com/boxcreate/boxlore/blob/master/ARCHITECTURE.md) and the module READMEs are the source of truth; this page summarises them.

An account is optional. With one, boxlore can also back up and sync your library through its servers. The recommendation guide notes that ranking state is uploaded only as part of an opt-in backup.

---

## Storage overview

```mermaid
flowchart TB
    subgraph Storage_Layers ["On the phone"]
        RoomMain["Room: boxlore_database (v38)<br/>Shows, episodes, folders, queue, history, downloads"]
        RoomRanking["Room: adaptive_ranking_database (v1)<br/>Ranking models, taste meters, exposures"]
        DataStore["DataStore: user_preferences<br/>Appearance, playback, library and download settings"]
        SharedPrefs["SharedPreferences: boxlore_* and others<br/>Caches, player state, widget snapshots"]
        DiskMedia["App storage<br/>Downloaded audio, chapters and transcripts"]
    end
```

---

## 1. Main Room database (`boxlore_database`)

`BoxLoreDatabase` in `:core:database`.

* **File:** `boxlore_database`. Renamed from the legacy `boxcast_database` on launch when that file exists.
* **Schema version:** 38. Exported schemas are committed under `core/database/schemas/`.

### Entities

| Entity | Role |
| :--- | :--- |
| `PodcastEntity` | Shows you follow or have cached. Primary key `podcastId`; `isSubscribed`; your tag and icon in `customGenre` and `customGenreIcon` |
| `FolderEntity` | Library folders. Primary key `folderId`; `displaySize`; `showPodcastGrid` |
| `PodcastFolderCrossRef` | Which shows are in which folder |
| `ListeningHistoryEntity` | Per-episode history, including `progressMs` and `isCompleted` |
| `ListeningSessionEntity`, `ListeningRollupEntity` | Listening sessions and roll-ups for the history screen |
| `QueueItem` | The queue. Auto-generated `id`; `contextType` is `MANUAL`, `AUTO_FILL` or `LORE` |
| `QueueMetadataEntity` | Queue sequence, device origin and sync state |
| `DownloadedEpisodeEntity` | Downloads: `sizeBytes`, `status`, `downloadId`, `isSmartDownloaded`, `downloadOrigin`, and cached chapter and transcript URLs |
| `AutoDownloadShowEntity`, `AutoDownloadReleaseEntity` | Auto-download state per show and per release |
| `RssEpisodeEntity` | Episodes of shows added by RSS feed. Primary key `episodeId`, a negative number |
| `EpisodeSupplementEntity`, `EpisodeSupplementItemEntity` | Feed metadata and episodes for catalog shows whose directory listing is missing episodes |
| `LocalEpisodeFeedEntity`, `LocalEpisodeEntity` | The local catalog of publisher-feed episodes for Podcast Index shows (`local_episode_feeds`, `local_episodes`) |

### Folder sizes

`FolderDisplaySize` defines `COMPACT` (1×1), `WIDE` (2×1), `FEATURED` (2×2), `LARGE` (2×3), `SHELF` (3×1), `PANEL` (3×2) and `SHOWCASE` (3×3). The folder editor offers Compact, Shelf, Panel and Showcase; the other values are kept so older folders still load.

### Migrations

Migrations run from `MIGRATION_12_13` to `MIGRATION_37_38`, plus a direct `MIGRATION_33_35` path. Recent steps:

| Step | Change |
| :--- | :--- |
| 32 → 33 | `customGenre` and `customGenreIcon` on shows |
| 33 → 34 | Folder and folder-membership tables; deleting a folder never deletes its shows |
| 34 → 35 | `showPodcastGrid` on folders |
| 35 → 36 | Chapter and transcript URLs on downloaded episodes |
| 36 → 37 | Sync and tombstone columns on shows and history, and the `queue_metadata` table |
| 37 → 38 | Auto-download tables and `downloadOrigin` |

---

## 2. Ranking database (`adaptive_ranking_database`)

Owned by `:core:ranking` and separate from the main database. Schema version 1.

* `AdaptiveModelEntity`: per-objective model state (`covariance`, `inverseCovariance`, `rewardVector`).
* `PreferenceFacetEntity`: taste meters, stored as positive and negative evidence per facet.
* `RankingExposureEntity`: what a surface showed and the features at that moment, kept until an action resolves it.

How these are used: [Recommendation & Ranking](Recommendation-and-Ranking).

---

## 3. DataStore

| Store | Owner | Holds |
| :--- | :--- | :--- |
| `user_preferences` | `UserPreferencesRepository` (`:core:prefs`) | Most settings |
| `privacy_consent` | `ConsentManager` (`:core:catalog`) | Analytics consent |
| `auto_download_background` | `AutoDownloadBackgroundSettings` (`:core:prefs`) | Background episode-check settings |

Keys in `user_preferences` are snake_case and must not be renamed. Examples:

* Appearance: `theme_brand`, `theme_config`, `surface_style`, `use_dynamic_color`, `artwork_colors_enabled`, `font_roundness`, `navigation_style`
* Library: `open_app_to`, `subscription_sort`, `subscription_manual_order`, `auto_organize_folders_enabled`
* Playback: `playback_speed`, `skip_beginning_ms`, `skip_ending_ms`, `seek_backward_ms`, `seek_forward_ms`, `same_show_queue_only`
* Downloads: `smart_downloads_enabled`, `smart_downloads_max_episodes`, `smart_downloads_storage_budget`, `smart_downloads_wifi_only`, `smart_downloads_charging_only`

`UserPreferenceKeys` has the full list. Backups use camelCase field names for some of the same settings.

---

## 4. SharedPreferences files

File names stay stable so older installs keep working. `PrefsFileMigrator` copies legacy `boxcast_*` files into their `boxlore_*` names on startup.

| File | Opened by | Purpose |
| :--- | :--- | :--- |
| `boxlore_prefs` | `BoxcastPrefs` | General flags (was `boxcast_prefs`) |
| `boxlore_theme_fast_cache` | `UserPreferencesRepository` | Theme cache read before Compose starts, so the first frame has the right colours |
| `boxlore_analytics_prefs` | `AnalyticsHelper` | Analytics consent state and the random analytics ID |
| `boxlore_player` | `PlaybackRepository`, `PodcastRepository`, `AutoPlaybackResumptionHandler` | Player state for resuming |
| `android_auto_artwork_sources` | `AutoArtworkSourceStore` | Artwork URIs for Android Auto collages |
| `boxlore_now_playing_widget` | `NowPlayingWidgetSnapshotStore` | Last Now Playing widget snapshot |
| `boxlore_library_widget` | `LibraryWidgetSnapshotStore` | Last Your Shows and New Episodes widget snapshot |
| `boxlore_api_config` | `BoxLoreAppRoot` | API base URL and public client key |
| `boxlore_referrer_prefs` | `InstallReferrerManager` | Install referrer parameters |

Other files include `adaptive_ranking_runtime` (`RankingRuntimeControls`), `content_catalog_cache` (`PodcastRepository`), `content_section_exposure_history` (`RecentSectionIntentStore`), `queue_skip_memory` (`QueueSkipMemory`) and the app-update preferences.

---

## 5. ID schemes

1. **Catalog shows:** positive numeric Podcast Index IDs as strings, for example `"12345"`.
2. **Shows added by RSS feed:** `rss:` followed by the SHA-256 hex of the normalised feed URL.
3. **RSS episodes:** stable negative IDs hashed from the item GUID, else the enclosure URL, else date and title. An existing ID, or a matching positive Podcast Index ID, is reused.
4. **Episode supplements:** keep the parent show's Podcast Index `podcastId` and use negative episode IDs. They are not `rss:` library rows.

---

## 6. Library backup

`LibraryBackupManager` in `:core:catalog` writes and reads a JSON backup. The current format version is **6**.

Top-level keys:

```json
{
  "version": 6,
  "subscriptions": [],
  "history": [],
  "folders": [],
  "globalPreferences": {},
  "adaptiveRanking": {},
  "directFeedOptIns": null
}
```

* `subscriptions` and `history` are entity rows, including your tags, icons and per-show settings, history and likes.
* `folders` holds each folder with its size and members.
* `globalPreferences` covers sort orders, manual order and pins, and settings such as theme, lettering, navigation, seek, skip and Smart Downloads rules.
* `adaptiveRanking` is `{version, models, facets, exposures}` from the ranking database.
* `directFeedOptIns` is read on import but written as `null` on export, so it does not appear in new backups.

OPML import and export cover subscriptions only.
