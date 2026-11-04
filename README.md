<div align="center">

# Craft Awesome Web

### One-page creative agency site with sticky section titles, sliders and a masonry portfolio

A one-page agency website ("We Craft Awesome Web And Graphic Design Solutions") with eight numbered sections, built with HTML, CSS and jQuery plugins.

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![jQuery](https://img.shields.io/badge/jQuery-1.12.4-0769AD?logo=jquery&logoColor=white)](https://jquery.com)
[![PHP](https://img.shields.io/badge/PHP-mail_handler-777BB4?logo=php&logoColor=white)](https://www.php.net)
<br>
[![Live on GitHub Pages](https://img.shields.io/badge/Live_on-GitHub_Pages-222222?logo=github&logoColor=white)](https://eslamraafat1.github.io/Craft-Awesome-Web/)

**[Live demo](https://eslamraafat1.github.io/Craft-Awesome-Web/)** ·
**[Portfolio](https://new-portfolio-ashy-xi.vercel.app/)** ·
**[LinkedIn](https://www.linkedin.com/in/eslamraafat-dev/)** ·
**[Email](mailto:eslamraafat736@gmail.com)**

<br>

<img src="docs/screenshots/desktop.jpg" alt="Hero section with the logo and headline over a duotone photo" width="100%">

</div>

<table>
  <tr>
    <td width="33%"><img src="docs/screenshots/mobile.jpg" alt="Hero section on an iPhone 13 viewport"></td>
    <td width="67%"><img src="docs/screenshots/desktop-portfolio.jpg" alt="Portfolio section with the sticky section title and the image grid"></td>
  </tr>
  <tr>
    <td align="center"><sub>Mobile (iPhone 13)</sub></td>
    <td align="center"><sub>Portfolio section</sub></td>
  </tr>
</table>

---

## Overview

A **practice project** from my 2023 front-end training. It is based on **Boxus**, a one-page HTML template by Colorlib (credited in the page's `author` meta tag); I used it to study how a multi-plugin jQuery site is put together and deployed it to GitHub Pages.

The agency, team, stories and testimonials are the template's demo content.

## Features

- **Eight numbered sections:** Home, Services, Portfolio, About, News (stories), Video, Skills and Contact, reached from a fixed top menu (SmartMenus, with a "MENU" toggle on small screens).
- **Sticky section titles** (Sticky-kit): each section's number and title stay pinned beside its content while you scroll.
- **Sliders** (carouFredSel, swipeable with mouse or touch) for the services, about images, team, text and full-width image sections.
- **Masonry portfolio grid** laid out with Isotope once the images have loaded (imagesLoaded), with a caption that fades in on hover.
- **Lightbox** (prettyPhoto) for portfolio images and a Vimeo video.
- **Skill bars** in the Skills section.
- **Contact form** that sends the message with AJAX to `php/sendMail.php`, which emails it to the address set in `config.php`.
- **Preloader** shown until the page has loaded.

## Tech stack

| Layer | Tools |
| --- | --- |
| Markup | HTML5, single page (`index.html`) |
| Styling | CSS3 (`style.css`, `css/common.css`), Font Awesome, Google Fonts (Roboto, Montserrat, PT Serif) |
| Scripting | jQuery 1.12.4, `js/main.js` |
| Plugins | Isotope 2.2.2, imagesLoaded, carouFredSel 6.2.0 (with TouchSwipe), prettyPhoto 3.1.5, Sticky-kit, SmartMenus, jQuery Easing |
| Back end | PHP mail handler (`php/sendMail.php` + `config.php`) |
| Base template | Boxus by Colorlib |
| Hosting | GitHub Pages |

## Project structure

```text
.
├── index.html            # the whole one-page site
├── style.css             # main styles
├── css/                  # reset, common styles and plugin CSS
├── js/
│   ├── main.js           # plugin setup, sticky titles, sliders, contact form AJAX
│   └── …                 # jQuery plugins
├── php/sendMail.php      # contact form handler
├── config.php            # recipient email address
├── demo-images/          # template demo images
├── images/ · fonts/      # UI images and icon fonts
└── docs/screenshots/     # README images
```

## Getting started

The page itself is static:

```bash
git clone https://github.com/Eslamraafat1/Craft-Awesome-Web.git
cd Craft-Awesome-Web
npx serve .        # or open index.html in a browser
```

The contact form needs PHP with `mail()` configured. Set your address in `config.php` (it is still `yourmail@here.com`), then run, for example:

```bash
php -S localhost:8000
```

## Deployment

Served by **GitHub Pages** from the default branch: [eslamraafat1.github.io/Craft-Awesome-Web](https://eslamraafat1.github.io/Craft-Awesome-Web/). GitHub Pages does not run PHP, so the contact form does not send email on the live demo.

## Known limitations

- The Google Fonts stylesheet is requested over `http://`, which browsers block on the HTTPS demo, so the page falls back to system fonts.
- Most of the text is still the template's lorem-ipsum demo content.

## Credits

Based on the **Boxus** one-page template by [Colorlib](https://colorlib.com).

## Author

**Eslam Raafat** — Front-End Developer (React · Next.js · TypeScript)

- **Portfolio:** [new-portfolio-ashy-xi.vercel.app](https://new-portfolio-ashy-xi.vercel.app/)
- **LinkedIn:** [linkedin.com/in/eslamraafat-dev](https://www.linkedin.com/in/eslamraafat-dev/)
- **GitHub:** [@Eslamraafat1](https://github.com/Eslamraafat1)
- **Email:** [eslamraafat736@gmail.com](mailto:eslamraafat736@gmail.com)
