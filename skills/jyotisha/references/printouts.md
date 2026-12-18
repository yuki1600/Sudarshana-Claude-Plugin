# Printouts and PDFs

A printout looks as the app's own (its Print button). Never improvise a layout, never draw a chart by hand.

| Level | What it holds |
|---|---|
| Simple (the default; about three pages) | Birth details and panchanga; the Rasi, Bhava, Navamsa (D-9) and Dasamsa (D-10) charts; the Vimsottari dasa (each mahadasa with its antardasas); Shadbala; Bhava Bala |
| Brief | Simple, and the graha positions, the highlights (strongest and weakest, exalted, combust, vargottama), the Ashtakavarga and the aspects |
| Detailed | Brief, and the speeds, KP lords, amsa rulers, bhava cusps, D-2 to D-60, the Yogini and best-fit dasas, the Shadbala break-up, Ishta-Kashta and rashmis, the Ashtakavarga's pindas, Vimsopaka, Vaiseshikamsas, the Tajika balas, the yogas, friendships, avasthas, longevity's methods and the favourable nakshatras for a partner |

## Steps, every time

1. **Ask in one round** before building anything:
   - state the level (Simple, unless the user said what it holds) and list what it holds;
   - anything to add (Brief or Detailed parts, a dasa, a varga);
   - which chart, unless clear;
   - South or North Indian, unless known (`draw_chart` uses the user's own style otherwise);
   - a short reading per part, or values only.
   Wait for the reply.
2. **Style**: call `printout_style` and follow it exactly. Draw every chart with `draw_chart`; put its SVG in as it is.
3. **Gather and build**: the rest with the tools (`open_chart`, `positions`, `dasa_periods`, `strengths`,
   `ashtakavarga`, `chart_table`, `yogas`, `kp`, `longevity`, `list_calculations`). An A4 PDF, or a page in the chat if
   you can't make files. Only the tools' values. Abbreviations are fine in its tables; a reading in it follows
   answering.md.
