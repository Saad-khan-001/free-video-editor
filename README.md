# Free Video Editor

Edit video free online — no watermark, no sign-up. Your files stay on your device; nothing is uploaded.

Live: https://saad-khan-001.github.io/free-video-editor/
All tool guides: https://saad-khan-001.github.io/free-video-editor/tools/

## The 15 tools (+ all-in-one editor)
Video editing (trim/speed), caption generator, video resize, audio cleanup, motion titles,
video effects, video templates, export, auto-cut silences, colour grading, voiceover preview,
subtitles (SRT), B-roll finder, storyboard generator, media organizer.

## Privacy promise
- Files are read and exported locally in your browser. No upload, no account, no watermark, no tracking, no ads.
- One honest exception: optional dictation uses the browser speech service; in Chrome your voice may go to the browser provider. It only runs when you tap Start dictation.
- Small settings (not media) may be auto-saved in browser local storage; you can clear them in the app.

## Run locally
Open `index.html` in a browser, or serve the folder: `python3 -m http.server` then open the local address.
Chrome or Edge recommended for MP4 export and dictation.

## Report a bug
Open an issue in this repo: tool name, phone or desktop, browser, what you tapped, what happened.

## Honest limits
Very large files and old phones may be slow or run out of memory. Export is real-time recording, so a 60-second video takes about 60 seconds to export. Automatic transcription of a video file is not offered (it would need a server).

Docs: PRD.md, DESIGN.md, ARCHITECTURE.md, DATABASE.md, API.md, AGENTS.md.
