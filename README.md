# parallax-image-with-loaded-images

Open [index.html](index.html) for the standalone browser demo.

## Describe the foreground photos independently of the CSS

The two foreground `<img>` elements under `#slide2` in [index.html](index.html) have no `alt` attribute (unlike background layers defined in the stylesheet). Decide which images are informative: provide concise descriptions if meaningful, or use `alt=""` if redundant with the title. This avoids relying on URLs as accessible names and does not alter their separate 3D depth transforms.

Source-level review; browser behavior not tested.
