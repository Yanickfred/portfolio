# OPTIC — WordPress website

A premium editorial-style website concept for a fictional independent optometry practice in Austin, Texas.

- Live WordPress demo: https://optic.lxi.be/
- Platform: self-hosted WordPress
- Theme: Ipsum
- Page builder: Elementor Free is installed, but the current homepage is custom Gutenberg HTML + global CSS (not an Elementor Pro template).
- Language: American English (WordPress locale: en_US)
- Visual direction: deep forest green, warm copper, paper/ivory surfaces, Besley + Inter typography, full-width image hero carousel, rounded cards and responsive layouts.

## Repository contents

- `homepage.html`: homepage Gutenberg HTML block.
- `header.html`: custom block template-part markup for the site header.
- `footer.html`: custom block template-part markup for the site footer.
- `pages-core.json`, `pages-services.json`, `pages-legal-drafts.json`, `pages-setup-drafts.json`: exported WordPress page content and metadata.
- `global-styles.css`: current custom CSS snapshot read from WordPress Global Styles.
- `tokens.css`: concise design tokens.
- `site-settings.json`: relevant WordPress settings and theme style tokens.
- `CONTENT_INVENTORY.md`, `CREDITS.md`, `SEO.md`, `HANDOVER.md`: project documentation.

## Important

This repository is a source snapshot of the custom implementation, not a complete WordPress backup or a one-click deployable static site. The WordPress database, plugins, theme files, navigation data, forms, and media library remain on the WordPress host. The hero images are referenced by their current public WordPress media URLs.

To migrate the complete site, export the WordPress content (WXR) from **Tools → Export** in the site's WordPress dashboard, and separately back up the theme, plugins, uploads, and database.

## Demo disclaimer

OPTIC, the practice, staff, address, phone number, and email are fictional portfolio placeholders. This is not a real clinic and does not provide medical services. Do not present the fictional credentials or contact details as real.
