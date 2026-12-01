<div align="center">
  <a href="./README.md">
    <img src="https://img.shields.io/badge/English-00599C?style=for-the-badge&logo=google-translate&logoColor=white" alt="English"/>
  </a>
  <a href="./README.tr.md">
    <img src="https://img.shields.io/badge/T%C3%BCrk%C3%A7e-C8102E?style=for-the-badge&logo=google-translate&logoColor=white" alt="Turkish"/>
  </a>
</div>

# Uygar Kılıç

**Full Stack & Backend Developer**

I build scalable web and mobile applications with a focus on backend architectures, real-time systems, REST APIs, database performance, and third-party service integrations.

My primary stack centers on **TypeScript, Node.js, Next.js, React, Vue.js, and Go**, taking products from initial system design through containerization, load testing, and deployment.

---

## Tech Stack

### Languages

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white&style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black&style=for-the-badge)
![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white&style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white&style=for-the-badge)
![C](https://img.shields.io/badge/C-283593?logo=c&logoColor=white&style=for-the-badge)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?logo=cplusplus&logoColor=white&style=for-the-badge)
![C#](https://img.shields.io/badge/C%23-68217A?logo=csharp&logoColor=white&style=for-the-badge)

### Frontend & Mobile

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB&style=for-the-badge)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=next.js&logoColor=white&style=for-the-badge)
![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?logo=vuedotjs&logoColor=white&style=for-the-badge)
![React Native](https://img.shields.io/badge/React_Native-20232A?logo=react&logoColor=61DAFB&style=for-the-badge)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white&style=for-the-badge)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white&style=for-the-badge)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white&style=for-the-badge)

### Backend & Real-Time

![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white&style=for-the-badge)
![Express.js](https://img.shields.io/badge/Express.js-000000?logo=express&logoColor=white&style=for-the-badge)
![Fastify](https://img.shields.io/badge/Fastify-000000?logo=fastify&logoColor=white&style=for-the-badge)
![Go Fiber](https://img.shields.io/badge/Go_Fiber-00ACD7?logo=go&logoColor=white&style=for-the-badge)
![Go Echo](https://img.shields.io/badge/Go_Echo-00ACD7?logo=go&logoColor=white&style=for-the-badge)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?logo=socketdotio&logoColor=white&style=for-the-badge)
![REST API](https://img.shields.io/badge/REST_API-02569B?style=for-the-badge)

### Databases & Caching

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white&style=for-the-badge)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white&style=for-the-badge)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white&style=for-the-badge)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white&style=for-the-badge)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white&style=for-the-badge)
![Microsoft SQL Server](https://img.shields.io/badge/Microsoft_SQL_Server-CC2927?logo=microsoftsqlserver&logoColor=white&style=for-the-badge)

### DevOps, Testing & Tools

![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white&style=for-the-badge)
![k6](https://img.shields.io/badge/k6-7D64FF?logo=k6&logoColor=white&style=for-the-badge)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black&style=for-the-badge)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white&style=for-the-badge)
![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white&style=for-the-badge)
![Postman](https://img.shields.io/badge/Postman-FF6C37?logo=postman&logoColor=white&style=for-the-badge)

---

## Featured Projects

### Traceline — Real-Time Multi-Tenant Issue Tracker

A Linear-inspired, multi-tenant Kanban and issue tracking platform built for concurrent team collaboration, strict tenant isolation, and real-time board synchronization.

**Key features:**

- Multi-tenant workspace and project isolation enforced with composite PostgreSQL foreign keys and role-based access control
- Real-time Kanban board syncing powered by a Go WebSocket Hub, Redis Pub/Sub fan-out, and single-use Redis WebSocket tickets
- Fractional indexing drag-and-drop with automatic column rebalancing, WIP limits, and Optimistic Concurrency Control (`409 Conflict` recovery)
- Custom authentication with Argon2id hashing and HttpOnly refresh token rotation with reuse detection
- Sprint cycles, editable comments, immutable workspace/issue audit logs, telemetry metrics, and a global `Cmd+K` command palette

**Technologies:** Go (Echo), Vue 3, TypeScript, Pinia, PostgreSQL, Redis, WebSockets, Tailwind CSS, Docker

[View Repository](https://github.com/Uygarkilic53/TraceLineWeb)

---

### VeloStream — Polyglot Live Streaming Platform

A Twitch-style live streaming web application engineered with a polyglot backend architecture to separate core API workflows from high-concurrency real-time workloads.

**Key features:**

- Polyglot microservices setup combining Node.js (Fastify) for authentication/REST APIs and Go (Fiber) for high-concurrency real-time processing
- Live streaming workflows and real-time viewer interaction
- Relational data modeling with PostgreSQL
- Containerized development and load/smoke testing workflow

**Technologies:** Go (Fiber), Node.js (Fastify), React, PostgreSQL, Docker, k6

[View Repository](https://github.com/Uygarkilic53/VeloStreamWeb)

---

### CHATUKMOBILE — Real-Time Mobile Chat Application

A cross-platform mobile messaging application designed for fast, reliable communication with caching and local offline persistence.

**Key features:**

- Real-time messaging architecture
- Redis caching layer for low-latency data access
- Local SQLite persistence for offline-first message storage
- Cross-platform mobile UI built with React Native
- Scalable Node.js backend API

**Technologies:** React Native, Node.js, Redis, SQLite, WebSockets

[View Repository](https://github.com/Uygarkilic53/CHATUKMOBILE)

---

### E-Commerce Management Platform

A centralized multi-channel SaaS platform designed to unify multiple e-commerce stores and marketplaces into a single operational workspace.

**Key features:**

- Multi-store product, order, inventory, and customer synchronization
- Marketplace, e-commerce, and shipping provider API integrations
- Encrypted API token and credential management
- Role-based access control, audit logging, and KPI dashboards
- Shipment management and automated background workflows

**Integrations include:** Shopify, Amazon, BigCommerce, WooCommerce, Trendyol, Hepsiburada, İkas, PrestaShop, IdeaSoft, and Kargomucuz.

**Technologies:** Next.js, TypeScript, Node.js, Express.js, MongoDB, REST APIs

---

### CinemaHall — Cinema Reservation Platform

A full-stack cinema reservation application with separate user and admin panels plus an AI-assisted recommendation flow.

**Key features:**

- JWT-based authentication and role-based authorization
- Interactive hall and seat selection with real-time reservation flow
- Admin dashboards for managing movies, halls, and bookings
- Gemini AI-powered cinema assistant
- REST API backend with MongoDB persistence

**Technologies:** React, Node.js, Express.js, MongoDB, Mongoose, JWT, Tailwind CSS, Gemini API

[View Repository](https://github.com/uygarkilic53/cinemahallMERN)

---

## Development Focus

- Full-stack web & cross-platform mobile development
- Polyglot backend architectures (Node.js & Go)
- REST API design, microservices, and third-party marketplace integrations
- Real-time systems (WebSockets / Socket.IO) and caching strategies (Redis)
- Relational and NoSQL database design (PostgreSQL, MongoDB, SQLite)
- Containerization, Linux environments, and performance testing (Docker, k6)
- SaaS platforms, dashboards, and clean, maintainable code

---

## GitHub Statistics

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=uygarkilic53&show_icons=true&theme=tokyonight" alt="GitHub Stats" height="180px"/>
  <img src="https://github-readme-stats.vercel.app/api?username=uygarkilic53&show_icons=true&theme=tokyonight" style="display:none"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=uygarkilic53&layout=compact&theme=tokyonight" alt="Top Languages" height="180px"/>
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=uygarkilic53&theme=tokyonight" alt="GitHub Streak" height="180px"/>
</p>

---

## Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white&style=for-the-badge)](https://www.linkedin.com/in/uygar-k%C4%B1l%C4%B1%C3%A7-5700761a9/)
[![Email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white&style=for-the-badge)](mailto:uygarkilic1@gmail.com)

---

<p align="center">
  <i>Building practical, scalable software with modern web and backend technologies.</i>
</p>
