# Canadian Association of Midwives Redesign

This project is an independent portfolio redesign concept for the Canadian Association of Midwives (CAM), built with React and Vite, featuring a polished modern UI, responsive layouts, and a content structure built around public information, programs, news, jobs, and member access. The site is optimized for both desktop and mobile, with careful attention to visual hierarchy, smooth interactions, and a professional nonprofit-style presentation. The application is structured using reusable React components for maintainability and scalability.

👉 **[View the live demo](https://kyla-zeit.github.io/canadian-midwives/)**

> **Portfolio concept:** This repository is not affiliated with, endorsed by, or maintained by the Canadian Association of Midwives. It is a front-end redesign prototype created for portfolio demonstration, and its content is not an official or current CAM publication. Member login, jobs, events, and contact pages are front-end demonstrations with no backend behind them.

---

## 🚀 Features

- Fully responsive layout (mobile, tablet, desktop)
- Component-based React architecture
- Smooth section and card animations
- Modern, polished nonprofit-style design
- Reusable page hero, CTA, header, and footer components
- GitHub Pages deployment via GitHub Actions
- Clean separation of layout, styling, assets, and logic

---

## 📦 Project Structure

```text
src/
├── assets/
│   ├── cam-logo.png
│   ├── hero-hands.jpg
│   ├── care-pregnant.jpg
│   ├── global-care.jpg
│   ├── indigenous-midwifery.jpg
│   ├── learning.jpg
│   └── become-midwife.jpg
├── components/
│   ├── PageHero.tsx
│   ├── Reveal.tsx
│   ├── SiteFooter.tsx
│   └── SiteHeader.tsx
├── routes/
│   ├── AboutPage.tsx
│   ├── BecomeMidwifePage.tsx
│   ├── ContactPage.tsx
│   ├── EventsPage.tsx
│   ├── HomePage.tsx
│   ├── JobsPage.tsx
│   ├── MemberLoginPage.tsx
│   ├── MidwiferyCarePage.tsx
│   ├── NewsPage.tsx
│   ├── ProgramsPage.tsx
│   └── ResourcesPage.tsx
├── App.tsx
├── main.tsx
└── styles.css
```
---

## 🛠️ Tech Stack
- React
- Vite 
- HTML5
- CSS3
- Framer Motion

---

## 🛠️ Run locally

```bash
git clone https://github.com/Kyla-Zeit/canadian-midwives.git
cd canadian-midwives
npm install
npm run dev
```

Then open the local URL Vite prints, normally `http://localhost:5173`. Note that `vite.config.ts` sets the base path to `/canadian-midwives/` for GitHub Pages.

## 🌐 Deployment

Deployed to **GitHub Pages** by `.github/workflows/deploy.yml` on every push to `main`.
Access it here → https://kyla-zeit.github.io/canadian-midwives/

## Licence

No licence file is included, so no licence to reuse this code is granted.
