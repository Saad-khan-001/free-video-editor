# ARCHITECTURE — Free Video Editor
Static site on GitHub Pages. No backend, no build step.
Files: index.html (whole app: markup, CSS tokens, JS), tools/ (15 SEO guide pages + index), sitemap.xml, robots.txt, 404.html, og-image.svg, google verification file (never delete).
Each tool is a panel in index.html; deep links #/tool/<slug> open the matching panel; guide pages link back into the tool.
Local file flow: file picker -> object URL -> preview canvas -> MediaRecorder captureStream export -> download. User files never leave the device; CSP connect-src 'none'.
Limits: big files/phone memory; export is real-time; Safari/Firefox may lack MP4 MediaRecorder, dictation, or TTS voices — app shows honest notes.
Add a tool safely: new panel + slug + mobile bar item + guide page + sitemap entry + self-test check, then test mobile/desktop and verify live.
