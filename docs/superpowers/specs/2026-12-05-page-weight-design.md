# JCB SHOP — page weight reduction and hero pattern (design)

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
6. **Leave everything else alone.** Cards, copy, colours, the SVG drawings,
   the `onerror` fallback, the call and WhatsApp buttons, the footer.

## Hero pattern

The hero's flat green gets a subtle tiled icon pattern so it reads as
deliberate texture rather than an empty block.

- **Asset:** `images/hero-pattern.svg` — 300x300 tile, 2,197 bytes.
- **Icons:** nine line icons from the shop's own stock list — bottle, bread,
  egg, cart, can, kota, candle, plus two amber accents (airtime coin, kota).
  Each is slightly rotated so the tile does not look gridded.
- **Colour:** white strokes at `0.12`; two accents in the brand amber
  `#F0A500` at `0.32`, used sparingly so they read as punctuation rather than
  decoration.
- **Contrast:** white-on-`#0C2B24` is roughly 15:1. At 12% the headline stays
  effectively untouched, and the amber accents match the existing amber of
  "Extension 4, Rooikopen" and the call button, so the palette does not drift.
- **CSS:** added as the top layer of the existing `.hero` background stack,
  ahead of the radial gradient and the flat green. No new rule.

```css
.hero{
  background:
    url("images/hero-pattern.svg") repeat,
    radial-gradient(60rem 30rem at 85% -10%, #1C5A4F 0%, transparent 60%),
    var(--green);
}
```

**Why this shape of solution:** static SVG, so there is no animation cost and
`prefers-reduced-motion` needs no new guard. Same-origin, so no third-party
origin is introduced. It costs 2.2 KB against the 973 KB being removed.

Three variants were compared side by side in the browser (6 icons at 7% with
no colour; 9 icons at 12% with 2 amber accents; 15 icons at varied sizes with
3 amber accents). The middle option was chosen: the boldest made the
background compete with the headline, the subtlest barely registered.

## Invariants

- Every card keeps its `alt` text.
- The `onerror="this.remove()"` fallback stays, so a missing photo still
  falls back to the card's SVG drawing and the page never breaks.
- The existing `object-position` rules for `Kotas`, `Maize meal` and
  `Airtime and data` keep working — square sources make them less necessary
  but they are harmless.
- No third-party origin is added. Photos stay same-origin in `images/`, and
  the hero pattern is a local SVG.
- No HTML, copy, colour, or layout change beyond the `src`/`loading`/`width`/
  `height` attributes and the `.hero` background stack.
- The hero headline, lead, place line and buttons keep their current contrast;
  the pattern never sits above them (it is a background layer).

## Expected result

| Metric | Before | Target |
|--------|--------|--------|
| `index.html` | 990 KB | ~20 KB |
| First load (page + first row) | 990 KB | ~150 KB |
| Repeat visit | 990 KB | ~20 KB (photos cached) |
| Photo resolution | up to 900 px | 640 px square |
| Hero pattern | absent | `images/hero-pattern.svg`, 2.2 KB |

## Verification

- `index.html` contains zero `data:image/jpeg;base64` occurrences.
- Every `images/*.jpg` referenced by the page returns HTTP 200.
- Page renders with all 15 photos showing and SVG drawings hidden.
- Removing a photo file by hand still falls back to the SVG drawing.
- `tel:` and WhatsApp links still work.
- The hero shows the icon pattern; `images/hero-pattern.svg` returns HTTP 200.
- Hero headline, lead and buttons remain readable against the pattern
  (visual check at desktop and narrow width).
- Compare file sizes before and after; record actual numbers.
- Check a narrow viewport for reflow (explicit width/height should prevent it).

## Out of scope

- `og:image` / WhatsApp share card
- Web app manifest and service worker (PWA install)
- JSON-LD local business schema
- Opening hours and prices (needs content from the shop)

These are agreed as later work, in that order.
