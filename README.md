# IQLab · MarketMakerIQ site

Static site, no build step:

| Path | What it is |
| --- | --- |
| `index.html` | The main page: content, styles, script and the settings block (`window.IQ_SITE`) |
| `success.html` | The after-payment page (not indexed by search engines) |
| `img/` | Chart previews as WebP; `img/tools/` holds new-release crops |
| `fonts/` | Self-hosted Bricolage Grotesque and IBM Plex (no Google Fonts requests) |
| `og.jpg`, `favicon.svg`, `apple-touch-icon.png` | Link preview image and icons |
| `robots.txt`, `sitemap.xml` | Search engine files |
| `_headers` | Cache and security headers |
| `.assetsignore` | Keeps `README.md` and the Wrangler config off the public site |

Live at <https://marketmakeriq-site.masterhands624.workers.dev> (Cloudflare Workers, deployed from this repo).
Every push to `main` redeploys automatically in about a minute.

## Hosting: Cloudflare

The Cloudflare project `marketmakeriq-site` is connected to this repository.
Build settings: build command **none**, deploy command **`npx wrangler deploy`**, root directory **`/`**.
A push to `main` starts a build; the dashboard's **Deployments** list shows each one.
If a build ever ran against an empty repository, open the newest deployment and choose **Retry**.

The real domain is added under the project's **Settings → Domains & Routes → Custom domain**
once marketmakeriq.com is active on Cloudflare (keep the Google Workspace MX, SPF, DKIM and DMARC records).

## Stripe setup

1. **Products.** In the Stripe Dashboard → **Product catalog**, create:
   - **iQPro Premium**, with two recurring prices: $33 / month and $66 every 3 months.
   - **iQPro Legendary**, with one recurring price: $432 / year.
2. **Payment Links.** Create one Payment Link per price. On each one:
   - **Add custom field:** Text, label `TradingView username`, required.
   - **After payment:** choose *Don't show confirmation page → Redirect customers to your website*,
     and enter `https://marketmakeriq-site.masterhands624.workers.dev/success.html`
     (switch to `https://marketmakeriq.com/success.html` after the domain move).
   - Optional: limit the number of payments to match each cycle's seat count (33 or 13).
3. **Customer portal.** Settings → Billing → **Customer portal**. Turn on *Cancel subscriptions*
   and *Update payment methods*, then select **Activate link** and copy the `billing.stripe.com/p/login/...` URL.
4. **Paste the links.** In `index.html`, search for `window.IQ_SITE`:

   ```js
   checkout: {
     premiumMonth:   'https://buy.stripe.com/...',
     premiumQuarter: 'https://buy.stripe.com/...',
     legendaryYear:  'https://buy.stripe.com/...'
   },
   portal: 'https://billing.stripe.com/p/login/...',
   ```

   Paste the same portal link into `const PORTAL = ''` in `success.html`.
   Any link left empty falls back to the current Gumroad or Patreon link, so the page always has a working button.

## Granting access after a sale

Every sale shows up in Stripe (Dashboard → Payments) with the buyer's **TradingView username** in its custom field.
Add that username in TradingView under each script → **Manage access**.
The Stripe mobile app sends a push notification for every payment.
When a subscription is cancelled or a payment fails (Stripe emails you), remove the user's access.

Next step, planned: a Cloudflare Pages Function at `/api/stripe` that receives Stripe webhooks and sends a Discord alert with the username and tier.

## Updating the site

- **Script catalog:** the JSON block `<script type="application/json" id="iqdata">` in `index.html`.
  Update it from the publish ledger in the iQPro Release Board.
- **Lab Notes:** `window.LAB_NOTES` in `index.html`.
- Commit and push to `main`. Cloudflare redeploys in under a minute.

## Tools: library vs new releases

The site has two tool lists, both inside `index.html`:

| List | Where | What goes in it |
| --- | --- | --- |
| Published library | the `#iqdata` JSON block | Scripts that have a TradingView URL |
| New releases | `window.IQ_LAB` in the config block | Member tools not yet in the library list |

Each lab entry has a `stage`:

- `next`: shown as "New release" (gold badge)
- `update`: shown as "Upgrade" to a library script; set `updates` to that script's id, for example `'c6EwvhnT'` for iQMaps
- `lab`: shown as "Early access"

When a tool is published, delete its `IQ_LAB` entry and add it to `#iqdata` with its TradingView URL. The section hides itself when `IQ_LAB` is empty.

## Screenshot standard (site cards and TradingView publications)

1. One tool on the chart, nothing else. Put the dashboard and the logo in different corners.
2. Turn on 🔒 Public mode where the tool has it (FDxM Engine, FDxM Master, iQMaps).
3. Hide forward-test, ledger and hit-rate figures. They read as performance claims.
4. Use compact labels so price stays readable.
5. Use the same symbol across tools (BTC, ES or NQ).
6. Capture the full chart. Cards are cropped to about 16:10 (720×425) and saved to `img/tools/<tool>.jpg` at 1440 px wide.

## Library order

The library opens on **Featured**: invite-only scripts first, most viewed first, then the free ones.
It shows six cards with a **Show all** button; any filter or search shows every match.

## Search engines and link previews

`index.html` carries the title, description, canonical link, Open Graph and Twitter tags, and structured data
(organization, website, and the three membership prices). `og.jpg` is the 1200×630 image used when the link is shared.

**When marketmakeriq.com goes live**, replace `https://marketmakeriq-site.masterhands624.workers.dev/` with
`https://marketmakeriq.com/` everywhere it appears in `index.html`, `robots.txt` and `sitemap.xml`, then push.
Keep the Stripe redirects in step (see Stripe setup).

## Analytics

Cloudflare Web Analytics is built in and cookie-free, so no consent banner is needed.

1. Cloudflare dashboard → **Analytics & Logs → Web Analytics → Add a site**, and enter the site's hostname.
2. Copy the `token` value from the snippet Cloudflare shows.
3. Paste it into `analytics: ''` in `window.IQ_SITE` and push.

Sales conversion figures live in Stripe (Payment Links → each link's payments).

## Newsletter

`newsletter: ''` in `window.IQ_SITE` takes a provider's public form endpoint (Buttondown, ConvertKit, Beehiiv).
While it is empty, the closing section asks visitors to follow on TradingView instead of showing an email form.
