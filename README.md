# Linden Row — demo store

A test storefront for showing the team: a Bill Blass product catalog, filters, a shopping bag with checkout, a dark mode switch, and an admin page for managing products.

All products, prices and stock are sample data. The product pictures are simple drawings (placeholders), not brand imagery.

## Open it

It is one self-contained file: open `index.html` in a browser.

- Store: `index.html`
- Admin: `index.html#admin` (there is no button for it in the header on purpose)

## Where products are saved

- **On Claude (the shared artifact link):** products live in the artifact's shared database, so admin changes show up for everyone. Only the owner and Editors can make changes.
- **Opened from this repo / any other host:** the page falls back to the built-in sample catalog, and admin changes are saved only in that browser (localStorage).

To go live, swap that storage for a real backend (for example a Supabase `products` table) and add sign-in for the admin page.

## Legal note

Linden Row is an independent retailer name for this demo. Bill Blass is a trademark of Bill Blass Group; this site is not affiliated with or endorsed by Bill Blass Group.
