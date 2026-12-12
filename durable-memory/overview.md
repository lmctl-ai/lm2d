# Overview

lm2d is a Java 21 library for browser drawing and charting. TeaVM compiles the Java code for the browser, where a shared `Graphics2D` API draws through SVG DOM or HTML Canvas 2D.

- `src/main/java/com/lmctl/lm2d/` contains shared graphics primitives, the SVG and Canvas renderers, chart types and scales, the LMCode host, and the demo entry point.
- `src/main/lmcode/` contains the chart schema and annotated handlers. The Maven build compiles them and embeds the bytecode and schema for the demo.
- `src/main/webapp/` contains the demo book pages, styles, and bootstrap. `scripts/` contains the book generator and LMCode compiler bridge.
- `src/test/java/` contains JVM tests. `tests/browser.mjs` contains the Playwright suite.

The main repository dependency is `lmctl-ai/lmcode-java`, declared in [pom.xml](../pom.xml) and checked out by [CI](../.github/workflows/ci.yml).
