# lm2d agent guide

lm2d is a Java 21 SVG/Canvas/chart library compiled for the browser with TeaVM; the demo is generated under `target/demo/`.

Start with [durable-memory/index.md](durable-memory/index.md) for project context, then open the chapters relevant to your task.

## Relationships

```repo-map
repo: lmctl-ai/lm2d
depends_on: lmctl-ai/lmcode-java
```

## Build and test

- Needs Java 21, Maven, Node 24.15+, `lmcode-java` at the commit pinned in README.md installed in the local Maven repo, and the LMCode compiler `@lmctl-ai/lmctl` at the pinned version (`LMCODE_COMPILER_MODULE` must point at its `dist/dsl.js`).
- `mvn clean verify` runs JVM tests and builds the demo; `npm ci && npm test` runs the Playwright browser tests.
- Generated book pages: `python3 scripts/generate-book.py` must leave `git diff` clean (CI checks this).

## Rules

- Keep the pinned lmcode-java commit and compiler version in sync with `.github/workflows/ci.yml` and README.md.
- Do not touch CI unless the task is about CI. Never commit secrets.
