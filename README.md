# Royal Invites — starter website

A responsive React + Vite starter for the Royal Invites digital invitation business.

## Run locally

1. Install Node.js (LTS).
2. Open this folder in a terminal.
3. Run `npm install`
4. Run `npm run dev`
5. Open the local URL shown by Vite.

## Build

Run `npm run build`. The production files are generated in `dist/`.

## Current status

This is a frontend starter/demo:
- Responsive homepage and navigation
- Invitation gallery with category filters
- Six sample template designs
- Template preview pages
- Customer enquiry form UI
- How-it-works and About pages

The enquiry form currently demonstrates the customer journey only. It does not yet save orders or process payments.

## Next implementation phase

Connect:
- Supabase Auth + Postgres for admin login and order records
- Supabase Storage for customer photos
- Server-side order submission and validation
- Razorpay test mode with server-side signature verification
- Admin order dashboard and invitation publishing
- Unique public invitation URLs

Do not add payment credentials to frontend environment variables. Keep all secret keys on the server.

## Free hosting path

This project builds to static assets (`dist/`) and can be deployed to Cloudflare Pages. Connect the GitHub repository, set build command to `npm run build`, and output directory to `dist`.

A custom domain is optional; Cloudflare Pages provides a project subdomain after deployment. Check current platform limits and terms before using any free tier for a commercial business.
