# Bradford Possession Tracker

Web app for tracking Bradford boys basketball possessions by play during games.

Live: https://camerons1232-coder.github.io/bradford-tracker/

- The whole app is `index.html`. `sw.js` is the offline cache, and `manifest.webmanifest` with `icons/` makes it installable on a phone.
- Game data stays on the phone in the browser. Nothing is stored here. Back up from the Team tab after every game.
- When `index.html` changes, set `CACHE` in `sw.js` to `pt-` plus the first 10 characters of the SHA-1 of `index.html`, or installed copies keep the old version.
- Don't rename storage keys or change the data format without migrating old data.
