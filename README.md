# xgridup-feeds

Curated video sources for the xGridUp app (Live News widget).

`video-sources.json` holds two lists:

- `news`: news channels (name, ISO country code, `youtubeID`)
- `webcams`: live webcams (name, location, ISO country code, `youtubeID`)

`youtubeID` is either an 11-character video ID, or a channel ID starting with `UC`, which plays that channel's current live stream and never goes stale. Keep each list sorted by country, then name.

The app uses this list as its main source for news channels and webcams. Sentinel Grid and a built-in copy are only fallbacks.

To change the lists, edit the file and push to `main`. The app checks for a new version every few hours and keeps the last copy it downloaded.

Before adding a video ID, check that it is live and allows embedding:
`https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=VIDEO_ID&format=json` must return 200. Channel IDs only work while the channel is live and allows embedding.
