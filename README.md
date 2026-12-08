# Web Dev I Lab Assignment 3 — Responsive Personal Portfolio

A one-page responsive portfolio for **Aditya Kumar** (B.Tech, K.R. Mangalam University). This version upgrades the Lab 2 portfolio with advanced CSS: **Flexbox**, **CSS Grid**, **mobile-first media queries**, **relative units**, **transitions**, **transforms**, and **keyframe animations**.

## Files

```text
portfolio-project-assignment-3/
├── index.html
├── style.css
├── README.md
└── images/
    ├── profile.svg
    ├── project-restaurant.svg
    ├── project-portfolio.svg
    └── project-quiz.svg
```

## Sections

- Header with Flexbox logo + navigation
- Hero with Flexbox text/image layout
- About with Grid layout
- Skills displayed as Grid cards
- Projects displayed as Grid cards
- Contact section with form and contact details
- Footer with copyright, quick navigation, and social links

## How to View

1. Open `index.html` in a modern browser.
2. Keep `index.html`, `style.css`, and the `images/` folder together.
3. For responsive testing, open DevTools and toggle the device toolbar.

Optional local server:

```bash
cd portfolio-project-assignment-3
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Responsive Behaviour / Breakpoints Tested

Mobile-first CSS was used. Layouts stack by default and expand at these breakpoints:

| Breakpoint | Tested Width | Layout Change |
| --- | --- | --- |
| Base | 375 px | Single-column hero, skills, projects, and contact form |
| `36em` | 576 px | Header becomes horizontal; skills become 2 columns |
| `48em` | 768 px | Hero becomes text-left/image-right; about, projects, contact become multi-column |
| `64em` | 1024 px | Skills become 4 columns; projects become 3 columns |

Tested at **375 px, 768 px, 1024 px, and 1440 px**.

## Assignment Checklist

- [x] Flexbox used in the header and hero.
- [x] CSS Grid used for About, Skills, Projects, and Contact layouts.
- [x] Skills and projects are displayed as cards.
- [x] Mobile-first media queries for mobile, tablet, and desktop.
- [x] Relative units used: `rem`, `em`, `%`, `vw`, and `vh`.
- [x] Google Font (Poppins) with a clear typography hierarchy.
- [x] Consistent 2–3 colour theme with a highlight accent.
- [x] “Full Stack Developer” uses a colour-changing keyframe animation.
- [x] Hover effects and smooth transitions on nav links, buttons, cards, and links.
- [x] Fade-up entrance animation on sections.
- [x] Fixed “Back to Top” button and sticky header.
- [x] Contact form with name, email, and message fields.
- [x] Footer with copyright, quick links, and social links.
- [x] Clean, commented CSS with `prefers-reduced-motion` support.
- [x] No inline or internal CSS — all styling is in `style.css`.

## GitHub Link

Add the submitted repository link here after pushing:

```text
https://github.com/<your-username>/<repository-name>
```
