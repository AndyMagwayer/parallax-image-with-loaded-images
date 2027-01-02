# Parallax image slides

Open [index.html](index.html) for the standalone prototype. Styles: [main.css](main.css).

## Test title-panel width at larger text settings

The `.title` panel has `width: 50%` and `padding: 5%`, but only `.slide` has `box-sizing: border-box`. Under default content-box sizing the panel occupies roughly 60% of its containing block horizontally, before any shadows. Keep that distinction when specifying a wider title panel or introducing a narrow-screen layout. Compare computed box width and content-area width at increased text zoom; do not use the percentage width alone as the visual measurement. Source-level review; browser behavior not tested.
