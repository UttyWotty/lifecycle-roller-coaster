# Development

Every npm script the project defines, and how the browser tests run. This moved here from the README.

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm start` | Serve the production build |
| `npm run lint` | Run ESLint |
| `npm run typecheck` | Generate route types and run the TypeScript compiler |
| `npm test` | Run the unit tests once, with no network or API key needed |
| `npm run test:watch` | Run the unit tests in watch mode |
| `npm run test:e2e` | Build the app and run the browser tests |

Browser tests need a browser, so run `npx playwright install chromium` once first. They always run in demo mode with an empty API key, so they never spend tokens, even if your `.env` holds a real key.
