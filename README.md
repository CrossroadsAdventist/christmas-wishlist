# Hanna's Christmas Wishlist

Interactive Christmas wishlist for Hanna Burnett — Christmas 2026.

## How to open it

Open `index.html` in any browser (double-click it, or serve the folder).
It is a single self-contained page — inline CSS and JavaScript, no build
step. It is mobile-friendly.

## How it works

- **Opening screen:** "Who's looking?" — Mom, Dad, Gabrielle, Matthew,
  plus "I'm Hanna". The choice is saved on that device, so the person
  can come back later and pick up where they left off.
- **Hanna view:** shows the full list with pictures, prices and details,
  and hides *all* claimed status — no ticks, no who claimed what, no
  progress — so Christmas stays a surprise for her.
- **Family view:** shows claimed status and who claimed each item, a
  progress bar ("X of 17 claimed"), filters by category, and
  Claim / Unclaim buttons (with a confirm step). Claiming an item shows
  it as picked for everyone else, so no two people buy the same thing.

## How sync will work

Claims are stored in `localStorage` for now, so they save on the device
that made them.

Live sync needs a Firebase Realtime Database behind the page. There is a
clearly marked `FIREBASE_CONFIG` placeholder object at the top of the
`<script>` in `index.html` — its fields are intentionally left empty,
no config has been invented. Once the real Firebase project values are
pasted in there, the page checks for a filled config and uses Firebase
Realtime Database instead of `localStorage`, so claims update live for
everyone who opens the page.

## Publishing (GitHub Pages)

Repo: `CrossroadsAdventist/christmas-wishlist` (public, `main` branch).

Push these files to the repo root, then turn on GitHub Pages for the
`main` branch (Settings → Pages). The page will then be live at
`https://crossroadsadventist.github.io/christmas-wishlist/`.

## Pictures

Pictures are direct links to Hanna's own Pinterest pins
(`i.pinimg.com`), collected 2026-11-28 and verified loading at the time.
See `../pinterest-pictures.md` for the full list with labels. The
footwear wishlist graphic (Ugg Tasman $108, Dunk Low Grey Fog $107,
Crocs black) is listed with text prices only — its direct image link
could not be isolated from Pinterest, so no broken image is included.
