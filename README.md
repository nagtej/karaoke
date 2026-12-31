# పాడుకుందాం — Indian Karaoke PWA v2

## Features
- Telugu-first responsive installable PWA.
- Song search opens YouTube results for karaoke instrumentals.
- Save a selected public YouTube video in your local song collection.
- Paste Telugu lyrics in LRC timestamp format; the current line highlights against YouTube playback time.
- Experimental live iPhone microphone monitoring through Web Audio, with mic gain.
- Song collection saved locally in the browser; no account/backend required.

## Run
`python3 -m http.server 8080` then open `http://localhost:8080`.

## Free hosting
Upload these files to a GitHub repository. Enable Settings → Pages → Deploy from branch → main → root. Open the HTTPS URL on iPhone Safari and choose Share → Add to Home Screen.

## LRC timing
One line per lyric:
```
[00:05.00]మొదటి పంక్తి
[00:10.50]రెండవ పంక్తి
[00:15.00]మూడవ పంక్తి
```
Times are offsets from the beginning of the YouTube video. The app highlights the last line whose timestamp has passed.

## Important limitations
- Search opens YouTube's public search results page; this starter does not use the YouTube Data API or automatically import results.
- Automatic lyric highlighting requires timestamped LRC data. There is no reliable free source for synchronized Telugu lyrics for every song. Add/curate timestamps for each song.
- YouTube playback needs internet; some videos disable embedding.
- Live mic monitoring is experimental. iOS browser and Bluetooth routing vary; Bluetooth may add latency. Feedback can be loud: begin at low volume, keep phone away from speakers, and consider a mixer/PA with echo control. Test on the actual iPhone/speaker setup.
- Mic permission requires HTTPS or localhost.
- Songs/lyrics are saved only in local browser storage on that device. Clearing site data may remove them.
- Do not redistribute copyrighted recordings or lyrics without permission. Use licensed karaoke videos and lyrics you own or are permitted to use.
