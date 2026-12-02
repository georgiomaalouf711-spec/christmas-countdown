# Christmas Countdown — GitHub Pages guide

Files: `index.html` (the app), `carols.json` (shared music list), `.nojekyll`, this README.

## Local vs shared
- **In each visitor's browser only (localStorage):** theme, settings, time zone, Advent doors opened, ornaments found, gift list, letters/mailbox, and any tracks added with the in-app "Add music" box.
- **Shared with everyone (via GitHub):** `index.html` (the app itself) and `carols.json` (the default carol list).
- A track you add in the app is private to that browser until you copy it into `carols.json` (Music → "Copy as carols.json").

## Deploy (web interface only)
1. Create a free account at github.com and sign in.
2. Click **+ → New repository**. Name it `christmas-countdown`, choose **Public**, tick nothing else, click **Create repository**.
3. Click **uploading an existing file**. Drag in `index.html`, `carols.json`, `.nojekyll`, `README.md`, `CHANGELOG.md` (unzip the package first). Click **Commit changes**.
4. Go to **Settings → Pages**. Under *Build and deployment* choose **Deploy from a branch**, branch **main**, folder **/ (root)**, **Save**.
5. Wait 1–3 minutes. Refresh the Pages screen; the address `https://YOUR-NAME.github.io/christmas-countdown/` appears. Open it.

## Add or change YouTube links
- Quick: open the site → Music → paste link → Add. (Private to that browser.)
- Shared: on GitHub open `carols.json` → pencil icon → add an item inside `"tracks"`, e.g.
  `{ "title": "My carol", "url": "https://www.youtube.com/watch?v=VIDEO_ID" },` → **Commit changes**. Live in ~1 minute.
- Playlist links use `...playlist?list=PLAYLIST_ID`.
- Some videos forbid embedding. The app shows a warning and skips to the next track.

## Publish a new version
Open the repo → `index.html` → **⋯ → Delete**, or simply **Add file → Upload files** and drop the new `index.html` (same name replaces it) → Commit. Hard-refresh the site (Ctrl+F5).

## Verify after deploying
1. Page loads, countdown ticks, no red errors (F12 → Console).
2. Music → press ▶ on a carol; sound plays. Add a YouTube link and play it (video box appears top-right).
3. Tap the tree ornaments, windows, snowman, gift, moon. Open Advent (Settings → Preview mode unlocks all doors).
4. Change time zone in Settings; refresh; it is remembered.
5. Open on your phone.

YouTube embeds do **not** work when `index.html` is opened directly from disk; they do on GitHub Pages.
