
# ShareCare — User Stories

## Epic 1: Authentication & Onboarding

---

### US-01: Patient Registration
**As a** diabetes patient,
**I want to** create an account with my name, email, and role,
**So that** I can access the medicine request portal and community feed.

**Acceptance Criteria:**
- User can register with first name, last name, email, and password
- Password must be at least 8 characters
- Role selection is required (Patient, Caregiver, Pharmacy)
- Duplicate email addresses are rejected with a clear error message
- On successful registration, user is redirected to the patient dashboard
- User document is created in Firestore with correct role

---

### US-02: Pharmacy Registration
**As a** pharmacy owner,
**I want to** register my pharmacy with its name, address, area, and phone number,
**So that** patients can find and send medicine requests to my pharmacy.

**Acceptance Criteria:**
- Pharmacy role selection reveals additional fields: name, address, area, phone
- All pharmacy fields are required before submission
- On successful registration, a pharmacy document is created in Firestore
- The user document is linked to the pharmacy document via pharmacyId
- Pharmacy owner is redirected to the pharmacy dashboard

---

### US-03: User Login
**As a** registered user,
**I want to** log in with my email and password,
**So that** I can access my personalised dashboard.

**Acceptance Criteria:**
- User can log in with valid email and password
- Invalid credentials show a clear error message
- Patient users are redirected to the patient dashboard
- Pharmacy users are redirected to the pharmacy dashboard
- If user navigated from a specific page before login, they are redirected back there
- Session persists across page refreshes

---

### US-04: User Logout
**As a** logged-in user,
**I want to** log out of my account,
**So that** my session is securely ended.

**Acceptance Criteria:**
- Logout button is accessible from every authenticated page via the sidebar
- Clicking logout calls Firebase signOut and clears the session
- User is redirected to the landing page after logout
- Navigating back after logout redirects to login, not the dashboard

---

## Epic 2: Medicine Request Portal — Patient

---

### US-05: Submit Medicine Request
**As a** patient,
**I want to** submit a medicine restock request to a pharmacy,
**So that** I can get my medicines without calling or visiting in advance.

**Acceptance Criteria:**
- Patient can select a pharmacy from a list loaded from Firestore
- Patient can add one or more medicines with name and quantity
- Patient can specify a preferred pickup time (Morning, Afternoon, Evening, Any)
- Patient can add optional notes for the pharmacy
- At least one medicine must be added before submission
- On successful submission, request is saved to Firestore with status "pending"
- Patient is redirected to the dashboard after submission
- Request appears immediately on the dashboard

---

### US-06: View My Requests
**As a** patient,
**I want to** see all my medicine requests and their current status,
**So that** I know when my medicines are ready for pickup.

**Acceptance Criteria:**
- Dashboard shows all requests ordered by most recent first
- Each request shows medicine names, pharmacy, pickup preference, and status
- Status counts (Total, Pending, Ready, Collected) are shown at the top
- Requests can be filtered by status using tab buttons
- Dashboard updates in real time when pharmacy changes a request's status
- Empty state is shown when no requests exist

---

### US-07: View Request Detail
**As a** patient,
**I want to** view the full details of a specific request,
**So that** I can track its progress and see any notes from the pharmacy.

**Acceptance Criteria:**
- Request detail page shows all medicines, quantities, pharmacy, and pickup time
- A status timeline shows the progression from Pending to Collected
- Pharmacy notes are displayed if added
- Pharmacy contact details (phone, address) are shown
- Status updates in real time via Firestore listener
- Cancel button is visible only when status is "pending"

---

### US-08: Cancel a Request
**As a** patient,
**I want to** cancel a pending medicine request,
**So that** I can withdraw it if my plans change.

**Acceptance Criteria:**
- Cancel button is only available when request status is "pending"
- Confirmation prompt is shown before cancellation
- On confirmation, request status is updated to "cancelled"
- Cancelled requests are still visible in the dashboard with cancelled status
- Cancel button is hidden for confirmed, ready, or collected requests

---

## Epic 3: Medicine Request Portal — Pharmacy

---

