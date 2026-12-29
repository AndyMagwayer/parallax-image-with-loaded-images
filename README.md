# parallax-image-with-loaded-images

Open [index.html](index.html) for the standalone browser demo. Styles: [main.css](main.css).

## Check the last section's text height independently

The `.slide` base combines `min-height: 100vh` with vertical padding of `25vh` on each side and `box-sizing: border-box`. A long title block can make a section exceed one viewport; the slide is not a fixed-height carousel. When adding more copy, compare scroll distance and heading visibility before forcing a fixed-height section.

Source-level review; browser behavior not tested.
