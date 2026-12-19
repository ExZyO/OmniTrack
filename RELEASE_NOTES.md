### BETA & EXPERIMENTAL WARNING -- USE AT YOUR OWN RISK

**Moon+ Reader Pro sync, External Readers / Local EPUB library, Nuvio quick-launch, and Chimanew integration** are **Beta / Experimental** features. Because they rely on third-party apps, local device storage access, and external backup formats that vary across devices and app versions, they **may not work as expected and may be buggy**. Please create a full `.omnibk` backup before enabling them and **use them at your own risk**.

## What's New in OmniTrack v1.1.7 (User-Friendly)

- **Fixed Discover Crash When Switching Categories or Filters:** Fixed an issue where switching categories or changing filters on the Discover screen while the top featured spotlight banner was transitioning could crash the app.

## Technical Details

- **Discover Spotlight Crossfade Guard (`DiscoverView.kt`):**
  - Fixed a `java.util.NoSuchElementException: List is empty.` crash in `DiscoverTopShowcaseItem` (`DiscoverLayoutStyle.EDITORIAL_SPOTLIGHT`) where Compose's outgoing `Crossfade` branch recomposed against a newly emptied `displayHeroPool` and invoked `displayHeroPool.first()`.
  - Cached `lastNonEmptyHeroPool` for smooth fade-out transitions and guarded both `isEmptyPool || pool.isEmpty()` and `pool.firstOrNull() ?: return@Crossfade` across `EDITORIAL_SPOTLIGHT` and `HERO_CAROUSEL`.
