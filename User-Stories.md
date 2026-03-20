<html><head></head><body><h1>ShareCare — User Stories</h1>
<h2>Epic 1: Authentication &amp; Onboarding</h2>
<hr>
<h3>US-01: Patient Registration</h3>
<p><strong>As a</strong> diabetes patient,
<strong>I want to</strong> create an account with my name, email, and role,
<strong>So that</strong> I can access the medicine request portal and community feed.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>User can register with first name, last name, email, and password</li>
<li>First and last name must contain only letters (2–50 characters)</li>
<li>Email must be in a valid format</li>
<li>Password must be at least 8 characters and contain at least one letter and one number</li>
<li>Role selection is required (Patient, Caregiver, Pharmacy)</li>
<li>Duplicate email addresses are rejected with a clear error message</li>
<li>On successful registration, user is redirected to the patient dashboard</li>
<li>User document is created in Firestore with correct role</li>
</ul>
<hr>
<h3>US-02: Pharmacy Registration</h3>
<p><strong>As a</strong> pharmacy owner,
<strong>I want to</strong> register my pharmacy details after signing up,
<strong>So that</strong> patients can find and send medicine requests to my pharmacy.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>Pharmacy user signs up with name, email, password, and pharmacy role</li>
<li>On first login, dashboard shows a "Pharmacy not set up" state with a Set Up Pharmacy button</li>
<li>Clicking the button opens a modal to enter pharmacy name, address, area, and phone</li>
<li>All pharmacy fields are required before saving</li>
<li>Phone number must be in a valid numeric format</li>
<li>On save, a pharmacy document is created in Firestore and linked to the user via pharmacyId</li>
<li>Dashboard reloads and shows the order management view</li>
</ul>
<hr>
<h3>US-03: User Login</h3>
<p><strong>As a</strong> registered user,
<strong>I want to</strong> log in with my email and password,
<strong>So that</strong> I can access my personalised dashboard.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>User can log in with valid email and password</li>
<li>Email format is validated before submission</li>
<li>Invalid credentials show a clear error message</li>
<li>Patient users are redirected to the patient dashboard</li>
<li>Pharmacy users are redirected to the pharmacy dashboard</li>
<li>If user navigated from a specific page before login, they are redirected back there</li>
<li>Session persists across page refreshes</li>
</ul>
<hr>
<h3>US-04: User Logout</h3>
<p><strong>As a</strong> logged-in user,
<strong>I want to</strong> log out of my account,
<strong>So that</strong> my session is securely ended.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>Logout button is accessible from every authenticated page via the sidebar</li>
<li>Clicking logout calls Firebase signOut and clears the session</li>
<li>User is redirected to the landing page after logout</li>
<li>Navigating back after logout redirects to login, not the dashboard</li>
</ul>
<hr>
<h2>Epic 2: Medicine Request Portal — Patient</h2>
<hr>
<h3>US-05: Submit Medicine Request</h3>
<p><strong>As a</strong> patient,
<strong>I want to</strong> submit a medicine restock request to a pharmacy,
<strong>So that</strong> I can get my medicines without calling or visiting in advance.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>Patient can select a pharmacy from a list loaded from Firestore</li>
<li>If no pharmacies are registered, a set of demo pharmacies is shown as fallback</li>
<li>Patient can add one or more medicines with name and quantity</li>
<li>Patient can specify a preferred pickup time (Morning, Afternoon, Evening, Any)</li>
<li>Patient can add optional notes for the pharmacy</li>
<li>At least one medicine must be added before submission</li>
<li>Medicine name is required and quantity must be at least 1</li>
<li>On successful submission, request is saved to Firestore with status "pending"</li>
<li>Request includes patientName and pharmacyName for display purposes</li>
<li>Patient is redirected to the dashboard after submission</li>
</ul>
<hr>
<h3>US-06: View My Requests</h3>
<p><strong>As a</strong> patient,
<strong>I want to</strong> see all my medicine requests and their current status,
<strong>So that</strong> I know when my medicines are ready for pickup.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>Dashboard shows all requests ordered by most recent first</li>
<li>Each request shows medicine names, pharmacy, pickup preference, and status</li>
<li>Status counts (Total, Pending, Ready, Collected) are shown at the top</li>
<li>Requests can be filtered by status using tab buttons</li>
<li>Collected and cancelled requests are hidden from the All tab</li>
<li>Dashboard updates in real time when pharmacy changes a request's status</li>
<li>Empty state is shown when no requests exist</li>
</ul>
<hr>
<h3>US-07: View Request Detail</h3>
<p><strong>As a</strong> patient,
<strong>I want to</strong> view the full details of a specific request,
<strong>So that</strong> I can track its progress and see any notes from the pharmacy.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>Request detail page shows all medicines, quantities, pharmacy, and pickup time</li>
<li>A status timeline shows the progression from Pending to Collected</li>
<li>Pharmacy notes are displayed if added</li>
<li>Pharmacy contact details (phone, address) are shown</li>
<li>Status updates in real time via Firestore listener</li>
<li>Cancel button is visible only when status is "pending"</li>
</ul>
<hr>
<h3>US-08: Cancel a Request</h3>
<p><strong>As a</strong> patient,
<strong>I want to</strong> cancel a pending medicine request,
<strong>So that</strong> I can withdraw it if my plans change.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>Cancel button is only available when request status is "pending"</li>
<li>Confirmation prompt is shown before cancellation</li>
<li>On confirmation, request status is updated to "cancelled"</li>
<li>Cancelled requests are still visible in the dashboard under the Cancelled tab</li>
<li>Cancel button is hidden for confirmed, ready, or collected requests</li>
</ul>
<hr>
<h3>US-09: Choose Delivery or Pickup</h3>
<p><strong>As a</strong> patient,
<strong>I want to</strong> choose whether to pick up my order or have it delivered,
<strong>So that</strong> I can receive my medicines in the most convenient way.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>When request status changes to "ready", a delivery preference section appears</li>
<li>Patient can choose between "Pick up in person" or "Request delivery"</li>
<li>Delivery option is only available between 9 AM and 9 PM</li>
<li>If delivery is selected outside allowed hours, a warning is shown and selection is blocked</li>
<li>On selection, preference is saved to Firestore as deliveryPreference field</li>
<li>Once saved, the options are replaced with a confirmation message</li>
<li>Selection persists across page refreshes via Firestore</li>
</ul>
<hr>
<h2>Epic 3: Medicine Request Portal — Pharmacy</h2>
<hr>
<h3>US-10: View Incoming Orders</h3>
<p><strong>As a</strong> pharmacy owner,
<strong>I want to</strong> see all medicine requests sent to my pharmacy,
<strong>So that</strong> I can manage and fulfil them efficiently.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>Dashboard shows all active orders (pending, confirmed, ready) by default</li>
<li>Collected and cancelled orders are hidden from the All tab</li>
<li>Each order shows patient name, medicines, pickup preference, and status</li>
<li>Order counts (Pending, Confirmed, Ready, Collected) are shown at the top</li>
<li>NEW badge is shown on pending orders</li>
<li>Orders can be filtered by status using tab buttons</li>
<li>Dashboard updates in real time</li>
</ul>
<hr>
<h3>US-11: Update Order Status</h3>
<p><strong>As a</strong> pharmacy owner,
<strong>I want to</strong> update the status of a medicine request,
<strong>So that</strong> the patient is informed of their order's progress.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>Pharmacy can move an order through: Pending → Confirmed → Ready → Collected</li>
<li>Status can only move forward in the defined sequence</li>
<li>Pending and Confirmed orders can be cancelled by the pharmacy</li>
<li>If patient requested delivery and status is ready, button shows "Mark as Dispatched" instead of "Mark as Collected"</li>
<li>A "Delivery Requested" badge is shown on orders where patient chose delivery</li>
<li>Status update is reflected immediately on the patient's dashboard and detail page</li>
</ul>
<hr>
<h3>US-12: Add Notes to an Order</h3>
<p><strong>As a</strong> pharmacy owner,
<strong>I want to</strong> add notes to a patient's order,
<strong>So that</strong> I can communicate important information like delays or substitutions.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>Pharmacy can type a note in the order detail page</li>
<li>Note is saved to Firestore on clicking Save Note</li>
<li>Note is visible to the patient on their request detail page</li>
<li>Notes can be updated after being saved</li>
</ul>
<hr>
<h2>Epic 4: Community Feed</h2>
<hr>
<h3>US-13: Browse Community Feed</h3>
<p><strong>As a</strong> guest or logged-in user,
<strong>I want to</strong> browse community posts without logging in,
<strong>So that</strong> I can discover helpful content before deciding to join.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>Community feed is accessible without authentication</li>
<li>Posts are shown with title, author, category, excerpt, and helpful count</li>
<li>Posts can be filtered by category (Recipes, Exercise, Snacks, Support, Tips &amp; Tricks, Ask Community)</li>
<li>Posts can be sorted by Latest, Most Helpful, or Trending</li>
<li>A banner prompts guests to sign in to interact</li>
<li>Medical disclaimer is shown prominently</li>
</ul>
<hr>
<h3>US-14: Create a Community Post</h3>
<p><strong>As a</strong> logged-in patient or caregiver,
<strong>I want to</strong> share a post with the community,
<strong>So that</strong> others can benefit from my experience.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>User must be logged in to create a post</li>
<li>Post requires a category, title, and body</li>
<li>Optional tags can be added (up to 5)</li>
<li>User must confirm the post is personal experience only via a disclaimer checkbox</li>
<li>Post is saved to Firestore and appears in the feed immediately</li>
</ul>
<hr>
<h3>US-15: Interact with a Post</h3>
<p><strong>As a</strong> logged-in user,
<strong>I want to</strong> mark posts as helpful and save them,
<strong>So that</strong> I can engage with content and find it again later.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>Logged-in users can mark a post as helpful</li>
<li>Logged-in users can save a post to their saved list</li>
<li>Save state persists across sessions</li>
</ul>
<hr>
<h3>US-16: Comment on a Post</h3>
<p><strong>As a</strong> logged-in user,
<strong>I want to</strong> comment on community posts,
<strong>So that</strong> I can ask questions or share my own related experience.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>Logged-in users can add comments to any post</li>
<li>Comments are shown in chronological order</li>
<li>Each comment shows author name and timestamp</li>
<li>Comment count is shown on the post card in the feed</li>
</ul>
<hr>
<h3>US-17: Report Inappropriate Content</h3>
<p><strong>As a</strong> logged-in user,
<strong>I want to</strong> report a post or comment that violates community guidelines,
<strong>So that</strong> the community remains safe and appropriate.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>Report link is available on every post detail page</li>
<li>Clicking report saves a report document to Firestore</li>
<li>User receives confirmation that the report was submitted</li>
</ul>
<hr>
<h2>Epic 5: Safety &amp; Moderation</h2>
<hr>
<h3>US-18: View Medical Disclaimer</h3>
<p><strong>As a</strong> user,
<strong>I want to</strong> see a clear disclaimer that the community content is not medical advice,
<strong>So that</strong> I understand the limitations of peer-shared information.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>Disclaimer is shown on the community feed page</li>
<li>Disclaimer is shown on every post detail page</li>
<li>Disclaimer is shown on the new post form</li>
<li>Disclaimer text clearly states content is personal experience only</li>
</ul>
<hr>
<h2>Story Points Summary</h2>

