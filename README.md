# ☿ The Saturn Resort — Official Website

> **"A Paradise of Luxury & Comfort"**  
> A fully responsive, multi-page luxury resort website built with pure HTML, CSS, and JavaScript.

---

## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [Website Pages](#-website-pages)
- [Tools & Technologies Used](#-tools--technologies-used)
- [Project Structure](#-project-structure)
- [How to Run the Code](#-how-to-run-the-code)
- [Features](#-features)
- [Screenshots](#-screenshots)

---

## 🏨 Project Overview

**The Saturn Resort** website is a premium, fully responsive 10-page resort website designed to showcase luxury hospitality services including rooms, dining, spa, activities, events, and online booking.

The website features:
- A stunning animated hero section with parallax effects
- Scroll-reveal animations on every section
- A fully functional booking form with live price calculator
- An interactive photo gallery with lightbox popup
- FAQ accordion, contact form, and Google Maps integration
- Gold (#C9A84C) luxury color theme with dark mode aesthetic
- Mobile-responsive design for all screen sizes

---

## 📄 Website Pages

| # | Page | File | Description |
|---|------|------|-------------|
| 1 | 🏠 Home | `index.html` | Main landing page with hero, facilities overview, rooms showcase, reviews |
| 2 | 👤 About Us | `about.html` | Resort story, mission & vision, team, why choose us |
| 3 | 🛏️ Rooms & Suites | `rooms.html` | 4 room types with prices, features, and booking buttons |
| 4 | 🏊 Facilities | `facilities.html` | Pool, spa, gym, indoor/outdoor games, kids play area |
| 5 | 🍽️ Restaurant | `restaurant.html` | Multi-cuisine dining, buffet details, rooftop dining, café & bar |
| 6 | 🖼️ Gallery | `gallery.html` | Filterable photo gallery with full-screen lightbox |
| 7 | 🎯 Activities | `activities.html` | Campfire nights, DJ nights, sports, wellness, kids activities |
| 8 | 🎉 Events | `events.html` | Weddings, birthdays, corporate events, enquiry form |
| 9 | 📋 Booking | `booking.html` | Online reservation form with live price calculator and add-ons |
| 10 | 📞 Contact | `contact.html` | Contact form, map, FAQ accordion, social media links |

---

## 🛠️ Tools & Technologies Used

### 1. 🌐 HTML5 (HyperText Markup Language)
- **Version:** HTML5
- **Purpose:** Structure and content of all 10 web pages
- **Features Used:**
  - Semantic elements (`<section>`, `<nav>`, `<footer>`, `<article>`)
  - Forms with validation attributes (`required`, `type="email"`, `type="date"`)
  - Meta tags for SEO (`description`, `og:title`, `og:description`)
  - `data-*` attributes for JavaScript interactivity (gallery filter, counters, parallax)
  - IFrame for Google Maps embedding

---

### 2. 🎨 CSS3 (Cascading Style Sheets)
- **Version:** CSS3 (Vanilla CSS — no frameworks)
- **Purpose:** All visual styling, animations, and responsive design
- **Files:**
  - `css/style.css` — Global design system (navbar, footer, typography, buttons, forms)
  - `css/index.css` — Homepage-specific styles (hero, rooms, reviews sections)
  - `css/lightbox.css` — Gallery lightbox popup styles
- **Advanced CSS Features Used:**
  - **CSS Custom Properties (Variables)** — `--gold`, `--dark`, `--transition` etc. for consistent theming
  - **CSS Grid** — Multi-column layouts throughout the site
  - **CSS Flexbox** — Navigation, card rows, and aligned elements
  - **CSS Animations & Keyframes** — Hero zoom effect, twinkle stars, marquee scroll, scroll indicator pulse
  - **CSS Transitions** — Smooth hover effects on all interactive elements
  - **Glassmorphism** — `backdrop-filter: blur()` for glass-like card effects
  - **Clamp()** — Fluid responsive typography without media query overload
  - **Pseudo-elements** (`::before`, `::after`) — Decorative gold lines and overlays
  - **Media Queries** — Breakpoints at 1024px, 768px, and 480px for full responsiveness

---

### 3. ⚡ JavaScript (Vanilla JS — ES6+)
- **Version:** ES6+ (No frameworks or libraries)
- **Purpose:** All interactive behavior and dynamic features
- **File:** `js/main.js`
- **Features Implemented:**
  - **Navbar Scroll Effect** — Navbar becomes opaque with blur on scroll
  - **Hamburger Mobile Menu** — Toggle animation for mobile navigation
  - **Active Nav Link Detection** — Highlights current page in navbar
  - **Intersection Observer API** — Scroll-reveal animations (`.reveal`, `.reveal-left`, `.reveal-right`)
  - **Counter Animation** — Stats count up from 0 to target when scrolled into view (`data-count` attribute)
  - **Parallax Scrolling** — Smooth parallax effect on `data-parallax` elements
  - **Star Particle Generator** — Dynamically creates animated star particles inside `.stars-bg` containers
  - **Gallery Lightbox** — Click any gallery image to open full-screen lightbox with prev/next/close/keyboard support
  - **Form Validation** — Client-side validation with visual error feedback
  - **Back-to-Top Button** — Appears after scrolling 400px, smooth scroll to top
  - **Booking Price Calculator** — Live total price updates based on room type, nights, and add-ons selected
  - **Guest Counter** — Increment/decrement adults and children count
  - **FAQ Accordion** — Smooth max-height animation toggle for FAQ answers
  - **Gallery Filter** — Filter gallery items by category (Rooms, Pool, Dining, Events, Nature)

---

### 4. 🖼️ AI-Generated Images (Google DeepMind — Antigravity)
- **Tool:** Antigravity AI Image Generation
- **Purpose:** All resort images are AI-generated (no stock photos)
- **Images Created:**

| File | Description |
|------|-------------|
| `images/hero.png` | Aerial luxury resort view at dusk |
| `images/pool.png` | Infinity pool at night with LED lighting |
| `images/room.png` | Elegant luxury hotel room interior |
| `images/restaurant.png` | Fine dining restaurant with chandeliers |
| `images/spa.png` | Luxury spa treatment room |
| `images/wedding.png` | Wedding banquet hall with fairy lights |
| `images/campfire.png` | Campfire night under stars |
| `images/garden.png` | Resort garden with lake view |
| `images/villa.png` | Honeymoon villa with private pool |

---

### 5. 🔤 Google Fonts (Web Typography)
- **Source:** [fonts.google.com](https://fonts.google.com)
- **Fonts Used:**

| Font | Weight | Usage |
|------|--------|-------|
| **Playfair Display** | 400, 500, 600, 700, 900 | All headings (h1–h5), logo name |
| **Inter** | 300, 400, 500, 600, 700 | Body text, navigation, buttons, labels |
| **Cormorant Garamond** | 300, 400, 600 (including italic) | Elegant quotes, taglines |

---

### 6. 🐍 Python (Local Development Server)
- **Version:** Python 3.x
- **Purpose:** Serving the static website files locally for development
- **Command Used:**
  ```bash
  python -m http.server 5500
  ```
- **Why needed:** Web browsers require a server to load local files properly (especially Google Fonts and relative paths)

---

### 7. 🗺️ Google Maps Embed API
- **Purpose:** Embedded interactive map on the Contact page
- **Usage:** Shows resort location (Coimbatore, Tamil Nadu) inside an `<iframe>`
- **No API key required** for basic embed usage

---

## 📁 Project Structure

```
satrun resort/
│
├── 📄 index.html          → Home Page
├── 📄 about.html          → About Us Page
├── 📄 rooms.html          → Rooms & Suites Page
├── 📄 facilities.html     → Facilities & Amenities Page
├── 📄 restaurant.html     → Restaurant & Dining Page
├── 📄 gallery.html        → Photo Gallery Page
├── 📄 activities.html     → Activities & Entertainment Page
├── 📄 events.html         → Events & Celebrations Page
├── 📄 booking.html        → Booking / Reservation Page
├── 📄 contact.html        → Contact Us Page
├── 📄 README.md           → This file
│
├── 📂 css/
│   ├── style.css          → Global styles (navbar, footer, design system)
│   ├── index.css          → Homepage-specific styles
│   └── lightbox.css       → Gallery lightbox popup styles
│
├── 📂 js/
│   └── main.js            → All JavaScript functionality
│
└── 📂 images/
    ├── hero.png           → Resort aerial hero image
    ├── pool.png           → Infinity pool image
    ├── room.png           → Luxury room image
    ├── restaurant.png     → Restaurant image
    ├── spa.png            → Spa & wellness image
    ├── wedding.png        → Wedding banquet image
    ├── campfire.png       → Campfire night image
    ├── garden.png         → Garden & lake view image
    └── villa.png          → Honeymoon villa image
```

---

## 🚀 How to Run the Code

You have **3 options** to run this website:

---

### ▶️ Option 1 — Python Local Server (Recommended)

> Requires Python 3.x installed. Check with: `python --version`

**Step 1:** Open PowerShell or Command Prompt

**Step 2:** Navigate to the project folder:
```powershell
cd "c:\VSCODE\satrun resort"
```

**Step 3:** Start the Python HTTP server:
```powershell
python -m http.server 5500
```

**Step 4:** Open your browser and visit:
```
http://localhost:5500
```

**Step 5:** To stop the server, press `Ctrl + C` in the terminal.

---

### ▶️ Option 2 — Node.js HTTP Server

> Requires Node.js installed. Check with: `node --version`

**Step 1:** Install the `http-server` package globally (one-time only):
```powershell
npm install -g http-server
```

**Step 2:** Navigate to the project folder:
```powershell
cd "c:\VSCODE\satrun resort"
```

**Step 3:** Start the server:
```powershell
http-server -p 5500
```

**Step 4:** Open your browser and visit:
```
http://localhost:5500
```

---

### ▶️ Option 3 — VS Code Live Server Extension (Easiest)

> Requires VS Code with the **Live Server** extension installed.

**Step 1:** Open VS Code

**Step 2:** Open the project folder:
```
File → Open Folder → Select "satrun resort"
```

**Step 3:** Right-click on `index.html` in the Explorer panel

**Step 4:** Click **"Open with Live Server"**

**Step 5:** The site will automatically open in your browser at:
```
http://127.0.0.1:5500
```

> ✅ Live Server also **auto-refreshes** the browser whenever you save a file — great for development!

---

### ▶️ Option 4 — Direct File Open (Basic)

> No server needed — but Google Fonts and Maps may not load.

Simply **double-click** `index.html` to open it directly in your browser.

> ⚠️ Note: Some features like Google Fonts may not load due to browser CORS restrictions when opening files directly. Use Options 1–3 for full functionality.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 📱 Responsive Design | Works on mobile, tablet, and desktop |
| 🌙 Dark Luxury Theme | Deep dark background with gold `#C9A84C` accents |
| 🎞️ Hero Animation | Auto-zooming hero image with animated text entrance |
| ⭐ Star Particles | Animated twinkling star particles in background sections |
| 📜 Scroll Animations | Elements fade/slide in as you scroll down the page |
| 🔢 Stat Counters | Numbers count up from 0 when scrolled into view |
| 🖼️ Photo Lightbox | Click any gallery image to view full-screen with navigation |
| 🔍 Gallery Filter | Filter photos by category: Rooms, Pool, Dining, Events, Nature |
| 💰 Price Calculator | Booking page live-updates total price as you select options |
| ➕ Guest Counter | Click +/− to set number of adults and children |
| ❓ FAQ Accordion | Smooth open/close animation on FAQ questions |
| 📝 Form Validation | Shows errors on empty required fields, success on submit |
| 🔝 Back to Top | Smooth scroll button appears after scrolling 400px |
| 🍔 Mobile Menu | Animated hamburger menu for mobile navigation |
| 🗺️ Google Maps | Embedded interactive map on Contact page |

---

## 👨‍💻 Built With

```
HTML5  +  CSS3  +  Vanilla JavaScript  +  Google Fonts  +  Python HTTP Server
```

> **No frameworks. No libraries. No dependencies.**  
> Pure, clean, and fast — just open and run!

---

## 📞 Resort Contact Info (Demo)

| | |
|--|--|
| 📍 **Address** | The Saturn Resort, Lakeside Road, Nature Valley, Tamil Nadu – 641001 |
| 📞 **Phone** | +91 98765 43210 |
| ✉️ **Email** | info@saturnresort.in |
| 🌐 **Website** | http://localhost:5500 |

---

*© 2024 The Saturn Resort. All rights reserved.*  
*Built with ❤️ for unforgettable experiences.*
