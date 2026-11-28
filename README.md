# AWARENZA Website

A responsive, front-end website for AWARENZA — a global awareness and educational initiative.

## Run locally

This project uses plain HTML, CSS, and JavaScript and does not require a build step or package installation.

### Option 1: Python

From this folder, run:

```bash
python -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

### Option 2: Open the file

Open `index.html` directly in a modern browser. A local web server is recommended for the best experience.

## Project files

- `index.html` — page shell, site header, navigation, and app/footer containers.
- `styles.css` — responsive design system, layouts, and component styles.
- `app.js` — page content, hash-based navigation, division data, resource filtering, and contact form interaction.

## Included pages and features

- Homepage with the five equally represented AWARENZA divisions.
- Dedicated pages for AWARENZA GREEN, HEALTH, SOCIAL, DIGITAL, and COMMUNITY.
- About, learning resources, news and updates, partner opportunities, contact, donation, privacy, and terms pages.
- Responsive navigation with dropdown menus and a mobile menu.
- Search and category filtering for learning resources.
- Front-end contact form with a confirmation message.
- Responsive layouts and accessible labels for interactive controls and imagery.

## Content and integrations

This is a front-end implementation only. It does not include a backend, database, email delivery, payment processing, or form storage. The contact form is demonstrative and does not transmit or store submissions. Donation and official contact details are placeholders until configured with confirmed information.

Photographs are loaded from Unsplash, and typography is loaded from Google Fonts, so those assets require an internet connection. Update the image URLs in `app.js` or replace them with local assets as needed.

## Customising content

Division copy, focus areas, programme areas, and image references are maintained in the `divisions` object near the top of `app.js`. Homepage and supporting page markup is rendered by the page functions in the same file. Global styles and responsive breakpoints are in `styles.css`.
