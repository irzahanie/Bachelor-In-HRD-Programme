# SHMRH Programme Hub

A public-facing repository of SHMRH programmes (published only) with an admin dashboard to create/manage programme records and upload evidence (cover image, report PDF, gallery photos).

## Features
- Public directory of **published programmes only**
- Programme detail page (cover, objectives, outcomes, gallery)
- Admin dashboard (create/edit/delete)
- Uploads:
  - cover image (public bucket)
  - report PDF (private bucket + signed download)
  - gallery photos (public bucket)
- Supabase Row-Level Security (RLS)

## Tech Stack
- Next.js (App Router) + TypeScript
- Supabase (Postgres + Auth + Storage)
- Vercel (deployment)

---

## 1) Setup Supabase
1. Create a Supabase project.
2. Run the SQL in `supabase/schema.sql`.
3. Create storage buckets:
   - `programme-images` (Public)
   - `programme-files` (Private)

---

## 2) Local development
### Prereqs
- Node.js 18+

### Install
```bash
npm install
cp .env.example .env.local

