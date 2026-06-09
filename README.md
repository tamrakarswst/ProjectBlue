# ProjectBlue — SDG 6 Awareness Website

A multi-page awareness website about the global clean water crisis, built as part of a group web development project. The site covers UN Sustainable Development Goal 6 (Clean Water and Sanitation) with a focus on Sub-Saharan Africa.

> **Group project** — this repository contains only the pages I was personally responsible for building.

## My contributions

- `style.css` — global CSS stylesheet shared across the entire team
- `home.html` — the website home page
- `gallery.html` — interactive photo gallery page
- `content_ST1.html` — individual content page: *The Scale of the Crisis*
- `pageEditor_ST1.html` — page editor documenting technical decisions and process
- `validation_ST1.html` — W3C validation evidence

## Built with

- HTML5
- CSS3 (no frameworks — all written from scratch)
- Vanilla JavaScript (gallery modal and interactions)

## Features

- Sticky navigation header shared across all pages
- Hero section with layered background image and overlay
- Statistics bar with key crisis data
- Three mission cards with hover effects
- Interactive tile gallery linking to content pages
- Photo gallery with click-to-expand modal
- Modal supports colour scheme and font customisation (JavaScript-driven)
- Keyboard accessible — all gallery cards navigable by Tab, Enter, and Escape
- Sticky sidebar navigation on the content page
- Fully responsive — tested at 860px and 560px breakpoints
- CSS-only "Back to Top" button (no JavaScript)
- All pages validated with W3C Markup Validation Service

## How to view

Open `home.html` in any browser. No setup or installation needed.

All pages link to each other — start from `home.html` and navigate from there.

## File structure

```
projectblue/
├── style.css
├── home.html
├── gallery.html
├── content_ST1.html
├── pageEditor_ST1.html
├── validation_ST1.html
├── logo.png
├── bgg.jpg
└── .jpeg   (photo assets)
```

## Notes

- Pages linking to other team members' work (AIS, Profile, Feedback, Team, Sitemap) will show broken links as those files are not included in this repo.
- Images are not included in this repository to keep the repo lightweight. To preview the site locally, add your own images to the root folder and match the filenames referenced in the HTML.
