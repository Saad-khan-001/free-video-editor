# API — browser APIs only, no server API
- File picker / drag-drop: read local files. All modern browsers. Wrong/oversize file -> clear message. No data leaves device.
- Canvas + captureStream + MediaRecorder: preview and export MP4/WebM. Chrome/Edge best; Safari/Firefox limited -> honest note shown.
- WebAudio: audio cleanup graph (gain/gate/compressor). Missing -> note, editing still works.
- speechSynthesis (TTS): voiceover preview. Voices vary by device.
- SpeechRecognition: optional dictation, only on tap. In Chrome voice may go to the browser provider — disclosed in-app. This is the one not-fully-on-device feature.
- localStorage: settings/auto-save only, no media.
No paid API, no API key, no upload service. CSP connect-src 'none' blocks network calls from the page.
