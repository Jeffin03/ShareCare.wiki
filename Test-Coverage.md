# 📋 Main Test Cases Overview

| Test Area            | Key Scenarios                                                                 | Expected Outcome |
|----------------------|-------------------------------------------------------------------------------|------------------|
| **Authentication**   | Patient & Pharmacy sign-up validation, redirects, error handling              | Accounts created, redirected to correct dashboards, clear error messages |
| **Input Validation** | Names, emails, passwords, roles, phone numbers, posts, medicines              | Invalid inputs flagged, valid inputs accepted |
| **Community Module** | Post creation, category validation, helpful count, edit permissions           | Posts stored correctly, categories/icons mapped, helpful count formatted |
| **Patient Workflow** | Request creation, medicine validation, cancellation, delivery preference       | Requests stored with status `pending`, errors shown for invalid medicines, delivery/pickup labels correct |
| **Pharmacy Workflow**| Request handling, status updates, delivery preference                         | Status updated (`confirmed`, `ready`), consistent labels across patient & pharmacy views |
| **Status Handling**  | Status labels and CSS classes across modules                                  | Consistent labels and styles, “Unknown” fallback for invalid statuses |
| **Integration Flow** | Auth ↔ Patient, Auth ↔ Pharmacy, Patient ↔ Pharmacy, Community ↔ Auth          | Smooth data flow, role-based redirects, authenticated posting |
| **Error Handling**   | Invalid inputs across modules                                                 | Appropriate error messages without breaking flow |
| **Delivery Flow**    | Delivery vs pickup preference integrated across modules                       | Correct labels shown throughout workflow |
| **E2E Journeys**     | Full patient & pharmacy lifecycle: sign-up → request → processing → delivery   | Seamless workflow, synchronized status updates |
| **UAT Scenarios**    | Business acceptance: usability, reliability, stakeholder criteria             | Meets acceptance criteria, ready for deployment |


# Unit Tests 

## `auth.test.js`

| Function              | Test Case Description                                    | Expected Outcome |
|-----------------------|----------------------------------------------------------|------------------|
| **getRedirectTarget** | Patient default redirect                                 | `/patient/dashboard.html` |
|                       | Pharmacy default redirect                                | `/pharmacy/dashboard.html` |
|                       | Intended path overrides (patient/pharmacy)               | Uses intended path |
| **validateSignUpInput** | Valid patient/pharmacy inputs                          | No errors |
|                       | Empty/single char name                                   | Error: Name required |
|                       | Invalid email                                            | Error: Valid email required |
|                       | Short password                                           | Error: ≥8 chars required |
|                       | Invalid role                                             | Error: Invalid role |
|                       | Multiple invalid inputs                                  | Multiple errors returned |
| **mapFirebaseAuthError** | Maps Firebase codes (email-in-use, wrong-password, etc.) | Correct user-friendly message |
|                       | Unknown error code                                       | Fallback message |
| **buildUserData**     | Builds patient/pharmacy user object                      | Correct fields set |
| **getStatusLabel**    | Pending, ready, collected                                | Correct labels |
|                       | Unknown status                                           | “Unknown” |
| **validateEmail**     | Valid formats                                            | True |
|                       | Invalid formats (missing @, domain, spaces, empty)       | False |
| **validatePassword**  | Valid (letters+numbers, mixed case)                      | Null (no error) |
|                       | Invalid (too short, only letters, only numbers)          | Error message |
| **validateName**      | Valid (simple, hyphen, apostrophe)                       | True |
|                       | Invalid (single char, numbers, special chars, empty)     | False |
| **validatePhone**     | Valid (digits, dashes, country code)                     | True |
|                       | Invalid (letters, too short, empty)                      | False |

---

## `community.test.js`

