# parallax-image-with-loaded-images

Open [index.html](index.html) to inspect the browser demo.

## Retain foreground image proportions

The general `img` rule in [main.css](main.css) assigns width 320px and height 240px plus padding, but no `object-fit`. A replacement with another aspect ratio may be visibly stretched before its perspective transform is applied. Compare the original ratio to the image content box and choose proportional sizing or an intentional object-fit rule separately from the scene depth.
