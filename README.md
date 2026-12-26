<div align="center">

<img src="images/banner.jpg" alt="Tiny Cabin — Forest retreat hero banner" width="100%" />

# 🌲 TINY CABIN

### *Leave the office behind and unwind.*

A moody, forest-inspired cabin getaway landing page built with **pure HTML5, modular CSS3, and zero-dependency Vanilla JavaScript** — engineered to scale smoothly from a **320px pocket phone** all the way up to a **3840px 4K ultra-wide display**.

<p>
  <img src="https://img.shields.io/badge/HTML5-Semantic%20Markup-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-Modular%20%26%20Responsive-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-Zero%20Deps-F7DF1E?style=for-the-badge&logo=javascript&logoColor=111111" alt="Vanilla JS" />
  <img src="https://img.shields.io/badge/Viewport-320px%20%E2%86%92%204K%20UHD-233d2c?style=for-the-badge" alt="Responsive 320px to 4K" />
  <img src="https://img.shields.io/badge/Build%20Step-None-f5b963?style=for-the-badge" alt="No Build Step" />
  <img src="https://img.shields.io/badge/Author-Sarasij%20Mallick-22223c?style=for-the-badge" alt="Author Sarasij Mallick" />
</p>

[Explore Features](#-features--interactions) • [Design System](#-design-system) • [Responsive Matrix](#-8-tier-responsive-matrix-320px--4k) • [Asset Audit](#-image-asset-inventory) • [Optimization Roadmap](#-deep-audit--roadmap) • [Run Locally](#-quick-start)

</div>

---

## 📊 Project Snapshot

| Metric | Value |
| --- | --- |
| **Total Codebase** | `84.11 KB` · `4,288` lines across `1` HTML + `6` CSS files |
| **HTML Markup** | `index.html` — `673` lines (`28.4 KB`), `11` landing-page sections |
| **Responsive Engine** | `css/responsive.css` — `2,612` lines (`38.5 KB`), `8` viewport tiers (`320px` → `3400px+`) |
| **Images Directory** | `12` JPEG assets (`3.95 MB` total) — `10` active, `2` unused |
| **Runtime Dependencies** | `0` npm packages · `0` frameworks · `0` bundlers |
| **External CDNs** | Google Fonts + Font Awesome `7.3.1` |

---

## 🗺️ Page Architecture & Section Flow

Every section is crafted to take the visitor from **burnout → curiosity → social proof → booking**.

```mermaid
flowchart LR
    H["1. Fixed / Sticky Header"] --> HERO["2. Hero Banner"]
    HERO --> FORM["3. Cabin Search Bar"]
    FORM --> DISC["4. Discover Cabins (3 Cards)"]
    DISC --> INSP["5. Getaway Inspiration (3 Cards)"]
    INSP --> TEST["6. Testimonial Banner"]
    TEST --> VID["7. Video Section (Desktop)"]
    VID --> CTA["8. Spirit CTA (Tablet+)"]
    CTA --> FAQ["9. FAQ Accordion Rows"]
    FAQ --> FOOTCTA["10. Footer CTA (Desktop)"]
    FOOTCTA --> MEGA["11. Mega Footer + Newsletter"]
```

| # | Section | Selector | Highlights |
| --- | --- | --- | --- |
| 1 | **Navigation Header** | `header`, `.header_content` | Logo left, nav links right; transforms into a sleek **`48px` sticky bar** with an animated 3-line hamburger menu on `≤ 767px`. |
| 2 | **Hero Banner** | `.hero`, `.hero-content` | Moody cabin photography blended into `#090e0a` with a multi-stop `linear-gradient` overlay and `#f5b963` amber accent headline. |
| 3 | **Cabin Search Form** | `.find_cabin`, `.cabin` | Floating booking bar with destination, check-in/out dates, traveller selector (custom SVG chevron), and primary search button. |
| 4 | **Discover Cabins** | `.discover_cabin` | Countryside cabin cards featuring location tag, name, nightly rate (`£210pp`), description, 5-star Font Awesome rating, and review count. |
| 5 | **Getaway Inspiration** | `.insprition` | Mint-tinted (`#f2faf9`) section showcasing curated travel moods: *Nature*, *Relax & Reset*, and *Four-Legged Friends*. |
| 6 | **Testimonial Banner** | `.wonderful` | Full-bleed twilight backdrop highlighting a 5-star guest review dated `1 Jan 2023`. |
| 7 | **Unwind Video** | `.unwind` | Split layout pairing editorial copy with an HTML5 `<video controls>` container (shown on `≥ 1024px`). |
| 8 | **Spirit CTA Banner** | `.catch_all`, `.sprit` | High-contrast forest callout with amber action button (*"Nourish the mind, body, and spirit"*). |
| 9 | **FAQ Section** | `.asked_question` | Three structured Q&A rows with preview bullet points and clickable amber chevron action cards. |
| 10 | **Footer Escape CTA** | `footer` | Sunset lakeside banner (*"Escape from endless Zoom calls"*) with mint-tinted CTA button (shown on `≥ 1024px`). |
| 11 | **Mega Footer** | `.footer_menu` | 5-column link matrix, dark newsletter signup bar, `UNWINDCABINS` wordmark, copyright, and 5 social icons + floating Back-to-Top button. |

---

## ✨ Features & Interactions

- **🍔 Accessible Three-Line Hamburger Menu (`≤ 767px`)**
  - Smooth CSS 3-bar → `X` morph using mathematically centered `translateY(±6px) rotate(±45deg)` transforms.
  - Full keyboard & UX polish: `aria-expanded`, `aria-controls`, closes on link click, outside click, `Escape` key (restoring focus to the toggle button), and viewport resize above `767px`.
- **⬆️ Simple & Responsive Back-to-Top Button**
  - Appears automatically past `300px` scroll using a `{ passive: true }` scroll listener.
  - Smooth-scrolls to the top and scales proportionally: `38px` (mobile) → `40px` (large phone) → `42px` (tablet) → `44px` (laptop/desktop) → `54px` (2560px) → `62px` (4K).
- **🧭 Custom Inline SVG Select Dropdown**
  - Restores a crisp chevron arrow on `<select id="travellers">` after `css/reset.css` strips native chrome via `appearance: none`.
- **🛡️ Modern CSS Reset (`css/reset.css`)**
  - Includes `box-sizing: border-box`, `min-width: 0` anti-overflow guard on flex/grid children, `100svh` viewport stability, `scrollbar-gutter: stable`, `overscroll-behavior: contain`, `text-wrap: balance/pretty`, `interpolate-size: allow-keywords`, and `#root` stacking isolation.
- **📉 Smart Progressive Disclosure**
  - Smaller screens intentionally drop heavy background photos, duplicate columns, secondary copy, and non-essential banners so visitors reach the search bar, cabins, and footer immediately without endless scrolling.
- **⚡ Zero Build Pipeline**
  - Open `index.html` directly in any browser — no bundler, transpiler, or package manager required.

---

## 📱 8-Tier Responsive Matrix (`320px` → `4K`)

> **Cascade Strategy:** `css/responsive.css` is linked **after** `css/style.css` in `index.html` (instead of using `@import` at the top of `style.css`), ensuring every breakpoint overrides desktop rules cleanly without `!important` hacks.

| Tier | Breakpoint | Header | Container | Background Images | Cards / Section | `.unwind` Video | `footer` CTA | `.catch_all` CTA | Footer Menu |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Mobile Portrait** | `320px – 425px` | `48px` sticky · 3-line menu | `100%` (`14px` pad) | Solid theme colors | **1** card (compact) | Hidden | Hidden | Hidden | `2×2` grid (4 cols) |
| **Mobile Landscape** | `426px – 767px` | `48px` sticky · 3-line menu | `100%` (`16px` pad) | Solid theme colors | **1** card (compact) | Hidden | Hidden | Hidden | `2×2` grid (4 cols) |
| **Tablet** | `768px – 1023px` | `70px` fixed · horizontal | `100%` (`28px` pad) | Full `cover` + scrim | **2** cards (2-col) | Hidden | Hidden | Visible | `4`-col grid |
| **1024px Laptop** | `1024px – 1199px` | `76px` fixed · horizontal | `100%` (`30px` pad) | Full `cover` | **3** cards (3-col) | Visible (`42/58`) | Visible | Visible | `5`-col grid |
| **Standard Desktop** | `1200px – 1599px` | `80px` fixed · horizontal | `1200px` max | Full `cover` | **3** cards (3-col) | Visible (`40/55`) | Visible | Visible | `5`-col flex |
| **Full HD / Wide** | `1600px – 2559px` | `80px` fixed · horizontal | `1440px` max | Full `cover` | **3** cards (3-col) | Visible (`40/55`) | Visible | Visible | `5`-col flex |
| **2K / QHD** | `2560px – 3399px` | `92px` fixed · scaled | `1760px` max | Full `cover` | **3** cards (3-col) | Visible (`40/55`) | Visible | Visible | `5`-col flex |
| **4K Ultra-HD** | `3400px+` | `92px` fixed · scaled | `2100px` max | Full `cover` | **3** cards (3-col) | Visible (`40/55`) | Visible | Visible | `5`-col flex |

**Mobile Content & Typography Trim (`≤ 767px`):**
- Hides verbose hero intro, card descriptions, section intro paragraphs, 2nd testimonial paragraph, FAQ bullet previews, newsletter subtext, duplicate `.second_menu` lists, and the untitled 4th footer column.
- Scales Hero `h1` down from `44px` (desktop) → `2rem` (tablet) → `1.6rem` (large phone) → `1.45rem` (small phone), while scaling *up* to `3.5rem` (`2560px`) and `4rem` (`4K`).
- Fixes the flexbox column collapse bug on `.form input` by resetting `flex: none` at `≤ 425.98px` so email input and button always match heights (`42px` mobile / `44px` tablet & laptop / `46px` desktop / `52px` 2560px / `58px` 4K).

---

## 🎨 Design System

Defined centrally in `css/variables.css`:

| Token | Value | Role |
| --- | --- | --- |
| `--primary-color` | `#f5b963` | Amber Gold — highlights, underlines, CTA & hover accents |
| `--secondary-color` | `#22223c` | Midnight Indigo — headings, labels, mobile testimonial bg |
| `--success-color` | `#233d2c` | Deep Forest Green — logo, search button, back-to-top, mobile spirit bg |
| `--subtext-color` | `#47475f` | Slate Indigo — body copy & FAQ text |
| `--info-color` | `#d7fff1` | Mint Mist — card tags, star icons, footer escape CTA |
| `--top-card-bg-color` | `#2b3030` | Charcoal Slate — cabin card body surface |
| `--bottom-card-bg-color` | `#596363` | Sage Grey — inspiration card body surface |
| `--footer-menu-color` | `#c1c7cd` | Fog Silver — footer links, newsletter copy, copyright |
| `--bg-dark` | `#090e0a` | Pine Obsidian — hero base & mobile fallback dark surface |

**Typography Tokens:**
- `--primary-font-family`: `"Volkhov", sans-serif` — headings, logo, navigation, card titles
- `--secondary-font-family`: `"Open Sans", sans-serif` — body copy, descriptions, form labels
- Helper classes in `css/typography.css`: `.volkhov-regular`, `.poppins-thin`

---

## 📂 Project Structure

```text
tinycabin/
├── index.html                 # 673 lines · 11 semantic sections + inline menu & back-to-top JS
├── README.md                  # You are reading this!
├── css/
│   ├── variables.css          #  18 lines · Color & font custom properties
│   ├── layout.css             #   5 lines · Base .container (max-width: 1200px)
│   ├── reset.css              # 258 lines · Modern CSS reset & normalization
│   ├── typography.css         #  11 lines · Font utility classes
│   ├── style.css              # 711 lines · Desktop styles, @imports, SVG select, back-to-top
│   └── responsive.css         # 2612 lines · 8-tier responsive engine (320px → 4K UHD)
└── images/                    # 12 JPEG assets (3.95 MB total)
    ├── banner.jpg             # Hero background (927×500 · 208 KB)
    ├── BGimage1.jpg           # Spirit CTA background (1220×490 · 396.6 KB)
    ├── Purple woman.jpg       # Testimonial background (1561×663 · 659.9 KB)
    ├── escape.jpg             # Footer escape banner (1559×676 · 1,132.1 KB)
    ├── rustic.jpg             # Cabin card 1 (339×247 · 142.2 KB)
    ├── cabin.jpg              # Cabin card 2 (339×247 · 99.4 KB)
    ├── retreat.jpg            # Cabin card 3 (339×247 · 93.7 KB)
    ├── nature.jpg             # Inspiration card 1 (334×284 · 190.6 KB)
    ├── relax.jpg              # Inspiration card 2 (334×284 · 151.4 KB)
    ├── friend.jpg             # Inspiration card 3 (334×284 · 160.6 KB)
    ├── Hero section.jpg       # Unused asset (1561×500 · 790.4 KB)
    └── BG detail.jpg          # Unused asset (150×150 · 15.7 KB)
```

---

## 🖼️ Image Asset Inventory

| File | Dimensions | Size | Status | Where Used |
| --- | --- | --- | --- | --- |
| `banner.jpg` | `927 × 500` | `208.0 KB` | Active | `.hero` background |
| `rustic.jpg` | `339 × 247` | `142.2 KB` | Active | `.discover_cabin` card 1 |
| `cabin.jpg` | `339 × 247` | `99.4 KB` | Active | `.discover_cabin` card 2 |
| `retreat.jpg` | `339 × 247` | `93.7 KB` | Active | `.discover_cabin` card 3 |
| `nature.jpg` | `334 × 284` | `190.6 KB` | Active | `.insprition` card 1 |
| `relax.jpg` | `334 × 284` | `151.4 KB` | Active | `.insprition` card 2 |
| `friend.jpg` | `334 × 284` | `160.6 KB` | Active | `.insprition` card 3 |
| `Purple woman.jpg` | `1561 × 663` | `659.9 KB` | Active | `.wonderful` background |
| `BGimage1.jpg` | `1220 × 490` | `396.6 KB` | Active | `.sprit` background |
| `escape.jpg` | `1559 × 676` | `1,132.1 KB` | Active | `footer` background |
| `Hero section.jpg` | `1561 × 500` | `790.4 KB` | Unused | — |
| `BG detail.jpg` | `150 × 150` | `15.7 KB` | Unused | — |
| `movie.mp4` | — | — | **Missing** | Referenced by `<video>` in `.unwind` |

---

## 🔍 Deep Audit & Roadmap

A real engineering inspection of the current codebase uncovered high-impact wins for the next iteration:

### Performance & Assets
- [ ] **Add or replace `movie.mp4`** — currently missing from the repo, so the `.unwind_video` player renders blank on `≥ 1024px`.
- [ ] **Convert large JPEGs to WebP/AVIF** — especially `escape.jpg` (`1.13 MB`), `Purple woman.jpg` (`659.9 KB`), and `BGimage1.jpg` (`396.6 KB`).
- [ ] **Prune unused images** — `Hero section.jpg` (`790.4 KB`) and `BG detail.jpg` (`15.7 KB`) add `~806 KB` of unused weight to the repo.
- [ ] **Trim Google Fonts request** — `index.html` currently loads `8` font families (`Inter`, `Montserrat`, `Open Sans`, `Poppins`, `Roboto`, `Source Serif 4`, `Volkhov`, `Vollkorn`), while the stylesheets only use `Volkhov` and `Open Sans` (plus the `.poppins-thin` helper).
- [ ] **Upgrade hero & card image resolution** — `banner.jpg` (`927px` wide) and the `334–339px` card photos will appear softer on `2560px`/4K and Retina screens.

### Semantics, Accessibility & CSS Hygiene
- [ ] **Unify brand naming** — header & `<title>` say **Tiny Cabin**, while FAQ & footer say **UnwindCabins**.
- [ ] **Fix single-list navigation markup** — consolidate the 5 separate `<ul>` elements inside `<nav class="menu">` into one `<ul>` with 5 `<li>` items.
- [ ] **Add descriptive `alt` text** — the 6 card `<img>` tags currently have empty `alt` attributes.
- [ ] **Fill placeholder links & fix copy typos** — replace empty `href` / `#` links, fix `"Find avilable cabins"` → `"Find available cabins"`, differentiate duplicate card copy (*"Rustic country retreat"* appears twice), and de-duplicate the repeated footer location columns.
- [ ] **Reorder `@import` in `css/style.css`** — place `reset.css` *before* `variables.css` and `layout.css` (and consider linking them directly in `index.html` for parallel loading).
- [ ] **Fix font fallback** — change `--primary-font-family: "Volkhov", sans-serif;` to `"Volkhov", serif;` since Volkhov is a serif typeface.
- [ ] **Consolidate `css/responsive.css`** — removing superseded legacy blocks (`426px–991px`) will cut file size significantly while keeping the exact same visual output.

### Interactivity
- [ ] **Wire up booking search form** — use the existing `.search-status` live region (`role="status" aria-live="polite"`) to show filtered availability or validation feedback.
- [ ] **Wire up newsletter form** — validate email and display a friendly confirmation message.
- [ ] **Make FAQ rows expandable accordions** — reveal real answers inline when users click the amber chevron cards.
- [ ] **Extract inline `<script>` to `js/main.js`** — separate behavior cleanly from markup as features grow.

---

## 🚀 Quick Start

No installation needed! Clone or open the folder and launch `index.html`:

```powershell
# Option 1: Open directly in your default browser (Windows)
start d:\tinycabin\index.html

# Option 2: Serve with Python (if installed)
cd d:\tinycabin
python -m http.server 8000

# Option 3: Serve with Node
npx serve d:\tinycabin
```

> **Tip:** In VS Code / Antigravity, right-click `index.html` → **Open with Live Server** for instant hot-reload while testing across DevTools device presets (`320px`, `425px`, `768px`, `1024px`, `1440px`, `2560px`).

---

## 👨‍💻 Author

**Sarasij Mallick**  
20 years old · West Bengal, India  
Creator of **Tiny Cabin**

<p>
  <sub>Built line by line with curiosity, clean CSS tokens, and a passion for crafting calm web experiences across every screen size. 🌿</sub>
</p>
