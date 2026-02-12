# Meeting Notes & Sprint Planning

## Sprint Overview

| Sprint | Duration | Focus | Status |
|--------|----------|-------|--------|
| Sprint 1 | Week 1–2 | Project setup, team formation, requirements | Done |
| Sprint 2 | Week 3–4 | Core features (auth, auctions, bidding) | Upcoming |
| Sprint 3 | Week 5–6 | Wallet, notifications, admin dashboard | Planned |
| Sprint 4 | Week 7–8 | Polish, testing, deployment | Planned |

---

## Sprint 1 — Project Setup

**Goal:** Establish team, define requirements, set up repositories, wiki, and dev environment.

| Task | Assignee | Status |
|------|----------|--------|
| Create GitHub organisation and repos | Mykola | Done |
| Set up monorepo with git submodules | Mykola | Done |
| Scaffold React frontend (Vite) | Mykola | Done |
| Scaffold Spring Boot backend (Maven) | Mykola | Done |
| Configure Lefthook git hooks | Mykola | Done |
| Configure GitHub Actions CI | Mykola | Done |
| Set up Spotless + Google Java Format | Mykola | Done |
| Set up ESLint + Husky for frontend | Mykola | Done |
| Write README (team, scenario, requirements) | Team | Done |
| Create wiki pages (architecture, setup, API docs) | Team | Done |
| Define branch strategy | Team | Done |
| Define database schema | Zitao | Done |
| Define application scenario | Team | Done |

---

## Sprint 2 — Core Features (Upcoming)

**Goal:** Implement authentication, auction CRUD, bidding logic, and category management.

| Task | Assignee | Status |
|------|----------|--------|
| User registration + login (JWT) | TBD | Pending |
| User entity + repository | TBD | Pending |
| Auth controller + security config | TBD | Pending |
| Category CRUD (backend) | TBD | Pending |
| Auction entity + CRUD (backend) | TBD | Pending |
| Image upload for auctions | TBD | Pending |
| Bid entity + placement logic | TBD | Pending |
| Auction listing page (frontend) | TBD | Pending |
| Auction detail page (frontend) | TBD | Pending |
| Login / register pages (frontend) | TBD | Pending |
| Auction scheduler (end expired auctions) | TBD | Pending |

---

## Meeting 1 — Kickoff

**Date:** Week 1
**Attendees:** Mykola, Xunze, Zitao, Zihan, Oliver
**Duration:** ~1 hour

### Agenda

1. Team formation and role assignment
2. Project idea brainstorming
3. Technology stack decisions
4. Repository and branch strategy
5. Communication tools

### Decisions

- **Project:** Auction platform for the Irish market (BidHub)
- **Tech stack:** React + Vite (frontend), Spring Boot + Java 21 (backend), PostgreSQL + H2
- **Repo strategy:** Monorepo with git submodules (parent, frontend, backend)
- **Branch strategy:** `main` (protected) + `development` (default) + feature branches
- **Communication:** WhatsApp (daily), GitHub Issues/Projects (task tracking), GitHub PRs (code reviews)

### Action Items

- [x] Mykola — set up repos and CI
- [x] Team — define requirements and scenario for README
- [x] Team — create wiki documentation

---

## Meeting Template

Copy this template for future meeting notes:

```markdown
## Meeting N — [Title]

**Date:** YYYY-MM-DD
**Attendees:** [names]
**Duration:** ~X hour(s)

### Agenda

1. ...
2. ...

### Discussion

- ...

### Decisions

- ...

### Action Items

- [ ] [Name] — [task]
```
