<picture><source media="(prefers-color-scheme: dark)" srcset="assets/overview-dark.svg" /><img src="assets/overview-light.svg" width="100%" alt="Mohammad Shazil Moin — Full-stack developer. Reliable backends. Thoughtful interfaces." /></picture>

[**Portfolio**](https://my-portfolio-three-brown-13.vercel.app/) · [Interactive canvas](https://my-portfolio-three-brown-13.vercel.app/canvas) · [Resume PDF](https://my-portfolio-three-brown-13.vercel.app/shazil-resume.pdf) · [LinkedIn](https://www.linkedin.com/in/shazil81)

I build end-to-end applications with **React and Django**, focusing on reliable APIs, database transactions, background processing, and responsive interfaces. Based in **Patna, India**.

## Selected work

<a href="https://github.com/Shazil81/SprintLens"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/project-sprintlens-dark.svg" /><img src="assets/project-sprintlens-light.svg" width="100%" alt="SprintLens — Developer activity, delivery, and growth in one workspace." /></picture></a>

A **team-delivery workspace** for **tasks, sprints, blockers**, and **two-way reviews**.

[**Live demo**](https://sprintlens-kohl.vercel.app/) · [Source code](https://github.com/Shazil81/SprintLens) · [Case study](https://my-portfolio-three-brown-13.vercel.app/work/sprintlens)

<a href="https://sprintlens-kohl.vercel.app/"><img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/work/sprintlens-2-cropped.webp" width="100%" alt="SprintLens application screenshot" /></a>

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

<a href="https://railwise-phi.vercel.app/"><img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/work/railwise-home.jpg" width="100%" alt="Railwise application screenshot" /></a>

<details>
<summary>Architecture and engineering</summary>

- **PostgreSQL transaction locks and exclusion constraints** prevent overlapping seat reservations; group bookings allocate atomically.
- **Ten-minute seat holds**, **signed Razorpay webhooks**, and payment reconciliation recover interrupted test checkouts.
- **Celery and Redis** handle hold expiry, refund reconciliation, and email delivery; hosted background jobs run through a PC-hosted Docker worker.
- **Live inventory updates over SSE**, server-calculated fares, and **PDF tickets**. Timetables and inventory are simulated; tickets are not valid for travel.

**Stack** — React, TypeScript, Django REST Framework, PostgreSQL, Redis, Celery, Razorpay

</details>

<a href="https://github.com/Shazil81/flash-sale-ecommerce"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/project-flashsale-dark.svg" /><img src="assets/project-flashsale-light.svg" width="100%" alt="FlashSale — Shopping, payments, and delivery — connected." /></picture></a>

A **full-stack ecommerce application** with **customer, administrator, and delivery-partner workflows**.

[**Live demo**](https://flash-sale-ecommerce.vercel.app/) · [Source code](https://github.com/Shazil81/flash-sale-ecommerce) · [Case study](https://my-portfolio-three-brown-13.vercel.app/work/flashsale)

<a href="https://flash-sale-ecommerce.vercel.app/"><img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/work/flashsale-1-cropped.webp" width="100%" alt="FlashSale application screenshot" /></a>

<details>
<summary>Architecture and engineering</summary>

- **JWT authentication** and separate customer, administrator, and delivery portals.
- **Razorpay test checkout** with **server-side payment verification**.
- **PostgreSQL transaction locking** and **atomic fulfillment**.
- **Redis catalog caching** and cache invalidation after fulfillment.

**Stack** — React, Django REST Framework, PostgreSQL, Redis, Razorpay

</details>

## Skills & toolkit

### Frontend

<img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/html5-original.svg" height="32" width="32" alt="HTML5" title="HTML5" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/css3-original.svg" height="32" width="32" alt="CSS3" title="CSS3" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/javascript-original.svg" height="32" width="32" alt="JavaScript" title="JavaScript" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/Typescript.svg" height="32" width="32" alt="TypeScript" title="TypeScript" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/react-original.svg" height="32" width="32" alt="React" title="React" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/redux.svg" height="32" width="32" alt="Redux" title="Redux" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/bootstrap-original.svg" height="32" width="32" alt="Bootstrap" title="Bootstrap" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/tailwindcss-original.svg" height="32" width="32" alt="Tailwind CSS" title="Tailwind CSS" />

HTML5, CSS3, JavaScript, TypeScript, React, Redux, Bootstrap, Tailwind CSS

### Backend

<img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/python-original.svg" height="32" width="32" alt="Python" title="Python" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/django.svg" height="32" width="32" alt="Django" title="Django" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/rest.png" height="32" width="32" alt="Django REST Framework" title="Django REST Framework" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/celery.svg" height="32" width="32" alt="Celery" title="Celery" />

Python, Django, Django REST Framework, Celery

### Databases & Cache

<img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/postgresql-original.svg" height="32" width="32" alt="PostgreSQL" title="PostgreSQL" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/mysql-original.svg" height="32" width="32" alt="MySQL" title="MySQL" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/redis-original.svg" height="32" width="32" alt="Redis" title="Redis" />

PostgreSQL, MySQL, Redis

### Tools & DevOps

<img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/git-original.svg" height="32" width="32" alt="Git" title="Git" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/github-original.svg" height="32" width="32" alt="GitHub" title="GitHub" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/docker-original.svg" height="32" width="32" alt="Docker" title="Docker" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/kubernetes.svg" height="32" width="32" alt="Kubernetes" title="Kubernetes" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/vite.svg" height="32" width="32" alt="Vite" title="Vite" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/postman-original.svg" height="32" width="32" alt="Postman" title="Postman" />

Git, GitHub, Docker, Kubernetes, Vite, Postman

### Integrations

<img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/razorpay.svg" height="32" width="32" alt="Razorpay" title="Razorpay" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/gemini.svg" height="32" width="32" alt="Gemini API" title="Gemini API" /> &nbsp; <img src="https://raw.githubusercontent.com/Shazil81/My-Portfolio/main/public/logos/jwt.svg" height="32" width="32" alt="JWT" title="JWT" />

Razorpay, Gemini API, JWT

## About me

- Based in **Patna, India**.
- **M.Tech, Information Technology (Courseware Engineering)** â€” Jadavpur University, 2026â€“2028.
- **B.Tech, Computer Science & Engineering (Data Science)** â€” Brainware University, 2021â€“2025.
- **Django Development Intern** â€” Webguru Infosystems Pvt. Ltd., Kolkata, November 2024â€“January 2025.
- Problem solving: [LeetCode](https://leetcode.com/u/Shazil81/) Â· [GeeksforGeeks](https://www.geeksforgeeks.org/profile/msmoin)


<picture><source media="(prefers-color-scheme: dark)" srcset="assets/connect-dark.svg" /><img src="assets/connect-light.svg" width="100%" alt="Let’s build something. Email Mohammad Shazil Moin." /></picture>

[Email](mailto:mohammadshazilmoin@gmail.com) · [LinkedIn](https://www.linkedin.com/in/shazil81) · [LeetCode](https://leetcode.com/u/Shazil81/) · [GeeksforGeeks](https://www.geeksforgeeks.org/profile/msmoin)