### US-09: View Incoming Orders
**As a** pharmacy owner,
**I want to** see all medicine requests sent to my pharmacy,
**So that** I can manage and fulfil them efficiently.

**Acceptance Criteria:**
- Dashboard shows all orders for the pharmacy ordered by most recent first
- Each order shows patient name, medicines, pickup preference, and status
- Order counts (Pending, Confirmed, Ready, Collected) are shown at the top
- NEW badge is shown on pending orders
- Notification dot appears when there are pending orders
- Orders can be filtered by status
- Dashboard updates in real time

---

### US-10: Update Order Status
**As a** pharmacy owner,
**I want to** update the status of a medicine request,
**So that** the patient is informed of their order's progress.

**Acceptance Criteria:**
- Pharmacy can move an order through: Pending → Confirmed → Ready → Collected
- Status can only move forward in the defined sequence
- Both Pending and Confirmed orders can be cancelled by the pharmacy
- Status update is reflected immediately on the patient's dashboard and detail page
- Action button label changes based on current status

---

### US-11: Add Notes to an Order
**As a** pharmacy owner,
**I want to** add notes to a patient's order,
**So that** I can communicate important information like delays or substitutions.

**Acceptance Criteria:**
- Pharmacy can type a note in the order detail page
- Note is saved to Firestore on clicking Save Note
- Note is visible to the patient on their request detail page
- Notes can be updated after being saved

---

## Epic 4: Community Feed

---

### US-12: Browse Community Feed
**As a** guest or logged-in user,
**I want to** browse community posts without logging in,
**So that** I can discover helpful content before deciding to join.

**Acceptance Criteria:**
- Community feed is accessible without authentication
- Posts are shown with title, author, category, excerpt, and helpful count
- Posts can be filtered by category
- A banner prompts guests to sign in to interact
- Medical disclaimer is shown prominently

---

### US-13: Create a Community Post
**As a** logged-in patient or caregiver,
**I want to** share a post with the community,
**So that** others can benefit from my experience.

**Acceptance Criteria:**
- User must be logged in to create a post
- Post requires a category, title, and body (minimum 100 characters)
- Optional tags can be added (up to 5)
- User must confirm the post is personal experience only via a disclaimer checkbox
- Post is saved to Firestore and appears in the feed immediately

---

### US-14: Interact with a Post
**As a** logged-in user,
**I want to** mark posts as helpful and save them,
**So that** I can engage with content and find it again later.

**Acceptance Criteria:**
- Logged-in users can mark a post as helpful
- Logged-in users can save a post to their saved list
- Save state persists across sessions

---

### US-15: Comment on a Post
**As a** logged-in user,
**I want to** comment on community posts,
**So that** I can ask questions or share my own related experience.

**Acceptance Criteria:**
- Logged-in users can add comments to any post
- Comments are shown in chronological order
- Each comment shows author name and timestamp
- Comment count is shown on the post card in the feed

---

### US-16: Report Inappropriate Content
**As a** logged-in user,
**I want to** report a post or comment that violates community guidelines,
**So that** the community remains safe and appropriate.

**Acceptance Criteria:**
- Report link is available on every post detail page
- Clicking report saves a report document to Firestore
- User receives confirmation that the report was submitted

---

## Epic 5: Safety & Moderation

---

### US-17: View Medical Disclaimer
**As a** user,
**I want to** see a clear disclaimer that the community content is not medical advice,
**So that** I understand the limitations of peer-shared information.

**Acceptance Criteria:**
- Disclaimer is shown on the community feed page
- Disclaimer is shown on every post detail page
- Disclaimer is shown on the new post form
- Disclaimer text clearly states content is personal experience only

---

## Story Points Summary

| Epic | Stories | Priority |
|---|---|---|
| Authentication & Onboarding | US-01 to US-04 | Must Have |
| Medicine Portal — Patient | US-05 to US-08 | Must Have |
| Medicine Portal — Pharmacy | US-09 to US-11 | Must Have |
| Community Feed | US-12 to US-16 | Should Have |
| Safety & Moderation | US-17 | Must Have |