<div align="center">

# 🎬 Encodr Lite — Media Transcoding & Job Queue Dashboard

**Strictly typed Next.js 16 + React 19 media transcoding dashboard featuring shared Zod validation, HMAC-authenticated API routes, and a deterministic run state machine.**

[![Next.js](https://img.shields.io/badge/Next.js-16.2.6-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2.0-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![TanStack Query](https://img.shields.io/badge/TanStack_Query-5-FF4154?style=flat-square&logo=reactquery&logoColor=white)](https://tanstack.com/)
[![Vitest](https://img.shields.io/badge/Vitest-4-6E9F18?style=flat-square&logo=vitest&logoColor=white)](https://vitest.dev/)
[![License](https://img.shields.io/badge/License-Proprietary-DC2626?style=flat-square)](LICENSE.md)

</div>

---

## 🔍 Visual Preview

> Media transcoding job queue dashboard with real-time FFmpeg worker progress and job status tracking.

---

## Existing Solutions & Critical Gaps

- **Disconnected Client/Server Validation**: Traditional media dashboards often duplicate form validation on the frontend and backend, leading to schema drift, inconsistent error messages, and invalid job payloads reaching transcoding workers.
- **Unpredictable Background Polling & State**: Naive polling implementations continue firing network requests when browser tabs are inactive, wasting bandwidth and causing UI flicker when job states transition asynchronously.
- **Heavyweight Stateful Infrastructure**: Many job queue prototypes require external Redis/worker daemons just to demonstrate or test pipeline state transitions, making deterministic unit and component testing difficult.
- **Weak Route-Level Security**: Take-home and prototype dashboards frequently omit stateless token verification, leaving job creation and run-triggering endpoints unauthenticated.

---

## Proposed Solution

Encodr Lite delivers a **strictly typed, full-stack media transcoding and job queue dashboard** built on Next.js 16 App Router and React 19. It unifies client-side React Hook Form validation and server-side API route guards under single-source Zod schemas, replaces brittle async timers with a pure elapsed-time finite state machine (`computeRun`), and secures all job and run endpoints with stateless HMAC-SHA256 Bearer authentication.

---

## Technical Approach & System Architecture

Encodr Lite pairs a client-side React Hook Form + TanStack React Query dashboard with Next.js App Router API routes and a pure elapsed-time transcoding state machine (`computeRun`):

```mermaid
flowchart LR
    UI["Jobs Dashboard & Detail UI<br/>(React Hook Form + Zod)"] -->|Bearer Auth + JSON| API["Next.js App Router API<br/>(/api/auth, /api/jobs, /api/runs)"]
    API --> Store["In-Memory Store & Pure State Machine<br/>(QUEUED -> DOWNLOADING -> TRANSCODING -> COMPLETED/FAILED)"]
    Store -->|1s Visibility-Aware Poll| Query["TanStack React Query + useRunPolling"]
    Query --> UI
```

> 📄 For the full engineering breakdown, see the [Technical Report](REPORT.pdf).

---

## ✨ Key Features

- **Shared Client & Server Validation**: Single-source Zod schemas (`sourceUrlSchema`, `createJobSchema`, `loginSchema`, `startRunSchema`) power both inline React Hook Form validation and server-side API route guards.
- **Deterministic Run State Machine**: `computeRun` models transcoding lifecycle transitions (`QUEUED` -> `DOWNLOADING` -> `TRANSCODING` -> `COMPLETED` across a 12-second timeline) purely from elapsed time, producing `1080p`, `720p`, and `480p` rendition outputs as well as simulated failure handling (`FAILED` at 8s for corrupt media streams).
- **Real-Time Job Queue & Polling**: Built with TanStack React Query and a custom `useRunPolling` hook that polls active runs every 1 second, pauses automatically when the browser tab is hidden, and streams stage-by-stage progress percentages and execution logs.
- **HMAC-Signed Bearer Authentication**: Stateless `userId.expiry.signature` tokens signed with Node.js `crypto` HMAC-SHA256 (`timingSafeEqual` verification and 8-hour TTL) protect job and run endpoints alongside a dedicated `/signin` flow.
- **Enterprise Dashboard & Theme Support**: Multi-metric Jobs Dashboard (`/jobs`), detailed pipeline inspector (`/jobs/[id]`) with optional auto-start, and profile/theme preferences (`/settings` with Light/Dark mode toggle).
- **Automated Test Suite**: Unit and component tests with Vitest, React Testing Library, and `jsdom` covering Zod schemas, API routes, job creation forms, and state machine boundaries.

---

## Impact

- **Zero Schema Drift**: Sharing Zod schemas between React Hook Form and Next.js Route Handlers eliminates validation mismatches across the stack.
- **Deterministic Testability**: Modeling transcoding progress as a pure function of elapsed time enables fast, reproducible Vitest unit and component tests without external queue brokers.
- **Resource-Efficient UX**: Visibility-aware polling (`useRunPolling`) halts background requests when tabs are hidden while delivering 1-second stage updates when active.

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Framework & Language** | Next.js 16 (App Router), React 19, TypeScript 5 |
| **Styling & UI** | Tailwind CSS v4, Custom Theme Toggle (Light / Dark Mode) |
| **State & Data Fetching** | TanStack React Query v5, Custom `useRunPolling` Hook |
| **Forms & Validation** | React Hook Form, `@hookform/resolvers`, Zod v4 |
| **Backend & Auth** | Next.js Route Handlers, Node.js `crypto` HMAC-SHA256 Bearer Tokens, In-Memory `Map` Store |
| **Testing & QA** | Vitest 4, React Testing Library, `@testing-library/jest-dom`, `jsdom` |

---

## 👨‍💻 Author & Links

<table border="0" itemscope itemtype="https://schema.org/Person">
  <tr>
    <td width="130" align="center" valign="middle">
      <img src="https://github.com/Tharun4743.png" width="105" style="border-radius: 6px;" alt="Tharunkumar K — Full Stack Developer & AI Systems Engineer at V.S.B. Engineering College" title="Tharunkumar K — V.S.B. Engineering College (VSBEC)" itemprop="image" />
    </td>
    <td>
      <h3 itemprop="name">Tharunkumar K</h3>
      <p>
        <b itemprop="jobTitle">Full-Stack Systems Engineer &amp; AI/ML Developer</b> | <b>V.S.B. Engineering College (VSBEC)</b><br/>
        🎓 <b>B.Tech in Information Technology</b> — <b>V.S.B. Engineering College, Karur</b> (Batch 2024–2028)<br/>
        💼 <b>Full-Stack Engineering Intern</b> — <b>Neura Global</b> (Certificate ID: <code>NG/SIP/2026/015</code>) · <b>Software Intern</b> — <b>Infosys Springboard</b><br/>
        🏆 <b>1st Place Winner</b> — <b>Code Thugs 2K26</b> | 🥉 <b>3rd Prize</b> — <b>Neural Minds AI/ML Hackathon</b><br/>
        🇮🇳 <b>National Finalist</b> — <b>Odoo × NMIT 2026 &amp; India Innovates 2026</b> | 🚀 <b>SIH 2025 &amp; 2026 Top 50 Nominee</b>
      </p>
      <p>
        🚀 <b>Flagship Engineering Systems:</b><br/>
        • ⚡ <b>GOAT Code Editor (GOAT-CE)</b> — Real-Time Collaborative Web IDE, WebRTC Voice Mesh &amp; AI &nbsp;<a href="https://github.com/Tharun4743/GOAT-CE"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://goatcode-editor.onrender.com"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        • 🏛️ <b>VSBEC IT Vault (TaskManager)</b> — Institutional Task Governance, Coding Sandbox &amp; LeetCode/GitHub Sync &nbsp;<a href="https://github.com/Tharun4743/taskmanager"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://taskmanagervsbec.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        <a href="https://tharunkumark4743.netlify.app/"><img src="https://img.shields.io/badge/Portfolio-0284c7?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>&nbsp;
        <a href="https://github.com/Tharun4743"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>&nbsp;
        <a href="https://www.linkedin.com/in/tharunkumark4743"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>&nbsp;
        <a href="https://leetcode.com/u/Tharunkumar__K/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=white" alt="LeetCode" /></a>&nbsp;
        <a href="mailto:tharunkumark42007@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
      </p>
    </td>
  </tr>
</table>

---

## 🔒 License

This repository and its source code are governed by a proprietary license. See [LICENSE.md](LICENSE.md) for full terms and conditions.

<!--
SEO & Recruiter Metadata:
Project: Encodr-lite-take-home (Encodr Lite — Media Transcoding & Job Queue Dashboard)
Author: Tharunkumar K | B.Tech IT, V.S.B. Engineering College (VSBEC), Karur (2024–2028)
Role Relevance: Full-Stack Engineer, Frontend Engineer, Next.js / TypeScript Developer
Core Stack: Next.js 16, React 19, TypeScript, Tailwind CSS v4, TanStack React Query, React Hook Form, Zod, Vitest, HMAC-SHA256 Auth
Highlights: Deterministic finite state machine for transcoding runs, shared client/server Zod schemas, visibility-aware polling, unit & component test coverage
-->
