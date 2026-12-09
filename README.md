# Encodr-lite-take-home — Media Transcoding Dashboard

[![Next.js](https://img.shields.io/badge/Framework-Next.js_16_%2B_React_19-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![Tailwind CSS](https://img.shields.io/badge/Styling-Tailwind_CSS_v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

**Encodr Lite** is a **Next.js 16 + React 19 + TypeScript + Tailwind CSS v4** media-transcoding dashboard built with TanStack React Query, React Hook Form, and Zod (`package.json`, `BRIEF.md`).

---

## ⚙️ Technical Approach & System Architecture

```mermaid
flowchart LR
    Form["React Hook Form + Zod"] --> Query["TanStack React Query"]
    Query --> Jobs["Simulated Transcode Job Runner (~12s)"]
```

---

## 🔒 License

Governed by [LICENSE.md](LICENSE.md). • [Technical Report](REPORT.pdf)
