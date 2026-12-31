### BETA & EXPERIMENTAL WARNING -- USE AT YOUR OWN RISK

**Built-in Ebook Reader (Native & Readium mode), Built-in Audiobook Player, Moon+ Reader Pro sync, External Readers / Local EPUB library, Nuvio quick-launch, and Chimanew integration** are **Beta / Experimental** features. Because they rely on third-party apps, local device storage access, and external backup formats that vary across devices and app versions, they **may not work as expected and may be buggy**. **Moon+ Reader Pro sync may be removed in the future, though importing will remain.** Please create a full `.omnibk` backup before enabling them and **use them at your own risk**.

## What's New in OmniTrack v1.2.0 (User-Friendly)

### Built-in Ebook Reader & Read-Aloud (Beta)
- **Built-in Ebook Reader:** Read your local books right inside OmniTrack — supporting **EPUB, TXT, Markdown, HTML, FB2, and RTF** — complete with highlights, notes, bookmarks, table of contents, search, customizable fonts and spacing, and clean dark-mode reading.
- **Readium Mode (Beta):** Also includes an optional **Readium** rendering mode. **Native mode is recommended** for everyday reading — switch to Readium if a book's formatting does not display right.
- **Read-Aloud:** Listen to your books with natural online voices or your device's built-in voice fallback, with live sentence and word highlighting, voice preview, customizable skip filters, and quick tap/scrub controls.

### Built-in Audiobook Player (Beta)
- **Listen Inside OmniTrack:** Added local **M4B / audiobook** playback with chapter lists, playback speed, audio controls, sleep timer, multi-file omnibus support with drag-to-reorder, and chapter-aware progress syncing with your ebook.
- **Flexible Player Look & Mini-Bar:** Switch between Full Cover and minimal player styles, open the matching ebook in one tap, and use the global mini-bar across the app (kept clear of bottom actions and automatically hidden during Library multi-select).

### Library, Discover, Details & Appearance
- **Seamless Startup Splash & Appearance:** Smooth startup splash matching the app icon, optional animated splash with a custom color picker, and three floating navigation bar styles (**Off / Frosted Blur / Neutral Liquid Glass**).
- **Library Improvements:** Pin favorite entries, filter **Manga subtypes** with multi-select, see a clear **Select All breakdown** (loose items, groups, contained entries, and hidden/filtered entries), updated filter icon with yellow active highlight, and faster full deletes.
- **Discover Improvements:** Dynamic catalog shelves, **remembers your scroll position** when returning from an entry, smoother first-time tab opening, and quick search right from Discover.
- **Details, Profiles & Layouts:** Per-category and per-entry episode layouts with 1:1 previews and hold-to-switch progress units, fullscreen photo viewer for character/staff and profile photos, clickable in-app bio links, and long-press character cards.
- **Covers, Settings & Shortcuts:** Background library cover pre-cacher with progress/retry controls, larger image cache option (up to 5 GB), startup update-check toggle, GitHub link next to Discord in Settings, deep searchable Settings, and selective Clear Reader Data and duplicate cleanup tools in Backup Repair.

### Chimanew & Moon+ Reader Pro (Beta)
- **Chimanew Live Bridge:** Added an auto-add toggle, a browsable **Unlinked Entries** review list that stays visible across repeated syncs (with Link, Add, Skip, and Restore Skipped actions), safer matching, and matching status totals after backup imports.
- **Moon+ Reader Pro:** Improved Moon+ Reader Pro syncing and importing reliability. *(Note: Moon+ Reader Pro sync may be removed in the future, but importing will remain.)*

### Performance, Optimizations & Bug Fixes
- **Overall App Optimizations:** Faster app startup, smoother scrolling and screen transitions across Home, Discover, Library, and Details, fewer redundant network requests when loading artwork and details, lighter memory use when handling large libraries and media, and faster background backups and restores.
- **Safer Backups & Restores:** Safe **Merge** restores that keep your existing library intact, stronger checks before any Full Replace restore so incomplete or damaged backups never wipe data, automatic cover refresh after restore, and safer ebook relinking.
- **Bug Fixes & Stability:** Fixed raw HTML characters appearing in synopses and metadata, fixed Library tab switching, fixed Discover jumping to the top on Back, fixed Back gesture unselecting items before leaving book import, prevented unnecessary crashes and freezes on large books and audiobooks, and fixed artwork backdrop and glow loading.
- **Sign-In & Account Safety:** Stronger sign-in protection, safer token refreshes so simultaneous syncs do not accidentally sign you out, queued tracker edits preserved during temporary server outages, and sensitive details kept out of logs and exports.
