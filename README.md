# 👗 ClothingCo — Multi-Page Fashion Website

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![jQuery](https://img.shields.io/badge/jQuery-3.7.1-0769AD?style=flat&logo=jquery&logoColor=white)
![LightSlider](https://img.shields.io/badge/LightSlider-1.1.6-orange?style=flat)
![Google Fonts](https://img.shields.io/badge/Google_Fonts-4285F4?style=flat&logo=google&logoColor=white)
![Responsive](https://img.shields.io/badge/Responsive-Design-green?style=flat)
![License](https://img.shields.io/badge/License-MIT-yellow?style=flat)

A fully responsive multi-page clothing brand website built with HTML, CSS and JavaScript. Features an editorial fashion aesthetic with a charcoal, cream and terracotta colour palette. Includes a hero slider, dropdown navigation, service cards with hover animations, product grid, about page, and a full contact page with opening hours table.

---

## 🌐 Live Demo

**[https://jinaljain733-cmd.github.io/clothingco/](https://jinaljain733-cmd.github.io/clothingco/)**

---

## ✨ Features

- Multi-page site — Home, Services, Products, About, Contact
- Sticky header with logo and search bar
- Dark navigation bar with hover dropdown menu
- Hero image carousel (LightSlider plugin — jQuery)
- Two-column layout: main content + dark sidebar
- 3-column service cards with hover lift, animated underline & icon tilt
- 3-column product grid with image zoom on hover
- About page — 2-column layout with stats boxes and values list
- Contact page — form + info blocks + opening hours table + Google Maps iframe
- Dark CTA strip with radial glow
- 4-column footer with brand, sitemap, quick links and info
- Responsive at 960px (tablet) and 640px (mobile)

---

## 🛠️ Tech Stack

| Technology | Usage |
|---|---|
| HTML5 | Semantic structure — 5 separate pages |
| CSS3 | Variables, Grid, Flexbox, pseudo-elements, transitions |
| JavaScript | Slider activation via jQuery |
| jQuery 3.7.1 | DOM manipulation, plugin support — via CDN |
| LightSlider 1.1.6 | Auto-playing hero image carousel — via CDN |
| Google Fonts | Cormorant Garamond + DM Sans |

---

## 🧠 Advanced CSS Concepts Used

- CSS Custom Properties (variables) — full design token system
- `::before` pseudo-element — radial glow overlays on hero & CTA
- `::after` pseudo-element — animated terracotta underline on card hover (`scaleX`)
- `transform: scaleX(0)` → `scaleX(1)` — bar reveal animation from left
- `transform: scale(1.1) rotate(-4deg)` — icon tilt on card hover
- `transform: translateY(-5px)` — card lift on hover
- `object-fit: cover` — image cropping inside fixed-ratio containers
- `aspect-ratio` — consistent image proportions across cards
- `clamp()` — fluid responsive typography
- `position: sticky` — header stays visible while scrolling
- `z-index` stacking — header (200), dropdown (199)
- `border-collapse: collapse` — clean HTML table for opening hours
- `:focus-within` — entire form border highlights when input is focused
- `align-self: flex-start` — prevents button from stretching full width
- CSS Grid — services, products, about, footer, contact layouts
- Flexbox — header, nav, sidebar, value items, info blocks
- 2 responsive breakpoints: `960px`, `640px`

---

## 📁 Project Structure

```
clothingco/
├── index.html       # Home page
├── services.html    # Services page
├── products.html    # Products page
├── about.html       # About page
├── contact.html     # Contact page
├── css/
│   └── style.css    # Shared stylesheet for all pages
└── README.md
```

---

## 📱 Responsive Breakpoints

| Breakpoint | Layout Change |
|---|---|
| `≤ 960px` | Services & products go 2-col, footer 2-col, about stacks |
| `≤ 640px` | All grids go 1-col, nav wraps, header stacks, sidebar moves below |

---

## 🚀 Getting Started

```bash
git clone https://github.com/jinaljain733-cmd/clothingco.git
cd clothingco
open index.html
```

No install needed — jQuery and LightSlider load from CDN automatically.

---

## 👤 Author

**Jinal Jain**
- GitHub: [@jinaljain733-cmd](https://github.com/jinaljain733-cmd)
- LinkedIn: [linkedin.com/in/jinal-jain-08b70328b](https://linkedin.com/in/jinal-jain-08b70328b)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

> ⚠️ Please do not reuse or redistribute this project as your own work.