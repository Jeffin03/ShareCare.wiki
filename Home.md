# ShareCare — Project Wiki

Welcome to the ShareCare project wiki. This is the central reference for everything related to the project — setup, design, sprint history, and contribution guidelines.

---

## Quick Links

| | |
|---|---|
| 🌐 **Dev (Vercel Preview)** | [share-care-git-master-jeffin-issacs-projects.vercel.app](https://share-care-git-master-jeffin-issacs-projects.vercel.app) |
| 🚀 **Prod (Vercel)** | [share-care-bice.vercel.app](https://share-care-bice.vercel.app) |
| 📦 **Repository** | [github.com/Jeffin03/ShareCare](https://github.com/Jeffin03/ShareCare) |

---

## What is ShareCare?

ShareCare is a web platform for people living with diabetes. It combines two features:

- **Medicine Request Portal** — patients raise restock requests to their pharmacy and track status in real time
- **Community Feed** — peer support platform where members share recipes, exercises, snack ideas, and emotional support

---

## Wiki Pages

| Page | Description |
|---|---|
| [[Design Reference for Claude]] | Color tokens, layout patterns, component examples — read this before building any page |
| [[Contributor Guide]] | Full onboarding guide for new contributors — git workflow, code rules, testing, PR checklist |
| [[User Stories]] | All 18 user stories with acceptance criteria across 5 epics |
| [[Sprint Log]] | What was delivered in each sprint |
| [[Setup Guide]] | How to run the project locally |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JS (ES Modules) |
| Auth | Firebase Authentication |
| Database | Cloud Firestore |
| Hosting | Vercel (preview + prod) |
| CI/CD | GitHub Actions |
| Testing | Jest |

---

## Branching Strategy

| Branch | Purpose |
|---|---|
| `master` | Development — triggers Vercel preview deployment |
| `prod` | Production — triggers Vercel production deployment |

All changes must go through a pull request. Direct pushes to `master` are not allowed. See [[Contributor Guide]] for the full workflow.

---

## Sprint Status

| Sprint | Deliverable | Status |
|---|---|---|
| 1 | Firebase setup, authentication, CI/CD pipeline | ✅ Complete |
| 2 | Medicine portal — patient side | ✅ Complete |
| 3 | Pharmacy dashboard, order management, delivery preference | ✅ Complete |
| 4 | Community feed, seed script, final deployment | 🔲 In Progress |

---

## Contributors

| Name | Role |
|---|---|
| Jeffin Issac | Lead — auth, medicine portal, CI/CD, deployment |
| Lejo Mathew Reji | Community feed, seed script, documentation |