# Wattle Wheels – Static Car Dealership Website

Assessment 3 (Static website) – a responsive, accessible website for **Wattle Wheels**, a fictional family-run used car dealer in Parramatta, NSW.

Built with plain **HTML5, CSS3 and JavaScript**. No frameworks or build tools are needed.

## Pages

| Page | What it does |
|------|--------------|
| `index.html` | Home – hero banner, shop by body type, featured cars, why choose us, promo video |
| `cars.html` | Inventory – search, filter (type, fuel, price), sort, and a details pop-up for each car |
| `finance.html` | Loan repayment calculator (weekly / fortnightly / monthly) and FAQ |
| `about.html` | Our story, values, team, opening hours table and map |
| `contact.html` | Simulated enquiry and test drive form with validation |
| `404.html` | Custom "page not found" page for compatible static hosts |

## Folder structure

```
wattle-wheels/
├── index.html, cars.html, finance.html, about.html, contact.html, 404.html
├── css/style.css          (one mobile-first stylesheet)
├── js/main.js             (menu, footer year, back-to-top – every page)
├── js/cars-data.js        (car list + helper functions)
├── js/inventory.js        (search / filter / sort / dialog)
├── js/finance.js          (repayment calculator)
├── js/contact.js          (form validation)
├── images/                (WebP images in 2 sizes each + SVG favicon)
├── fonts/                 (local Montserrat and Open Sans WOFF2 files and licences)
└── media/                 (promo video in WebM + MP4, poster, captions .vtt)
```

## Run it locally

Extract the ZIP folder and open `wattle-wheels/index.html` in a modern browser. Keep the folder structure intact. The HTML, CSS, JavaScript, fonts, illustrations and video are included locally. All page links, inventory filters, the finance calculator and the demonstration enquiry form work without a web server. The OpenStreetMap embed requires an internet connection.

Use sample details in the contact form. The enquiry and test drive workflows are simulations and no request is transmitted.

## Optional static hosting

This package is prepared for local ZIP submission. A hosted link can be created separately if required. To deploy on GitHub Pages:

1. Create a new **public** repository on GitHub, e.g. `wattle-wheels`.
2. Upload all files in this folder (so `index.html` is at the top level of the repo) and commit.
3. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, branch `main`, folder `/ (root)`, and save.
4. After deployment completes, copy the actual published URL from the Pages settings. Verify navigation, the forms, media and the hosting service's custom 404 behavior at that URL.

(Alternative: drag the folder onto <https://app.netlify.com/drop> for an instant Netlify URL.)

## Credits

- All car images, the hero image, showroom image, logo and promo video are original artwork made for this project.
- Fonts: locally bundled Montserrat and Open Sans from Fontsource (SIL Open Font License). Licence notices are included in `fonts/`.
- Map: © OpenStreetMap contributors.
- Colour palette based on a palette from coolors.co.
- AI use: see the AI declaration and verification summary in the accompanying assessment report.

*Wattle Wheels is a fictional business. All cars, prices, staff and contact details are made up for demonstration.*
