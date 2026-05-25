# ☿ The Saturn Resort — Official Website

> **"A Paradise of Luxury & Comfort"**
> A fully responsive, multi-page luxury resort website built with pure HTML, CSS, and JavaScript.
> Live URL: https://saturn-resort.vercel.app

---

## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [Website Pages](#-website-pages)
- [Tools & Technologies Used — Detailed](#-tools--technologies-used--detailed)
- [Purpose of Every File](#-purpose-of-every-file)
- [Project Structure](#-project-structure)
- [How to Run the Code](#-how-to-run-the-code)
- [Deployment — GitHub & Vercel](#-deployment--github--vercel)
- [Features](#-features)
- [Viva Questions & Answers](#-viva-questions--answers)

---

## 🏨 Project Overview

**The Saturn Resort** website is a premium, fully responsive 10-page resort website designed to
showcase luxury hospitality services including rooms, dining, spa, activities, events, and online
booking. It is a **static website** — meaning it uses only HTML, CSS, and JavaScript with no
backend server or database required.

**Project Type:** Front-End Web Development (Static Website)
**Total Pages:** 10
**Total Files:** 26 files (HTML + CSS + JS + Images)
**Deployed On:** Vercel (https://saturn-resort.vercel.app)
**Version Control:** GitHub (https://github.com/balaguru1807/saturn-resort)

---

## 📄 Website Pages

| # | Page | File | Purpose |
|---|------|------|---------|
| 1 | 🏠 Home | `index.html` | Main landing page — first impression, hero section, highlights |
| 2 | 👤 About Us | `about.html` | Resort story, mission, vision, team, stats |
| 3 | 🛏️ Rooms | `rooms.html` | All 4 room types with price, features, booking buttons |
| 4 | 🏊 Facilities | `facilities.html` | Pool, spa, gym, games, kids area, amenities |
| 5 | 🍽️ Restaurant | `restaurant.html` | Dining options, buffet, rooftop, café & bar |
| 6 | 🖼️ Gallery | `gallery.html` | Filterable photo gallery with lightbox |
| 7 | 🎯 Activities | `activities.html` | Campfire, DJ, sports, wellness, kids zone |
| 8 | 🎉 Events | `events.html` | Weddings, birthdays, corporate events |
| 9 | 📋 Booking | `booking.html` | Reservation form with live price calculator |
| 10 | 📞 Contact | `contact.html` | Contact form, map, FAQ, social media |

---

## 🛠️ Tools & Technologies Used — Detailed

---

### 1. 🌐 HTML5 — HyperText Markup Language

**Full Form:** HyperText Markup Language  
**Version Used:** HTML5 (latest standard)  
**Type:** Markup Language (not a programming language)

#### What is HTML?
HTML is the **skeleton / structure** of a webpage. Every element you see on a webpage — headings,
paragraphs, images, buttons, forms, navigation — is defined using HTML tags. Without HTML, there
is no webpage.

#### Why HTML5 specifically?
HTML5 is the modern version that introduced:
- Semantic tags (`<header>`, `<nav>`, `<section>`, `<article>`, `<footer>`) for better meaning
- Native audio/video support
- Canvas for graphics
- Better form input types (`email`, `date`, `tel`, `number`)
- `data-*` custom attributes for JavaScript communication

#### How it is used in this project:
| Feature | HTML Used |
|---------|-----------|
| Page structure | `<html>`, `<head>`, `<body>` |
| Navigation bar | `<nav>`, `<ul>`, `<li>`, `<a>` |
| Page content sections | `<section>`, `<div>`, `<article>` |
| Images | `<img src="..." alt="...">` |
| Booking form | `<form>`, `<input>`, `<select>`, `<textarea>`, `<button>` |
| Google Maps | `<iframe>` embed |
| SEO meta data | `<meta name="description">`, `<meta property="og:title">` |
| Gallery data | `data-caption`, `data-category`, `data-count` attributes |
| Heading hierarchy | `<h1>` (one per page), `<h2>`, `<h3>`, `<h4>` |
| Linking pages | `<a href="rooms.html">` |
| Google Fonts | `<link rel="stylesheet" href="https://fonts.googleapis.com/...">` |

#### Files using HTML:
All 10 `.html` files — `index.html`, `about.html`, `rooms.html`, `facilities.html`,
`restaurant.html`, `gallery.html`, `activities.html`, `events.html`, `booking.html`, `contact.html`

---

### 2. 🎨 CSS3 — Cascading Style Sheets

**Full Form:** Cascading Style Sheets  
**Version Used:** CSS3 (latest standard)  
**Type:** Style Sheet Language

#### What is CSS?
CSS is the **design / appearance** of the webpage. It controls colors, fonts, spacing, layout,
animations, and how the page looks on different screen sizes. Without CSS, a webpage is plain black
text on a white background.

#### Why "Cascading"?
"Cascading" means styles are applied in a specific order of priority:
1. Browser default styles
2. External CSS file (our `style.css`)
3. Internal styles (inside `<style>` tag)
4. Inline styles (inside the HTML element)
The last one wins if there's a conflict.

#### How it is used in this project:

**CSS Files in this project:**

**`css/style.css`** — Global Design System
- Defines CSS Custom Properties (variables) for the entire site:
  ```css
  :root {
    --gold: #C9A84C;
    --dark: #08080F;
    --font-serif: 'Playfair Display', serif;
  }
  ```
- Navbar styles (sticky, scroll blur effect)
- Footer layout (4-column grid)
- Button styles (`.btn-gold`, `.btn-outline`)
- Card styles (`.glass-card` with glassmorphism)
- Section headers (`.section-title`, `.section-label`, `.gold-divider`)
- Animation classes (`.reveal`, `.reveal-left`, `.reveal-right`, `.reveal-delay-1` to `5`)
- Form input styles
- Mobile responsive breakpoints (768px, 480px)

**`css/index.css`** — Homepage Only
- Hero section styles (full-screen background, animated text)
- Star particles background
- Marquee scrolling strip (horizontal scrolling text)
- Homepage-specific room cards
- Customer review cards
- Scroll indicator animation

**`css/lightbox.css`** — Gallery Lightbox
- Full-screen overlay when clicking a gallery image
- Navigation arrows (prev/next)
- Close button
- Image caption display
- Keyboard and click-outside-to-close support

#### Advanced CSS Features Used:
| Feature | What it Does | Where Used |
|---------|-------------|------------|
| CSS Variables | Store colors/fonts as reusable values | Throughout all pages |
| CSS Grid | Multi-column page layouts | Cards, gallery, footer, forms |
| CSS Flexbox | Row/column alignment | Navbar, buttons, info rows |
| @keyframes | Define multi-step animations | Hero zoom, star twinkle, marquee |
| transition | Smooth hover effects | All buttons, cards, links |
| backdrop-filter: blur() | Frosted glass / glassmorphism | Navbar, cards |
| clamp() | Fluid font sizes | All headings (h1, h2) |
| ::before / ::after | Decorative elements without extra HTML | Gold divider lines, overlays |
| @media queries | Different styles for different screen sizes | Mobile/tablet layouts |
| object-fit: cover | Images fill container without distorting | All images |
| z-index | Stack elements in layers | Navbar, lightbox, overlays |
| position: sticky | Navbar stays at top when scrolling | Navbar |
| overflow: hidden | Prevent content spilling outside box | Cards, image containers |

---

### 3. ⚡ JavaScript (ES6+) — Vanilla JS

**Full Form:** JavaScript (ECMAScript 2015 and above)  
**Type:** Programming Language (Client-side scripting)  
**Library/Framework:** None (Pure/Vanilla JavaScript)

#### What is JavaScript?
JavaScript is the **brain / behaviour** of the webpage. While HTML gives structure and CSS gives
style, JavaScript makes the page **interactive and dynamic**. It responds to user actions
(clicks, scrolls, typing) and updates the page without reloading.

#### Why Vanilla JS (no framework)?
- Faster loading — no extra library downloads
- Easier to understand for beginners
- No dependency management needed
- Best for static websites of this scale

#### File: `js/main.js`

#### All features implemented in JavaScript:

| Feature | How it Works | JavaScript Concept Used |
|---------|-------------|------------------------|
| **Navbar Scroll Effect** | Navbar gets blur + shadow after scrolling 50px | `window.addEventListener('scroll')`, `classList.add()` |
| **Hamburger Menu** | Click ☰ to open mobile menu | `querySelector()`, `classList.toggle()` |
| **Active Nav Highlight** | Current page link gets gold color | `window.location.pathname`, `classList.add('active')` |
| **Scroll-Reveal Animations** | Elements fade/slide in when visible | `IntersectionObserver API` |
| **Counter Animation** | Numbers count up from 0 to target | `IntersectionObserver`, `setInterval()`, `data-count` |
| **Star Particles** | Random twinkling stars generated in background | `createElement()`, `Math.random()`, CSS injection |
| **Parallax Effect** | Background image moves slower than scroll | `addEventListener('scroll')`, `style.transform` |
| **Gallery Lightbox** | Click image → full-screen popup with arrows | `addEventListener('click')`, DOM manipulation |
| **Gallery Filter** | Filter by category tabs | `data-category`, `data-filter`, `style.display` |
| **Form Validation** | Check required fields, show errors | `querySelector('[required]')`, `value.trim()` |
| **Booking Price Calculator** | Live price update as options change | `addEventListener('change')`, arithmetic, `innerHTML` |
| **Guest Counter** | +/- buttons for adults/children | `parseInt()`, `textContent`, min/max limits |
| **FAQ Accordion** | Click question to expand/collapse answer | `classList.toggle()`, `max-height` CSS animation |
| **Back to Top Button** | Button appears after scroll, smooth scroll up | `scrollY`, `scrollTo({behavior:'smooth'})` |
| **Success Modal** | Booking confirmation popup | `style.display`, timeout, `classList` |

---

### 4. 🖼️ AI Image Generation — Google DeepMind Antigravity

**Tool:** Antigravity AI (by Google DeepMind)  
**Purpose:** Generate all resort images using artificial intelligence  
**Type:** Text-to-Image AI Generation

#### What is AI Image Generation?
AI image generation uses deep learning models trained on millions of images to create new,
original images from text descriptions (called "prompts"). This means we don't need stock photos
or real photography.

#### Images Generated:
| Image File | AI Prompt Theme | Used On Pages |
|------------|----------------|--------------|
| `images/hero.png` | Aerial luxury resort at dusk, lush greenery, pool | Home |
| `images/pool.png` | Infinity pool at night, LED lights, lake reflection | Facilities, Rooms |
| `images/room.png` | 5-star luxury hotel room, king bed, warm lighting | Rooms, Home |
| `images/restaurant.png` | Fine dining restaurant, chandeliers, white tablecloths | Restaurant |
| `images/spa.png` | Luxury spa treatment room, candles, stone basins | Facilities, Restaurant |
| `images/wedding.png` | Grand banquet hall, fairy lights, wedding flowers | Events |
| `images/campfire.png` | Bonfire night at resort, stars, people gathered | Activities |
| `images/garden.png` | Resort garden, lake view, manicured lawns | About, Contact |
| `images/villa.png` | Honeymoon private villa, plunge pool, tropical | Rooms |

---

### 5. 🔤 Google Fonts — Web Typography

**Provider:** Google (fonts.google.com)  
**Type:** Web font service (free, CDN-hosted)  
**Purpose:** Load professional fonts that look the same on all browsers and devices

#### What are Google Fonts?
Google Fonts is a free library of 1,500+ open-source fonts that can be embedded in any website
using a simple `<link>` tag. The fonts are served from Google's fast CDN (Content Delivery Network).

#### Why not use system fonts?
System fonts (Arial, Times New Roman) look basic and vary between Windows/Mac/Android. Google
Fonts ensure a consistent, professional look everywhere.

#### Fonts Used:
| Font Name | Category | Weights Used | Purpose in Project |
|-----------|----------|-------------|-------------------|
| **Playfair Display** | Serif | 400, 500, 700, 900 | All main headings (H1, H2, H3), logo name — gives luxury/editorial feel |
| **Inter** | Sans-serif | 300, 400, 500, 600, 700 | Body text, navigation, buttons, labels — clean and readable |
| **Cormorant Garamond** | Serif (italic) | 300, 400, 600 | Elegant quotes, taglines — gives classic, refined feel |

#### How loaded in HTML:
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700&family=Inter:wght@400;600&display=swap" rel="stylesheet">
```

---

### 6. 🐍 Python — Local Development Server

**Version Used:** Python 3.x  
**Module:** `http.server` (built into Python, no install needed)  
**Purpose:** Run a local web server to serve the HTML files during development

#### What is a Local Server?
When you open an HTML file directly (double-click), the browser uses the `file://` protocol.
This causes problems with loading Google Fonts, relative URLs, and some JavaScript features
due to CORS (Cross-Origin Resource Sharing) security restrictions. A local server uses the
`http://` protocol — just like a real website — solving these issues.

#### Command Used:
```bash
python -m http.server 5500
```
This starts a server at `http://localhost:5500` that serves all files in the current folder.

#### Why port 5500?
Port 5500 is commonly used for web development. Port 80 is the default HTTP port (used by real
websites), but it requires administrator permissions. 5500 works without any special permissions.

---

### 7. 🐙 Git — Version Control System

**Version Used:** Git 2.52  
**Purpose:** Track changes to code, maintain history, and upload to GitHub

#### What is Git?
Git is a **version control system** — it records every change you make to your code files.
This lets you go back to any previous version, collaborate with others, and maintain code history.

#### Git Commands Used in This Project:
| Command | What it Does |
|---------|-------------|
| `git init` | Creates a new Git repository in the project folder |
| `git add .` | Stages all changed files for the next commit |
| `git commit -m "message"` | Saves a snapshot of all staged changes with a message |
| `git branch -M main` | Renames the default branch to "main" |
| `git remote add origin URL` | Links local repo to GitHub remote repo |
| `git push -u origin main` | Uploads commits to GitHub |

#### Key Git Concepts:
- **Repository (Repo):** The folder tracked by Git
- **Commit:** A saved snapshot of the code at a point in time
- **Branch:** A separate line of development (we use `main` branch)
- **Remote:** The online copy of the repo (on GitHub)
- **Push:** Upload local commits to the remote

---

### 8. 🐙 GitHub — Code Hosting Platform

**URL:** https://github.com/balaguru1807/saturn-resort  
**Purpose:** Store code online, share with others, connect to Vercel for deployment

#### What is GitHub?
GitHub is a web-based platform for hosting Git repositories. It provides:
- Cloud storage for your code
- Version history browsing
- Collaboration tools (issues, pull requests)
- Integration with deployment platforms like Vercel

#### How Used in This Project:
1. Created repository `saturn-resort` on GitHub
2. Pushed all 26 project files using `git push`
3. Connected the GitHub repo to Vercel for automatic deployment

---

### 9. ▲ Vercel — Web Hosting & Deployment Platform

**URL:** https://vercel.com  
**Live Site:** https://saturn-resort.vercel.app  
**Purpose:** Host the website online so anyone can access it from the internet

#### What is Vercel?
Vercel is a **cloud hosting platform** specialized in deploying front-end websites. It connects
directly to GitHub and automatically deploys your site whenever you push new code.

#### Key Features Used:
- **Automatic Deployment:** Every `git push` triggers a new deployment
- **Free SSL/HTTPS:** Site is automatically secured with HTTPS
- **Global CDN:** Files are served from servers closest to the user for speed
- **Custom Domain Support:** Added `saturn-resort.com` domain
- **Preview Deployments:** Each commit gets a unique preview URL

#### How Deployment Works:
```
You edit code → git push → GitHub updates → Vercel detects change
→ Vercel builds & deploys → Site is live in ~30 seconds
```

---

### 10. 🗺️ Google Maps Embed API

**Purpose:** Show the resort location on an interactive map in the Contact page  
**Type:** Embedded iframe (no API key needed for basic use)

#### How it Works:
```html
<iframe src="https://www.google.com/maps/embed?pb=..." allowfullscreen loading="lazy"></iframe>
```
The `<iframe>` loads Google Maps inside the page as an embedded element. Users can zoom,
pan, and interact with the map directly on the Contact page.

---

### 11. 💻 Visual Studio Code (VS Code) — Code Editor

**Purpose:** Write, edit, and manage all project files  
**Extensions Used:**
- **Live Server** — Auto-refresh browser on file save
- **Prettier** — Auto-format code
- **HTML CSS Support** — Autocomplete for class names

---

## 📁 Purpose of Every File

### 📄 HTML Files (10 files)

| File | Purpose | Key Sections |
|------|---------|-------------|
| `index.html` | **Home Page** — First page visitors see. Creates the first impression with a full-screen animated hero, facility highlights, room previews, and customer reviews. | Hero, Marquee, Features, Rooms, Dining, Testimonials |
| `about.html` | **About Us Page** — Tells the story of the resort. Builds trust with visitors by showing the resort's history, values, team, and achievements. | Story, Stats, Mission, Vision, Why Choose Us, Team |
| `rooms.html` | **Rooms & Suites Page** — Displays all accommodation options with photos, prices, features, and booking buttons. Helps guests choose the right room. | 4 Room Cards, Policies, CTA |
| `facilities.html` | **Facilities Page** — Showcases all amenities available at the resort. Helps guests understand the full value of staying here. | Pool, Spa, Gym, Indoor Games, Outdoor Sports, Kids Area |
| `restaurant.html` | **Restaurant Page** — Promotes dining options. Shows cuisine variety, timings, buffet prices, and special dining experiences. | Main Restaurant, Buffet Cards, Rooftop, Café & Bar, Signature Dishes |
| `gallery.html` | **Gallery Page** — Visual showcase of the resort with filterable photos and a lightbox for full-screen viewing. | Filter Tabs, Photo Grid, Lightbox |
| `activities.html` | **Activities Page** — Lists all entertainment and recreational activities. Encourages guests to stay longer and enjoy more. | Campfire, DJ Nights, Outdoor Sports, Indoor Games, Wellness, Kids |
| `events.html` | **Events Page** — Promotes the resort as a venue for special occasions. Includes a detailed enquiry form for event bookings. | Weddings, Birthdays, Corporate, Spaces, Catering, Enquiry Form |
| `booking.html` | **Booking Page** — The most important conversion page. Allows guests to check availability, select rooms, choose add-ons, and get a live price estimate. | Room Selector, Date Picker, Guest Counter, Add-ons, Price Summary |
| `contact.html` | **Contact Page** — Provides all ways to reach the resort. Includes a contact form, Google Maps, social media links, and FAQ. | Info Cards, Form + Map, Social Media, FAQ Accordion |

---

### 🎨 CSS Files (3 files)

| File | Purpose | What it Contains |
|------|---------|-----------------|
| `css/style.css` | **Global Design System** — The most important CSS file. Defines the entire brand identity and shared components used across all pages. | CSS variables (colors, fonts, spacing), Navbar, Footer, Buttons, Cards, Section headers, Animations, Form styles, Responsive breakpoints |
| `css/index.css` | **Homepage Styles** — Styles specific to the home page only. Separated to keep the global CSS clean and avoid conflicts. | Hero section, Star animation, Marquee strip, Room preview cards, Review cards, Scroll indicator |
| `css/lightbox.css` | **Gallery Lightbox** — Styles for the full-screen image viewer that appears when clicking a gallery photo. | Lightbox overlay, Image display, Prev/next arrows, Close button, Caption, Keyboard navigation styles |

---

### ⚡ JavaScript File (1 file)

| File | Purpose | Functions Inside |
|------|---------|----------------|
| `js/main.js` | **All JavaScript Logic** — Single JS file shared across all pages. Handles every interactive feature on the website. | `initNavbar()` — Scroll + hamburger, `initRevealAnimations()` — Scroll-reveal via IntersectionObserver, `initCounters()` — Animated stat numbers, `initStarParticles()` — Background stars, `initParallax()` — Parallax scroll, `initLightbox()` — Gallery popup, `initFormValidation()` — Form checking, `initBooking()` — Price calculator, `initBackToTop()` — Back-to-top button |

---

### 🖼️ Image Files (9 files — all AI generated)

| File | Used In | Visual Content |
|------|---------|---------------|
| `images/hero.png` | `index.html` hero section | Aerial luxury resort view at dusk |
| `images/pool.png` | `facilities.html`, `rooms.html` | Infinity pool at night with LED lighting |
| `images/room.png` | `rooms.html`, `index.html` | Elegant luxury hotel room interior |
| `images/restaurant.png` | `restaurant.html` | Fine dining restaurant with chandeliers |
| `images/spa.png` | `facilities.html`, `restaurant.html` | Luxury spa treatment room |
| `images/wedding.png` | `events.html` | Grand banquet hall with fairy lights |
| `images/campfire.png` | `activities.html` | Bonfire night under stars |
| `images/garden.png` | `about.html`, `contact.html` | Resort garden with lake view |
| `images/villa.png` | `rooms.html` | Honeymoon villa with private pool |

---

### 📋 Other Files

| File | Purpose |
|------|---------|
| `README.md` | Project documentation — explains the entire project, tools, files, how to run, and viva Q&A |
| `.gitignore` | Tells Git which files/folders to NOT upload to GitHub (e.g., system files, temp files) |

---

## 📁 Project Structure

```
satrun resort/                    ← Root project folder
│
├── index.html                    ← Home Page (main entry point)
├── about.html                    ← About Us Page
├── rooms.html                    ← Rooms & Suites Page
├── facilities.html               ← Facilities & Amenities Page
├── restaurant.html               ← Restaurant & Dining Page
├── gallery.html                  ← Photo Gallery Page
├── activities.html               ← Activities & Entertainment Page
├── events.html                   ← Events & Celebrations Page
├── booking.html                  ← Booking / Reservation Page
├── contact.html                  ← Contact Us Page
│
├── README.md                     ← Project documentation (this file)
├── .gitignore                    ← Files to exclude from Git
│
├── css/                          ← All CSS stylesheets
│   ├── style.css                 ← Global design system (shared by all pages)
│   ├── index.css                 ← Homepage-specific styles
│   └── lightbox.css              ← Gallery lightbox popup styles
│
├── js/                           ← All JavaScript files
│   └── main.js                   ← All interactive features (shared by all pages)
│
└── images/                       ← All image assets (AI-generated)
    ├── hero.png                  ← Resort aerial view
    ├── pool.png                  ← Infinity pool
    ├── room.png                  ← Luxury room interior
    ├── restaurant.png            ← Fine dining restaurant
    ├── spa.png                   ← Spa & wellness center
    ├── wedding.png               ← Wedding banquet hall
    ├── campfire.png              ← Campfire night
    ├── garden.png                ← Resort gardens
    └── villa.png                 ← Honeymoon villa
```

---

## 🚀 How to Run the Code

### ▶️ Option 1 — Python Local Server (Recommended)

```powershell
# Step 1: Navigate to project folder
cd "c:\VSCODE\satrun resort"

# Step 2: Start the server
python -m http.server 5500

# Step 3: Open browser at
# http://localhost:5500
```

### ▶️ Option 2 — VS Code Live Server
1. Open VS Code → Open the project folder
2. Right-click `index.html` → **Open with Live Server**
3. Browser opens automatically at `http://127.0.0.1:5500`

### ▶️ Option 3 — Node.js HTTP Server
```powershell
npm install -g http-server
http-server -p 5500
# Visit: http://localhost:5500
```

### ▶️ Option 4 — Direct Open (Basic)
Double-click `index.html` — works but Google Fonts may not load.

---

## 🌐 Deployment — GitHub & Vercel

### Step 1 — Git Commands Used
```bash
git init                                        # Initialize repo
git add .                                       # Stage all files
git commit -m "Initial commit"                  # Save snapshot
git branch -M main                              # Set branch name
git remote add origin https://github.com/balaguru1807/saturn-resort.git
git push -u origin main                         # Upload to GitHub
```

### Step 2 — Vercel Deployment
1. Login to vercel.com with GitHub account
2. Click "Add New Project" → Import `balaguru1807/saturn-resort`
3. Framework: **Other** | Build: *(empty)* | Output: *(empty)*
4. Click Deploy → Live in ~30 seconds!

**Live URL:** https://saturn-resort.vercel.app

### Auto-Deploy Workflow
```
Code change → git add . → git commit → git push → Vercel auto-deploys in 30 sec
```

---

## ✨ Features

| Feature | Technology Used | Description |
|---------|----------------|-------------|
| Responsive Design | CSS Media Queries | Works on mobile, tablet, desktop |
| Dark Luxury Theme | CSS Variables | Deep dark + gold `#C9A84C` accents |
| Animated Hero | CSS Keyframes + JS | Full-screen zooming background |
| Star Particles | JavaScript (DOM) | Randomly generated twinkling stars |
| Scroll Animations | IntersectionObserver API | Elements reveal as user scrolls |
| Animated Counters | JavaScript + CSS | Stats count up from 0 |
| Photo Lightbox | JavaScript (DOM) | Full-screen image viewer with arrows |
| Gallery Filter | JavaScript | Filter photos by category tabs |
| Price Calculator | JavaScript | Live booking cost calculation |
| Guest Counter | JavaScript | +/- buttons for adults/children |
| FAQ Accordion | JavaScript + CSS | Smooth expand/collapse animation |
| Form Validation | JavaScript | Client-side required field checks |
| Mobile Hamburger Menu | CSS + JavaScript | Animated slide menu for mobile |
| Google Maps | iframe Embed | Interactive resort location map |
| Back to Top Button | JavaScript | Smooth scroll to top after 400px |
| Glassmorphism Cards | CSS backdrop-filter | Frosted glass visual effect |

---

## 🎓 Viva Questions & Answers

### SECTION A — Basic Concepts

---

**Q1. What is the full form of HTML? What is it used for?**

**A:** HTML stands for **HyperText Markup Language**. It is used to create the **structure and
content** of web pages. HTML defines what elements appear on a page — headings, paragraphs,
images, links, forms, buttons, etc. — using tags like `<h1>`, `<p>`, `<img>`, `<a>`.
HyperText means it can contain links to other pages. Markup means it uses tags to annotate content.

---

**Q2. What is the difference between HTML, CSS, and JavaScript?**

**A:**
| | HTML | CSS | JavaScript |
|-|------|-----|-----------|
| **Role** | Structure | Style | Behaviour |
| **Analogy** | Skeleton of a body | Clothes and looks | Brain / muscles |
| **Controls** | Content & layout | Colors, fonts, spacing | Interactions, logic |
| **Example** | `<button>Click</button>` | `button { color: gold; }` | `button.onclick = function(){}` |

---

**Q3. What is a static website? Is this project static or dynamic?**

**A:** A **static website** is one where every page is pre-built as HTML files and shows the same
content to every user. There is no server-side processing or database.
A **dynamic website** generates pages on the server based on user data, login status, database
content, etc. (e.g., Facebook, Amazon).

**This project is a STATIC website** because:
- All pages are pre-written `.html` files
- No backend server (no PHP, Python Flask, Node.js server)
- No database (no MySQL, MongoDB)
- Same content is shown to all visitors
- It can be hosted on Vercel as just HTML/CSS/JS files

---

**Q4. What is CSS and what does "Cascading" mean?**

**A:** CSS stands for **Cascading Style Sheets**. It is used to style the appearance of HTML elements —
colors, fonts, sizes, spacing, animations, and layout.

"Cascading" refers to the **priority order** in which styles are applied:
1. Browser default styles (lowest priority)
2. External CSS files (`style.css`)
3. Internal styles (`<style>` tag in HTML)
4. Inline styles (`style=""` attribute — highest priority)

When the same element has multiple styles, the one with the highest priority wins.

---

**Q5. What is the purpose of `css/style.css` in this project?**

**A:** `style.css` is the **global design system** — it contains:
- **CSS Variables:** Colors, fonts, spacing values used everywhere (`--gold: #C9A84C`)
- **Navbar styles:** Sticky positioning, scroll effects, hamburger menu
- **Footer layout:** 4-column grid with links and contact info
- **Button styles:** `.btn-gold` and `.btn-outline` classes
- **Card styles:** `.glass-card` glassmorphism effect
- **Section headers:** `.section-title`, `.section-label`, `.gold-divider`
- **Animation classes:** `.reveal`, `.reveal-left`, `.reveal-right` for scroll animations
- **Form styles:** Input fields, select boxes, textarea
- **Media queries:** Responsive breakpoints for mobile/tablet

Every HTML page links to this file to ensure consistent branding.

---

**Q6. What is JavaScript? Why is it called "Vanilla JS" in this project?**

**A:** JavaScript is a **programming language** that runs in the browser and makes web pages
interactive. It can respond to user actions (clicks, scrolls, keypresses) and modify the page
without reloading.

"**Vanilla JS**" means **pure JavaScript with no external libraries or frameworks**. We did NOT
use jQuery, React, Vue, Angular, or any other library. The term "vanilla" means plain/original.

Benefits of Vanilla JS:
- Faster loading (no library file to download)
- Less complexity
- Better understanding of core concepts
- Sufficient for static websites

---

**Q7. What is the Intersection Observer API? How is it used in this project?**

**A:** The `IntersectionObserver` API is a modern JavaScript API that detects when an element
**enters or exits the viewport** (the visible area of the browser screen).

In this project it is used for:
1. **Scroll-reveal animations:** When a section comes into view → add `.visible` class → 
   element fades/slides in
2. **Counter animations:** When the stats section is visible → start counting from 0 to target

```javascript
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('visible');
    }
  });
});
document.querySelectorAll('.reveal').forEach(el => observer.observe(el));
```

---

**Q8. What are CSS Custom Properties (CSS Variables)?**

**A:** CSS Custom Properties (also called CSS Variables) allow you to **store values that can be
reused throughout the CSS file**. They are defined with `--` prefix inside `:root {}`.

Example from this project:
```css
:root {
  --gold: #C9A84C;          /* Gold accent color */
  --dark: #08080F;          /* Deep dark background */
  --font-serif: 'Playfair Display', serif;
}
```

Usage:
```css
.heading { color: var(--gold); }
body { background: var(--dark); }
```

**Benefits:**
- Change one value → updates everywhere
- Makes theming easy
- Better code maintainability

---

**Q9. What is Responsive Web Design?**

**A:** Responsive Web Design (RWD) means a website that **adapts its layout to different screen
sizes** — mobile phones, tablets, and desktops — using the same HTML file.

**How it's achieved in this project:**
- **CSS Media Queries:** Different styles at different screen widths
  ```css
  @media (max-width: 768px) {
    .feature-grid { grid-template-columns: 1fr; }
  }
  ```
- **CSS Grid & Flexbox:** Automatically re-arrange columns
- **clamp():** Font sizes that scale fluidly between min and max
- **Percentage widths:** Elements resize with the screen

**Breakpoints used:**
- Desktop: > 1024px (full multi-column layout)
- Tablet: 768px - 1024px (2 columns)
- Mobile: < 768px (single column, hamburger menu)

---

**Q10. What is the lightbox feature? How does it work?**

**A:** A **lightbox** is a UI pattern where clicking an image shows it in a **full-screen overlay**
on top of the page without opening a new tab.

In this project:
1. Gallery images have class `gallery-item` and `data-caption="Resort Pool"`
2. JavaScript adds a `click` event listener to each gallery item
3. On click → create a full-screen `<div>` overlay with the image inside
4. Previous/Next arrows let you navigate between photos
5. Clicking outside or pressing `Escape` closes the lightbox
6. The image caption is shown at the bottom

This is entirely built in **Vanilla JavaScript** with no external library.

---

### SECTION B — Project-Specific Questions

---

**Q11. Why did you choose a dark luxury theme for this resort website?**

**A:** A dark luxury theme was chosen because:
- **Psychology:** Dark backgrounds with gold accents create a **premium, high-end feel** — similar
  to luxury brands like Rolex, Rolls Royce, and 5-star hotel chains
- **Visual impact:** Light-colored resort images pop against a dark background
- **Modern trend:** Dark mode websites are popular and easier on the eyes at night
- **Gold color #C9A84C:** The specific gold tone is rich but not garish — it conveys elegance
- **Contrast:** Dark background + bright gold text = high readability and visual hierarchy

---

**Q12. How does the booking price calculator work?**

**A:** The booking page (`booking.html`) has a **live price calculator** that works as follows:

1. User selects a room type (Deluxe ₹4,999 | Family ₹7,999 | Honeymoon ₹9,999 | Villa ₹14,999)
2. User picks check-in and check-out dates → JavaScript calculates number of nights
3. User selects optional add-ons (Breakfast +₹499/day, Spa +₹999, Airport Transfer +₹800)
4. JavaScript listens to all `change` events using `addEventListener`
5. On every change → recalculates: `(room price × nights) + (add-on costs × nights)`
6. Updates the **Price Summary** panel in real-time without reloading the page

This is all done with **client-side JavaScript** — no server needed.

---

**Q13. What is Glassmorphism? Where is it used in this project?**

**A:** **Glassmorphism** is a modern UI design trend that creates a **frosted glass effect** — elements
appear semi-transparent with a blur effect, similar to looking through frosted glass.

**CSS properties used:**
```css
.glass-card {
  background: rgba(255, 255, 255, 0.05);   /* Semi-transparent white */
  backdrop-filter: blur(10px);              /* Blur the background behind */
  -webkit-backdrop-filter: blur(10px);      /* Safari support */
  border: 1px solid rgba(255, 255, 255, 0.1); /* Subtle border */
}
```

**Where used in this project:**
- Feature cards across all pages
- The navbar (gets blur on scroll)
- Info cards on facilities and contact pages
- Booking form sections

---

**Q14. What is Git and why is version control important?**

**A:** **Git** is a **distributed version control system** — it tracks every change made to code files
over time, allowing developers to go back to any previous version.

**Why it's important:**
- **History:** See every change made and when
- **Backup:** Code is safe even if local files are deleted
- **Collaboration:** Multiple developers can work on the same project without conflicts
- **Rollback:** Undo mistakes by going back to a working version
- **Branching:** Try new features without breaking the main code

**In this project:**
```
git init → git add . → git commit → git push → GitHub → Vercel
```

---

**Q15. What is Vercel? How is it different from GitHub?**

**A:**
| | GitHub | Vercel |
|-|--------|--------|
| **Purpose** | Code storage & version control | Website hosting & deployment |
| **Analogy** | A hard drive for code | A server that shows your website to the world |
| **What it stores** | Source code files | Built & running website |
| **URL given** | github.com/balaguru1807/saturn-resort | saturn-resort.vercel.app |

**GitHub** is where you **store and manage code**.  
**Vercel** is where you **deploy and host the website** so people can visit it.

Vercel connects to GitHub — when you push code to GitHub, Vercel **automatically detects the
change, builds, and deploys** the updated website in ~30 seconds.

---

**Q16. What is the purpose of the `.gitignore` file?**

**A:** `.gitignore` tells Git which files and folders to **NOT include** when committing code to GitHub.

In this project it excludes:
- `.DS_Store` — Mac OS system file (not needed in the project)
- `Thumbs.db` — Windows thumbnail cache file
- `.vscode/` — Personal VS Code editor settings
- `node_modules/` — If Node packages are installed, they shouldn't be uploaded (too large)
- `*.log` — Log files generated during development

**Why exclude these?**
- They are not part of the actual project
- They would clutter the GitHub repository
- Some contain personal machine-specific information

---

**Q17. What is the difference between `<div>` and semantic HTML tags?**

**A:**
- `<div>` is a **generic container** with no meaning. Using only divs makes HTML harder to
  understand and is bad for SEO and accessibility.
- **Semantic tags** have **meaningful names** that describe what they contain.

| Semantic Tag | Meaning | Used In Project |
|-------------|---------|----------------|
| `<nav>` | Navigation menu | Navbar |
| `<header>` | Top section | Page header |
| `<section>` | Thematic section | Every content section |
| `<footer>` | Bottom section | Footer |
| `<article>` | Self-contained content | Blog/review cards |
| `<main>` | Main page content | Page body |
| `<form>` | Input form | Booking, Contact |

**Benefits of semantic HTML:**
- Better SEO (search engines understand the page structure)
- Better accessibility (screen readers for visually impaired users)
- Easier code readability and maintenance

---

**Q18. What is a CDN and why are Google Fonts loaded from one?**

**A:** **CDN** stands for **Content Delivery Network**. It is a global network of servers that deliver
files from the server **closest to the user's location**, making loading faster.

Google Fonts uses a CDN:
```html
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display" rel="stylesheet">
```

**Benefits:**
- **Speed:** Fonts load from a server near the user (e.g., user in Chennai → font served from
  Google's Mumbai server)
- **Caching:** If the user visited another site using the same Google Font, it's already cached
  in their browser — loads instantly
- **Reliability:** Google's CDN has 99.99% uptime
- **Free:** Google Fonts are completely free to use

---

**Q19. What is the purpose of `meta` tags in HTML?**

**A:** `<meta>` tags provide **metadata** — information about the page that is not displayed on screen
but used by browsers, search engines, and social media platforms.

Meta tags used in this project:
```html
<!-- Encoding: Support all characters including Tamil text -->
<meta charset="UTF-8">

<!-- Responsive viewport: Disable browser zoom on mobile -->
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<!-- SEO Description: Shown in Google search results under page title -->
<meta name="description" content="The Saturn Resort – A luxury resort in Tamil Nadu...">

<!-- Social Media Preview (Open Graph) -->
<meta property="og:title" content="The Saturn Resort">
<meta property="og:description" content="A Paradise of Luxury & Comfort">
```

---

**Q20. Why were all images AI-generated instead of using real photos?**

**A:** AI image generation was chosen for several reasons:
1. **Copyright-free:** Real resort photos are copyrighted — using them without permission
   is illegal. AI-generated images are original and owned by the creator.
2. **Cost:** Stock photos from sites like Shutterstock cost money. AI generation is free.
3. **Customization:** AI can generate exactly the scene needed (e.g., "infinity pool at night
   with gold lighting") — stock photos may not have the exact composition needed.
4. **Consistency:** All images have a consistent aesthetic (dark luxury, warm gold tones)
   that matches the website's design theme.
5. **Speed:** Generated in seconds instead of searching for hours.

---

### SECTION C — Advanced / Deep Questions

---

**Q21. What is the difference between `position: absolute`, `relative`, `fixed`, and `sticky`?**

**A:**
| Value | Behavior | Used In Project |
|-------|----------|----------------|
| `static` | Default. Follows normal document flow | Most elements |
| `relative` | Positioned relative to its own normal position | Parent containers |
| `absolute` | Removed from flow, positioned relative to nearest `relative` parent | Badges on images, overlays |
| `fixed` | Stays fixed relative to the viewport (doesn't scroll) | Back-to-top button |
| `sticky` | Like relative until it hits a scroll threshold, then acts fixed | Navbar (stays at top) |

---

**Q22. Explain the CSS Box Model.**

**A:** Every HTML element is a box made of 4 layers (from inside to outside):

```
┌─────────────────────────────┐
│           MARGIN            │  ← Space outside the element
│  ┌───────────────────────┐  │
│  │        BORDER         │  │  ← Border line around element
│  │  ┌─────────────────┐  │  │
│  │  │    PADDING      │  │  │  ← Space inside, between content and border
│  │  │  ┌───────────┐  │  │  │
│  │  │  │  CONTENT  │  │  │  │  ← The actual text/image
│  │  │  └───────────┘  │  │  │
│  │  └─────────────────┘  │  │
│  └───────────────────────┘  │
└─────────────────────────────┘
```

In CSS:
```css
.card {
  margin: 20px;    /* outside space */
  border: 1px solid gold;
  padding: 15px;   /* inside space */
  width: 300px;    /* content width */
}
```

---

**Q23. What is Flexbox and CSS Grid? When do you use each?**

**A:**
**Flexbox** — 1-dimensional layout (either row OR column at a time)
- Best for: navigation bars, button groups, centering items, single rows/columns
```css
.navbar { display: flex; align-items: center; justify-content: space-between; }
```

**CSS Grid** — 2-dimensional layout (rows AND columns together)
- Best for: page layouts, card grids, gallery grids, complex 2D arrangements
```css
.cards-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 2rem; }
```

**In this project:**
- Flexbox: Navbar, footer columns, button groups, info rows
- Grid: Room cards, facility cards, gallery, footer 4-column layout

---

**Q24. What is the difference between `localStorage` and `sessionStorage`?**

**A:** Both are ways to store data in the browser without a database.

| | localStorage | sessionStorage |
|-|-------------|----------------|
| **Persistence** | Until manually cleared | Until browser tab is closed |
| **Scope** | All tabs of same origin | Only current tab |
| **Capacity** | ~5-10MB | ~5MB |

*(Note: This project does not use localStorage/sessionStorage, but it's a common viva question.)*

---

**Q25. What is the purpose of `alt` attribute in `<img>` tags?**

**A:** The `alt` (alternative text) attribute serves multiple purposes:
1. **Accessibility:** Screen readers read the alt text aloud to visually impaired users
2. **Fallback:** If the image fails to load, the alt text is displayed instead
3. **SEO:** Search engines index alt text to understand what the image is about
4. **Compliance:** Missing alt text fails WCAG accessibility standards

Example in this project:
```html
<img src="images/pool.png" alt="Saturn Resort infinity pool at night with LED lighting">
```

---

**Q26. How does form validation work in this project?**

**A:** This project uses **client-side JavaScript validation** (not browser's built-in validation):

1. User clicks "Submit" button
2. JavaScript intercepts the form submit with `event.preventDefault()`
3. It loops through all fields with `[required]` attribute
4. Checks if each `field.value.trim()` is empty
5. If empty → highlights field with red border + shows error message
6. If all fields valid → shows success message / modal

```javascript
form.addEventListener('submit', function(e) {
  e.preventDefault();
  let valid = true;
  this.querySelectorAll('[required]').forEach(field => {
    if (!field.value.trim()) {
      valid = false;
      field.style.borderColor = 'red';
    }
  });
  if (valid) { showSuccess(); }
});
```

**Types of validation:**
- **Client-side:** JavaScript in the browser (used here) — fast, no server request
- **Server-side:** Validation on the server — more secure (not used here as no backend)

---

**Q27. What is CORS and why is a local server needed?**

**A:** **CORS** stands for **Cross-Origin Resource Sharing**. It is a browser security feature that
blocks a webpage from requesting resources from a different origin (domain/protocol/port).

When you open an HTML file directly with `file://`, the browser blocks:
- Loading Google Fonts (they come from `https://fonts.googleapis.com`)
- Some JavaScript fetch requests
- Certain CSS imports

**Solution:** Run a local HTTP server with:
```bash
python -m http.server 5500
```
Now the page loads from `http://localhost:5500` — same protocol as Google Fonts → no CORS block.

---

**Q28. What are data attributes (`data-*`) and how are they used?**

**A:** `data-*` attributes allow storing **custom data** directly in HTML elements that can be
read by JavaScript.

**Examples in this project:**
```html
<!-- Counter: stores the target number to count up to -->
<div class="stat" data-count="500">0</div>

<!-- Gallery: stores category for filtering -->
<div class="gallery-item" data-category="pool" data-caption="Infinity Pool">

<!-- Parallax: stores scroll speed multiplier -->
<div class="hero" data-parallax="0.5">
```

**Reading in JavaScript:**
```javascript
const count = element.dataset.count;    // "500"
const category = element.dataset.category;  // "pool"
```

---

**Q29. What is the difference between `em`, `rem`, `px`, `%`, and `vw/vh`?**

**A:**
| Unit | Full Form | Relative To | Best Used For |
|------|-----------|------------|--------------|
| `px` | Pixels | Fixed (absolute) | Borders, shadows |
| `em` | em-height | Parent element font-size | Padding, margins on components |
| `rem` | root em | Root (`<html>`) font-size | Typography (consistent sizing) |
| `%` | Percent | Parent element dimension | Widths, responsive layouts |
| `vw` | viewport width | Browser window width | Full-width sections |
| `vh` | viewport height | Browser window height | Full-screen hero sections |
| `clamp()` | — | Min, preferred, max | Fluid responsive font sizes |

**In this project:**
```css
/* Hero is full-screen height */
.hero { height: 100vh; }

/* Font scales between 1.5rem and 3rem */
h1 { font-size: clamp(1.5rem, 5vw, 3rem); }

/* Card width relative to parent */
.card { width: 100%; }
```

---

**Q30. Why is the website deployed on Vercel instead of a traditional web hosting service?**

**A:**
| | Vercel | Traditional Hosting (cPanel/Hostinger) |
|-|--------|--------------------------------------|
| **Price** | Free for static sites | Paid (₹1,000–₹5,000/year) |
| **Deploy** | Automatic on git push | Manual FTP upload |
| **SSL** | Free, automatic HTTPS | Sometimes paid |
| **CDN** | Built-in global CDN | Usually extra cost |
| **Speed** | Very fast (edge network) | Depends on plan |
| **Downtime** | 99.99% uptime SLA | Varies |
| **Setup** | 2 minutes | Hours of configuration |

**Vercel is the best choice for this project because:**
1. The site is static (HTML/CSS/JS only) — perfect fit for Vercel
2. Zero cost
3. Automatic deployments from GitHub
4. Globally fast CDN
5. Free SSL certificate (HTTPS)

---

## 👨‍💻 Built With

```
HTML5  +  CSS3  +  Vanilla JavaScript  +  Google Fonts
+  Python HTTP Server  +  Git  +  GitHub  +  Vercel
```

> **No frameworks. No libraries. No paid tools.**
> Pure, clean, and fast — just open and run!

---

## 📞 Resort Contact Info (Demo Data)

| | |
|--|--|
| 📍 **Address** | The Saturn Resort, Lakeside Road, Nature Valley, Tamil Nadu – 641001 |
| 📞 **Phone** | +91 98765 43210 |
| ✉️ **Email** | info@saturnresort.in |
| 🌐 **Live Website** | https://saturn-resort.vercel.app |
| 🐙 **GitHub** | https://github.com/balaguru1807/saturn-resort |

---

*© 2024 The Saturn Resort. All rights reserved.*
*Built with ❤️ for unforgettable experiences.*
