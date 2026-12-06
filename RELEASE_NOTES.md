### BETA & EXPERIMENTAL WARNING — USE AT YOUR OWN RISK

**Moon+ Reader Pro sync, External Readers / Local EPUB library, Nuvio quick-launch, and Chimanew integration** are **Beta / Experimental** features. Because they rely on third-party apps, local device storage access, and external backup formats that vary across devices and app versions, they **may not work as expected and may be buggy**. Please create a full `.omnibk` backup before enabling them and **use them at your own risk**.

## What's New (User-Friendly)

### Major New Features & Additions

1. **Local EPUB Library & Moon+ Reader Pro Integration** *(Beta — Use at Your Own Risk)*
   - **Add Local EPUB Folders:** Point OmniTrack at your device's EPUB folders so your local books and light novels appear right inside your normal Library, with a **Local EPUBs** filter in Library and per-folder **Combined Series** vs. **Separate Books** grouping.
   - **Smart Volume & Chapter Detection:** Automatically detects multi-volume series (including `Y2V5`, `Year 2 Vol. 5`, `V4`, and `#4` formats), separates multi-year light novel series cleanly, and detects chapter counts on compiled single-file Webnovels.
   - **Full-Resolution Lossless Covers + Generated Covers:** Extracts embedded EPUB covers at full original quality, and automatically generates clean color-coded typographic book-spine covers for local and manual entries when auto-fetching online art is turned off.
   - **Quiet Automatic EPUB Import:** Automatically checks your linked folders on startup for newly added EPUBs without needing to tap Rescan (skipping immediately when nothing changed).
   - **Link & Unlink Online Metadata:** Optional streaming search to attach online descriptions, covers, and ratings to local EPUBs, plus one-tap **Unlink Online Metadata** (single entry, Library multi-select batch, or **Unlink All** in Settings) without losing your files or reading progress.
   - **Light Novel Volume EPUB Binding:** Link individual EPUBs to specific Light Novel volumes, drag-to-reorder your EPUB volumes, open bound EPUBs straight from the Volumes section, and keep read checkmarks synced both ways.
   - **Moon+ Reader Pro Progress, Shelves & Groups Sync:** Link your Moon+ folder or import `.mrpro` backups directly (including from Google Drive) to auto-sync reading progress on startup and return, sync **Moon+ Custom Shelves / Favorites** as **Library Categories**, and sync **Moon+ Book Groups** as **Library Groups**.

2. **Chimanew Live Bridge & Manga Sync** *(Beta — Use at Your Own Risk)*
   - **Direct Chimanew Bridge & Backup Sync:** Connects directly to Chimanew installed on your phone (plus `.tachibk` backup import) to sync manga reading progress and categories automatically on startup, when opening Details, and when returning from Chimanew.
   - **Duplicate Source Picker & Remembered Sources:** When you have multiple copies or sources of a manga in Chimanew, pick which one to open, optionally remember your choice, long-press the Open button anytime to switch sources, or reset remembered sources in Settings.
   - **Untracked Manga Scanner:** Discover manga in your Chimanew library that aren't in OmniTrack yet and add them directly.

3. **Catalog & Metadata Addons (Stremio-Compatible)**
   - Install Stremio-compatible catalog and metadata addons (such as AIOMetadata, BingeCat, or custom manifests) to add custom rows to **Home** and **Discover**.
   - **Full Addon Management:** Open any addon's **Configure** page in your browser, one-tap **Copy** its manifest URL, toggle Home/Discover visibility, and **drag-to-reorder** addons to match your preferred priority.
   - **Home & Discover Shelf Customization:** Toggle and drag-to-reorder addon catalog shelves directly inside both **Home -> Customize -> Shelves** and **Discover -> Customize -> Shelves**, plus one-tap hide on Discover rails.

4. **MDBList Account Integration & Multi-Tracker Episode/Season Ratings**
   - **MDBList Support:** Connect via one-tap browser sign-in or Personal API Key for watched-progress/watchlist sync and MDBList ratings.
   - **Per-Episode & Per-Season Ratings:** Rate individual episodes and seasons directly inside Details with Trakt and MDBList sync, plus automatic Trakt sync when returning from external players.

5. **External Apps Hub & Quick-Launch** *(Beta — Use at Your Own Risk)*
   - Reorganized **Settings -> External Apps** hub housing **Local Books & Moon+**, **Chimanew**, and **Quick Launch**, each with a built-in step-by-step setup guide.
   - **Smart Quick-Launch Button (optional, off by default):** Open movies, shows, anime, manga, or books directly in your preferred external player or reader (**Nuvio**, **Chimanew**, **Moon+ Reader Pro**, or other EPUB readers) with customizable button width.
   - **Global Top Sync Bar + Hide Option:** Slim top status bar showing live background sync progress (and tap-to-dismiss error alerts), plus a **Hide Sync Loading Banner** toggle in Local Books & Moon+ settings.

### UI, Navigation, Calendar & Backup Improvements

- **Details Page & Hero Refresh:**
  - Instant Hero display with improved title logos and a seamless floating Cinematic/OLED top bar.
  - Pull-to-Refresh on **all** Details pages to freshly check Chimanew, Moon+ Reader Pro, and connected trackers.
  - Instant chapter loading from known progress and Chimanew counts, with background enrichment for chapter titles and volume covers.
  - Compact `-1 / +1` and `Next Ch.` / `Next Vol.` bar on a sleek second row so read counts always have breathing room, plus **Next** jump support on Light Novels and Webnovels and cleaner **Webnovel** labeling.
  - Full-width 2-line titles for long catalog rows so names don't get cut off.
