# Voxley Media — AI Agency Website

**A custom-coded, glassmorphic marketing and lead-generation website for an AI automation agency.**

> 🔒 **Source code is private.** This repository is a showcase of the project.
>
> 🌐 **Live:** [www.voxleymedia.com](https://www.voxleymedia.com)

![Voxley Media homepage hero](screenshots/01-home-hero.jpg)

---

## Overview

Voxley Media is an AI services agency that builds voice receptionists, chatbots and workflow automation for small businesses: trades, clinics, real estate and hospitality, in Pakistan, the US, the UK and the Gulf. This website is the agency's main sales tool. It is built from scratch (no website builder) to look like a serious AI provider and to turn visitors into booked calls, WhatsApp conversations or form leads.

The build follows a written product spec: a PRD, a fixed design system, a phased service roadmap, build rules and a running architecture log.

## Key features

- **One clear promise above the fold.** "AI that answers, books & follows up", with a rotating channel line (every call, every chat, every DM), a live website-chat demo that books an appointment, and a "Hear a live demo" button for the voice receptionist.
- **Proof before pitch.** A trust bar and problem statistics (unanswered calls, revenue lost per missed lead) sit within the first two scrolls.
- **10 launch services, all data-driven.** The services hub and service cards are generated from one typed `services` data file covering **25 services**: 10 live and 15 on the roadmap. Each has a pitch, deliverables, category and phase. The services hub has category filters (Automation, Conversational AI / Voice, Marketing, Sales, Data).
- **Interactive "Missed Call → Instant Reply" demo.** A step-by-step animation of a missed call triggering an automatic SMS/WhatsApp reply and a captured lead.
- **How it works, client wins, FAQ accordion and CTA bands.** These are reusable section components shared across pages.
- **Public roadmap page** (`/coming-soon`). Upcoming services are grouped by phase, each with a "Notify me" waitlist capture.
- **Contact page** with a booking-calendar panel and a lead form (name, business, phone/WhatsApp, service of interest, message).
- **Multiple conversion paths:** "Book a Free Call" buttons, a floating WhatsApp/chat button and forms all feed the same lead pipeline.
- **Express + MongoDB backend.** REST endpoints `POST /api/contact` and `POST /api/waitlist` store `Lead` and `WaitlistEntry` documents (Mongoose). A hook is ready to forward new leads to n8n automation webhooks.
- **Fixed design system.** A five-colour navy and ice-blue palette, frosted-glass panels over gradient backdrops, glossy CTAs and subtle Framer Motion fade/slide animations. The site is fully responsive.
- **Full site map:** Home, Services hub, per-service pages, About, Case Studies, Coming Soon, Contact, Thank You, Privacy Policy and Terms of Service.

## Tech stack

![Next.js](https://img.shields.io/badge/Next.js_16-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?logo=tailwindcss&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?logo=framer&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express_5-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB_+_Mongoose-47A248?logo=mongodb&logoColor=white)

| Layer | Technology |
|---|---|
| Frontend | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4, Framer Motion, Lucide icons |
| Backend | Node.js, Express 5, TypeScript, Mongoose, CORS, dotenv |
| Database | MongoDB (leads and waitlist entries) |
| Integrations (planned) | n8n webhooks, Cal.com booking embed, GA4 + Microsoft Clarity events |
| Hosting (planned) | Vercel (frontend), Railway (backend) |

## Screenshots

| | |
|---|---|
| **Homepage hero with live chat demo** | **Mobile** |
| ![Hero](screenshots/01-home-hero.jpg) | ![Mobile](screenshots/06-mobile.jpg) |
| **Five systems: services section** | **Case studies: real pilot results** |
| ![Services](screenshots/02-services.jpg) | ![Case studies](screenshots/04-case-studies.jpg) |
| **About** | |
| ![About](screenshots/05-about.jpg) | |

<details>
<summary><b>Full homepage</b> (services, how it works, pilot results, integrations, roadmap, CTA)</summary>

![Full homepage](screenshots/03-home-full.jpg)

</details>

## Architecture

```
frontend/  (Next.js App Router)
  app/                    pages: /, /services, /services/[slug], /about, /case-studies,
                          /coming-soon, /contact, /thank-you, legal pages
  components/glass/       GlassNav, GlassPanel (glassmorphism primitives)
  components/sections/    Hero, TrustBar, ProblemStats, ServicesGrid, HowItWorks,
                          LiveDemo, CaseStudiesTeaser, ComingSoonStrip, FAQ, CTABand ...
  data/services.ts        single source of truth for all 25 services
  data/siteConfig.ts      site-wide settings

backend/   (Express + MongoDB)
  src/routes/contact.ts   POST /api/contact  -> Lead
  src/routes/waitlist.ts  POST /api/waitlist -> WaitlistEntry
  src/models/             Mongoose schemas
  /health                 health check
```

**Flow:** visitor → CTA (book call / WhatsApp / form) → frontend `fetch` to the Express API → lead saved in MongoDB → (planned) n8n webhook for instant follow-up and CRM sync.

## Status

✅ **Live** at [www.voxleymedia.com](https://www.voxleymedia.com). New services are added from the public roadmap as they launch.

---

<sub>Built for Voxley Media. Screenshots were taken from the live site.</sub>
