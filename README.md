<div align="center">

![Berrywell — Animated 9-Bowl Split-Word Hero](./assets/readme-hero.svg)

<br/>

[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero%20Frameworks-C8577A?style=for-the-badge)](./index.html)
[![Motion Engine](https://img.shields.io/badge/Animation-Web%20Animations%20API-9C84C8?style=for-the-badge)](./index.html)
[![Bowls](https://img.shields.io/badge/Lineup-9%20Signature%20Bowls-74A57F?style=for-the-badge)](#-9-bowl-flavor-lineup)
[![Fonts](https://img.shields.io/badge/Fonts-Self--Hosted%20WOFF2-5CA6C8?style=for-the-badge)](#-project-structure)
[![License: MIT](https://img.shields.io/badge/License-MIT-1B0D14?style=for-the-badge)](./LICENSE)

**A single-file, zero-library animated smoothie-bowl storefront powered by GPU-composited Web Animations API (`element.animate`) sampled curves, 9 synchronized ceramic bowl slides, an interactive Bowl Builder, Daily Mood Matcher, and a liquid-wave spotlight footer.**

</div>

---

## Live Animated Showcase

> Captured directly from the running site across hero slide transitions, the 9-bowl collection, Build Your Bowl studio, Daily Mood Matcher, and the animated footer.

<div align="center">

![Berrywell Live Animated Showcase](./assets/berrywell-showcase.gif)

</div>

---

## 9-Bowl Flavor Lineup

All **9 bowls** animate through the hero slider (`BERRY` behind the bowls, `BOWL` in front) and synchronize **1-to-1** across bowl imagery, flavor heading, ingredient spec, tags, price, stage radial glow, footer floating bowl, and the slide-out basket drawer.

<div align="center">

![Berrywell Studio Bowl Carousel](./assets/bowl-carousel.gif)

</div>

| # | Flavor | Palette | Ingredients | Price | Asset Source |
|---|---|---|---|---|---|
| `01` | **Ruby** | `#C8577A` | Raspberry + Acai + Banana + Granola | `$14.99` | Sprite sheet (`s0`) |
| `02` | **Peach** | `#E8A07A` | Peach + Mango + Coconut + Chia | `$15.49` | Sprite sheet (`s1`) |
| `03` | **Ube** | `#9C84C8` | Ube Taro + Blueberry + Hemp + Cacao | `$15.99` | Sprite sheet (`s2`) |
| `04` | **Matcha** | `#74A57F` | Uji Matcha + Kiwi + Pistachio + Oats | `$15.99` | [`images/bowl-matcha.webp`](./images/bowl-matcha.webp) |
| `05` | **Ocean** | `#5CA6C8` | Blue Spirulina + Coconut + Blueberry | `$16.49` | [`images/bowl-ocean.webp`](./images/bowl-ocean.webp) |
| `06` | **Dragon** | `#D65C9A` | Red Pitaya + Strawberry + Pomegranate | `$15.99` | [`images/bowl-dragon.webp`](./images/bowl-dragon.webp) |
| `07` | **Cacao** | `#8F6052` | Raw Cacao + Hazelnut + Banana + Nibs | `$15.99` | [`images/bowl-cacao.webp`](./images/bowl-cacao.webp) |
| `08` | **Sol** | `#D99E42` | Mango + Pineapple + Turmeric + Goji | `$15.49` | [`images/bowl-sol.webp`](./images/bowl-sol.webp) |
| `09` | **Noir** | `#6F5A8E` | Blackberry + Black Sesame + Fresh Fig | `$16.49` | [`images/bowl-noir.webp`](./images/bowl-noir.webp) |

---

## Creative Architecture & Motion Highlights

- **Sampled WAAPI Physics (`decay(k, T)`):** Every hero entrance and slide exit/arrival is sampled every `20 ms` into `translate3d(...) rotate(...)` keyframes on the compositor thread — zero GSAP, zero Framer Motion, zero layout thrashing.
- **Responsive `1440×900` Frame + Viewport-Pinned UI:** Central split-word stage scales with `--f` while edge-pinned navigation, icons, product specs, and CTA scale with `--u` (`max(11px, ...)` floor) and reflow cleanly down to `320×568` phones and short landscape screens.
- **Multi-Input Navigation:** Supports `~3 s` visibility-aware autoplay, pointer drag/swipe (`> 40 px`), smart mouse-wheel stepping (releasing cleanly to scroll down), keyboard arrows, `9` hero flavor dots, and card `Preview` jumps.
- **Build Your Bowl Studio (`#build`):** Choose any of the `9` fruit bases, toggle `12 oz Regular` vs `16 oz Hero`, layer up to `6` superfood toppings, and watch calories, protein, fiber, antioxidants, and total price update live.
- **Daily Mood Matcher (`#mood`) & Basket Drawer:** Pairs energy moods (`Morning Glow`, `Post-Workout Power`, `Afternoon Velvet`) with one-click blending into the slide-out basket drawer.
- **Creative Liquid-Wave Footer (`#siteFooter`):** Smooth SVG wave crest, frosted **Berry Club** card with a floating synchronized ceramic bowl, theme switcher chips, newsletter signup (`BERRY15`), sunburst hover logo, and a pointer-tracked radial spotlight over the oversized `BERRYWELL` watermark.
- **Reduced Motion Ready:** Honors `prefers-reduced-motion: reduce` across entrance timelines, marquee ticker, floating bowl, card tilt, and autoplay.

---

## Project Structure

```text
berrywell/
├── index.html                  # Complete single-file app (inline CSS + WAAPI JS)
├── README.md                   # Animated project documentation
├── LICENSE                     # MIT License
├── .gitignore
├── assets/
│   ├── readme-hero.svg         # Animated SVG hero banner for GitHub README
│   ├── wave-footer.svg         # Animated SVG wave footer banner
│   ├── berrywell-showcase.gif  # Real browser capture showcase loop
│   └── bowl-carousel.gif       # Animated 6-bowl studio carousel
├── fonts/
│   ├── league-gothic-latin.woff2
│   ├── manrope-latin.woff2
│   └── kaushan-script-latin.woff2
└── images/
    ├── bowl-matcha.webp
    ├── bowl-ocean.webp
    ├── bowl-dragon.webp
    ├── bowl-cacao.webp
    ├── bowl-sol.webp
    └── bowl-noir.webp
```

---

## Quick Start

Serve the folder locally with any static HTTP server:

```bash
python -m http.server 8791
```

Then open **`http://localhost:8791/`** in your browser.

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for full details.

<div align="center">

![Berrywell Animated Footer](./assets/wave-footer.svg)

</div>
