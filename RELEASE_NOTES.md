### BETA & EXPERIMENTAL WARNING -- USE AT YOUR OWN RISK

**Moon+ Reader Pro sync, External Readers / Local EPUB library, Nuvio quick-launch, and Chimanew integration** are **Beta / Experimental** features. Because they rely on third-party apps, local device storage access, and external backup formats that vary across devices and app versions, they **may not work as expected and may be buggy**. Please create a full `.omnibk` backup before enabling them and **use them at your own risk**.

## What's New in OmniTrack v1.1.6 (User-Friendly)

- **Inline Catalog Reordering on Home & Discover:** Reorder individual catalog categories directly inside the Home and Discover customization menus without needing a separate reorder section.
- **Per-Category Library Filters & Active Filter Indicator:** Apply different filters to each Library category (such as one filter for Manga and another for Shows). When applying a filter, choose whether it affects **This Tab** only or **All Categories**, and spot filtered tabs at a glance via a subtle indicator dot.
- **Independent Poster Rating & Progress Controls:** Choose independently whether to show or hide **your own ratings** and **tracker ratings** on posters across Home, Discover, Library, and Details—and optionally hide episode/chapter progress badges on Library posters for a cleaner grid when viewing many items per row.
- **Single Episode or Chapter Mark-as-Watched:** Press and hold any episode or chapter on a Details page to mark just that single episode or chapter as watched/read without automatically marking all earlier ones.
- **Fanfiction EPUB Linking:** Link local EPUB files directly to fanfiction entries while keeping per-chapter web links intact.
- **Full Tracker Auto-Bind, Auto-Sync & Unbind Controls:** Added independent toggles for **Auto-Bind Trackers**, **Auto-Pull**, and **Auto-Push**, plus an **Unbind All Trackers** button. Turning Auto-Bind off keeps new entries completely unbound until you manually link them, Details pages now show the exact bound tracker count, and unlinking TMDb keeps artwork, episode lists, and Where to Watch info intact.
- **Per-Entry Cache Clearing & Full-Resolution Cover Viewer:** Clear cached artwork and metadata for an individual entry right from its Details page, and view full-resolution cover images directly when tapping a poster.
- **Cleaner Details Pull Navigation:** Removed the extra white outline from the Back and Refresh pills when pulling down on Details pages for a smoother, cleaner look.

## Technical Details

- **Catalog Customization & Per-Tab Library Filtering (`HomeCustomizerSheet`, `HomeScreen`, `HomeViewModel`, `PreferenceManager`):**
  - Replaced the separate catalog reorder section with inline up/down category reordering directly inside Home and Discover customization sheets.
  - Added per-category filter maps (`libraryCategoryFilters`), an apply-scope prompt (`This Tab` vs `All Categories`), and an active-filter indicator dot on filtered Library tabs.
- **Poster Display Toggles (`PosterCustomizationSheet`, `MediaCard`, `HomeScreen`, `DetailScreen`, `PreferenceManager`):**
  - Added independent `showUserRatingsOnPosters`, `showTrackerRatingsOnPosters`, and `showProgressBadgeOnLibraryPosters` preferences wired across Home, Discover, Library (grid and list rows), and Details poster cards.
- **Tracking, Fanfiction & Cache Controls (`DetailScreen`, `DetailViewModel`, `DetailFanficTrackingSection`, `MultiTrackerSheet`, `DetailPersonalNotesSection`, `TrackerSyncEngine`):**
  - Added long-press single-episode/chapter watched toggle without cascading prior episodes.
  - Added local EPUB linking support alongside per-chapter URLs for fanfiction entries.
  - Added `autoBindTrackers`, `autoPullTrackers`, `autoPushTrackers` preferences, bulk **Unbind All Trackers**, wildcard suppression (`"*"`) when Auto-Bind is disabled, reactive `unboundTrackerKeys` filtering in `DetailTrackingStatsRow` and `DetailPersonalNotesSection`, `"IGDB"` / `"OPENLIBRARY"` keys in `ALL_TRACKER_SYNC_KEYS`, and safe TMDb unlinking that preserves catalog `tmdbId`.
  - Added per-entry cache clearing and full-resolution cover preview loading before entering the manual artwork picker.
- **Visual Polish (`DetailScreen`):**
  - Removed the white stroke border from the pull-down Back/Refresh indicator pills.
