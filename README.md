# n2hub-voice

Story voices for the Fun Zone games in N2 Hub, served by GitHub Pages at
`https://renjithadhvaith.github.io/n2hub-voice/audio/<file>.mp3` with `index.json` (`{"lines": {key: file}}`).

Made with edge-tts (Microsoft neural voices Nanami and Keita) by `scripts/voice-edge` in n2-hub, using the same
per-sentence "grandma" tuning as Dokkai Line's narration; leading/trailing silence trimmed. N2 Hub's
`public/apps/_shared/hubvoice.js` plays these first, then the Kokoro clips, then the browser voice.
