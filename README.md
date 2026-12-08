<h1 align="center">Hi, I'm Aayam Sinha 👋</h1>

<p align="center">
  Full-stack developer in New Delhi building with TypeScript, Next.js, Node.js and PostgreSQL.<br/>
  Open to <b>SDE · Full Stack · Backend</b> roles.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/aayam-sinha/"><img src="https://img.shields.io/badge/LinkedIn-aayam--sinha-0a66c2?style=flat-square&logo=linkedin" alt="LinkedIn"/></a>
  <a href="mailto:sinhaaayam12@gmail.com"><img src="https://img.shields.io/badge/Email-sinhaaayam12%40gmail.com-ea4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

---

## About

I build web apps end to end: schema design, REST APIs, authentication, payments, real-time features and deployment. All three projects below are live, and each repo includes an architecture diagram, an API reference, and an **Engineering Trade-offs & Roadmap** section that documents known limitations and what I'd improve next.

- 🔨 **Working on:** tightening authorization and adding automated tests across my projects
- 📚 **Learning:** system design and testing with Vitest and Playwright
- 💬 **Ask me about:** Next.js App Router, Prisma + PostgreSQL, Socket.io, auth flows

---

## 🚀 Featured projects

### [Hudo](https://github.com/Thryyve/hudo) · Real-time collaborative Kanban

Trello-style task manager where teammates see each other's changes live.

- Split into two services, Next.js on Vercel for the UI and REST API and a standalone Socket.io server on Render, because serverless functions can't hold long-lived WebSocket connections
- Board-scoped socket rooms with Zod-validated payloads, plus drag-and-drop across lists with optimistic UI updates
- GitHub and Google OAuth (Auth.js v5, database sessions) with workspace roles: Owner, Admin, Member

`Next.js 16` `TypeScript` `Socket.io` `PostgreSQL` `Prisma` `Auth.js` `Zod` `dnd-kit`

**[Live demo](https://hudo.vercel.app)** · **[Code](https://github.com/Thryyve/hudo)**

### [ResumeIQ](https://github.com/Thryyve/resumeiq) · AI resume analyzer SaaS

Paste a resume and a job description to get a match score, a skill-gap report and ATS keywords.

- LLM output (via OpenRouter) parsed against a strict JSON contract; malformed responses fail safely without using up a credit
- Freemium credit system with a ₹499 Pro upgrade through Razorpay, verified server-side with HMAC-SHA256
- Layered route protection and user-scoped queries to prevent IDOR, plus an admin panel for usage and revenue

`Next.js 16` `TypeScript` `PostgreSQL` `Prisma` `NextAuth.js` `Razorpay` `Recharts`

**[Live demo](https://resumeiq-phi.vercel.app)** · **[Code](https://github.com/Thryyve/resumeiq)**

### [HireFlow](https://github.com/Thryyve/hireflow) · Job board with ATS pipeline

Companies post jobs and manage applicants; candidates search, apply and track their status.

- Four-stage hiring pipeline (applied → reviewed → shortlisted → rejected) with duplicate-application protection
- JWT auth with role middleware and ownership checks, so companies can only edit their own postings and applicants
- React frontend on Vercel and Express API on Render, with CORS locked to the deployed origin

`React` `Node.js` `Express` `MongoDB` `Mongoose` `JWT` `Tailwind CSS`

**[Live demo](https://job-portal-six-opal.vercel.app)** · **[Code](https://github.com/Thryyve/hireflow)**

---

## 🛠️ Tech stack

**Languages:** TypeScript, JavaScript, C++, C  
**Frontend:** React, Next.js (App Router), Tailwind CSS, shadcn/ui  
**Backend:** Node.js, Express, REST APIs, Socket.io, Auth.js / NextAuth, JWT  
**Data:** PostgreSQL, MongoDB, Prisma, Mongoose, Supabase  
**Tools:** Git, Zod, Vercel, Render

---

<p align="center">If you're hiring or want to talk about any of these projects, reach me on <a href="https://www.linkedin.com/in/aayam-sinha/">LinkedIn</a> or at <a href="mailto:sinhaaayam12@gmail.com">sinhaaayam12@gmail.com</a>.</p>
