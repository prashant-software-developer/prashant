# Portfolio (v1, React + Sanity)

> My first portfolio site: a React single-page app with its content (work, skills, testimonials) managed in Sanity.

**Status:** Superseded by [prashantworks.com](https://prashantworks.com) · **Stack:** React, SCSS, Framer Motion, Sanity

## About

A one-page portfolio with animated sections (header, about, work, skills, testimonials, contact). Content lives in a Sanity studio in `backend/`, so projects and skills could be updated without touching code. The contact form sends through EmailJS. The current site is in [prashantworks](https://github.com/prashant-software-developer/prashantworks).

## Tech stack

| Part | Tools |
|---|---|
| `frontend/` | React (Create React App), SCSS, Framer Motion, react-tooltip, EmailJS, Sanity client |
| `backend/` | Sanity Studio (schemas for about, works, skills, experiences, testimonials, brands and blogs) |

## Getting started

```bash
git clone https://github.com/prashant-software-developer/prashant.git
cd prashant/frontend
npm install
cp .env.example .env    # add your Sanity project ID, dataset and a read token
npm start               # http://localhost:3000

# Content studio
cd ../backend
npm install
npm start
```

---

<sub>Built by [Prashant Kumar Singh](https://prashantworks.com) · [GitHub](https://github.com/prashant-software-developer) · [LinkedIn](https://www.linkedin.com/in/prashant-product-engineer)</sub>
