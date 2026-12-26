# AI agent guidelines

## Project

**ecommerce-web-reactjs** is the web shop for `ecommerce-api-nodejs`: product list, cart, checkout with Stripe, order history and an admin area. It uses React 19, Redux, Material UI 9, React Router 7 and Vite 8, in plain JavaScript. The demo runs at `https://nixlab-shop.vercel.app`. Beginners learn from this code, so keep it simple to read.

| Path | What it does |
| --- | --- |
| `src/index.jsx`, `src/App.jsx` | Start the app, define the alerts and the top routes |
| `src/api/apiClient.js` | The only code that calls the API |
| `src/redux/` | Actions, reducers, constants and the store |
| `src/components/modules/<area>/` | The pages. Each `index.jsx` holds the routes of its area |
| `src/components/route/index.jsx` | `ProtectedRoute`, which sends visitors without a login to the login page. Known bug: on the first page of a visit without a login, `loading` in the user state is not set, so the page shows the loader and never redirects |
| `src/components/helpers/redirect.js` | Checks the `?redirect=` target after a login |

## Commands

Use Node.js 26 (`.nvmrc`) and the pnpm version in `packageManager`.

```bash
pnpm install --frozen-lockfile
pnpm dev     # http://localhost:3000
pnpm lint
pnpm build   # writes build/
pnpm test
```

Run lint, build and test before you call a change done. CI runs the same three. The tests need no API. The app itself needs `VITE_BASE_API_URL`, as the README describes.

## Rules that protect customers

1. **Never put a secret in a `VITE_` variable.** Vite copies the value into the public JavaScript. The Stripe key in `checkout/index.jsx` is a publishable test key, which is public by design.
2. **Card data goes only into the Stripe elements.** Never read it, store it or send it to the API.
3. **The API decides the price and the rights.** The totals and `ProtectedRoute` in this repo are only for display. Never treat them as protection.
4. **Use `getSafeRedirect`** for each redirect target from the address bar. It refuses addresses outside the shop.
5. **Never put text from the API into `dangerouslySetInnerHTML`.** The login token is in `localStorage`, so a script on the page could read it.

## Things that are easy to break

- **The totals must match the API.** `src/modules/order/pricing.js` in `ecommerce-api-nodejs` has the same calculation, and the API refuses an order if the paid amount differs. If you change one, change both. Known bug: the cart page (`src/components/modules/cart/my-cart/index.jsx`) has its own calculation with a discount, so it can show a different total than the checkout.
- **`react-alert` and `react-material-ui-carousel` are old.** Their peer ranges stop before React 19, so pnpm prints a warning and npm needs `--legacy-peer-deps`. `src/index.jsx` passes `AlertProvider.defaultProps` by hand, because React 19 ignores them. Keep that line.
- **Update `@stripe/stripe-js` and `@stripe/react-stripe-js` together**, and test the payment page.
- **A merge to `master` deploys.** Vercel puts every merge into production.

## Dependencies and CI

- Pin every dependency to an exact version and commit `pnpm-lock.yaml`.
- `build` and `version bumped` are required checks. Never rename those jobs.
- Pin each action to a full commit SHA, with the version in a comment.
- Give each workflow `permissions` and a `concurrency` group. Give each job `timeout-minutes`. A new run must never cancel a release.
- Set `persist-credentials: false` on each checkout. Never use `pull_request_target`.

## Conventions

- Write Conventional Commits. `.gitmessage` has the format.
- `master` changes only through a squash-merged PR. The PR title becomes the commit message. Never run the `push` script in `package.json`: it commits everything and pushes to `master`.
- Raise `version` in `package.json` in every PR that changes more than `.github/` or `.nvmrc`, and add an entry to `CHANGELOG.md`. After the merge, `release.yml` creates the tag and the GitHub release.
- Write one line per paragraph and per list item in Markdown. Never use an em dash.
- Write comments that explain why, not what.
