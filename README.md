# Safia Bibi — Software, Flutter & AI Developer Portfolio

A modern, responsive, SEO-engineered personal portfolio website built for **Safia Bibi**, showcasing cross-platform Flutter mobile applications, SEO-optimized business websites, and AI-powered automation solutions.

- **Live Website:** [https://safiabibiportfolio.site/](https://safiabibiportfolio.site/)
- **Location:** Mailsi / Multan, Punjab, Pakistan
- **Email:** [safia34740@gmail.com](mailto:safia34740@gmail.com)
- **GitHub:** [github.com/safiadeveloper](https://github.com/safiadeveloper)
- **LinkedIn:** [linkedin.com/in/safia-developer](https://www.linkedin.com/in/safia-developer)

---

## Portfolio Video Preview

Watch the interactive hero introduction video featured on the portfolio (`safia.webm`):

[![Safia Bibi Portfolio Video Preview](images/og-cover.jpg)](https://safiabibiportfolio.site/safia.webm)

> **Direct Video File:** [`safia.webm`](./safia.webm) — Click the preview banner above to watch the live portfolio introduction video.

---

## Portfolio Screenshots

| Desktop Hero & Bento View |  Social & Open Graph Preview |
| :---: | :---: | :---: |
| <img width="950" height="419" alt="image" src="https://github.com/user-attachments/assets/a42ce57c-9e5b-43f5-b7b9-2d637910332e" />
 | <img width="950" height="410" alt="image" src="https://github.com/user-attachments/assets/94bd80b5-4c9f-4d56-8287-072c4980de69" />
 |
| Full-width editorial layout with gradient hero, live status badge, and Bento skills grid. | Mobile-first responsive layout with collapsible drawer and touch-friendly cards. | 1200x630px Open Graph & Twitter card banner (`images/og-cover.jpg`). |

*(Note: Apne portfolio ke desktop aur mobile screenshots ko `images/portfolio-desktop.png` aur `images/portfolio-mobile.png` ke naam se save kar lein taake GitHub par yeh table automatically render ho jaye.)*

---

## Table of Contents

- [Portfolio Video Preview](#portfolio-video-preview)
- [Portfolio Screenshots](#portfolio-screenshots)
- [Overview & Design Philosophy](#overview--design-philosophy)
- [Key Features](#key-features)
- [Page Architecture & Sections](#page-architecture--sections)
- [Featured Projects Listed](#featured-projects-listed)
- [SEO & Structured Data (JSON-LD)](#seo--structured-data-json-ld)
- [Tech Stack](#tech-stack)
- [Project Folder & Asset Checklist](#project-folder--asset-checklist)
- [Local Development & Deployment](#local-development--deployment)
- [Pre-Launch Maintenance Notes](#pre-launch-maintenance-notes)

---

## Overview & Design Philosophy

This portfolio is crafted with a clean **white and deep rose-pink (`#a3124f` / `#5b0a2d`) aesthetic**, expressive editorial typography, and lightweight vanilla web standards for fast load times, accessibility, and strong search engine visibility.

- **Typography Pairing:** Combines `Syne` (bold geometric headings), `Plus Jakarta Sans` (clean UI & body copy), and `Instrument Serif` (italic accent highlights).
- **Responsive Mobile-First Layout:** Tailored breakpoints (`960px`, `900px`, `820px`, `760px`, `600px`, `520px`, `360px`) with a collapsible mobile navigation drawer, adaptive grids, and touch-friendly controls.
- **Motion & Accessibility:** Includes scroll-reveal animations (`.rv`), floating badges, continuous marquees, and `@media (prefers-reduced-motion: reduce)` support.

---

## Key Features

- **Interactive Hero Video Stage:** Renders `safia.webm` with dual-canvas layering, pink neon glow drop-shadows, fallback avatar initials, and toggleable captions.
- **Live Availability Indicator:** Real-time pulsing status badge inside the fixed glassmorphic header (`backdrop-filter: blur(16px)`).
- **Bento-Style Skills Grid:** Structured 4-column Bento layout highlighting core engineering domains, project metrics, and visual skill proficiency bars.
- **Interactive Resume / CV Card:** Embedded digital CV with education, technical experience, core competencies, and quick action buttons.
- **Infinite Testimonials Marquee:** Smooth horizontal scrolling review track that pauses on hover.
- **Native Accordion FAQ:** Zero-dependency expandable FAQs built with semantic `<details>` and `<summary>` elements.
- **Direct Contact & Floating Utilities:** Contact form alongside quick-connect cards, floating call shortcut, and scroll-to-top button.

---

## Page Architecture & Sections

1. **Header & Navigation (`<header>`):** Fixed translucent navbar with brand logo, section anchor links, live status indicator, and mobile hamburger toggle.
2. **Hero Section (`.hero`):** Availability badge, gradient headline, animated role subtitle, primary/secondary CTAs, tech pills, and interactive video/canvas showcase.
3. **Skills & Services Marquee (`.mq`):** Angled full-width continuous ticker highlighting services and core technologies.
4. **About & Career Timeline (`.about`, `.tl`):** Personal introduction, key delivery stats (`20+` projects), and chronological academic/professional milestones.
5. **Skills Bento Grid (`.bento`):** Categorized cards covering Mobile Development, Web & SEO, AI & Automation, Databases/Backend, and Network/CCTV Configuration.
6. **Featured Projects (`.pg`):** 3-column responsive card grid with hover elevation, gradient border masks, tech tags, and live/repository links.
7. **Curriculum Vitae (`.cv`):** Two-column structured resume layout with gradient header banner.
8. **Client Testimonials (`.tk`):** Auto-scrolling review cards from international and local clients.
9. **Frequently Asked Questions (`details`):** Expandable Q&A covering services, tech stack, hiring availability, and delivered work.
10. **Contact & Footer (`.contact`, `<footer>`):** Gradient contact info panel, interactive inquiry form, and copyright footer.

---

## Featured Projects Listed

| # | Project Name | Category | Summary |
| :--- | :--- | :--- | :--- |
| 01 | **AI-Leads-Hunter** | AI & Automation | AI-driven lead generation tool built in Python to automate prospect discovery and extraction. |
| 02 | **Audio Live Streaming App** | Mobile (Flutter) | Real-time audio streaming and interactive voice chat room application built with Flutter and Supabase. |
| 03 | **BarCode Studio App** | Mobile (Flutter) | Cross-platform Flutter utility for generating, scanning, and managing 1D/2D barcodes and QR codes. |
| 04 | **AI Voice Translator** | AI & Speech | Speech-to-text and real-time voice translation tool powered by Python and Google APIs. |
| 05 | **BizWebSolutions.us** | Web & Local SEO | Responsive agency website offering web development, Google Business Profile optimization, and SEO services. |
| 06 | **DocFlow Collaboration System** | Full-Stack Web | Document collaboration and multi-stage approval workflow system built with Python (Flask), Node.js, Socket.io, and MySQL. |
| 07 | **World Unit Converter** | Mobile (Android) | Multi-category unit conversion mobile application engineered for fast everyday calculations. |
| 08 | **AB Builders Marketplace** | Web Platform | Responsive contractor and construction services web platform for AB Builders and Contractors. |
| 09 | **London Carpet Cleaners** | Local SEO Web | Local SEO-focused business website with service pages and booking inquiry integration. |

---

## SEO & Structured Data (JSON-LD)

- **Meta & Social Tags:** Canonical URL, `hreflang="en"`, `robots` directives (`max-image-preview:large`), Open Graph (`og:type="profile"`), and Twitter `summary_large_image` cards.
- **Schema.org `@graph`:** `WebSite`, `ProfilePage`, and `Person` entities linked to `https://safiabibiportfolio.site/`.
- **Rich Result Schemas:** `VideoObject` (`safia.webm`), `FAQPage`, and `ItemList` indexing all 9 featured `CreativeWork` projects.

---

## Tech Stack

- **Frontend:** HTML5, Modern CSS3 (Custom Properties, Grid, Flexbox, `backdrop-filter`, CSS Animations)
- **Fonts:** Google Fonts (`Syne`, `Plus Jakarta Sans`, `Instrument Serif`)
- **Structured Data:** Schema.org JSON-LD
- **Hosting & Edge:** Compatible with Hostinger, Cloudflare Pages, GitHub Pages, or any static web server

---

## Project Folder & Asset Checklist

```text
portfolio/
├── index.html                  # Main portfolio HTML document
├── sitemap.xml                 # XML sitemap referenced in <head>
├── safia.webm                  # Hero introduction video
├── README.md                   # Project documentation
└── images/
    ├── favicon.png             # Browser tab icon
    ├── og-cover.jpg            # Open Graph & Twitter social preview image
    ├── portfolio-desktop.png   # Desktop view screenshot for README
    └── portfolio-mobile.png    # Mobile view screenshot for README
