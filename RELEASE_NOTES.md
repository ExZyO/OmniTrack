### BETA & EXPERIMENTAL WARNING -- USE AT YOUR OWN RISK

**Built-in Ebook Reader (Native & Readium mode), Built-in Audiobook Player, Moon+ Reader Pro sync, External Readers / Local EPUB library, Nuvio quick-launch, and Chimanew integration** are **Beta / Experimental** features. Because they rely on third-party apps, local device storage access, and external backup formats that vary across devices and app versions, they **may not work as expected and may be buggy**. **Moon+ Reader Pro sync may be removed in the future, though importing will remain.** Please create a full `.omnibk` backup before enabling them and **use them at your own risk**.

## What's New in OmniTrack v1.2.2

### Hotfix
- **Home Customization Crash:** Fixed crash when toggling Popular Fanfiction / customizing Home rows.

### Search & Discover
- **More Search Results:** Fixed a bug where one search source could silently fail and return nothing, so manga, novel, and anime searches now show the full results again.
- **Faster AI Search:** AI search no longer waits behind background loading or keeps retrying slow models. It now answers quickly, falls back to a fast model if the first one is slow, and gives up cleanly instead of hanging.
- **Discover Fixes:** Main manga series are no longer hidden by same-title one-shots in Discover, and chapter counts from AniList are trusted over duplicate sources.

### Library & Details
- **Chapter Counts That Stick:** Manual Total Chapters edits now stay saved, and custom-entry matches persist after reopening the app.
- **Character Roles:** Manga and novel characters marked as main cast now correctly say **Main Character** instead of Main Heroine.

### Performance, Optimizations & Bug Fixes
- **Privacy Fixes:** Diagnostic logs no longer include selected filenames or tracker usernames.
- **Bug Fixes & Stability:** Fixed search crashes when a source returns missing cover images, and fixed backup inspection logging personal file details.