| Function              | Test Case Description                                    | Expected Outcome |
|-----------------------|----------------------------------------------------------|------------------|
| **validatePost**      | Valid post                                               | No errors |
|                       | Invalid title (empty, whitespace, null, >120 chars)      | Title error |
|                       | Invalid body (empty, whitespace, null)                   | Body error |
|                       | Invalid category (null, empty, not allowed)              | Category error |
|                       | Multiple invalid fields                                  | Multiple errors |
|                       | Accepts all six valid categories                         | No category error |
| **getCategoryLabel**  | Valid categories                                         | Correct label |
|                       | Invalid/null/empty category                              | “Unknown” |
| **getCategoryIcon**   | Valid categories                                         | Correct Remixicon class |
|                       | Invalid/null category                                    | Fallback icon |
| **formatHelpfulCount**| 0, <1000, thousands, millions                            | Correct formatting (plain, k, m) |
|                       | Invalid inputs (negative, NaN, non-number)               | “0” |
| **canEditPost**       | Matching authorId/currentUserId                          | True |
|                       | Mismatch, null, empty, case difference                   | False |
| **buildPostData**     | Sets authorId, authorName, category, tags                | Correct values |
|                       | Trims title/body whitespace                              | Clean strings |
|                       | Defaults tags to empty if not provided/invalid           | Empty array |
|                       | Initializes helpfulCount, commentCount, helpfulBy        | Zero/empty |
|                       | Status defaults to pending                               | “pending” |
|                       | No createdAt field                                       | Undefined |

---

## `patient.test.js`

| Function              | Test Case Description                                    | Expected Outcome |
|-----------------------|----------------------------------------------------------|------------------|
| **getStatusLabel**    | Valid statuses (pending, confirmed, ready, collected, cancelled) | Correct labels |
|                       | Invalid status                                           | “Unknown” |
| **getStatusClass**    | Valid statuses                                           | Correct CSS class |
|                       | Invalid status                                           | `badge-gray` |
| **validateMedicines** | Valid medicines array                                    | No errors |
|                       | Empty/null array                                         | Error: Add medicine |
|                       | Empty name                                               | Error: Name required |
|                       | Quantity ≤0                                              | Error: Quantity ≥1 |
|                       | Multiple medicines with specific failures                | Specific error messages |
| **canCancel**         | Status = pending                                         | True |
|                       | Status = confirmed/ready/collected                       | False |
| **buildRequestData**  | Builds request with patient/pharmacy info, medicines, notes, pickup time | Correct fields, status pending |
| **isDeliveryAllowed** | Hours between 9 AM and <9 PM                             | True |
|                       | Before 9 AM, at/after 9 PM                               | False |
| **getDeliveryLabel**  | Preference = delivery                                    | Delivery message |
|                       | Preference = pickup                                      | Pickup message |
|                       | Unknown preference                                       | Empty string |

---

## `pharmacy.test.js`

| Function              | Test Case Description                                    | Expected Outcome |
|-----------------------|----------------------------------------------------------|------------------|
| **getStatusLabel**    | Valid statuses (pending, confirmed, ready, collected, cancelled) | Correct labels |
|                       | Invalid status                                           | “Unknown” |
| **getStatusClass**    | Valid statuses                                           | Correct CSS class |
|                       | Invalid status                                           | `badge-gray` |
| **validateMedicines** | Valid medicines array                                    | No errors |
|                       | Empty/null array                                         | Error: Add medicine |
|                       | Empty name                                               | Error: Name required |
|                       | Quantity ≤0                                              | Error: Quantity ≥1 |
|                       | Multiple medicines with specific failures                | Specific error messages |
| **canCancel**         | Status = pending                                         | True |
|                       | Status = confirmed/ready/collected                       | False |
| **buildRequestData**  | Builds request with patient/pharmacy info, medicines, notes, pickup time | Correct fields, status pending |
| **isDeliveryAllowed** | Hours between 9 AM and <9 PM                             | True |
|                       | Before 9 AM, at/after 9 PM                               | False |
| **getDeliveryLabel**  | Preference = delivery                                    | Delivery message |
|                       | Preference = pickup                                      | Pickup message |
|                       | Unknown preference                                       | Empty string |

---
# Integration Test 

## `integration.test.js`

| Function / Module     | Test Case Description                                    | Expected Outcome |
|-----------------------|----------------------------------------------------------|------------------|
| **Auth ↔ Patient**    | User sign‑up flows through validation and request creation | Valid patient request object created with correct defaults |
| **Auth ↔ Pharmacy**   | Pharmacy sign‑up and dashboard redirect                   | Pharmacy dashboard accessible with correct role mapping |
| **Community ↔ Auth**  | Posting requires valid authenticated user                 | Post created only if user is authenticated |
| **Patient ↔ Pharmacy**| Medicine request sent from patient to pharmacy            | Pharmacy receives request with correct medicines array |
| **Delivery Flow**     | Delivery preference integrated with pharmacy dispatch     | Correct delivery/pickup labels shown |
| **Error Handling**    | Invalid inputs across modules (auth, patient, community)  | Appropriate error messages returned without breaking flow |
| **Status Updates**    | Status changes propagate across patient and pharmacy views | Consistent status labels and CSS classes across modules |

