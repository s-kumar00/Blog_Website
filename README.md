# 📝 1-Bit Blog

The foundation of a blogging site: accounts and layout are built, blog posting is not yet.

![React](https://img.shields.io/badge/React-18-61DAFB) ![Express](https://img.shields.io/badge/Express-API-000000) ![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248)

## Features

- Registration and login with a JWT in an HTTP-only cookie
- Password reset with a 4-digit emailed code
- Dashboard to change username or password, delete the account and sign out
- Light/dark theme, responsive header and footer
- Contact page with embedded map and email link

**Tech:** React, Vite, Redux Toolkit, Tailwind CSS, Flowbite React, Node.js, Express, MongoDB, Nodemailer

## Run locally

Needs Node.js, MongoDB and an SMTP account (port 465). Create `.env` in the root with
`PORT=8000`, `MONGODB_URI`, `JWT_SECRET`, `HOST`, `USER` and `PASS`.

```bash
npm install && npm run dev                  # API, from the root
cd client && npm install && npm start       # second terminal
```

On macOS/Linux `USER` is already set: use `USER=you@example.com npm run dev`.

## Status

Learning project, not production-ready.

- Home, About and Blog pages are placeholders; search is not connected.

Built by [Sikandar Kumar](https://github.com/s-kumar00).
