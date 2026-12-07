# Portfolio Main Page — Design

## Intent & Why
Create the main landing page for the user's newly purchased domain, hosted on **Cloudflare Pages**, to present who they are, their technical expertise, and the real-world systems they have built and deployed.

## Audience & Goals
- **Profile:** 20-year-old Full-Stack Web Developer and Computer Engineering student.
- **Goals:**
  - Give visitors a clear, immediate overview of who they are.
  - Highlight their core technical expertise (Full-Stack Web, Backend & APIs, Automation, Self-Hosting / Infrastructure).
  - Showcase completed and deployed projects with clear descriptions, tech tags, and links (ready to wire up to live URLs / repos).
  - Deploy cleanly to Cloudflare Pages with zero build step.
- **Non-goals:** Multi-page CMS, blog engine, backend server, or heavy frontend frameworks.

## Approaches Considered
1. **Plain HTML, CSS & Vanilla JS (Selected)** — Zero build step, instant Cloudflare Pages deployment, fast load times, easy to edit directly.
2. **Astro** — Good for Markdown-driven blogs/case studies, but adds Node.js build overhead not needed for a single main page.

## Page Structure & Design
- **Aesthetic:** Clean, modern dark-first developer aesthetic (with a light/dark theme toggle), crisp typography, generous spacing, subtle hover states, and responsive layout across desktop and mobile.
- **Sections:**
  1. **Header / Nav:** Name/brand mark, quick anchor links (`About`, `Expertise`, `Projects`, `Contact`), and theme toggle.
  2. **Hero / Overview:** Profile photo, display name, headline, short intro (20-year-old Computer Engineering student & Full-Stack Web Developer), and primary CTAs (`View Projects`, `Contact on Telegram`).
  3. **About:** Concise background covering full-stack development, Computer Engineering studies, and hands-on infrastructure experience.
  4. **Expertise:** Grouped skill cards (Frontend, Backend & APIs, Automation & Tooling, Self-Hosting & Homelab).
  5. **Completed & Deployed Projects:** 5 featured project cards with status badges (`Deployed` / `Active`), descriptions, tech stack tags, and placeholder `Live` / `Source` links:
     - Photo & Video Gallery Hosting System
     - Note-Taking App
     - n8n Automations
     - Sewing Supply Store — Full Backend
     - Personal Homelab
  6. **Contact & Footer:** Primary Telegram contact button (`https://t.me/yourusername`), plus Email, GitHub, and LinkedIn placeholders.

## Files
- `index.html` — Semantic HTML structure and content.
- `styles.css` — Responsive styling, CSS variables for dark/light themes, clean layout.
- `main.js` — Theme toggle (with `localStorage` persistence), smooth scroll / active nav state, and copy-email interaction.
- `README.md` — Quick instructions for customizing placeholders and deploying to Cloudflare Pages with a custom domain.

## Open Placeholders (Easy to Edit)
- Display name, domain name, email address, GitHub/LinkedIn URLs, and live/repo URLs for each project (clearly marked in `index.html`).
