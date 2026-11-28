# WEBRIX website

A responsive, static website for WEBRIX built with HTML, CSS and vanilla JavaScript.

## Files
- `index.html` — page content and structure
- `styles.css` — styling and responsive layouts
- `script.js` — mobile navigation, current year and reveal animations

## Before publishing
1. In `index.html`, the WhatsApp contact link is already configured for `+234 905 894 9396`.
2. Replace the concept showcase with real client work as you complete projects. The current examples are clearly labelled as concepts.
3. Update the page title, description, contact details and service/pricing information as needed.

## Deploy with Cloudflare Pages
1. Push these files to a GitHub repository.
2. In Cloudflare, open **Workers & Pages** → **Create application** → **Pages** → **Connect to Git**.
3. Select the GitHub repository.
4. For a plain HTML/CSS/JS site, leave the framework preset as **None** and leave the build command blank.
5. Set the build output directory to `/` (or `.` if the dashboard requires a relative directory).
6. Deploy. Cloudflare will provide a `*.pages.dev` address.

No build step is required.
