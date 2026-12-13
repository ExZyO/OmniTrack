### BETA & EXPERIMENTAL WARNING -- USE AT YOUR OWN RISK

**Moon+ Reader Pro sync, External Readers / Local EPUB library, Nuvio quick-launch, and Chimanew integration** are **Beta / Experimental** features. Because they rely on third-party apps, local device storage access, and external backup formats that vary across devices and app versions, they **may not work as expected and may be buggy**. Please create a full `.omnibk` backup before enabling them and **use them at your own risk**.

## What's New in OmniTrack v1.1.5 (User-Friendly)

- **Discord Community & Bug Reporting:** Added a one-time welcome popup after updating inviting you to join the OmniTrack Discord server to report bugs or share feedback, along with a Discord shortcut icon at the bottom of Settings.
- **Monochrome Default for New Installs:** Fresh installs now start with the Monochrome theme by default. Existing users keep their current theme unchanged.
- **Smoother Pull-Down & Swipe Gestures:** Polished pull-down navigation and pull-to-refresh on Details pages and sheets so they feel fluid and steady with a clean "Back" / "Refresh" pill, and improved rapid horizontal swiping between Details pages so quick consecutive swipes respond reliably.
- **Artwork & Layout Fixes:** Fixed the Artwork Picker so selecting a cover from a specific source keeps its true source label and preserves the original cover as "Default". Also fixed using a cover as a banner on Details pages and prevented text clipping on Home and Discover Critics' Pick cards.
- **Custom Entries Stay Strictly Custom:** Creating or editing custom entries (including Web Novels and Light Novels) no longer auto-fills country of origin, ratings, or chapter counts from outside sources.
- **Theme Icons & Library Polish:** Fixed icons staying white across Settings, External Apps, multi-select batch actions, and History menus when using colored themes, fixed clipped Library group names, and restored item counts beside Library category tabs.
- **Performance & Smoothness Improvements:** Improved image loading pacing to eliminate brief scrolling stutters, capped oversized background image decodes to reduce memory spikes, and optimized heavier screens across the app for consistently smoother performance.

## Technical Details

- **Gesture Physics & Navigation (`DetailScreen`, `InWindowSheetContainer`):**
  - Moved pull-down gesture tracking to an outer stationary `PointerEventPass.Initial` closed-form pull tracker outside `graphicsLayer` transforms to eliminate coordinate-space feedback oscillation during pull-to-back and pull-to-refresh gestures.
  - Stabilized horizontal Details page swiping across consecutive rapid swipes by keeping gesture state across item transitions and committing pending navigation immediately on drag start.
- **Artwork Picker & Banner Handling (`DetailScreen`, `ArtworkPickerBottomSheet`, `ArtworkWaterfallRepository`, `DetailViewModel`, `HomeViewModel`):**
  - Preserved original `coverUrl` / `bannerUrl` values when applying custom artwork so `"Default"` candidates remain accurate and source-picked covers retain their provider label and active checkmark.
  - Fixed `hasAuthenticDetailBanner` handling for cover-as-banner selections and local `content:` URIs, and widened `DailyCriticsPickCard` layout bounds to avoid text truncation.
- **Custom Entry Isolation (`DetailViewModel`, `HomeViewModel`):**
  - Guarded enrichment, rating prefetch, pull-to-refresh, and auto-sync entry points against `isCustomEntry` across all media categories so manual entries are never overwritten by external metadata.
- **Image Pipeline & Compiler Optimization (`OmniTrackApplication`, UI & ViewModel modularization):**
  - Bounded Coil 3 decoding with `maxBitmapSize(Size(2048, 2048))` and limited concurrent image decode/fetch parallelism (`3` decoders / `8` fetchers) to smooth out scrolling frame times.
  - Modularized heavy Details, Settings, and sheet composables plus `DetailViewModel.loadRecommendationsAndReviews` into smaller helper functions so every method in the Release package stays cleanly below Android ART's 16,384 DEX instruction optimization limit.
- **Theming, UI Fixes & Discord Integration (`DiscordInviteComponents`, `SettingsView`, `ExternalAppsSettingsScreen`, `MultiSelectBatchBar`, `HistoryView`, `LibraryGroupComponents`, `HomeScreen`, `PreferenceManager`):**
  - Added one-time post-update Discord invite modal and bottom-of-Settings Discord shortcut, set Monochrome as the default theme for fresh installs only, replaced hardcoded white icon tints with theme accent tints, fixed `LibraryGroup` title clipping, and restored Library tab item counts.
