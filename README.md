# LabClarity (`Lab-Clarity-Final`)

A React + TypeScript + Vite web application for presenting and interpreting laboratory report data, built with Tailwind CSS and shadcn/ui.

> **Status:** Canonical public frontend application (`npm run build` verified passing).

---

## Table of Contents

- [Overview](#overview)
- [Routes & Stack](#routes--stack)
- [Project Structure](#project-structure)
- [Setup & Run](#setup--run)
- [Verification](#verification)
- [Known Limitations](#known-limitations)
- [Attribution](#attribution)

---

## Overview

`Lab-Clarity-Final` renders a single-page laboratory report clarity interface (`/` -> `src/pages/Index.tsx`, `*` -> `src/pages/NotFound.tsx`) using React, TypeScript, Tailwind CSS, and shadcn/ui components.

---

## Routes & Stack

| Route | Component | Purpose |
|---|---|---|
| `/` | `src/pages/Index.tsx` | Main LabClarity application |
| `*` | `src/pages/NotFound.tsx` | 404 fallback page |

- **Frontend:** React, TypeScript, Vite, Tailwind CSS, shadcn/ui

---

## Project Structure

```text
Lab-Clarity-Final/
├── public/
├── src/
│   ├── components/
│   ├── hooks/
│   ├── pages/
│   │   ├── Index.tsx
│   │   └── NotFound.tsx
│   ├── App.tsx
│   └── main.tsx
├── package.json
├── tailwind.config.ts
└── README.md
```

---

## Setup & Run

```bash
npm ci
npm run dev
```

Other scripts:
```bash
npm run build
npm run lint
npm run preview
```

---

## Verification

Verified on Node `v22.14.0`:
- `npm ci` — **Passed**
- `npm run build` — **Passed** (`dist/` built in `28.71s`)
- `npm run lint` — **Pre-existing failure** (`8` errors, `10` warnings, including `@typescript-eslint/no-require-imports` in `tailwind.config.ts`)

---

## Known Limitations

- Pre-existing ESLint errors remain in `tailwind.config.ts` and UI scaffold files.

---

## Attribution

- **Author:** Chethan Kumar B S (`StratagemVX`)
- **GitHub:** [https://github.com/StratagemVX](https://github.com/StratagemVX)
