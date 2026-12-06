# xgridup-feeds

Curated video sources for the xGridUp app (Live News widget).

`video-sources.json` holds two lists:

- `webcams`: live webcams (name, location, ISO country code, YouTube video ID)
- `news`: extra news channels, merged into the list the app gets from Sentinel Grid

To change the lists, edit the file and push to `main`. The app checks for a new version every few hours and keeps the last copy it downloaded.

Before adding an entry, check that the YouTube video is live and allows embedding:
`https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=VIDEO_ID&format=json` must return 200.
