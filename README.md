# DZ AI

DZ AI is a planned PS3 HEN homebrew AI chat application.

## Project status
This repository currently contains the initial backend/database scaffold only. It is not a finished PS3 application and does not yet produce a PKG.

## Planned architecture
- PS3 client: native C homebrew (PSL1GHT / PS3 toolchain).
- Backend: Node.js + Express.
- Database: PostgreSQL.
- Email sign-in: one-time verification codes.
- AI provider key: stored only on the server, never in the PS3 PKG.

## Owner account
The server will grant administrator privileges only when the verified email exactly matches the `ADMIN_EMAIL` environment variable. The intended owner email is configured privately by the server operator.

## Initial setup
1. Install a supported Node.js LTS version.
2. Copy `backend/.env.example` to `backend/.env`.
3. Fill in secrets locally. Never commit `.env`.
4. Create a PostgreSQL database and run `backend/schema.sql`.
5. Install backend dependencies with `cd backend && npm install`.

Email delivery and AI requests will not work until their providers and credentials are configured. Do not put API keys in the PS3 client or GitHub repository.
