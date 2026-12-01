# Studio District — untracked demo businesses

A self-contained fictional client website for manually learning web marketing integrations. It includes five business modules and several alternate customer journeys. It does **not** include any analytics implementation, external scripts, tracking settings, event simulator or preconfigured conversion events.

## Run on Windows

1. Extract this ZIP into a normal folder. Install Node.js 18 or newer if you don't have it.
2. Open the project folder in VS Code, then open Terminal > New Terminal.
3. Run `npm run dev`.
4. Open `http://localhost:4173` in Chrome. Keep the terminal open while testing. The app has no npm dependencies; `npm install` is not necessary.

Do not double-click index.html: site routes require an HTTP server.

## Deploy free (personal practice)

**Netlify (simple manual deploy):** Run `npm run build` and drag the generated `dist` folder into the Netlify manual deployment interface. Its `_redirects` file preserves SPA routes and the existing traditional pages. Repeat the build and deploy whenever you edit source files.

**Vercel:** Upload the project source to your GitHub repository (not only index.html). Import it into Vercel, choose Other if prompted, and use `npm run build` as the build command and `dist` as the output directory. The included `vercel.json` defines route rewrites. Redeploy from GitHub after editing.

**Cloudflare Pages:** Import the repository, select no framework, use `npm run build` and publish `dist`. The included `_redirects` provides an SPA fallback. Check the traditional `.html` routes after deployment.

Hosting accounts and free-tier eligibility are your responsibility. This package has not been published to a public domain. Hosting configuration has been prepared but not verified on those external platforms.

## Business areas

| Area | Start route | Actions |
| --- | --- | --- |
| FlowDesk SaaS | `/saas` | Sign up, log in, free trial, monthly/yearly subscription, simulated payment |
| ZCROV Store | `/store` | Search, wishlist, cart, quantities, checkout, discount, successful/failed/cancelled payments |
| ZCROV Creative | `/agency` | Services, portfolio, contact form, successful/failed leads, simulated contact buttons |
| StudioBook | `/booking` | Choose date, slot, reserve, reschedule, cancel |
| Creative Academy | `/courses` | Video, PDF downloads, FAQ, article, newsletter, course enrollment |
| Alternate flows | `/experiences` | Async inline lead, popup signup, same-dashboard signup, separate classic HTML site |

Use only fictional names, addresses, phone numbers, and `@example.com` emails. The demo login password is `demo1234`. The store coupon is `DEMO10`. Select a success or failure outcome on forms where available. No real payment or message is sent. No real password is saved; a fixed demo credential is checked in code. The simulated accounts and transactions are stored in browser localStorage. Use the footer Reset demo data button to start fresh.

## Source structure

- `index.html`: main HTML document and entry point for the SPA.
- `src/app.js`: React UI, History API navigation, ordinary form handlers, simulated business data. This is editable JavaScript, not a generated bundle.
- `traditional/`: separate HTML documents; the registration script uses a full document navigation.
- `assets/`: stylesheet, original product SVG illustrations, two sample PDFs, silent 20-second local video clip.
- `vendor/`: local MIT-licensed React 16 and ReactDOM libraries. No CDN requests.
- `server.cjs`: zero-dependency local server (with range requests for video).
- `build.cjs`: copies public assets and source into `dist/`.

When editing, change source files rather than `dist`, and rebuild before deployment. The HTML entry document for each separate traditional page is its own file. This is intentionally not a real production service: the checkout and business data are simulated in the browser. A real server-side event integration would need a backend you implement separately; never expose access tokens or credentials in client code.

## Verification status

Syntax checks, build, local HTTP responses, and offline business-handler tests are documented in TEST-RESULTS.txt. Full browser E2E verification was blocked by the execution environment; external deployment and live integration testing remain unverified. The site is intentionally free of tracking so there is nothing to verify against an external analytics account until you manually add it.

Run `npm test` for offline customer-action tests.
