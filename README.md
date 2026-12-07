# 72HRPRINT — Landing Page

A responsive landing page for **72HRPRINT**, a custom printing, signage and apparel brand. It's built with plain HTML, CSS and a small amount of vanilla JavaScript, with no framework and no build step.

**Live demo:** [72hrprint-landing-page.vercel.app](https://72hrprint-landing-page.vercel.app)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

![72HRPRINT landing page](docs/screenshot.png)

## What's on the page

| Section | Details |
|---|---|
| Header | Logo, product search bar, order tracking, click-to-call help line, login / register |
| Navigation | Category bar: Custom Apparel, Printing & Marketing, Signs & Banners, Promo Products, Trade Show, Design Services, Specials |
| Hero | Headline banner with three category cards (apparel, printing, signage), each with a product list |
| Popular Solutions | Five bundled solution kits: contractor branding, restaurant starter, trade show, team uniforms, promo bundles |
| Support | "Need help choosing?" block with live chat, email and click-to-call |
| Trusted by | Customer logo strip and a three-review carousel |
| Footer | Copyright line with Terms / Privacy / Contact links |

## Implementation notes

- **Responsive layout** using Flexbox and CSS Grid, with breakpoints at 900 px and 768 px.
- **Review carousel** in about 40 lines of vanilla JavaScript: previous / next arrows, dot navigation and wrap-around (`index.html`, bottom of the file).
- **Accessibility:** `prefers-reduced-motion` is respected, decorative icons use empty `alt`, and the search button has an `aria-label`.
- The whole page is two files, `index.html` and `styles.css`, with assets in `img/`.

## Run locally

No install is needed. Open `index.html` in a browser, or serve the folder:

```bash
git clone https://github.com/sachinpanchal1170-bhip/72hrprint-landing-page.git
cd 72hrprint-landing-page
npx serve .        # or: python -m http.server
```

## Project structure

```
72hrprint-landing-page/
├── index.html     # markup and carousel script
├── styles.css     # all styles and media queries
└── img/           # logos, product images, icons
```

## Possible improvements

- Convert large PNG / JPG product images to WebP and add `loading="lazy"` below the fold.
- Wire the search form and nav links to real destinations (they are placeholders in this demo).
- Add a mobile hamburger menu for the category bar.

## Disclaimer

This is a front-end landing page build. The 72HRPRINT name, logo, product photos and customer logos belong to their respective owners.

## Author

**Sachin Panchal**, Frontend Developer · [GitHub](https://github.com/sachinpanchal1170-bhip) · [LinkedIn](https://www.linkedin.com/in/sachin-panchal-a371802a8/)
