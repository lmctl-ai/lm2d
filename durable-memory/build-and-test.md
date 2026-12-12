# Build and test

The build requires Java 21, Maven, and Node 24.15 or newer. Install the pinned `lmcode-java` revision into the local Maven repository and install the pinned `@lmctl-ai/lmctl` compiler. Use the setup commands in the [README](../README.md) and keep the pins aligned with [CI](../.github/workflows/ci.yml). Set `LMCODE_COMPILER_MODULE` to the installed compiler's `dist/dsl.js`.

From the repository root after setup:

```sh
mvn clean verify
npm ci
npx playwright install --with-deps chromium
npm test
```

Maven runs JVM tests and builds the TeaVM demo in `target/demo/`. Playwright serves that output by default. Set `DEMO_URL` to test a deployed book or `PLAYWRIGHT_CHROMIUM_EXECUTABLE` to select an existing browser.

To verify generated pages on a clean checkout:

```sh
python3 scripts/generate-book.py
git diff --exit-code
```
