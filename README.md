# Mohammad Shazil Moin

**Full-stack developer building reliable backends and thoughtful interfaces.**

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/overview-dark.svg" /><img src="assets/overview-light.svg" width="100%" alt="Mohammad Shazil Moin — Full-stack developer. Reliable backends. Thoughtful interfaces." /></picture>

[**Portfolio**](https://my-portfolio-three-brown-13.vercel.app/) · [Interactive canvas](https://my-portfolio-three-brown-13.vercel.app/canvas) · [Resume PDF](https://my-portfolio-three-brown-13.vercel.app/shazil-resume.pdf) · [LinkedIn](https://www.linkedin.com/in/shazil81)

I build end-to-end applications with **React and Django**, focusing on reliable APIs, database transactions, background processing, and responsive interfaces. Based in **Patna / Kolkata, India**.

## Selected work

<a href="https://github.com/Shazil81/SprintLens"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/project-sprintlens-dark.svg" /><img src="assets/project-sprintlens-light.svg" width="100%" alt="SprintLens — Developer activity, delivery, and growth in one workspace." /></picture></a>

A **team-delivery workspace** for **tasks, sprints, blockers**, and **two-way reviews**.

[**Live demo**](https://sprintlens-kohl.vercel.app/) · [Source code](https://github.com/Shazil81/SprintLens) · [Case study](https://my-portfolio-three-brown-13.vercel.app/work/sprintlens)

<a href="https://sprintlens-kohl.vercel.app/"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/sprintlens-preview-still.png" /><img src="assets/sprintlens-preview.gif" width="100%" alt="Sprintlens screenshot slideshow showing the application screens" /></picture></a>

<details>
<summary>Architecture and engineering</summary>

- **Role-based access** for administrators, managers, and developers.
- **Celery and Redis** support background jobs; the current deployment schedules reminders through **GitHub Actions**.
- **Delivery analytics**, **audit trails**, and consent-based **Gemini insights**.
- **GitHub activity integration** and authenticated **PDF, CSV, and JSON reports**.

**Stack** — React, TypeScript, Django REST Framework, PostgreSQL, Redis, Celery, Gemini API

</details>

<a href="https://github.com/Shazil81/Railwise"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/project-railwise-dark.svg" /><img src="assets/project-railwise-light.svg" width="100%" alt="Railwise — Thoughtful journeys. Reliable bookings." /></picture></a>

A **railway booking application** with **segment-aware seat allocation**, **verified payments**, and **recoverable cancellations and refunds**.

[**Live demo**](https://railwise-phi.vercel.app/) · [Source code](https://github.com/Shazil81/Railwise) · [Case study](https://my-portfolio-three-brown-13.vercel.app/work/railwise)

<a href="https://railwise-phi.vercel.app/"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/railwise-preview-still.png" /><img src="assets/railwise-preview.gif" width="100%" alt="Railwise screenshot slideshow showing the application screens" /></picture></a>

<details>
<summary>Architecture and engineering</summary>

- **PostgreSQL transaction locks and exclusion constraints** prevent overlapping seat reservations; group bookings allocate atomically. A **local contention benchmark** recorded **1 successful hold and 99 conflicts across 100 attempts using 10 threads**. [Measured scope](https://github.com/Shazil81/Railwise/blob/main/docs/contention-results.json).
- **Ten-minute seat holds**, **signed Razorpay webhooks**, and payment reconciliation recover interrupted test checkouts.
- **Celery and Redis** handle hold expiry, refund reconciliation, and email delivery; hosted background jobs run through a PC-hosted Docker worker.
- **Live inventory updates over SSE**, server-calculated fares, and **PDF tickets**. Timetables and inventory are simulated; tickets are not valid for travel.

**Stack** — React, TypeScript, Django REST Framework, PostgreSQL, Redis, Celery, Razorpay

</details>

<a href="https://github.com/Shazil81/flash-sale-ecommerce"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Shazil81/Shazil81/c6b1172/assets/project-flashsale-dark.svg" /><img src="https://raw.githubusercontent.com/Shazil81/Shazil81/c6b1172/assets/project-flashsale-light.svg" width="100%" alt="FlashSale — Shopping, payments, and delivery — connected." /></picture></a>

A **full-stack ecommerce application** with customer, administrator, and delivery-partner workflows. **Prevents stock overselling** by serializing competing fulfilment transactions with **PostgreSQL row locks**, rechecking stock under the lock, and committing orders and stock deductions atomically.

[**Live demo**](https://flash-sale-ecommerce.vercel.app/) · [Source code](https://github.com/Shazil81/flash-sale-ecommerce) · [Case study](https://my-portfolio-three-brown-13.vercel.app/work/flashsale)

<a href="https://flash-sale-ecommerce.vercel.app/"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/flashsale-preview-still.png" /><img src="assets/flashsale-preview.gif" width="100%" alt="Flashsale screenshot slideshow showing the application screens" /></picture></a>

<details>
<summary>Architecture and engineering</summary>

- **JWT authentication** and separate customer, administrator, and delivery portals.
- **Razorpay test checkout** with **server-side payment verification**.
- **Concurrency-safe stock fulfilment** - locks product rows in a consistent order, rechecks available quantities, and creates orders and deducts stock in one transaction. Insufficient stock after captured payment enters refund recovery.
- **Idempotent payment fulfilment** - repeated verification of an already fulfilled payment returns its existing result without another stock deduction.
- **Redis catalog caching** and cache invalidation after fulfillment.

**Stack** — React, Django REST Framework, PostgreSQL, Redis, Razorpay

</details>

## Skills & toolkit

### Frontend

<img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/html5-original.svg" height="32" width="32" alt="HTML5" title="HTML5" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/css3-original.svg" height="32" width="32" alt="CSS3" title="CSS3" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/javascript-original.svg" height="32" width="32" alt="JavaScript" title="JavaScript" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/Typescript.svg" height="32" width="32" alt="TypeScript" title="TypeScript" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/react-original.svg" height="32" width="32" alt="React" title="React" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/redux.svg" height="32" width="32" alt="Redux" title="Redux" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/bootstrap-original.svg" height="32" width="32" alt="Bootstrap" title="Bootstrap" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/tailwindcss-original.svg" height="32" width="32" alt="Tailwind CSS" title="Tailwind CSS" />

### Backend

<img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/python-original.svg" height="32" width="32" alt="Python" title="Python" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/django.svg" height="32" width="32" alt="Django" title="Django" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/rest.png" height="32" width="32" alt="Django REST Framework" title="Django REST Framework" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/celery.svg" height="32" width="32" alt="Celery" title="Celery" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/java-original.svg" height="32" width="32" alt="Java" title="Java" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/c-original.svg" height="32" width="32" alt="C" title="C" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/rest.png" height="32" width="32" alt="REST APIs" title="REST APIs" />

### Databases & Cache

<img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/postgresql-original.svg" height="32" width="32" alt="PostgreSQL" title="PostgreSQL" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/mysql-original.svg" height="32" width="32" alt="MySQL" title="MySQL" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/redis-original.svg" height="32" width="32" alt="Redis" title="Redis" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/sql.svg" height="32" width="32" alt="SQL" title="SQL" />

### Tools & DevOps

<img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/git-original.svg" height="32" width="32" alt="Git" title="Git" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/github-original.svg" height="32" width="32" alt="GitHub" title="GitHub" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/docker-original.svg" height="32" width="32" alt="Docker" title="Docker" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/vite.svg" height="32" width="32" alt="Vite" title="Vite" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/postman-original.svg" height="32" width="32" alt="Postman" title="Postman" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/docker-original.svg" height="32" width="32" alt="Docker Compose" title="Docker Compose" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/githubactions.svg" height="32" width="32" alt="GitHub Actions" title="GitHub Actions" />

### Integrations

<img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/razorpay.svg" height="32" width="32" alt="Razorpay" title="Razorpay" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/gemini.svg" height="32" width="32" alt="Gemini API" title="Gemini API" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/jwt.svg" height="32" width="32" alt="JWT" title="JWT" />

### Cloud & Deployment

<img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/vercel-original.svg" height="32" width="32" alt="Vercel" title="Vercel" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/render.svg" height="32" width="32" alt="Render" title="Render" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/neon.svg" height="32" width="32" alt="Neon" title="Neon" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/upstash.svg" height="32" width="32" alt="Upstash" title="Upstash" />

## Problem solving

[![Live LeetCode solved count](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fmy-portfolio-three-brown-13.vercel.app%2Fapi%2Fleetcode&query=%24.total&label=LeetCode%20solved&color=873E52&style=for-the-badge&cacheSeconds=3600)](https://leetcode.com/u/Shazil81/)

[![Easy solved](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fmy-portfolio-three-brown-13.vercel.app%2Fapi%2Fleetcode&query=%24.breakdown%5B0%5D.solved&label=Easy&color=5C7057&style=flat-square&cacheSeconds=3600)](https://leetcode.com/u/Shazil81/) [![Medium solved](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fmy-portfolio-three-brown-13.vercel.app%2Fapi%2Fleetcode&query=%24.breakdown%5B1%5D.solved&label=Medium&color=873E52&style=flat-square&cacheSeconds=3600)](https://leetcode.com/u/Shazil81/) [![Hard solved](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fmy-portfolio-three-brown-13.vercel.app%2Fapi%2Fleetcode&query=%24.breakdown%5B2%5D.solved&label=Hard&color=A74141&style=flat-square&cacheSeconds=3600)](https://leetcode.com/u/Shazil81/)

Solved count comes from the same public API as my portfolio Canvas. Cached updates may take about an hour to appear.

## About me

- Based in **Patna / Kolkata, India**.
- **M.Tech, Information Technology (Courseware Engineering)** - Jadavpur University, 2026-2028 - **Pursuing**.
- **B.Tech, Computer Science & Engineering (Data Science)** - Brainware University, 2021-2025.
- **Django Development Intern** - Webguru Infosystems Pvt. Ltd., Kolkata, November 2024-January 2025.
  Gained hands-on Django development experience through guided backend practice, application structure, debugging, and problem solving.
- Problem solving - [LeetCode](https://leetcode.com/u/Shazil81/) / [GeeksforGeeks](https://www.geeksforgeeks.org/profile/msmoin)

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Shazil81/Shazil81/c6b1172/assets/connect-dark.svg" /><img src="https://raw.githubusercontent.com/Shazil81/Shazil81/c6b1172/assets/connect-light.svg" width="100%" alt="Let’s build something. Email Mohammad Shazil Moin." /></picture>

[Email](mailto:mohammadshazilmoin@gmail.com) · [LinkedIn](https://www.linkedin.com/in/shazil81) · [LeetCode](https://leetcode.com/u/Shazil81/) · [GeeksforGeeks](https://www.geeksforgeeks.org/profile/msmoin)
