# Parallax layer notes

The effect in [main.css](main.css) uses a `1px` perspective on the scroll root. Background layers move back with `translateZ(-1px)` and scale up to keep them filling the view, while some foreground images move in the opposite depth direction and are scaled down.

When replacing artwork in [index.html](index.html) or [main.css](main.css), keep the depth and scale paired. Scroll from the mountain scene to the underwater scene and compare foreground and background motion before changing another layer.
