# parallax-image-with-loaded-images

Open [index.html](index.html) for the standalone CSS demo.

## Keep foreground photo transforms scoped to their scene

The two images in `#slide2` of [index.html](index.html) share a global `img` rule in [main.css](main.css). The second transform comes from `img:last-of-type`, so adding another image to the same parent can move the effect to the new last image. If extending the gallery, give each intended depth layer a dedicated class and scope the image rules to that scene.
