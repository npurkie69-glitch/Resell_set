# RESELL SET — Netlify deployment

## Included
- Responsive storefront with live product catalogue
- Private administrator sign-in (8-hour session)
- Admin product create, edit and delete
- Product image upload from a phone gallery (JPG, PNG, WEBP or GIF; 4 MB limit)
- Product price, sizes, colour, category, description and stock fields
- Telegram and email contact links (configure the details in `index.html`)
- Netlify Functions and Netlify Blobs for shared product and image storage

## 1. Configure private admin credentials
In Netlify, open **Site configuration → Environment variables** and add:

- `ADMIN_PASSWORD` — choose a long, unique password. Do not put it in `index.html` or share it in chat.
- `ADMIN_TOKEN_SECRET` — a long random secret used to sign admin sessions. Generate one locally with `openssl rand -base64 48` and paste the result into Netlify. Keep it private.

Redeploy after adding or changing environment variables. The dashboard will not allow sign-in until both values are configured.

## 2. Set business contact details
Open `index.html` and edit the `STORE_CONFIG` values near the bottom:

- `businessEmail`: your customer-service email address
- `telegramUsername`: your Telegram username without the `@`
- `currency` and `currencyLocale`: the currency used for displayed prices (default is GBP / en-GB)

The starter file intentionally contains placeholders; replace them before publishing.

## 3. Deploy
1. Create or sign in to your Netlify account.
2. Choose **Add new site → Import an existing project** and connect the Git repository containing this folder, or drag the extracted folder into Netlify Drop for a manual static deploy.
3. For a Git deploy, Netlify reads `netlify.toml`; the publish directory is the project root and the functions directory is `netlify/functions`.
4. Add the two environment variables above and trigger a new deploy.
5. Open the deployed site and use **Administrator access** in the footer to sign in.

For ongoing updates, use a Git-connected deployment so Netlify can build and publish the Functions with the site. A plain static hosting service will not run the protected API or Blobs storage.

## Notes
- Product records and uploaded images are stored in Netlify Blobs, not only in one visitor's browser.
- The catalogue is public; only create, update, delete and upload operations require an authenticated admin session.
- Do not deploy with the placeholder contact details. Confirm your currency, business email and Telegram username first.
- The original sample products were illustrative; the upgraded live catalogue starts empty so you can add accurate product information and genuine photos.
