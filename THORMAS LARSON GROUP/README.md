# Thomas Larson Group | Luxury Real Estate Single-Page Website

An elegant, production-ready, single-page real estate application built using modern web layouts. This project balances an editorial, premium design aesthetic (inspired by minimalist beige and espresso palettes) with highly robust, accessible front-end development standards.

---

## ✨ Features & Architecture Highlights

*   **Responsive Multi-Column Grids:** Built with a fluid CSS Grid architecture (`repeat(auto-fit, minmax(...))`) to scale from small smartphones to massive ultra-wide desktop monitors without breaking layout grids.
*   **Accessibility First (WCAG Compliant):** Utilizes semantic HTML5 structures (`<main>`, `<article>`, `<section>`, `<blockquote`, and `<cite>`) alongside descriptive fallback `alt` properties and `aria-label` tags for assistive text-to-speech readers.
*   **Centralized Tokens via CSS Variables:** Color schemes and editorial typographic families (**Sorts Mill Goudy** and **Teachers**) are centrally managed in a single `:root` scope for immediate global configuration scaling.
*   **Asymmetric Design Overlays:** Implements crisp, absolute-positioned decorative frames behind active key photography blocks without introducing structural "div soup."
*   **Smart Scroll Color-Inversion Navigation:** Houses a battery-friendly performance script tracking intersection margins. The fixed top header remains a readable deep espresso brown on all light-beige layouts but gracefully transitions to an ultra-clean white text format when scrolling over the dark dark-tint footer backdrop.
*   **Click-to-Action Mobile Hooks:** Includes active local network protocols (`tel:` and `mailto:`) that interact natively with smartphone dialer interfaces and default mail engines when triggered by touch targets.

---

## 📂 Project Directory Architecture

To ensure assets resolve cleanly across local environments, maintain this directory footprint inside your project root:

```text
THOMAS LARSON GROUP/
│
├── index.html                  # Core Semantic Layout & Intersection Observer Script
├── styles.css                  # Typography Variables, Base Layouts & Responsive Media Overrides
│
└── images/                     # Asset Pipeline Subdirectory Folder
    ├── hero-bg.jpeg            # Modern Living Room Backdrop Photography
    ├── real-estate-agent.jpg   # Introductory Content Image Vector Set
    ├── house1.jpg              # Milena Grove Property Hero Presentation Photo
    ├── 2d-design.png           # Fine Architectural Line Blueprint Asset
    ├── house2.jpg              # Featured Card 1 Asset Image
    ├── minimalistic villa.jpg  # Featured Card 2 Asset Image
    ├── facade estate.jpg       # Featured Card 3 Asset Image
    ├── villa.jpg               # Lease Card 1 Asset Image
    ├── front-elevation.jpg     # Lease Card 2 Asset Image
    ├── pool-house.jpg          # Lease Card 3 Asset Image
    ├── alice-xavier.jpg        # Profile Avatar Headshot Portrait Asset
    ├── robert-miller.jpg       # Profile Avatar Headshot Portrait Asset
    ├── mayara-caroline.jpg     # Profile Avatar Headshot Portrait Asset
    └── company-photo.jpg       # Split-Screen Footer Full Width Presentation Canvas
```

---

## 🛠️ System Prerequisites & Network CDN Hooks

The site leverages high-performance asset distribution networks to minimize initial layout payload weights. Ensure that your HTML head includes active connections to these asset endpoints:

1.  **Google Fonts Connection (Combined Asset Pipeline):**
    ```html
    <link rel="preconnect" href="https://googleapis.com">
    <link rel="preconnect" href="https://gstatic.com" crossorigin>
    <link href="https://googleapis.com/css2?family=Sorts+Mill+Goudy:ital@0;1&family=Teachers:ital,wght@0,400..800;1,400..800&display=swap" rel="stylesheet">
    ```

2.  **Font Awesome Version 6 Vector Engine Engine:**
    ```html
    <link rel="stylesheet" href="https://cloudflare.com" integrity="sha512-DTOQO9RWCH3ppGqcWaEA1BIZOC6xxalwEsw9c2QQeAIftl+Vegovlnee1c9QX4TctnWMn13TZye+giMm8e2LwA==" crossorigin="anonymous" referrerpolicy="no-referrer" />
    ```

---

## 🚀 Execution & Local Development Setup

1. Clone or download your project directory matrix into your local desktop environment.
2. Verify that your graphics match the naming conventions listed in the directory layout above and are placed inside the `images/` directory.
3. Open the folder in an editor tool such as **VS Code**.
4. Boot up your workspace engine using a hot-reloading tool like **Live Server** to preview active media modifications seamlessly.

---

## ✒️ Production Metadata

*   **Author Framework Architect:** Mahaba Salim Web Developer
*   **Design Framework Alignment:** Modern Luxury Boutique Real Estate Template Matrix
