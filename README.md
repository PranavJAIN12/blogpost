# BlogVerse

Full-stack blogging platform built with **Next.js**, **Supabase**, **MDX / Remark / Rehype**, **Tailwind CSS**, and **ShadCN UI**.

**Live Demo:** [blogverse-ten.vercel.app](https://blogverse-ten.vercel.app)

---

## Overview

BlogVerse combines a syntax-highlighted Markdown reading experience with Supabase authentication, interactive post likes, contact messaging, and light/dark theme switching.

## Key Features

- **Article Listing & Reader** — Browse posts (`app/blog`) and read dynamic slug routes (`app/blogpost/[slug]`) loaded from `public/content/`
- **Rich Markdown Rendering** — Processed with `unified`, `gray-matter`, `remark-parse`, `remark-rehype`, `rehype-pretty-code`, and `@rehype-pretty/transformers` for syntax-highlighted code blocks
- **Supabase Auth & Database** — Email/password sign-up, login, session checks, and sign-out (`supabase.auth`), plus post likes persisted via `supabase.from("like Count").upsert(...)`
- **Interactive UI** — Like button (`components/likeButton.js`), top loading bar, and light/dark theme toggle (`next-themes`)
- **Contact Form** — Email delivery via `@emailjs/browser`

## Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | Next.js (App Router), React, Tailwind CSS, Radix / ShadCN UI, Lucide Icons |
| **Content Pipeline** | `unified`, `gray-matter`, `remark-parse`, `remark-rehype`, `rehype-pretty-code`, `rehype-stringify` |
| **Backend & Auth** | Supabase (`@supabase/supabase-js`) |
| **Email** | EmailJS (`@emailjs/browser`) |

## Project Structure

```text
app/
├── about/              # About page
├── blog/               # Blog listing page
├── blogpost/[slug]/    # Dynamic article detail page
├── contact/            # Contact form page
├── login/ & signup/    # Authentication pages (Supabase Auth)
├── client.js           # Supabase client setup
└── layout.js           # Root layout & providers
components/
├── ui/                 # ShadCN / Radix UI primitives
├── likeButton.js       # Post like control (Supabase)
├── navbar.js           # Navigation bar (session aware)
├── speakMsg.js         # Speech/message helper component
└── theme-btn.js        # Theme switcher
public/content/         # Markdown articles
lib/                    # Utility functions
```

## Getting Started

### Prerequisites

- Node.js 18+
- A [Supabase](https://supabase.com/) project (with a `like Count` table for likes)

### Installation

```bash
git clone https://github.com/PranavJAIN12/blogpost.git
cd blogpost
npm install
```

### Run Locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

> **Configuration Note:** `app/client.js` currently initializes the Supabase client directly. For your own deployment, point it to your own Supabase project URL and anon key using environment variables (`NEXT_PUBLIC_SUPABASE_URL` / `NEXT_PUBLIC_SUPABASE_ANON_KEY`).

## Available Scripts

- `npm run dev` — Start the development server (`next dev --turbopack`)
- `npm run build` — Build for production
- `npm run start` — Start the production server
- `npm run lint` — Run ESLint

## Contributing

Contributions and suggestions are welcome via issues and pull requests.
