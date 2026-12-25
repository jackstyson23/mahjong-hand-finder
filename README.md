# How close am I? — a mahjong hand finder

Tap in the tiles on your rack. The hands re-rank live by how many tiles away you
are, jokers counted, missing tiles outlined, and the tiles nothing is using are
flagged so you know what to pass.

It opens with practice hands. The **My card** tab lets each player copy in their
own card once; after that the finder ranks their real hands.

**Live site:** https://jackstyson23.github.io/mahjong-hand-finder/

## How to use it on a phone

Open the link, then **Share → Add to Home Screen**. It gets its own icon and
opens full screen, like an app. Works the same on iPhone and Android.

## Where the hands are saved

In the browser, on that one device (`localStorage`). Nothing is sent anywhere —
there is no account, no server, no tracking. Two consequences worth knowing:

- Each player enters their own card on their own phone.
- Clearing browser data clears the hands. The **Copy my card** button under
  "Paste or copy many hands" gives you a text backup you can paste back in.

## Editing it

Everything is in `index.html` — one file, no build step, no dependencies. Open it
in a browser straight off your computer to test a change, then commit the file
and GitHub Pages republishes in about a minute.

| File | What it is |
| --- | --- |
| `index.html` | The whole app: markup, styles, logic |
| `manifest.webmanifest` | Name and icons for Add to Home Screen |
| `icon*.png`, `icon.svg` | App icons |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is |

## Not affiliated

Not affiliated with or endorsed by the National Mah Jongg League. The practice
hands were written for this page and are not taken from any published card.
