# parallax-image-with-loaded-images

Open [index.html](index.html) for the standalone CSS demo.

## Avoid a misleading pointer on the closing credit

The final slide in [index.html](index.html) contains an author credit in a plain `span`. The global `span` rule in [main.css](main.css) assigns `cursor: pointer`, but the span is not an anchor or other interactive control. If the credit is meant to link to a portfolio, use a real anchor with a verified destination; otherwise use a normal text cursor.
