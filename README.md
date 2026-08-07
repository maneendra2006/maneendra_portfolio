# Maddipati NagaSatya Durga Maneendra — Portfolio

A personal portfolio website built with plain **HTML, CSS, and JavaScript** — no frameworks. It showcases my background, skills, projects, internships, and certifications, with a glassmorphism-style UI, an animated entry splash screen, and a working contact form.

- **Live Site:** https://maneendra2006.github.io/maneendra_portfolio/
- **Repository:** https://github.com/maneendra2006/maneendra_portfolio

---

## Overview

The site is a single static page (`index.html`) styled entirely by `style.css`, with all interactivity handled by inline JavaScript at the bottom of the page — there is no separate JS bundle, build step, or framework involved. It's deployed directly via **GitHub Pages**.

---

## How It Works

### Page Flow

```
Visitor lands on the page
 │
 ▼
Splash Screen ("Welcome" + Enter Portfolio button)
 │
 ← Mouse-move listener drives a following light/glow effect
 │
 ← On click: splash fades out, portfolio content fades in
 ▼
Main Portfolio (single-page, section-based navigation)
 │
 ← Sticky glass navbar with active-section highlighting on scroll
 ← IntersectionObserver reveals each section as it enters the viewport
 ← Tabbed panels (e.g. Skills / Education) switch content without reloading
 ▼
Contact Form
 │
 ← On submit: intercepted with JS, data POSTed to a Google Apps Script endpoint
 ← Google Apps Script writes the submission to a connected Google Sheet
 ← A loading overlay is shown while sending, then a success overlay on completion
```

### Section-by-Section Breakdown

| Section | ID | Content |
|---|---|---|
| Home | `#header` | Name, tagline (Generative AI • Cybersecurity • Data Analysis), core tools, CTA buttons |
| About | `#about` | Career summary, tabbed **Skills** / **Education** panels |
| Soft Skills | `#softskills` | Problem Solving, Communication, Critical Thinking, Time Management, Teamwork |
| Projects | `#portfolio` | Project cards with images, descriptions, and links to individual GitHub repos |
| Internships | `#services` | Internship experience at 1Stop.ai and SkillDzire, with downloadable certificates |
| Certifications | `#certifications` | Certification list with downloadable PDF proofs |
| Contact | `#contact` | Contact form (writes to Google Sheets), email, phone, and social links |

### Key JavaScript Behaviors

| Feature | How it's implemented |
|---|---|
| Splash screen → portfolio transition | Opacity/display toggling with a short `setTimeout` for a smooth crossfade |
| Mouse-following glow on splash screen | Tracks `mousemove`, sets `--mouse-x` / `--mouse-y` CSS custom properties |
| Scroll-triggered animations | `IntersectionObserver` adds an `active` class to `.scroll-reveal` elements as they enter view |
| Tabbed content (Skills/Education) | `opentab()` toggles `.active-link` / `.active-tab` classes on click |
| Mobile nav menu | `openmenu()` / `closemenu()` slide the sidebar in/out via inline style changes |
| Active nav-link highlighting | Scroll listener calculates the current section by offset and updates the matching nav link |
| Contact form submission | `fetch()` POSTs form data to a Google Apps Script Web App URL (no page reload) |

---

## Features

- Single-page layout with smooth section navigation
- Animated splash/entry screen with a cursor-reactive glow effect
- Scroll-reveal animations powered by the Intersection Observer API
- Tabbed "About" section (Skills / Education)
- Responsive glassmorphism navbar with a mobile hamburger menu
- Project showcase cards linking out to individual GitHub repositories
- Internship and certification sections with downloadable PDF proofs
- Working contact form that logs submissions to a Google Sheet via Google Apps Script — no backend server required
- Fully static — deployable on any static host (GitHub Pages, Netlify, Vercel, etc.)

---

## Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure and content |
| CSS3 | Styling, glassmorphism effects, responsive layout, animations |
| Vanilla JavaScript | Splash screen logic, tabs, scroll effects, nav highlighting, form handling |
| Font Awesome (CDN) | Icons throughout the site |
| Google Fonts — Inter & Outfit (CDN) | Typography |
| Google Apps Script + Google Sheets | Serverless contact form backend |
| GitHub Pages | Static hosting / deployment |

---

## Project Structure

```
maneendra_portfolio/
│
├── index.html            # Entire site markup, sections, and inline script
├── style.css              # All styling — splash screen, layout, glassmorphism, animations
├── brace_check.js          # Local development/lint helper script
│
└── images/
    ├── user.jpg             # Profile photo
    ├── logo.png              # Site logo
    ├── slw.png                # Project image — Simple List Website
    ├── mobile.png             # Project image — Mobile Pentest Lab
    ├── AuraVault.png           # Project image — AuraVault AI Chatbot
    ├── ipldashboard.png        # Project image — IPL Analytics Dashboard
    ├── ManeendraResume.pdf     # Downloadable resume
    ├── 1 stop ai 2025.pdf      # Internship certificate — 1Stop.ai
    ├── skilldzire.pdf           # Internship certificate — SkillDzire
    ├── java-certificate.pdf     # Certification — Java (Oracle)
    ├── python.pdf                # Certification — Python (Cisco)
    ├── iot.pdf                    # Certification — IoT (NPTEL)
    ├── cybersecurity-certificate.pdf  # Certification — Cybersecurity (Google Cloud)
    ├── sql.pdf                     # Certification — SQL (Oracle/IBM)
    ├── ai.pdf                       # Certification — AI (Coursera)
    └── web.pdf                       # Certification — HTML/CSS/JS (Infosys Springboard)
```

---

## Running Locally

Since this is a fully static site with no build step, you can run it directly:

```bash
git clone https://github.com/maneendra2006/maneendra_portfolio.git
cd maneendra_portfolio
```

Then either:

- Open `index.html` directly in a browser, **or**
- Serve it locally for correct relative-path behavior:

```bash
python -m http.server 8000
```

Then visit **http://localhost:8000**

---

## Deployment

The site is deployed via **GitHub Pages** directly from this repository. To deploy your own copy:

1. Fork or clone the repository
2. Push it to your own GitHub account
3. In the repo settings, go to **Pages** and set the source branch to `main` (root)
4. GitHub will publish the site at `https://<your-username>.github.io/<repo-name>/`

### Setting up the contact form
The form submits to a **Google Apps Script Web App URL** (`scriptURL` in `index.html`), which writes each submission to a connected Google Sheet. To use your own:
1. Create a Google Sheet
2. Go to **Extensions → Apps Script**, add a script that accepts POST requests and appends form data as a new row
3. Deploy it as a Web App and copy the deployment URL
4. Replace `scriptURL` in `index.html` with your own URL

---

## Author

**Maddipati NagaSatya Durga Maneendra**
- GitHub: https://github.com/maneendra2006
- Portfolio: https://maneendra2006.github.io/maneendra_portfolio/
- LinkedIn: https://www.linkedin.com/in/maneendra-maddipati-797746283/
- Email: maddipatimaneendra@gmail.comv
