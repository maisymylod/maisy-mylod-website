# Design Notes

"Stage-lit dark." One long scroll that reads as a survey of a person: software
engineer first, then comic, drummer, and mathematician.

## The brief

The previous site was a formal, cream-paper, eval-only portfolio. It was accurate and
said nothing about who Maisy is. This version keeps the engineering unmistakable (it is
the first word of the headline and the first act of the page) and gives the stage work
equal billing after it.

## Tokens (`theme.css`)

Pulled from a real photo: The Grisly Pear stage, near-black walls, one warm spotlight,
red velvet curtains. Token names are unchanged from the previous system so
`styles.css` components re-skin without edits.

| Token | Value | Job |
|---|---|---|
| `--paper` | `#0d0c0b` | the house, lights down |
| `--paper-raised` | `#191715` | cards |
| `--ink` ... `--ink-faint` | `#f4efe7` ... `#8a8478` | prominence ladder, all AA on `--paper` |
| `--accent` | `#ff5a46` | curtain red: links, emphasis, the ticker |
| `--measure` | `#f2b45c` | spotlight amber: a number produced by running code |

Type: Bricolage Grotesque (display, 700 to 800, tight tracking), Inter (body),
JetBrains Mono (labels, repo names, dates).

## Home page structure (`index.html`)

1. Hero: "Software engineer. Comic. Drummer. Mathematician." The three non-engineering
   words are outlined, so engineering reads first. Stage photo on the right.
2. Ticker: venues and credits on a curtain-red band.
3. 01 Engineering: condensed timeline, six project cards with one real metric each,
   tool chips. Links to `experience.html` and `projects.html` for depth.
4. 02 Stage: stand-up (photo + setlist of venues), Dookie Gunk, UCB Sketch 101.
5. 03 The speech: Michigan math commencement, Class of 2024.
6. 04 Contact.

## Motion

Transform and opacity only. A slow spotlight drift in the hero, a pulsing live dot,
the ticker, and the band tile's level meters. Every loop stops under
`prefers-reduced-motion` and lands on a static final state. Scroll reveals and the
command palette (⌘K, `g` then `w/s/p/r/c/h`) are unchanged from the previous system.

## Media

- `assets/img/grisly-pear-{800,1400}.{jpg,webp}`: exported upright from the original
  HEIC with all metadata (including location) stripped.
- Video: GitHub Pages caps files at 100 MB. Clips should be short muted loops
  (H.264, 720p, under 6 MB) with a poster frame, not the phone originals.

## Verify locally

```
python3 -m http.server 8765
python3 scripts/check_links.py
```

Check 1440 px and 390 px, toggle reduced motion, and confirm no horizontal overflow.
