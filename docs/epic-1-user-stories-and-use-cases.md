# SGSITS Alumni Global Network  
## Epic 1: Alumni Profile Management  
### Requirements Specification: Refined User Stories and Use Cases  

---

### Epic Overview  
The **Alumni Profile Management** epic governs the creation, update, verification, and privacy control of alumni profiles on the SGSITS networking portal. It enables alumni to register, enrich their profiles with academic and professional details, upload verification documents, and manage visibility preferences. Admins can verify profiles and documents to ensure authenticity. This epic forms the foundation for search, communication, contribution tracking, and analytics.

---

### User Stories  

**User Story 1.1**  
As an **Alumni**, I want to register and create my profile so that I can join the network and be discoverable.

**User Story 1.2**  
As an **Alumni**, I want to update my personal, academic, and professional details so that my profile reflects my current status.

**User Story 1.3**  
As an **Alumni**, I want to upload a profile photo and supporting documents (e.g., degree certificate, ID proof) so that my identity can be verified.

**User Story 1.4**  
As an **Admin**, I want to review and verify alumni profiles and documents so that only authentic users are listed.

**User Story 1.5**  
As an **Alumni**, I want to control the visibility of my contact and personal information so that my privacy preferences are respected.

**User Story 1.6**  
As an **Admin**, I want to view verification status and profile completeness metrics so that I can monitor onboarding progress.

---

### Use Cases  

#### Use Case 1.1: Alumni Registration and Profile Creation  

- **Actors:** Alumni, System  
- **Preconditions:**  
  - Alumni has a valid email address and mobile number.  
  - System is operational and registration is open.

- **Basic Flow:**  
  1. Alumni accesses the registration page.  
  2. Fills in required fields: Full Name, Email, Mobile, Year of Graduation, Branch, Password.  
  3. Submits the form.  
  4. System validates inputs and creates a user account in “Pending Verification” status.  
  5. System sends email verification link and optional OTP to mobile.  
  6. Alumni verifies email and/or mobile.  
  7. System activates account and redirects to profile completion page.  
  8. Alumni adds optional details (LinkedIn, employer, skills, location).

- **Alternative Flows:**  
  - 3a. If email already exists, system prompts for login or password recovery.  
  - 5a. If verification fails or expires, alumni can request a new link/OTP.  
  - 6a. If mobile verification is skipped, system flags profile as partially verified.

- **Postconditions:**  
  - Alumni account is created and verified.  
  - Profile is initialized and ready for enrichment.

---

#### Use Case 1.2: Update Alumni Profile Details  

- **Actors:** Alumni, System  
- **Preconditions:**  
  - Alumni is logged in.  
  - Profile exists.

- **Basic Flow:**  
  1. Alumni accesses profile dashboard.  
  2. Edits personal, academic, and professional fields.  
  3. Saves changes.  
  4. System validates inputs and updates profile.  
  5. Changes are reflected in search and analytics modules.

- **Alternative Flows:**  
  - 2a. Alumni can bulk update via LinkedIn sync (Epic 8).  
  - 4a. System flags invalid formats (e.g., malformed email, unsupported characters).

- **Postconditions:**  
  - Profile is updated and available for downstream modules.

---

#### Use Case 1.3: Upload Photograph and Supporting Documents  

- **Actors:** Alumni, System, Admin  
- **Preconditions:**  
  - Alumni is logged in.

- **Basic Flow:**  
  1. Alumni navigates to “Uploads” section.  
  2. Selects profile photo and document files (PDF, JPG, PNG).  
  3. System validates file type and size.  
  4. Files are uploaded to secure storage.  
  5. Admin receives notification of pending verification.  
  6. Admin reviews and approves/rejects each file.  
  7. Alumni receives status update.

- **Alternative Flows:**  
  - 3a. If file exceeds limits, system prompts for re-upload.  
  - 6a. Admin can request re-upload or clarification.

- **Postconditions:**  
  - Profile includes verified photo and documents.  
  - Verification status is updated.

---

#### Use Case 1.4: Admin Verification of Alumni Profiles  

- **Actors:** Admin, System  
- **Preconditions:**  
  - Profiles or documents are marked “Pending Verification”.

- **Basic Flow:**  
  1. Admin logs into verification dashboard.  
  2. Views queue of pending profiles and uploads.  
  3. Reviews profile data and documents.  
  4. Approves, rejects, or requests more info.  
  5. System updates verification status and logs action.  
  6. Alumni is notified.

- **Alternative Flows:**  
  - 4a. Admin escalates suspicious profiles for manual review.  
  - 5a. System tracks verification timestamps and reviewer ID.

- **Postconditions:**  
  - Verified profiles are searchable and trusted.  
  - Audit trail is maintained.

---

#### Use Case 1.5: Manage Alumni Profile Privacy Settings  

- **Actors:** Alumni, System  
- **Preconditions:**  
  - Alumni is logged in.

- **Basic Flow:**  
  1. Alumni accesses “Privacy Settings”.  
  2. Toggles visibility for fields like Email, Mobile, Location, LinkedIn.  
  3. Saves preferences.  
  4. System enforces visibility rules in search, directory, and messaging modules.

- **Alternative Flows:**  
  - 2a. Alumni can set visibility per audience (e.g., visible to verified alumni only).  
  - 4a. System logs privacy changes for audit.

- **Postconditions:**  
  - Profile respects alumni’s privacy preferences.

---

#### Use Case 1.6: Admin View of Profile Completeness and Verification  

- **Actors:** Admin, System  
- **Preconditions:**  
  - Alumni profiles exist.

- **Basic Flow:**  
  1. Admin opens “Profile Metrics” dashboard.  
  2. Views completeness scores (e.g., % fields filled, documents uploaded).  
  3. Filters by verification status, batch, branch, or location.  
  4. Exports summary for onboarding reports.

- **Postconditions:**  
  - Admin has visibility into onboarding progress and gaps.

---

### Implementation Notes & Dependencies  

- This epic is **MVP-critical** and must be implemented in Phase 1.  
- Dependencies:  
  - Epic 6 (Security): Login, MFA, RBAC  
  - Epic 8 (Integration): LinkedIn sync, document storage  
  - Epic 2 (Search): Profile fields indexed  
  - Epic 3 (Communication): Verification notifications  
- Suggested schema tables:  
  - `alumni_profiles`  
  - `profile_documents`  
  - `verification_queue`  
  - `privacy_settings`  
  - `profile_metrics`

---

**Priority:** Phase 1 / MVP  
**Version:** 1.1 (Refined)  
**Maintained by:** Requirements Documentation Team  