Epic | Stories | Status | Priority
-- | -- | -- | --
Authentication & Onboarding | US-01 to US-04 | ✅ Complete | Must Have
Medicine Portal — Patient | US-05 to US-09 | ✅ Complete | Must Have
Medicine Portal — Pharmacy | US-10 to US-12 | ✅ Complete | Must Have
Community Feed | US-13 to US-17 | 🔲 Sprint 4 | Should Have
Safety & Moderation | US-18 | 🔲 Sprint 4 | Must Have

</body></html><html><head></head><body><h1>ShareCare — User Stories</h1>
<h2>Epic 1: Authentication &amp; Onboarding</h2>
<hr>
<h3>US-01: Patient Registration</h3>
<p><strong>As a</strong> diabetes patient,
<strong>I want to</strong> create an account with my name, email, and role,
<strong>So that</strong> I can access the medicine request portal and community feed.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>User can register with first name, last name, email, and password</li>
<li>First and last name must contain only letters (2–50 characters)</li>
<li>Email must be in a valid format</li>
<li>Password must be at least 8 characters and contain at least one letter and one number</li>
<li>Role selection is required (Patient, Caregiver, Pharmacy)</li>
<li>Duplicate email addresses are rejected with a clear error message</li>
<li>On successful registration, user is redirected to the patient dashboard</li>
<li>User document is created in Firestore with correct role</li>
</ul>
<hr>
<h3>US-02: Pharmacy Registration</h3>
<p><strong>As a</strong> pharmacy owner,
<strong>I want to</strong> register my pharmacy details after signing up,
<strong>So that</strong> patients can find and send medicine requests to my pharmacy.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>Pharmacy user signs up with name, email, password, and pharmacy role</li>
<li>On first login, dashboard shows a "Pharmacy not set up" state with a Set Up Pharmacy button</li>
<li>Clicking the button opens a modal to enter pharmacy name, address, area, and phone</li>
<li>All pharmacy fields are required before saving</li>
<li>Phone number must be in a valid numeric format</li>
<li>On save, a pharmacy document is created in Firestore and linked to the user via pharmacyId</li>
<li>Dashboard reloads and shows the order management view</li>
</ul>
<hr>
<h3>US-03: User Login</h3>
<p><strong>As a</strong> registered user,
<strong>I want to</strong> log in with my email and password,
<strong>So that</strong> I can access my personalised dashboard.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>User can log in with valid email and password</li>
<li>Email format is validated before submission</li>
<li>Invalid credentials show a clear error message</li>
<li>Patient users are redirected to the patient dashboard</li>
<li>Pharmacy users are redirected to the pharmacy dashboard</li>
<li>If user navigated from a specific page before login, they are redirected back there</li>
<li>Session persists across page refreshes</li>
</ul>
<hr>
<h3>US-04: User Logout</h3>
<p><strong>As a</strong> logged-in user,
<strong>I want to</strong> log out of my account,
<strong>So that</strong> my session is securely ended.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>Logout button is accessible from every authenticated page via the sidebar</li>
<li>Clicking logout calls Firebase signOut and clears the session</li>
<li>User is redirected to the landing page after logout</li>
<li>Navigating back after logout redirects to login, not the dashboard</li>
</ul>
<hr>
<h2>Epic 2: Medicine Request Portal — Patient</h2>
<hr>
<h3>US-05: Submit Medicine Request</h3>
<p><strong>As a</strong> patient,
<strong>I want to</strong> submit a medicine restock request to a pharmacy,
<strong>So that</strong> I can get my medicines without calling or visiting in advance.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>Patient can select a pharmacy from a list loaded from Firestore</li>
<li>If no pharmacies are registered, a set of demo pharmacies is shown as fallback</li>
<li>Patient can add one or more medicines with name and quantity</li>
<li>Patient can specify a preferred pickup time (Morning, Afternoon, Evening, Any)</li>
<li>Patient can add optional notes for the pharmacy</li>
<li>At least one medicine must be added before submission</li>
<li>Medicine name is required and quantity must be at least 1</li>
<li>On successful submission, request is saved to Firestore with status "pending"</li>
<li>Request includes patientName and pharmacyName for display purposes</li>
<li>Patient is redirected to the dashboard after submission</li>
</ul>
<hr>
<h3>US-06: View My Requests</h3>
<p><strong>As a</strong> patient,
<strong>I want to</strong> see all my medicine requests and their current status,
<strong>So that</strong> I know when my medicines are ready for pickup.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>Dashboard shows all requests ordered by most recent first</li>
<li>Each request shows medicine names, pharmacy, pickup preference, and status</li>
<li>Status counts (Total, Pending, Ready, Collected) are shown at the top</li>
<li>Requests can be filtered by status using tab buttons</li>
<li>Collected and cancelled requests are hidden from the All tab</li>
<li>Dashboard updates in real time when pharmacy changes a request's status</li>
<li>Empty state is shown when no requests exist</li>
</ul>
<hr>
<h3>US-07: View Request Detail</h3>
<p><strong>As a</strong> patient,
<strong>I want to</strong> view the full details of a specific request,
<strong>So that</strong> I can track its progress and see any notes from the pharmacy.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>Request detail page shows all medicines, quantities, pharmacy, and pickup time</li>
<li>A status timeline shows the progression from Pending to Collected</li>
<li>Pharmacy notes are displayed if added</li>
<li>Pharmacy contact details (phone, address) are shown</li>
<li>Status updates in real time via Firestore listener</li>
<li>Cancel button is visible only when status is "pending"</li>
</ul>
<hr>
<h3>US-08: Cancel a Request</h3>
<p><strong>As a</strong> patient,
<strong>I want to</strong> cancel a pending medicine request,
<strong>So that</strong> I can withdraw it if my plans change.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>Cancel button is only available when request status is "pending"</li>
<li>Confirmation prompt is shown before cancellation</li>
<li>On confirmation, request status is updated to "cancelled"</li>
<li>Cancelled requests are still visible in the dashboard under the Cancelled tab</li>
<li>Cancel button is hidden for confirmed, ready, or collected requests</li>
</ul>
<hr>
<h3>US-09: Choose Delivery or Pickup</h3>
<p><strong>As a</strong> patient,
<strong>I want to</strong> choose whether to pick up my order or have it delivered,
<strong>So that</strong> I can receive my medicines in the most convenient way.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>When request status changes to "ready", a delivery preference section appears</li>
<li>Patient can choose between "Pick up in person" or "Request delivery"</li>
<li>Delivery option is only available between 9 AM and 9 PM</li>
<li>If delivery is selected outside allowed hours, a warning is shown and selection is blocked</li>
<li>On selection, preference is saved to Firestore as deliveryPreference field</li>
<li>Once saved, the options are replaced with a confirmation message</li>
<li>Selection persists across page refreshes via Firestore</li>
</ul>
<hr>
<h2>Epic 3: Medicine Request Portal — Pharmacy</h2>
<hr>
<h3>US-10: View Incoming Orders</h3>
<p><strong>As a</strong> pharmacy owner,
<strong>I want to</strong> see all medicine requests sent to my pharmacy,
<strong>So that</strong> I can manage and fulfil them efficiently.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>Dashboard shows all active orders (pending, confirmed, ready) by default</li>
<li>Collected and cancelled orders are hidden from the All tab</li>
<li>Each order shows patient name, medicines, pickup preference, and status</li>
<li>Order counts (Pending, Confirmed, Ready, Collected) are shown at the top</li>
<li>NEW badge is shown on pending orders</li>
<li>Orders can be filtered by status using tab buttons</li>
<li>Dashboard updates in real time</li>
</ul>
<hr>
<h3>US-11: Update Order Status</h3>
<p><strong>As a</strong> pharmacy owner,
<strong>I want to</strong> update the status of a medicine request,
<strong>So that</strong> the patient is informed of their order's progress.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>Pharmacy can move an order through: Pending → Confirmed → Ready → Collected</li>
<li>Status can only move forward in the defined sequence</li>
<li>Pending and Confirmed orders can be cancelled by the pharmacy</li>
<li>If patient requested delivery and status is ready, button shows "Mark as Dispatched" instead of "Mark as Collected"</li>
<li>A "Delivery Requested" badge is shown on orders where patient chose delivery</li>
<li>Status update is reflected immediately on the patient's dashboard and detail page</li>
</ul>
<hr>
<h3>US-12: Add Notes to an Order</h3>
<p><strong>As a</strong> pharmacy owner,
<strong>I want to</strong> add notes to a patient's order,
<strong>So that</strong> I can communicate important information like delays or substitutions.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>Pharmacy can type a note in the order detail page</li>
<li>Note is saved to Firestore on clicking Save Note</li>
<li>Note is visible to the patient on their request detail page</li>
<li>Notes can be updated after being saved</li>
</ul>
<hr>
<h2>Epic 4: Community Feed</h2>
<hr>
<h3>US-13: Browse Community Feed</h3>
<p><strong>As a</strong> guest or logged-in user,
<strong>I want to</strong> browse community posts without logging in,
<strong>So that</strong> I can discover helpful content before deciding to join.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>Community feed is accessible without authentication</li>
<li>Posts are shown with title, author, category, excerpt, and helpful count</li>
<li>Posts can be filtered by category (Recipes, Exercise, Snacks, Support, Tips &amp; Tricks, Ask Community)</li>
<li>Posts can be sorted by Latest, Most Helpful, or Trending</li>
<li>A banner prompts guests to sign in to interact</li>
<li>Medical disclaimer is shown prominently</li>
</ul>
<hr>
<h3>US-14: Create a Community Post</h3>
<p><strong>As a</strong> logged-in patient or caregiver,
<strong>I want to</strong> share a post with the community,
<strong>So that</strong> others can benefit from my experience.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>User must be logged in to create a post</li>
<li>Post requires a category, title, and body</li>
<li>Optional tags can be added (up to 5)</li>
<li>User must confirm the post is personal experience only via a disclaimer checkbox</li>
<li>Post is saved to Firestore and appears in the feed immediately</li>
</ul>
<hr>
<h3>US-15: Interact with a Post</h3>
<p><strong>As a</strong> logged-in user,
<strong>I want to</strong> mark posts as helpful and save them,
<strong>So that</strong> I can engage with content and find it again later.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>Logged-in users can mark a post as helpful</li>
<li>Logged-in users can save a post to their saved list</li>
<li>Save state persists across sessions</li>
</ul>
<hr>
<h3>US-16: Comment on a Post</h3>
<p><strong>As a</strong> logged-in user,
<strong>I want to</strong> comment on community posts,
<strong>So that</strong> I can ask questions or share my own related experience.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>Logged-in users can add comments to any post</li>
<li>Comments are shown in chronological order</li>
<li>Each comment shows author name and timestamp</li>
<li>Comment count is shown on the post card in the feed</li>
</ul>
<hr>
<h3>US-17: Report Inappropriate Content</h3>
<p><strong>As a</strong> logged-in user,
<strong>I want to</strong> report a post or comment that violates community guidelines,
<strong>So that</strong> the community remains safe and appropriate.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>Report link is available on every post detail page</li>
<li>Clicking report saves a report document to Firestore</li>
<li>User receives confirmation that the report was submitted</li>
</ul>
<hr>
<h2>Epic 5: Safety &amp; Moderation</h2>
<hr>
<h3>US-18: View Medical Disclaimer</h3>
<p><strong>As a</strong> user,
<strong>I want to</strong> see a clear disclaimer that the community content is not medical advice,
<strong>So that</strong> I understand the limitations of peer-shared information.</p>
<p><strong>Acceptance Criteria:</strong></p>
<ul>
<li>Disclaimer is shown on the community feed page</li>
<li>Disclaimer is shown on every post detail page</li>
<li>Disclaimer is shown on the new post form</li>
<li>Disclaimer text clearly states content is personal experience only</li>
</ul>
<hr>
<h2>Story Points Summary</h2>

Epic | Stories | Status | Priority
-- | -- | -- | --
Authentication & Onboarding | US-01 to US-04 | ✅ Complete | Must Have
Medicine Portal — Patient | US-05 to US-09 | ✅ Complete | Must Have
Medicine Portal — Pharmacy | US-10 to US-12 | ✅ Complete | Must Have
Community Feed | US-13 to US-17 | 🔲 Sprint 4 | Should Have
Safety & Moderation | US-18 | 🔲 Sprint 4 | Must Have

</body></html>