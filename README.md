# ZARA US Homepage Replication

A high-fidelity, interactive recreation of the Zara US storefront homepage (`https://www.zara.com/us/`).

This project captures Zara's famous editorial layout, overlapping typography, full-bleed vertical snap-scrolling, off-grid aesthetic, and high-fashion UX details.

---

## 🏛️ Design System & Replicas

*   **Iconic Overlapping Logo**: Extracted and compiled as a clean vector SVG from official sources to reproduce the exact typographic overlap of the letterforms "ZARA".
*   **Stark Minimal Layout**: Full-screen vertical snap-scrolling (`scroll-snap-type: y mandatory`) filling `100vh` on each viewport scroll.
*   **Grotesque Minimalist Typography**: Using **Inter** with Arial fallbacks in ultra-lightweights, combined with generous margins and uppercase, tiny tracking guidelines (`letter-spacing: 0.12em` to `0.2em`).
*   **High-Fashion Imagery**: Loaded full-screen editorial model photography and premium home decor assets from high-resolution Unsplash resources.

---

## ✨ Features & Components

### 1. Left Off-Canvas Multi-Level Navigation Menu
*   Clicking the hamburger menu slides out a clean, high-fashion sidebar from the left.
*   Supports nested sub-menus: Clicking categories like **WOMAN**, **MAN**, or **KIDS** triggers full slide-in transitions for deeper, realistic collection links.

### 2. Full-Page Search Overlay
*   Triggers from "SEARCH" in the header to open a minimalist fullscreen input.
*   Pre-loaded with "Trending Searches" and "Trending Collections".
*   As you type, it queries a **mock client-side product database** in real-time, displays suggested item cards, and offers direct shopping links.

### 3. Bottom Shop-The-Look Drawer (Interactive Cart Inlay)
*   Instead of a basic catalog, clicking **SHOP THE LOOK** on any slide slides a clean drawer up from the bottom of the viewport.
*   Displays the exact products worn by the model in that slide.
*   Features an active size selector (S, M, L, XL) and a direct **ADD TO BAG** trigger.

### 4. Right Shopping Bag Drawer
*   Sliding shopping cart panel with quantity increments, removals, and instant subtotal price calculating.
*   Triggers custom golden badge bounce animations on the header counter when items are added to satisfy the **Doherty Threshold** of instant feedback.

---

## 🛠️ Technology Stack

*   **HTML5 & CSS3**: Custom grid alignments, responsive design, and CSS snap-scrolling.
*   **Tailwind CSS v4 (via CDN)**: Custom utility configurations.
*   **Vanilla JavaScript**: Zero dependencies, fully responsive client-side state management for cart drawers, multi-level side menus, search suggestions, and drawers.

---

## 🚀 Running Locally

Open `index.html` directly in any modern browser.

---

## ✒️ Author

Created under the direction of the **agents-vps** organization. All rights reserved © 2026.
