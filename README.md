# CampusCare — College Complaint Portal

A clean, classy web portal where students submit campus complaints and track them transparently until resolution, while the administration manages everything from one dashboard.

**Team Lead:** Sachin Swami · BCA Cyber Security, JECRC University, Jaipur
**Project period:** Sep 2025 – Apr 2026 (original team project; this is the rebuilt, publishable web version)

## Live demo

https://sachinswami3722.github.io/campuscare/

Open `index.html` in any browser — no build step, no server needed.

## Demo credentials

| Role | Email | Password |
|------|-------|----------|
| Student | demo@jecrcu.edu.in | Demo@123 |
| Admin | admin@campuscare.in | Admin@123 |

> Demo-only accounts. Data is stored in your browser (localStorage), so nothing leaves your device.

## Features

- **Student sign-up / login** with `@jecrcu.edu.in` email validation and a live password-strength meter
- **Raise a complaint** — category (Hostel, Mess, Wi-Fi, Academics, Transport, Infrastructure, Library, Other), priority, and a 300-character description
- **Ticket IDs** like `CMP-2026-101` with a 4-stage progress tracker: Submitted → Under Review → In Progress → Resolved
- **My Complaints** list with status filters (All / Pending / In Progress / Resolved) and an admin-reply thread
- **Admin dashboard** — stat cards (Total, Pending, In Progress, Resolved), search, category/status filters, status updates and replies
- **Seed data** so the portal feels alive on first open, plus light/dark mode

## Tech stack

HTML5 · CSS3 (custom properties, glassmorphism, no framework) · Vanilla JavaScript (ES6+) · localStorage · Google Fonts (Fraunces + Inter)

## Design

Warm, editorial "classy" look: cream background, deep ink text, one restrained gold accent, serif display headings, hairline borders and soft shadows — a deliberate break from the generic purple-gradient template style.
