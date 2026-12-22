# CampusCare — College Complaint Portal

A clean, classy web portal where students submit campus complaints and track them transparently until resolution, while the administration manages everything from one dashboard.

**Team Lead:** Sachin Swami · BCA Cyber Security, JECRC University, Jaipur
**Project period:** Sep 2025 – Apr 2026 (original team project; this is the rebuilt, publishable web version)

## Live demo
Open `index.html` in any browser — no build step, no server needed.
Once hosted on GitHub Pages it will be live at:
`https://sachinswami3722.github.io/campuscare/`

## Demo credentials
| Role    | Email              | Password   |
|---------|--------------------|------------|
| Student | student@campus.edu | student123 |
| Admin   | admin@campus.edu   | admin123   |

You can also sign up with any email to create a new student account.

> Demo note: authentication and data storage are client-side (`localStorage`) so the app runs anywhere, including GitHub Pages. It is clearly labelled as a demo in the UI. A production version would use a real backend (see Future Scope).

## Features
- **Landing page** with animated hero (canvas particles + gradient orbs), live animated counters (total / resolved / resolution rate) and category shortcuts
- **Student auth** — sign up & login (demo, localStorage) with inline form validation
- **Raise a complaint** — category (Hostel, Academics, Infrastructure, Mess & Canteen, Library, Transport, IT & Wi-Fi, Sports, Cleanliness, Other), title, description, location, priority, optional photo upload with preview
  - Inline validation errors, character counters, **draft autosave** (restores if you leave mid-form)
  - Success toast with complaint ID + one-tap **Copy ID**
- **My complaints dashboard** — animated status cards, search, category filter, **status filter chips**, sort by date/priority, skeleton loading, friendly empty states
- **Status timeline** — animated Pending → In Progress → Resolved progress line, with admin remarks visible to the student
- **Notifications** — bell icon with unread badge; students get notified when admin changes status or adds a remark
- **Print complaint slip** — clean printable receipt for any complaint
- **Public tracking** — track any complaint by ID (e.g. `CC-1003`) without logging in
- **Admin panel** — all complaints, update status, add remarks, delete, search/filter chips/sort
- **Analytics** — category-wise and status-wise animated bar charts for management
- **Dark / light mode** toggle (remembered), glassmorphism touches, reveal-on-scroll, button ripple/shine micro-interactions
- **Mobile bottom navigation**, keyboard accessible (focus rings, Esc closes panels, Enter to track), `prefers-reduced-motion` respected
- **Seed data** — 8 realistic sample complaints so the demo feels alive on first open
- Fully **mobile responsive**, simple sober classy navy/gold design — premium but believable as a student project

## Tech stack
- HTML5, CSS3 (custom properties, grid/flex, no framework)
- Vanilla JavaScript (ES6), `localStorage` persistence
- Original project tools: VS Code, MongoDB (database design), Canva (UI assets)

## How to run locally
```bash
# just open the file, or serve it:
python3 -m http.server 8000
# then visit http://localhost:8000
```

## How to publish on GitHub Pages
1. Create a public repo named `campuscare` on GitHub.
2. Push `index.html`, `README.md`, `CampusCare-Report.md`.
3. Repo → Settings → Pages → Source: `main` branch, `/ (root)` → Save.
4. Live in ~1 minute at `https://<username>.github.io/campuscare/`.

## Screenshots (what to capture for portfolio)
1. Landing page hero with live stats
2. Student dashboard with status timeline
3. Raise-a-complaint form
4. Admin panel with category/status charts

## Future scope (real backend)
- Node.js + Express API with MongoDB (original design), JWT authentication with hashed passwords
- Role-based access: student / department staff / admin, department-wise routing
- Email/SMS notifications on status change, SLA timers and escalation
- Anonymous complaint option, upvoting common issues, feedback rating after resolution
- College ERP / SSO login integration
