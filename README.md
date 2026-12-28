# Parallax image slides

Open [index.html](index.html) for the standalone browser demo. Styles: [main.css](main.css).

## Use the existing shadows as a layer diagnostic

The `.slide` rule has an outer shadow, and its `:before` pseudo-element has a second shadow. Images and the text block also have separate shadows. When a dark boundary between sections appears unusually strong, toggle the slide and pseudo-element shadows individually in DevTools; changing the image's contrast does not remove those CSS effects.
