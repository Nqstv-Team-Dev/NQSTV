# NQSTV — Company Portfolio Website

A professional company portfolio website for **NQSTV**, a design, construction, planning, and consultancy services firm based in Liliw, Laguna, Philippines. The site showcases the company's services, projects, and team while providing seamless ways for clients to connect and enroll.

---

## Features

- **Service Showcase** — Highlights NQSTV's core offerings across design, construction, planning, and consultancy.
- **Project Portfolio** — Carousel-based gallery of major and minor projects with images, glow effects, and drag/swipe navigation.
- **Team Page** — Staff profiles presented in an interactive card carousel.
- **Enrollment System** — EmailJS-powered enrollment form with applicant auto-reply and admin notification emails.
- **Live Support Chat** — Integrated Crisp chat widget with AI/human handoff for real-time client assistance.
- **Site Search** — Full-site search with spell suggestion ("Did you mean: ...") across all HTML pages.
- **Cookie Consent Banner** — GDPR-friendly consent prompt stored via localStorage.
- **Open Graph Meta Tags** — Optimized social sharing previews for Facebook, LinkedIn, and more.
- **Responsive Design** — Mobile-first layout with smooth animations and carousel interactions across all screen sizes.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS (custom properties), Vanilla JavaScript |
| Email Service | EmailJS |
| Live Chat | Crisp |
| Hosting | GitHub Pages |
| Domain | [www.nqstv.net](https://www.nqstv.net) (GoDaddy) |
| Version Control | Git / GitHub |
| Performance | Cache-Control headers, GPU-composited animations, 30fps cap for low-end devices |

---

## Performance

Lighthouse audit scores:
                                                      
| Metric | Score |
|---|---|
| Performance | 99 |
| Accessibility | 92 |
| Best Practices | 100 |
| SEO | 91 |

Lighthouse score from Inspect Element:                               
| Metric | Score |
|---|---|
| Performance | 47 |
| Accessibility | 90 |
| Best Practices | 96 |
| SEO | 100|
---

## Project Structure

```
nqstv-website/
├── index.html          # Landing page
├── services.html       # Services overview
├── projects.html       # Project portfolio
├── team.html           # Team profiles
├── mission.html        # Mission & Vision
├── enroll.html         # Enrollment / Contact
├── css/
│   └── theme.css       # Centralized theme variables and styles
├── js/                 # Page scripts and utilities
├── assets/             # Images, videos, and media
└── sitemap.xml         # For search engine indexing
```

---

## Getting Started

Open `index.html` in your browser, or serve via any static file server.

---

## Deployment

The site is deployed via **GitHub Pages** and served under the custom domain `www.nqstv.net`. DNS is configured through GoDaddy with GitHub's Pages CNAME settings.

---

## Contact & Support

For inquiries, use the **Enroll Now** form on the site or reach us through the **live chat** widget available on every page.

> Built and maintained by the IT Department — NQSTV OJT Team.
