# parallax-image-with-loaded-images

Open [index.html](index.html) for the standalone browser demo.

## Use article headings to describe the slide sequence

[index.html](index.html) uses an `h1` for the title and again for each of the four content/end slides. For a reusable article, retain the page title as the main heading and use level-two headings for the individual slides. The [main.css](main.css) `h1` rule currently assigns size globally, so preserve the intended visual scale through a scoped slide-heading class rather than using heading rank solely for styling. Check the heading outline with no images loaded.

Source-level review; browser behavior not tested.
