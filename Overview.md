# Overview

**Ebook Learning Platform** is a web app where users browse ebooks by category, read the PDF online, save favorites, and **earn a certificate after reading a book for the required time**.

> Items marked **(proposed)** are planned and not built yet.

---

## What users can do

- **Browse by category** (built): categories with search, icons and "Show more" (8 at a time)
- **Search ebooks** (built): search by ebook title from the home page
- **Read online** (proposed): open the book PDF from Google Drive inside the site
- **Favorites** (built): save books and remove them later
- **Reading progress** (proposed): track total reading time per book
- **Certificate** (proposed): unlocked when the reading time reaches the book's required minutes, downloadable as PDF

---

## How it works

```
Browse categories → Open a book → Read the PDF (time is tracked)
      → Required minutes reached → Certificate unlocked → Download
```

Each book has `estimated_reading_time` (in minutes). The certificate is earned when:

```
reading_seconds >= estimated_reading_time * 60
```

It is issued once per user per book.

---

## Tech stack

- **Frontend:** Vue 3, vue-router, axios
- **Backend:** Node.js + Express REST API (`/api`)
- **Database:** Supabase (PostgreSQL)
- **Book files:** Google Drive (embed and download)

---

## Data at a glance

- `categories`: book categories
- `ebooks`: books with title, `pdf_url`, `image_url`, category and required minutes
- `users`: accounts
- `user_reading_progress`: reading time per user per book, and the certificate date
- `favorites`: books a user saved

---

## Wiki pages

- **Overview:** this page, what the project is and how the pieces fit
- [Architecture](Architecture): system diagram, frontend pages, API, certificate flow, security
- [Database and Certificates](Database-and-Certificates): tables, the certificate rule, SQL fixes

---

## Getting started

Fill in the exact commands for your project.

1. **Database:** create a Supabase project and run the SQL from [Database and Certificates](Database-and-Certificates).
2. **Backend:** copy `.env.example` to `.env`, set `DATABASE_URL`, `JWT_SECRET` and `PORT`, then run `npm install` and `npm run dev`.
3. **Frontend:** run `npm install` and `npm run dev`. Point the `/api` proxy at the backend.
4. **Add content:** create categories, then add ebooks with a Google Drive `pdf_url`, a cover `image_url` and `estimated_reading_time`.

---

## Roadmap

- [ ] Reader page with PDF embed, timer and progress bar
- [ ] Heartbeat and certificate endpoints
- [ ] Certificates page with PDF download
- [ ] JWT authentication, user id read from the token
- [ ] Row Level Security enabled on all Supabase tables