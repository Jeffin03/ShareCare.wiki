# Sprint Log

## 📊 Overview

| Sprint | Dates | Deliverables | Status | Notes |
|--------|-------|--------------|--------|-------|
| 1 | Jan 10 – Jan 24 | Firebase setup, authentication, CI/CD pipeline | ✅ Complete | All 17 Jest unit tests passing before merge |
| 2 | Jan 25 – Feb 7 | Medicine portal — patient side | ✅ Complete | Medicine request flow wired to Firestore |
| 3 | Feb 8 – Feb 21 | Pharmacy dashboard, order management, delivery preference | ✅ Complete | Pharmacy workflows integrated with patient requests |
| 4 | Feb 22 – Mar 7 | Community feed, seed script, final deployment | ✅ Complete | Community posting and helpful count features delivered |

---

## 📌 Detailed Breakdown

### Sprint 1 — Foundational Setup
- **Deliverables**
  - Firebase initialisation and environment config  
  - Authentication — signup, login, logout, role-based redirect  
  - Route guards (`requireAuth`, `redirectIfLoggedIn`)  
  - Firestore security rules and compound indexes  
  - GitHub Actions workflows for dev (GitHub Pages) and prod (Vercel)  
  - Jest unit test suite for auth logic (17 tests passing)  
  - Updated README  
- **Testing**: All Unit tests passing on `master` before merge  
- **Status**: ✅ Complete  

---

### Sprint 2 — Patient Portal
- **Deliverables**
  - `patient.js` — submit request, fetch requests, live status listener, cancel logic  
  - Patient dashboard — real-time Firestore listener, status labels and filtering  
  - New request form — pharmacy dropdown loads from Firestore with demo fallback  
  - Request detail page — live status updates, cancel button, pharmacy contact  
  - Prescription upload removed (Firebase Storage not used)  
  - Logout fixed across all patient pages  
  - Firestore compound indexes updated, redundant single-field index removed  
- **Testing**: Unit + integration tests passing  
- **Status**: ✅ Complete  

---

### Sprint 3 — Pharmacy Dashboard
- **Deliverables**
  - `pharmacy.js` — order fetching, status updates, pharmacy registration  
  - Pharmacy dashboard — live orders, filtering, counts, setup modal  
  - Pharmacy order-detail — status action buttons, save notes, delivery badge, dispatched label  
  - Patient request-detail — delivery preference (pickup/delivery) with 9AM–9PM restriction  
  - Signup simplified — pharmacy details moved to dashboard setup modal  
  - Input validation — email regex, password strength, name and phone validation on login/signup  
  - Collected/cancelled orders hidden from All tab on both dashboards  
  - `patientName` and `pharmacyName` now stored in request documents  
  - Logout fixed and consistent across all pages  
  - `env.js` loading fixed on all pages  
- **Testing**: End‑to‑end tests validated request lifecycle  
- **Status**: ✅ Complete  

---

### Sprint 4 — Community Feed
- **Deliverables**
  - Community feed implementation  
  - Seed script for initial posts  
  - Final deployment to production  
- **Testing**: UAT validated posting, helpful counts, and category labels  
- **Status**: ✅ Complete  
