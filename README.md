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

## Current contents (06-Dec-2026)

54 news channels and 23 webcams, sorted by country name (not code), then name. The file was rebuilt from Ali's cleaned spreadsheet (columns Type, Name, Location, Country, YouTube ID, Watch link).

## Updating the list

1. Edit `video-sources.json` (or send the cleaned sheet to Claude to regenerate it). Keep `version` at 2 and set `updated` to today in DD-MMM-YYYY.
2. Commit, then push from Terminal:
   `cd "/Users/alikhawaja/Dropbox/__K2Labs Projects/_xGridUp/xgridup-feeds" && git push`
3. The app picks up the new list the next time it launches (and hourly for news, every 6 hours for webcams while running). raw.githubusercontent.com can serve a stale copy for a few minutes after a push.

Webcam widgets already placed on a screen keep their saved stream ID, so removing an entry here does not remove it from widgets that use it.
