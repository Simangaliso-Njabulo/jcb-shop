# JCB SHOP — page weight reduction (design)

Date: 2026-12-05
Status: approved by user, pending spec review
Repo: `Simangaliso-Njabulo/jcb-shop`

## Problem

`index.html` is 990,399 bytes. 972,871 bytes of that (98%) is 13 base64-encoded
JPEGs inlined in the HTML. Nothing on the page can render until the whole file
arrives, and the photos cannot be cached or lazy-loaded separately.

Measured state (2026-12-05):

| # | Card | Encoded size | Dimensions |
|---|------|-------------|-----------|
| 1 | Kota | 137 KB | 900x585 |
| 2 | Tin fish | 29 KB | 332x335 |
| 3 | Maize meal | 24 KB | 344x468 |
| 4 | Bread | 87 KB | 900x506 |
| 5 | Spices | 23 KB | 231x255 |
| 6 | Eggs | 33 KB | 638x480 |
| 7 | Chips and snacks | 140 KB | 679x450 |
| 8 | Sweets | 50 KB | 516x387 |
| 9 | Cold drinks | 59 KB | 713x429 |
| 10 | Energy drinks | 63 KB | 678x452 |
| 11 | Airtime and data | 24 KB | 436x458 |
| 12 | Candles | 16 KB | 447x447 |
| 13 | Matches | 28 KB | 515x388 |

Total decoded: 712 KB. Two further photos (`cooking-oil.jpg`,
`sports-drinks.jpg`) already live in `images/` as separate files — the pattern
works and is already in production.

Cards display at roughly 340 px wide on desktop and less on mobile, inside a
square `.art` box using `object-fit:cover`. Photos up to 900 px wide are 2-7x
larger than the display size.

The file's own comment states photos belong in the `images/` folder. Inlining
them was a deviation from that design.

## Goal

Make the page paint fast on mobile data, and make repeat visits nearly free.

## Approach

Extract, square-crop, resize, and lazy-load.

1. **Extract.** Decode all 13 base64 JPEGs into `images/`, one file per card,
   named after the card (e.g. `images/kota.jpg`, `images/tin-fish.jpg`).
2. **Square crop.** Crop each photo to a square from the centre. The `.art`
   box is square with `object-fit:cover`, so a square source wastes no bytes
   and needs no cropping at render time.
3. **Resize.** 640x640 on the long edge — 2x retina for a 340 px card.
4. **Re-encode.** JPEG quality ~75.
5. **Reference.** Replace each `src="data:image/jpeg;base64,..."` with
   `src="images/<name>.jpg"`, keeping the existing `alt` text, and add
   `loading="lazy"` and explicit `width="640" height="640"` so the browser
   reserves space and does not reflow.
6. **Leave everything else alone.** Hero, cards, copy, colours, the SVG
   drawings, the `onerror` fallback, the call and WhatsApp buttons, the
   manifest-less footer.

## Invariants

- Every card keeps its `alt` text.
- The `onerror="this.remove()"` fallback stays, so a missing photo still
  falls back to the card's SVG drawing and the page never breaks.
- The existing `object-position` rules for `Kotas`, `Maize meal` and
  `Airtime and data` keep working — square sources make them less necessary
  but they are harmless.
- No third-party origin is added. Photos stay same-origin in `images/`.
- No HTML, copy, colour, or layout change beyond the `src`/`loading`/`width`/
  `height` attributes.

## Expected result

| Metric | Before | Target |
|--------|--------|--------|
| `index.html` | 990 KB | ~20 KB |
| First load (page + first row) | 990 KB | ~150 KB |
| Repeat visit | 990 KB | ~20 KB (photos cached) |
| Photo resolution | up to 900 px | 640 px square |

## Verification

- `index.html` contains zero `data:image/jpeg;base64` occurrences.
- Every `images/*.jpg` referenced by the page returns HTTP 200.
- Page renders with all 15 photos showing and SVG drawings hidden.
- Removing a photo file by hand still falls back to the SVG drawing.
- `tel:` and WhatsApp links still work.
- Compare file sizes before and after; record actual numbers.
- Check a narrow viewport for reflow (explicit width/height should prevent it).

## Out of scope

- `og:image` / WhatsApp share card
- Web app manifest and service worker (PWA install)
- JSON-LD local business schema
- Opening hours and prices (needs content from the shop)

These are agreed as later work, in that order.
