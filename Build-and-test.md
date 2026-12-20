1. Install Node.js 22.
2. From the Web UI repository, install the locked dependencies, run the unit tests, and build the interface.

```bash
npm ci
npm test
npm run build
```

3. Install the Playwright browsers and their system dependencies. Run the browser tests.

```bash
npx playwright install --with-deps
npm run test:e2e
```

The browser tests use simulated controller responses. Run `npm run dev` to start the development server.

The build uses `/` as its base path. To use a different path, set `NAIM_WEB_UI_BASE_PATH` before the build. See the [build instructions](https://github.com/Chainzano/naim-web-ui#build-and-test) and the [browser test configuration](https://github.com/Chainzano/naim-web-ui/blob/main/playwright.config.js).
