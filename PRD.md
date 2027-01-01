# PRD — Free Video Editor
Problem: free editors often add watermarks, force sign-up, or upload private video to a server.
User: creators on a phone or modest computer who need quick edits (captions, resize, auto-cut) free.
Goals: 15 tools separate + all-in-one; local files only; no sign-up/watermark/tracking/ads; light professional theme; mobile bottom bar with every tool; SEO guides on separate tool pages; GitHub Pages, zero running cost.
Non-goals: accounts, cloud storage, server transcription, paid plans, domain/ads without owner approval.
Flow: open tool -> add file (stays local) -> edit -> export/download. Same Upload -> Edit -> Export on every tool.
Success checks: built-in self-test passes; every tool tap works mobile + desktop; real sample export downloads; no external requests in page.
Risks: phone memory with big files; browser differences (MediaRecorder/TTS/dictation); real-time export speed.
Will NOT build: login, database, upload pipeline, analytics, fake claims/reviews.
