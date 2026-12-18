# University Library

A library management app with a public catalogue for students and an admin dashboard for managing books.

Built while following JavaScript Mastery's [University Library tutorial](https://youtu.be/EZajJGOMWas) to learn Next.js, Drizzle and PostgreSQL. I later reused and extended this foundation in [Helpr](https://github.com/hugdesousa/IFT3150).

## Features

- Sign up and sign in, with an automated onboarding email flow
- Book catalogue and book detail pages
- Student profile
- Admin dashboard for listing and adding books, with image uploads
- Rate limiting

## Stack

Next.js 15, TypeScript, Tailwind CSS, NextAuth, Drizzle ORM, PostgreSQL (Neon), Upstash, ImageKit.

## Running locally

```bash
cp .env.example .env.local   # fill in the values
npm install
npm run db:migrate
npm run dev
```