---

### Notes
- Integration tests validate **cross‑module interactions** rather than isolated helper functions.  
- They ensure **auth, patient, pharmacy, and community modules** work together correctly.  
- Focus areas: **data flow, role‑based redirects, request building, error propagation, and status synchronization**.
# 

---

# End-to-End (E2E) Test 

## `e2e.test.js`

| Scenario              | Test Case Description                                    | Expected Outcome |
|-----------------------|----------------------------------------------------------|------------------|
| **Patient Sign-Up Flow** | New patient registers, validates inputs, redirected to dashboard | Patient account created, redirected to `/patient/dashboard.html` |
| **Pharmacy Sign-Up Flow** | Pharmacy registers, validates inputs, redirected to dashboard | Pharmacy account created, redirected to `/pharmacy/dashboard.html` |
| **Medicine Request Workflow** | Patient creates a request with medicines, notes, pickup time | Request stored with status `pending`, visible to pharmacy |
| **Pharmacy Processing** | Pharmacy confirms and updates request status            | Status changes to `confirmed` or `ready`, reflected in patient view |
| **Delivery Preference** | Patient selects delivery vs pickup                      | Correct delivery/pickup label shown throughout workflow |
| **Community Interaction** | Authenticated user posts in community, others mark helpful | Post created, helpful count increments correctly |
| **Error Handling**    | Invalid inputs during sign-up or request creation        | Appropriate error messages displayed, no crash |
| **Status Synchronization** | Status updates propagate across patient and pharmacy dashboards | Consistent labels and CSS classes across both views |
| **Cancellation Flow** | Patient cancels a pending request                        | Request marked as cancelled, pharmacy notified |
| **End-to-End Validation** | Full journey: sign-up → request → pharmacy processing → delivery/pickup | Smooth workflow, all modules integrated correctly |

---

### Notes
- E2E tests simulate **real user journeys** across the entire system.  
- They validate that **auth, patient, pharmacy, and community modules** work seamlessly together.  
- Focus areas: **account creation, request lifecycle, delivery/pickup preferences, community posting, error handling, and status synchronization**.

---

# User Acceptance Testing (UAT) 

## `uat.test.js`

| Scenario              | Test Case Description                                    | Expected Outcome |
|-----------------------|----------------------------------------------------------|------------------|
| **Patient Registration** | Patient can sign up with valid details                  | Account created, redirected to patient dashboard |
| **Pharmacy Registration** | Pharmacy can sign up with valid details                | Account created, redirected to pharmacy dashboard |
| **Medicine Request Creation** | Patient submits request with medicines, notes, pickup time | Request stored with status `pending` |
| **Pharmacy Request Handling** | Pharmacy views and processes patient requests       | Status updated to `confirmed` or `ready`, visible to patient |
| **Delivery Preference** | Patient chooses delivery vs pickup                      | Correct label shown in patient and pharmacy views |
| **Cancellation Flow** | Patient cancels a pending request                        | Request marked as `cancelled`, pharmacy notified |
| **Community Posting** | Authenticated user posts in community                    | Post visible under correct category, helpful count works |
| **Error Messaging**   | Invalid inputs during sign-up or request creation        | Clear error messages displayed, no system crash |
| **Status Synchronization** | Status updates propagate across patient and pharmacy dashboards | Consistent labels and CSS classes |
| **Business Acceptance Criteria** | Full workflow tested against stakeholder requirements | Meets acceptance criteria for usability, reliability, and correctness |

---

### Notes
- UAT validates that the system meets **business and stakeholder expectations**, not just technical correctness.  
- Focus areas: **account creation, request lifecycle, delivery/pickup preferences, cancellation, community posting, and error handling**.  
- Ensures the application is ready for **real-world deployment** and satisfies **end-user needs**.


