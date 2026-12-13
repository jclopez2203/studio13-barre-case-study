# Studio 13 Barre — Production Booking Platform (Architecture Case Study)

> **Role:** Sole Full-Stack Software Developer  
> **Status:** Live in Production with Active Users (`Cloudflare Pages` + `Supabase`)  
> *Note: Production source code, environment configurations, and operational backups are intentionally kept in a private repository to protect business and user privacy. This repository documents the engineering architecture, database invariants, security model, and test coverage.*

## Problem Statement

A boutique fitness studio needed a reliable, mobile-friendly web platform to replace manual class scheduling and credit tracking. The core technical challenge was **financial and operational consistency**: preventing double-booking on the final seat, enforcing package expiration dates, handling cancellations/refunds accurately after package renewals, and isolating student vs. administrator capabilities.

## Tech Stack

- **Frontend:** React, Vite, Tailwind CSS, Custom Auth Context & Hooks
- **Backend / Database:** Supabase (PostgreSQL, Auth, PostgREST), Row Level Security (RLS), Transactional PL/pgSQL RPC Functions
- **Testing & Quality:** **168 Automated Tests** — 92 database/domain tests (Node + PGlite) & 76 UI interaction tests (Vitest + jsdom)
- **Hosting & Security:** Cloudflare Pages with strict HTTP security headers (`CSP`, `HSTS`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`)

## Key Architectural Decisions

### 1. Database-as-Authority (PostgreSQL RLS + Atomic RPCs)
Rather than trusting client-side checks, critical booking and credit mutations execute inside atomic PostgreSQL `RPC` functions (`book_class_atomic` and administrative booking engine across 5 versioned SQL migrations):
- **Deterministic Row Locking:** Locks the target class row first, then the user profile row, preventing deadlocks and race conditions on the last available spot.
- **Package Versioning:** Tracks package assignment versions so canceling an older booking never corrupts credits belonging to a newly renewed package.
- **Explicit Privilege Hygiene:** `SECURITY DEFINER` functions enforce an empty `search_path`, explicit role validation, and restricted `EXECUTE` grants (`anon` blocked from administrative RPCs).

### 2. Zero-Data-Loss Production Releases
Every production schema release (e.g., Migration `005`) follows a disciplined checklist:
- Automated pre-release gate (**168/168 tests passing**, lint, production build).
- Pre- and post-migration table snapshots and integrity diagnostics verifying **0 inconsistent capacities, 0 duplicate bookings, 0 negative credits, and 0 tables without RLS**.
- SHA-256 verification of deployed static bundles and HTTP security header verification on Cloudflare Pages.

### 3. Automated Testing Strategy (168 Tests)
- **92 Database & Domain Tests (Node + PGlite):** Validate SQL migrations, RLS policies, capacity limits, renewal edge cases, credit deductions/refunds, and staging upgrade paths.
- **76 UI Component Tests (Vitest / jsdom):** Cover authentication flows, client & admin booking workflows, student directory, studio catalog, calendar reports, and auto-refresh hooks.
