# Generated demo book

The demo is structured as a linked cover and eight chapters. The repository tracks the generated HTML under `src/main/webapp/` so page changes can be reviewed in Git.

Edit chapter content in [scripts/generate-book.py](../scripts/generate-book.py), rerun the generator, and commit the resulting HTML with the source change. CI regenerates the pages and checks for drift before building the TeaVM demo. The [browser suite](../tests/browser.mjs) visits the cover and all eight chapters.
