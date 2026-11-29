# Repository Guidelines

## Project Structure & Module Organization

ShopLedger is a small Node.js/Express POS, inventory, Khata ledger, and GST invoicing app. `server.js` mounts the API and serves the browser app. HTTP handlers live in `routes/`; business logic is in `lib/` (`orders.js`, `inventory.js`, `pricing.js`, `ledger.js`, and related modules). `config.js` holds shop, tax, coupon, and inventory settings. The UI is plain HTML, CSS, and JavaScript in `public/`. `data/db.json` is the local JSON database. `docs/architecture.svg` diagrams the system. There is currently no test directory.

## Build, Test, and Development Commands

- `npm start` runs `node server.js` and serves the app on port 3000 by default; set `PORT` to override it.
- `npm test` currently exits with “no test specified”; no test framework or build script is configured.

Do not commit generated runtime data or local secrets. Before changing persistence behavior, account for the fact that `lib/store.js` reads and rewrites the entire `data/db.json` file.

## Coding Style & Naming Conventions

Follow the existing CommonJS and ES5-style JavaScript conventions: `var`, `require`, `module.exports`/`exports`, semicolons, and two-space indentation. Use lower camel case for functions and variables, and descriptive lowercase filenames such as `gst-reconciliation` only for URL names; module filenames use lowercase names like `inventory.js`. Route handlers should keep HTTP concerns in `routes/` and call business logic from `lib/`. No formatter or linter is configured; keep edits consistent with neighboring code.

## Testing Guidelines

There is no automated test suite or coverage target in the repository. For behavior changes, add focused tests if introducing a test framework is part of the change, and document the command used. At minimum, manually verify the affected route and related calculations, including invalid input and boundary cases. Be especially careful with inventory cancellation, GST totals, and Khata balance updates because these affect persisted financial or stock records.

## Commit & Pull Request Guidelines

Recent commits use short, lowercase, descriptive summaries (for example, `customer khata credit ledger and order cancellation`). Follow that style and keep each commit focused. Pull requests should explain the behavior change, list affected routes/modules, describe verification performed, link any related issue, and include screenshots for visible UI changes.

## Security & Configuration

Review `config.js` before deploying: it contains shop-specific settings and a configured admin key. Keep credentials out of commits, and avoid exposing full database exports or customer information in logs or screenshots.
