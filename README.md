# Linden Row — demo store

A test storefront for showing the team, designed after premium fashion retailers: an editorial homepage, mega menu, search panel, product listings with filters and quick add, product pages with gallery, size guide and recommendations, favorites, a bag with a free-delivery bar and checkout, dark mode, and an admin page for managing products and photos.

All products, prices and stock are sample data. The product pictures are simple drawings (placeholders), not brand imagery.

## Open it

It is one self-contained file: open `index.html` in a browser.

- Store: `index.html`
- Admin: `index.html#admin` (there is no button for it in the header on purpose)
- Pages use plain hash links: `#women`, `#men`, `#shoes`, `#bags`, `#accessories`, `#fragrance`, `#sale`, `#favorites`, `#women-shoes`, and `#p-<product id>` for a product.

## Where products are saved

- **On Claude (the shared artifact link):** products live in the artifact's shared database, so admin changes show up for everyone. Only the owner and Editors can make changes.
- **Opened from this repo / any other host:** the page falls back to the built-in sample catalog, and admin changes are saved only in that browser (localStorage).

Product photos uploaded in the admin page are stored on Claude, so they only show on the Claude link. To go live, swap that storage for a real backend (for example a Supabase `products` table) and add sign-in for the admin page.

## Legal note

Linden Row is an independent retailer name for this demo. Bill Blass is a trademark of Bill Blass Group; this site is not affiliated with or endorsed by Bill Blass Group.
