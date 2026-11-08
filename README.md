# IQLab · MarketMakerIQ site

Static site: `index.html` (main page), `success.html` (after-payment page), `img/` (script screenshots).
No build step. Hosted on **Cloudflare Pages**. Every push to `main` redeploys automatically.

## One-time setup: Cloudflare Pages (about 5 minutes)

1. Create a free account at <https://dash.cloudflare.com/sign-up>.
2. Go to **Workers & Pages → Create → Pages → Connect to Git**, and authorize GitHub.
3. Choose this repository.
4. Build settings: Framework preset **None**, build command **empty**, build output directory **`/`**.
5. Choose **Save and Deploy**. The site goes live at `https://<project-name>.pages.dev`.
   Name the project `marketmakeriq` (or `iqlab-mmiq` if that name is taken).

The real domain is added later under **Custom domains**, once the marketmakeriq.com transfer is done.

## Stripe setup

1. **Products.** In the Stripe Dashboard → **Product catalog**, create:
   - **iQPro Premium**, with two recurring prices: $33 / month and $66 every 3 months.
   - **iQPro Legendary**, with one recurring price: $432 / year.
2. **Payment Links.** Create one Payment Link per price. On each one:
   - **Add custom field:** Text, label `TradingView username`, required.
   - **After payment:** choose *Don't show confirmation page → Redirect customers to your website*,
     and enter `https://<your-site>.pages.dev/success.html`.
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
