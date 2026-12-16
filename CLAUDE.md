# Side A

Side A is a web app for Spotify. Each playlist (and Liked Songs) gets one fixed shuffle order. The app always picks up at the next song the person hasn't heard, so every song plays once per round. It replaces an earlier version that ChatGPT built.

- Live at https://chrishagedorn15-sys.github.io/side-a/ (GitHub Pages, deployed from the `main` branch root). A change takes up to about 10 minutes to show, because Pages and the browser cache the page.
- Owner: Chris. He uses it on an Android phone, installed through Chrome's "Install app". Installing from Brave only gives a badged shortcut.

## Files

- `index.html` holds the whole app: HTML, CSS and JS in one file, with no build step and no libraries. The script is wrapped in `{ }` at the end of `<body>`.
- `manifest.json`, `sw.js` (a pass-through service worker so the app can be installed) and `icon-180/192/512.png` make it installable. The icon is drawn with cairo: a sunset gradient with a black record and an orange "A" label.

## Spotify

- Sign-in uses PKCE in the browser, with no server. Each person pastes their own Spotify Client ID. The redirect URI is the page's own address, ending in `/`.
- Development (Personal) apps allow the owner plus 5 users, and the owner needs Premium. An added user who isn't the owner gets a 403 when creating playlists, so friends should make their own Spotify app. Help has an invite link (`?cid=`) for people the owner has added in User Management.
- Spotify's 2026 API: playlist songs come from `/playlists/{id}/items`, where the old `/tracks` path returns 403. Each entry is `item`, or `track` in older responses. Liked Songs come from `/me/tracks` (50 per page).
- Scopes: playlist-read-private, playlist-read-collaborative, user-read-playback-state, user-modify-playback-state, user-read-recently-played, user-library-read, playlist-modify-private, playlist-modify-public.
- Recently played only shows the last 50 plays, and a play counts after about 30 s, not at the end of the song.
- Songs can come back from Spotify under a different ID, as a relinked or regional copy. `resolveUri()` matches them by `linked_from` or by name and first artist.

## How it behaves (decisions Chris made)

- **Play in order** builds a private playlist in Spotify called "Side A · <name>", filled with every unheard song in order (`PUT` the first 100, then `POST` the rest). It plays that playlist with Spotify's shuffle off. The playlist is reused, starting with `offset:{uri}`, and only rebuilt when the order changes. This keeps Spotify's app from re-caching it over and over.
- **Jumps** forward inside the playlist, while Spotify's shuffle is off, mark the skipped songs heard and pick up at the song jumped to. Undo is shown at the top. `noJump` blocks a re-jump for 10 minutes after Undo or Previous.
- The card shows the song Spotify is actually on (Now playing / Paused) until it ends, even if it already counts as heard. The next song shows as "Then:".
- Controls: Previous restarts the song if more than 5 s in, otherwise it goes back to the last song heard. Play/pause resumes in place. Skip marks the song heard.
- **New shuffle** (which replaced "Mark heard") reshuffles, starts a new round, deletes the old Side A playlist and builds a new one.
- The app opens to the last playlist used. It shows the saved shuffle right away and refreshes in the background, reading 6 pages at a time.
- Playing music inside the page with the Web Playback SDK was considered and rejected: it has background-play limits and DRM problems on Android.

## Storage

Everything is in `localStorage` with the prefix `sideA.`: `cfg`, `tok`, `me`, `acct`, `lists`, `pl.<id>` (order, heard, round, meta `[name, artists, added, ms, art]`, snap, dups, `v:2`), `mirror` (playlist id → Side A playlist id), `fill.<id>`, `active`, `lastOpen`, `lastSeen`, `lastJump`, `noJump`, `lastCheck`, `lastErr`. Keep these keys and shapes when changing the code, so people's saved progress still loads.

## Working on it

- Check the script after edits: pull the last `<script>` out of the file and run `node --check`.
- Test in Playwright with seeded `localStorage` and the Spotify API mocked through `page.route`. The service worker error you'll see under `file://` is expected.
- Commit to `main` and push. That deploys it.
