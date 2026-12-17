# parallax-image-with-loaded-images

## Find the actual scroll surface

[main.css](main.css) makes the scene scroll with `overflow-y: scroll` and defines separate `translateZ()` offsets for the layers. Position the pointer over the scene while testing the effect: scrolling the outer page is not an equivalent test of the scene's inner scroll.
