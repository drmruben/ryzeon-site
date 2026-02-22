# CONTENT_EDIT_GUIDE

All editable core content is centralized in `content.js` (`window.RYZEON_CONTENT`).

## What to edit first
1. `brand.booking` → replace `[BOOKING_LINK]`.
2. `brand.address`, `brand.maps`, `brand.phone`, `brand.opening` placeholders.
3. Social links / email if changed.
4. Navigation labels and submenus in `nav`.
5. Homepage highlight cards in `homeHighlights`.
6. Itinerary cards in `itineraries` and notebook list in `posts`.

## Page-level copy
- Individual page copy currently lives inside each page `index.html` file.
- Fast update strategy: keep structure and replace paragraph blocks + headings.

## Image swapping
- Place final assets under `assets/images/`.
- Keep same filenames to avoid changing markup, or update `src` paths in relevant pages.

## Forms wiring
- Newsletter/contact forms are front-end only.
- Connect to your provider by adding JS submit handlers in `app.js`.
