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
   - **iQPro Premium**, with two recurring prices: $99 / year and $33 / month.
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
     premiumYear:   'https://buy.stripe.com/...',
     premiumMonth:  'https://buy.stripe.com/...',
     legendaryYear: 'https://buy.stripe.com/...'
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
