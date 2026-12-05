# Fat Finger

**▶ [Open the app](https://kevinvw2000-github.github.io/fat-finger/)** (runs in your browser; nothing to install)

A minimal typing drill for phones, built to cut down on fat-fingered typos. It shows one common word. You type
it. One wrong letter and the word flashes red and clears, so you start it again. Get it right and the next word
appears. That's the whole app.

## Using it

1. Open the link on your iPhone in Safari.
2. Tap **Share → Add to Home Screen**. It then opens full screen like any other app, and works offline after the
   first launch.
3. Tap the word to bring up the keyboard and start typing.

Letters fill in as you type them correctly, with a thin progress bar underneath. The faint number in the top
corner is your current streak of words in a row, followed by your best streak (kept on your phone only).

Autocorrect and auto-capitalization are turned off. iOS may still show the predictive-text bar; tapping a
suggestion counts as typing the word. To practise without it, turn off **Predictive** in
Settings → General → Keyboard (this affects every app).

## How it's built

One self-contained `index.html` with no build step and no dependencies. The word list is an array near the top
of the script, so it's easy to swap in your own words.

| File | Purpose |
| --- | --- |
| `index.html` | The whole app: markup, styles and script |
| `manifest.webmanifest` | Name, icon and full-screen mode for Add to Home Screen |
| `sw.js` | Service worker that caches the app for offline use and picks up updates on the next launch |
| `icon-*.png` | Home Screen and browser icons |
| `.github/workflows/deploy.yml` | Publishes to GitHub Pages on every push to `main` |

To run it locally, open `index.html` in a browser (offline caching only switches on over HTTPS).

When you change `index.html`, bump `CACHE` in `sw.js` (for example `fat-finger-v2`) so phones that already
installed it get the update promptly.

## License

[MIT](LICENSE)
