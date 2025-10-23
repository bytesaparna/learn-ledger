# Web3 Course Hub — Hackathon Starter

A hackathon-ready starter for a "Web3 Course Hub" that aggregates course metadata, provides real-time enrollment/certificate status, verifies certificates, and demonstrates Avail Nexus wallet UX and PayPal PYUSD flows.

This repo contains:
- Next.js 14+ (app router) + TypeScript frontend + server routes
- Prisma + PostgreSQL schema for canonical data model
- Docker Compose for Postgres and Redis
- Example Avail Nexus frontend widget component (init snippet)
- PayPal Checkout server endpoints (demo PYUSD flow)
- Seed script with sample provider data

Quick start (dev)
1. Copy env:
   cp .env.example .env
2. Start Postgres + Redis + Next.js:
   docker-compose up --build
3. Inside the web container or locally:
   yarn install
   npx prisma migrate dev --name init
   node prisma/seed.js
   yarn dev
4. Open http://localhost:3000

Key endpoints
- GET /api/courses — searchable canonical course list
- POST /api/certificates/verify — upload certificate link or hash, returns verification result
- POST /api/paypal/create-order — creates PayPal order (demo)

Data model (high level)
- Course: canonicalized metadata from providers
- EnrollmentSnapshot: time-series counts per course
- Certificate: certificate event with hash and optionally onchain attestation
- User: hub profiles with connected wallets
- AuditLog: ingestion and event audit

MVP checklist
- Ingest course lists from Coursera/edX/Udemy (seed included)
- Searchable catalog UI
- Upload certificate -> hash -> verify -> optionally mint demo ERC-721 (minting example stub)
- Avail Nexus wallet connect widget (demo)
- PayPal Checkout demo + mock PYUSD transfer via Nexus SDK demo flow
- Admin event viewer (API endpoint + simple UI)

Dev tasks & milestones
- See /MILESTONES in README (inline in repo)

Notes
- Avail Nexus code uses the Nexus SDK (refer to docs.availproject.org) — the included widget is a minimal illustrative example.
- PayPal PYUSD handling requires working with PayPal and using their PYUSD token contracts & APIs; server endpoints are scaffolds.

License: MIT
