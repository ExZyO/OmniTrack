### BETA & EXPERIMENTAL WARNING -- USE AT YOUR OWN RISK

**Built-in Ebook Reader (Native & Readium mode), Built-in Audiobook Player, Moon+ Reader Pro sync, External Readers / Local EPUB library, Nuvio quick-launch, and Chimanew integration** are **Beta / Experimental** features. Because they rely on third-party apps, local device storage access, and external backup formats that vary across devices and app versions, they **may not work as expected and may be buggy**. **Moon+ Reader Pro sync may be removed in the future, though importing will remain.** Please create a full `.omnibk` backup before enabling them and **use them at your own risk**.

## What's New in OmniTrack v1.2.5

### Backup reliability

- Backup exports are now fully verified before and after saving, so truncated or corrupt files are caught immediately.
- Restoring a damaged backup now salvages your library, settings and credentials when possible, skipping only corrupt artwork.
- Corrupt or incomplete backups show a clear error instead of a raw ZIP/ZLIB message, and your existing library is left untouched.
- Overwriting an existing backup file now truncates correctly.

## What's New in OmniTrack v1.2.4

### Discover, Details & Metadata Edits
- **Edited Titles Now Show Inside Details:** Editing the title of an entry added from Discover now shows your edited title inside its detail page too, not just in the Library, and it stays after reopening the app.
- **Detail Sections Stay After Editing:** Editing the title or total chapters of a protected Discover entry no longer makes the overview, characters, staff, genres, and editions disappear from its detail page. Entries already affected heal automatically the next time their detail page is opened, while your edited title and chapter total stay protected.
- **Manual Metadata Edits Stick:** Title, total chapters, and other manual metadata edits are protected from being overwritten by later refreshes, while online chapter lists can still load for protected entries.
- **Adaptation Covers Fall Back Cleanly:** Covers in the Screen Adaptations row now fall back to the banner, then a letter placeholder, when a cover fails to load instead of staying blank forever.
- **Correct Progress Units:** Detail progress now uses the right unit for the entry, such as chapters, episodes, volumes, or pages, instead of showing the wrong label.

### Reader & Audiobook
- **Publisher Font Selection Fixed:** Publisher mode now uses the book's own embedded font when the EPUB provides one, and a normal serif font when it does not. Custom-folder fonts no longer leak into publisher rendering unless you explicitly select one.
- **Swipe Audiobook Title to Skip Chapters:** On the compact audiobook bars, swipe the title left or right to jump to the next or previous chapter.

### Feedback
- **Report a Bug From Inside the App:** New **Settings → Report a Bug** lets you describe a problem in a few taps, optionally attach a screenshot, preview exactly what device info and scrubbed logs would be sent, and send it without creating any account.
- **Privacy-Safe Diagnostics:** File paths, book names, and API keys are stripped from logs before upload, and diagnostics can be turned off entirely.
