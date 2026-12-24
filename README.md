# parallax-image-with-loaded-images

Open [index.html](index.html) for the standalone CSS demo.

## Check how added slides affect title alignment

[`main.css`](main.css) alternates `.title` alignment using `.slide:nth-child(2n)` and `.slide:nth-child(2n+1)`, not the slide IDs. Inserting a new scene before the mountain section can swap the alignment of later titles even though their IDs and images remain the same. After reordering scenes, check title placement and any overlap with foreground images.
