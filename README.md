# parallax-image-with-loaded-images

Browser prototype. Source: [index.html](index.html), [main.css](main.css).

## Keep the shared perspective when restructuring the slides

[main.css](main.css) gives the scene `perspective: 1px` and uses `transform-style: preserve-3d` and inheritance for its slide layers. When embedding a slide inside another wrapper, check whether the layers still share that 3D context before changing their image sizes.
