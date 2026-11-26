# Smart Rac — Website

Institutional website for **Smart Rac**, a company that provides IT infrastructure services:
workstation setup, computer maintenance, network infrastructure and CCTV (security camera) systems.

**Live:** https://site-rac.vercel.app

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Font Awesome](https://img.shields.io/badge/Font%20Awesome-6-528DD7?logo=fontawesome&logoColor=white)
![Vercel](https://img.shields.io/badge/deploy-Vercel-000000?logo=vercel&logoColor=white)

## Features

- **Services showcase** — workstations, networking and CCTV, each with what's done and the materials used
- **Service scheduling form** with client-side validation (on blur/input) before submitting
- **Contact form**
- **Scroll animations** with `IntersectionObserver` — sections fade in as they enter the viewport
- Responsive layout, single-page navigation (Home · Services · Scheduling · About · Contact)

## Stack

Plain HTML, CSS and JavaScript — no framework, no build step. Icons from Font Awesome.

```
index.html   # all sections
style.css    # layout, responsive rules, animations
script.js    # navigation, forms, IntersectionObserver
assets/      # images
```

## Running locally

```bash
npx serve .
```

or just open `index.html` in the browser.