- **Fullscreen Release Calendar & Filters:** Redesigned fullscreen calendar view with faster loading, more reliable release alerts, and an option to hide **Dropped** and **On Hold** titles.
- **Discover & Discovery Queue Upgrades:** Drag-to-reorder Discover shelves, improved search using title synonyms and Japanese/Korean/Chinese aliases, a new options menu in **Discovery Queue**, and reliable category/group prompts in Queue.
- **Library Groups Visual Polish:** Group folder cards (Stack, Split, Bento 2x2 grid, and List view) and opened group thumbnails display both local covers and in-app generated book-spine covers seamlessly.
- **Manage Categories Bulk Cleanup:** Added **Select / Select All / Delete** mode in **Manage Categories** to clean up multiple categories at once.
- **Asianfanfics Support:** Added support alongside AO3, Wattpad, and FF.net.
- **Trackers Navigation Polish:** Pressing Back from any tracker screen now keeps your exact scroll position.
- **Full-Fidelity Backup & Restore:** Updated `.omnibk` backups to preserve all new features and settings — local EPUB links, volume mappings, Moon+ reading progress, extracted EPUB covers, Library Groups, Catalog Addons, Chimanew/Moon+ caches, and MDBList settings — with memory-safe streaming restore so large backups with many covers restore cleanly without running out of memory.
- **Speed & Smoothness:** Smoother 120Hz scrolling and tab swiping across Home, Library, and Discover, plus faster image loading and improved OAuth sign-in reliability across MAL, Trakt, SIMKL, and MDBList.

## Technical Details

- **Local EPUB Engine & Moon+ Reader Pro Sync** *(Beta)*:
  - Added `LocalEpubScanner` and `LocalEpubFileEntity` / `LocalEpubDao` with incremental SAF directory scanning, multi-year/volume parsing (`Y2V5`, `Year X Vol. Y`, `V#`, `#N`), OPF/ZIP lossless cover extraction (`covers/epub`), series vs. separate grouping, manual volume binding/reordering, and single/batch/global online metadata unlinking.
  - Added `MoonReaderSyncParser` supporting 2-pass `.mrpro` ZIP archives, `mrbooks.db`, `pop_group.xml`, `positions10.xml`, `books.sync`, and `.po` files to sync reading progress, custom shelves (`favorite` -> Categories), and book groups (`bak2` / `pop_group.xml` -> Library Groups).
- **Chimanew Live Bridge & External Quick-Launch** *(Beta)*:
  - Added `ChimanewBridgeManager` & `ChimanewBridgeReceiver` for live `ContentProvider` sync (`content://<pkg>.omnitrack.bridge/library`), GZIP + Protobuf `.tachibk` backup decoding, in-memory duplicate-source caching, remembered source IDs, and untracked manga discovery.
  - Added `ExternalAppLauncher` (`nuvio://meta`, off-main-thread `eu.kanade.tachiyomi.SHOW_MANGA` launch + `ON_RESUME` return sync, and Moon+ Reader Pro `bookFile`/SAF launching) plus `ExternalAppsSettingsScreen` and built-in setup guide sheets.
- **Catalog Addons & Shelf Customizers:**
  - Added `CatalogAddonRepository` (Stremio manifest/catalog fetching with 5-minute rail caching) and `CatalogAddonsSettingsScreen` (Configure, Copy, drag-to-reorder).
  - Added `HomeRowKey.CATALOG_ADDONS` + per-rail Home toggles (`CatalogAddonsSettings.disabledHomeAddonRailIds`) in `HomeCustomizerSheet` / `HomeDashboardView`, and unified native + addon shelf ordering/toggling (`DiscoverOrderedShelf`) in `DiscoverCustomizerSheet` / `DiscoverView`.
- **MDBList & Multi-Tracker Updates:**
  - Added `MdblistLoopbackOAuth` (RFC 8252 loopback PKCE on `http://localhost:48731/oauth/callback`), API key auth, `MDBLIST_CLIENT_ID` BuildConfig wiring, MDBList ratings/watchlist sync, and per-episode/per-season ratings sync across Trakt and MDBList.
- **UI, Performance & Backup Fidelity:**
  - Added `EditorialTypographicCover` (including `mini` mode for `LibraryGroupGridCard`, `LibraryGroupListRow`, and `LibraryGroupDetailScreen` thumbnails) with `ArtworkModelResolver.toCoilModel` local path resolution.
  - Updated `MarkdownText` (`parseMarkdownToAnnotatedString`) to render blockquotes, skip horizontal rules, and handle combined `***bold italic***` tokens cleanly in `UpdateBottomSheet`.
  - Added immediate known-chapter rendering in `DetailViewModel.launchMangaSeriesFetch` with per-source `withTimeoutOrNull` guards in `EnrichmentRepository.fetchMangaVolumesAndChapters` and full Details Pull-to-Refresh.
  - Optimized Compose state reads and recomposition across `CoverAutoHealManager`, `MediaCard`, `NuvioRailPosterCard`, and `HomeScreen` (`derivedStateOf` over snapshot state and hoisted group maps).
  - Extended `OmniBackupManager` / `OmniBackupModels` to export and stream-restore `local_epub_files`, extracted `covers/epub` artwork, custom artwork, and cached covers directly to disk (16 KB copy buffer) to prevent `OutOfMemoryError` on large `.omnibk` archives, with automatic path remapping and full static preference/token cache rehydration.
  - Added Asianfanfics provider support, redesigned fullscreen Release Calendar with Dropped/On-Hold filtering, and bulk multi-select deletion in Manage Categories.
