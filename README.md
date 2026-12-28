# MainCrafts Landing Page

<!-- live-demo:start -->
[![Live Demo](https://img.shields.io/badge/LIVE_DEMO-Open_App-087F6D?style=for-the-badge)](https://kalyan870.github.io/maincrafts-landing/)

🌐 **Live App:** [https://kalyan870.github.io/maincrafts-landing/](https://kalyan870.github.io/maincrafts-landing/)

<!-- live-demo:end -->


[![GitHub repository](https://img.shields.io/static/v1?label=GitHub&message=kalyan870%2Fmaincrafts-landing&color=181717&style=flat-square&logo=github)](https://github.com/kalyan870/maincrafts-landing) [![Primary language](https://img.shields.io/badge/Primary%20language-HTML-2563eb?style=flat-square)](https://github.com/kalyan870/maincrafts-landing) [![Hosted preview](https://img.shields.io/badge/Hosted%20preview-Open-2ea44f?style=flat-square)](https://kalyan870.github.io/maincrafts-landing/)

<p align="center"><strong>A responsive single-page landing site created for the MainCrafts internship Task 1.</strong></p>

<p align="center">HTML · CSS · JavaScript · Vite</p>

## Live demo


![Live screenshot of MainCrafts Landing Page](docs/screenshots/live-preview.png)

[Open the live app →](https://kalyan870.github.io/maincrafts-landing/)

[Open MainCrafts landing-page demo](https://kalyan870.github.io/maincrafts-landing/)

This is a static internship exercise. Placeholder company statistics, contact details, and social links are sample content; its contact form is not connected to a service.

## Project overview

This repository contains a static landing-page experience with its page markup, styling, JavaScript interactions, and Vite configuration. It is a frontend exercise; there is no application server or database in this repository.

## Architecture

![maincrafts-landing architecture map](docs/images/maincrafts-landing-architecture.png)

[Architecture notes](docs/architecture.md) · [Editable SVG](docs/images/maincrafts-landing-architecture.svg)


```mermaid
flowchart LR
  B[Browser] --> H[index.html]
  H --> C[style.css]
  H --> J[main.js]
  H --> A[Local assets and external fonts/icons]
```

## Run locally

```bash
npm install
npm run dev
```

Open the local URL printed by Vite. Create a production bundle with `npm run build`; preview that bundle with `npm run preview`.

## Project structure

- `index.html` — landing page
- `style.css` — responsive layout and styling
- `main.js` — interactive behavior
- `public/` — icon assets
- `vercel.json` — static deployment configuration

## Scope

The page contains placeholder social links. Replace them with verified profile URLs before presenting the site as a personal or company landing page.
