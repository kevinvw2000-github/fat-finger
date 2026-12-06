# Fat Finger

**▶ [Open the app](https://kevinvw2000-github.github.io/fat-finger/)** (runs in your browser; nothing to install)

A minimal typing drill for phones, built to cut down on fat-fingered typos. It shows one common word. You type
it. One wrong letter and the word flashes red and clears, so you start it again. Get it right and the next word
appears. That's the whole app.

## Using it

1. Open the link on your iPhone in Safari.
2. Tap **Share → Add to Home Screen**. It then opens full screen like any other app, and works offline after the
   first launch.
3. Tap anywhere to bring up the keyboard and start typing. Tap the **?** in the top left any time for instructions.

Letters fill in as you type them correctly, with a thin progress bar underneath. The faint number in the top
right corner is your current streak of words in a row, followed by your best streak (kept on your phone only).

Hitting **delete** counts as a slip too. You never need it on purpose (any typo restarts the word), and on the
iPhone keyboard it sits right next to M and just below L, so it's one of the easiest keys to hit by accident.

## Missed keys map

Tap the small keyboard icon in the top left corner to see a heat map of your slips, laid out like the iPhone
keyboard. Pale amber means few misses and deep red means many.

- **Keys I aim for** shades each letter by how often you miss it when it's the letter you need: misses divided
  by tries, so common letters like E don't look worse just because they come up more. A key is shaded only
  after 10 tries; before that it shows a dash.
- **Keys I hit instead** shades the keys your thumb actually lands on by mistake, including delete.
- Tap any key for details, such as "L: missed 9 of 24 tries (38%). Usually hit Delete instead (9×)."
- Switch between **All time** and **This session**, or reset everything at the bottom.

The map shows which letter iOS registered, not exactly where your thumb touched the glass, since a web page
can't see touch positions on the system keyboard. All stats are stored on your phone only.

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
