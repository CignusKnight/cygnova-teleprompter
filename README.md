# Cygnova Teleprompter

Phone teleprompter (installable web app) for filming Cygnova videos.

- `index.html`: the whole app (auto-scroll by words per minute, voice-follow via Chrome speech recognition, mirror, countdown, sections, wake lock).
- `scripts.json`: the script library. Claude adds scripts here: `[{id, title, updated, text}]`. In `text`, lines starting with `## ` are sections and `[brackets]` are notes that aren't read.
- Hosted on GitHub Pages from the `main` branch.
