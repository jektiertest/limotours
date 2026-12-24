# Limo Tours — static site

Landing page for Limo Tours (Marsa Alam, Red Sea): 13 trips with published euro
prices, hotel pickup, booking through WhatsApp.

This repository is the **static** build served by GitHub Pages. It is a copy of
the live Cloudflare Worker site at https://limotours.shazli-manfaa.workers.dev
(the address the client already has).

## Files

- `index.html` — the whole page (CSS and JS inline), with the data call pointed
  at `data.json` and the images at the repository root.
- `data.json` — trips and settings, exported from the Worker's KV store. Edit
  this file to change trips, prices or text.
- `*.webp` — the site images.
- `favicon.svg`

## What works here and what does not

- Works: page, tours, prices, WhatsApp booking, contact links.
- Not here: the booking form cannot store a request (there is no server on
  GitHub Pages), so a booking arrives as the WhatsApp message the page opens.
  The admin dashboard stays on the Cloudflare Worker; the footer "Admin" link
  opens it.
