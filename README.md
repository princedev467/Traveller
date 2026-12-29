# Travosca — Travel Website

A six-page travel agency website built with plain HTML and CSS. Visitors can
explore destinations, browse travel packages with prices, read travel
stories, and send a trip enquiry through the contact form.

## Pages

| Page | What it shows |
| --- | --- |
| **Home** (`index.html`) | Hero section, featured destinations and packages with prices, about preview, enquiry form and newsletter signup |
| **About Us** (`about.html`) | The Travosca story — "15 Years of Crafting Perfect Journeys" |
| **Packages** (`packages.html`) | Travel packages, custom-package callout and exclusive-deals signup |
| **Destinations** (`destinations.html`) | Featured and all destinations — Bali, Paris, Singapore, Thailand and more, in a swipeable carousel |
| **Blog** (`blog.html`) | Featured and latest travel stories, with a newsletter signup |
| **Contact** (`contact.html`) | Enquiry form with destination, travel dates and traveller details |

## Features

- Responsive layout with a dedicated mobile stylesheet and hamburger menu
- Swiper carousels for destination showcases
- Font Awesome icons throughout
- Package cards with prices and "Book Now" actions
- Contact/enquiry and newsletter forms on multiple pages
- Clean URLs on Vercel (`/about`, `/packages`, `/destinations`, `/blog`,
  `/contact`) via `vercel.json` rewrites

## Tech Stack

- HTML5
- CSS3 (custom stylesheets in `assets/css/` — `style.css`, `responsive.css`,
  `font.css`)
- [Swiper](https://swiperjs.com/) 11 (CDN) for carousels
- Font Awesome (bundled in `assets/css/all.min.css` + `assets/webfonts/`)

No build step and no backend — it is a static site.

## Project Structure

```
Traveller/
├── index.html          # Home page
├── about.html
├── packages.html
├── destinations.html
├── blog.html
├── contact.html
├── vercel.json         # Clean-URL rewrites for Vercel
└── assets/
    ├── css/            # Stylesheets
    ├── font/           # Font files
    ├── image/          # Destination and site images
    └── webfonts/       # Font Awesome webfonts
```

## Run Locally

Clone the repository and open `index.html` in a browser, or serve the folder
with any static server:

```bash
git clone https://github.com/princedev467/Traveller.git
cd Traveller
npx serve .
```

## Deployment

The site is set up for [Vercel](https://vercel.com/) — `vercel.json` maps
clean URLs such as `/about` and `/packages` to their `.html` pages. Import
the repository into Vercel and deploy; no build settings are needed.

## Author

**Prince Movaliya** — Full Stack / MERN Stack Developer, Surat, Gujarat, India

- GitHub: [@princedev467](https://github.com/princedev467)
- Portfolio: https://protfoliyo-flame.vercel.app/
- Email: princemovaliya56@gmail.com
