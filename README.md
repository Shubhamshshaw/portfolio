# 🚀 Shubham Shaw — Personal Portfolio

> *"Full-stack engineer architecting scalable systems across the .NET universe — 6+ years collapsing complexity into elegant, high-performance solutions."*

[![Live Portfolio](https://img.shields.io/badge/🌐_Live_Portfolio-Visit_Site-00F5FF?style=for-the-badge)](https://shubhamshaw.dev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-9D5CFF?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/shubham-s-9a1a34168)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-FF00FF?style=for-the-badge&logo=github)](https://github.com/Shubhamshshaw)
[![Email](https://img.shields.io/badge/Email-Contact-00FF88?style=for-the-badge&logo=gmail)](mailto:shubhamshaw.dev@gmail.com)

---

## ✨ Overview

A **cinematic, sci-fi-inspired personal portfolio** built with pure HTML, CSS, and JavaScript — no frameworks, no build tools, just handcrafted code that pushes the browser to its limits. Featuring real-time WebGL particle systems, procedural starfields, GSAP-powered entrance animations, and a full cyberpunk aesthetic, this isn't your average portfolio.

Every pixel was intentional. Every animation has a purpose. This is what happens when an engineer builds their own stage.

---

## 🎬 Features at a Glance

| Feature | Description |
|---|---|
| 🌌 **WebGL Particle Universe** | Three.js powered warp particles, orbital rings, and entanglement field lines — all mouse-reactive |
| ⭐ **Procedural Starfield** | Canvas-drawn animated starfield with depth parallax effect |
| 🎥 **Cinematic Video Background** | Dual-layer video compositing with custom blur, saturation, and hue-rotation filters |
| 🖱️ **Custom Cursor System** | Glowing dot + ring cursor with smooth lag and interactive states |
| 🔠 **Glitch Typography** | CSS `clip-path` glitch animation on the hero name — subtle, eerie, perfect |
| 📡 **HUD Overlays** | Sci-fi corner indicators displaying lat/lon coords, system status, and experience metrics |
| 🎞️ **GSAP Entrance Timeline** | Staggered reveal sequence for eyebrow, name, role, and tech stack on page load |
| 📊 **Animated Skill Bars** | Scroll-triggered progress bars with percentage labels |
| 🔢 **Count-Up Stats** | Animated number counters for key career metrics |
| 🧭 **Section Navigation Dots** | Fixed sidebar dots with active-state tracking as you scroll |
| 📜 **Reading Progress Bar** | Gradient progress indicator at the top of the page |
| 🔊 **Audio-Reactive Hint** | Ambient audio toggle with visual feedback |
| 🤖 **Floating Guide Avatar** | Contextual tooltip system tied to a floating 3D avatar |
| 📱 **Fully Responsive** | Adaptive layout from mobile to ultra-wide; respects `prefers-reduced-motion` |
| 📩 **Contact Form** | Live contact form with a 24-hour response promise |

---

## 🛠️ Tech Stack

```
Frontend      →  Vanilla HTML5, CSS3, JavaScript (ES6+)
3D / WebGL    →  Three.js (r128)
Animations    →  GSAP 3 + custom CSS keyframes
Fonts         →  Space Grotesk · Space Mono · Orbitron  (Google Fonts)
Hosting       →  GitHub Pages
Assets        →  AI-generated avatar (Gemini Image)
```

---

## 📁 Project Structure

```
portfolio/
├── index.html                        # Single-file portfolio (all CSS + JS inline)
├── shubham-shaw.jpg                  # Portrait (About section)
├── shubham-shaw-avatar.jpg           # Round avatar
├── shubham-shaw-og.jpg               # Social share image
├── favicon.png
└── ShubhamShaw_Resume.pdf            # Downloadable resume
```

> Everything lives in `index.html` — styles, scripts, and markup, all in one cohesive file. No npm. No webpack. No dependencies to install.

---

## 🚀 Getting Started

### Option 1 — Just Open It

```bash
# Clone the repo
git clone https://github.com/Shubhamshshaw/portfolio.git

# Open in your browser
open index.html
```

That's it. No build step. No `npm install`. It just works.

### Option 2 — Serve Locally (recommended for video/audio)

```bash
# Using Python
python3 -m http.server 8080

# Using Node.js
npx serve .

# Then visit
http://localhost:8080
```

> ⚠️ Browsers block autoplay and some media APIs when opening HTML files directly from disk (`file://`). A local server ensures full functionality including video backgrounds and audio.

---

## 🎨 Design System

The portfolio uses a custom CSS variable palette — dark, neon, cyberpunk:

```css
--void:     #02020D   /* Background black — the void */
--cyan:     #00F5FF   /* Primary accent — electric cyan */
--violet:   #9D5CFF   /* Secondary accent — deep violet */
--magenta:  #FF00FF   /* Tertiary accent — hot magenta */
--green:    #00FF88   /* Status / success — neon green */
--white:    #EEF8FF   /* Body text — cool white */
```

**Typography Trio:**
- `Orbitron` — Display / headings (the sci-fi hero font)
- `Space Grotesk` — Body text (readable, modern)
- `Space Mono` — Labels, tags, nav items (monospace precision)

---

## 📊 Career at a Glance

```
6+  years of engineering experience
4+  companies and roles
35% scalability improvements delivered at Optum
40% manual effort saved at Keka HR
50% turnaround time reduction at Wipro
99% platform uptime maintained
```

### Experience Timeline

| Period | Company | Role |
|---|---|---|
| Nov 2025 — Present | **Optum** | Senior Software Engineer ◈ |
| Sep 2024 — Nov 2025 | **Keka HR** | Software Engineer |
| Aug 2021 — Aug 2024 | **DIATOZ Digital** | Software Development Engineer ★ |
| Nov 2018 — Jan 2020 | **Wipro** | Associate |

---

## 🔬 Featured Projects

### 01 — Vatsalya Circle · Family Elder-Care App *(Founder & Solo Engineer, 2026)*
A free, ad-free Android app for families looking after ageing parents: check-ins that ring like an alarm, missed-check-in alerts to the family, sibling turn-taking, one-tap SOS with location, and an AI-assisted Safety Check for scam calls. English, Hindi, Bengali and Kannada. Live on Google Play in India, the US, the UK, Canada and Australia; launched on Product Hunt on 20 Nov 2026.

- **Mobile:** React Native 0.87 (TypeScript), Android 16, Firebase Phone Auth, FCM push
- **Backend:** Spring Boot 3 / Java 21 on Google Cloud Run (scale-to-zero), Cloud Scheduler jobs with row-level locks
- **Data & AI:** Supabase PostgreSQL with RLS; Gemini voice logging and a rules-plus-model Safety Check
- **Delivery:** GitHub Actions CI/CD, Artifact Registry, Firebase Hosting; website with 40 care guides, structured data and GA4

[Google Play](https://play.google.com/store/apps/details?id=com.vatsalyacircle.app) · [Website](https://vatsalyacircle.web.app/) · [Product Hunt](https://www.producthunt.com/posts/vatsalya-circle) · [YouTube](https://www.youtube.com/@vatsalyacircle)
`React Native · TypeScript · Spring Boot · Java 21 · Cloud Run · Supabase · Firebase · Gemini AI · GitHub Actions`

### 02 — L&T Construction Data Management Suite
Full-stack platform spanning transformer management, HVAC modules, and global masters. Azure-integrated with document workflow automation including PDF merging, ZIP creation, and mobile-ready approvals for engineering, finance, and supply chain teams.
`  .NET Core · Angular · Azure · PDF Automation · REST APIs`

### 03 — Mashreq BCM Risk System
Backend API and database layer for a Business Continuity Management risk platform at a major financial institution. Built for compliance-grade reliability, data integrity, and performance.
`.NET Core · MS SQL · Risk Management · API Design`

### 04 — e2eWorkforce Reporting Automation
Spring Boot APIs built with full TDD practices, wired into GitLab CI/CD pipelines with SonarQube quality gates. Drastically reduced deployment cycle times.
`Java Spring Boot · GitLab CI/CD · SonarQube · TDD`

### 05 — Keka HR Automated Workflow Scheduler
Migrated legacy HR workflows to a microservices architecture. Automated report scheduling, resource allocation, and compliance-compliant image processing — cutting manual reporting time by 40%.
`Microservices · .NET Core · Scheduler · Image Processing · HR Platform`

---

## 🏆 Certifications & Recognition

- 🥇 **Pat on Back Award** — DIATOZ Digital (Feb 2022) — for outstanding process improvement and client delivery
- 🎓 **Post Graduate Diploma in Software Engineering** — Jadavpur University (JU GRD NO 1001256)
- ✅ **SQL Intermediate** — HackerRank (June 2023)
- ✅ **C# Basic** — HackerRank (May 2023)
- ✅ **Problem Solving Basic** — HackerRank (May 2023)
- 🐍 **Advanced & Basic Python** — Brainware University (2021)

---

## ♿ Accessibility

- `prefers-reduced-motion` media query respected — all animations disabled for users who prefer it
- Semantic HTML landmarks throughout (`<nav>`, `<section>`, `<footer>`)
- ARIA labels on interactive elements (mute button, scroll CTA, guide avatar)
- Keyboard-navigable contact form with proper `<label>` associations
- Responsive from 320px to 4K

---

## 📬 Contact

Open to the right conversations — hiring, freelance, or just a good chat about systems design.

| Channel | Details |
|---|---|
| 📧 Email | [shubhamshaw.dev@gmail.com](mailto:shubhamshaw.dev@gmail.com) |
| 📞 Phone | +91-7003994052 |
| 💼 LinkedIn | [linkedin.com/in/shubham-s-9a1a34168](https://www.linkedin.com/in/shubham-s-9a1a34168) |
| 🐙 GitHub | [github.com/Shubhamshshaw](https://github.com/Shubhamshshaw) |
| 🌐 Portfolio | [https://shubhamshaw.dev](https://shubhamshaw.dev) |

**Available for:** Senior SDE · Lead Engineer · Architect roles · Freelance (API design, backend systems, cloud migrations) · Technical consulting & mentorship

---

## 📄 License

This portfolio and its source code are personal work and are not licensed for reuse or redistribution. Feel free to draw inspiration, but please don't clone or redistribute as your own.

---

<div align="center">

**Built with obsessive attention to detail by Shubham Shaw**

*"SYS: ONLINE · UPTIME: 99.5% · SECTOR-7 · OPTUM"*

</div>
