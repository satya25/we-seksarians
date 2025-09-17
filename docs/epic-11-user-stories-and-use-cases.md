# SGSITS Alumni Global Network  
## Epic 11: Institutional Collaboration & Opportunities  
### Requirements Specification: User Stories and Use Cases  

---

### Epic Overview  
The **Institutional Collaboration & Opportunities** epic enables alumni to contribute to SGSITS through structured opportunities—such as internships, placements, research projects, guest lectures, and funding partnerships. It provides a formal channel for alumni to post opportunities, for faculty to validate and match them, and for students to engage meaningfully.  
This epic strengthens alumni–faculty–student collaboration and supports institutional growth through real-world engagement.

---

### User Stories  

**User Story 11.1**  
As an **Alumni**, I want to post internship, job, or collaboration opportunities so that I can support students and the institute.

**User Story 11.2**  
As a **Faculty Member**, I want to review and approve posted opportunities so that quality and relevance are ensured.

**User Story 11.3**  
As a **Student**, I want to browse and apply to alumni-posted opportunities so that I can gain real-world experience.

**User Story 11.4**  
As an **Admin**, I want to track opportunity engagement metrics so that I can report impact and improve outreach.

**User Story 11.5**  
As an **Alumni**, I want to view responses and manage applications to my posted opportunities so that I can select suitable candidates.

**User Story 11.6**  
As a **Faculty or Admin**, I want to link opportunities to alumni profiles and institutional goals so that strategic partnerships are visible.

---

### Use Cases  

#### Use Case 11.1: Alumni Post Opportunities  

- **Actors:** Alumni, System  
- **Preconditions:**  
  - Alumni is logged in and verified.

- **Basic Flow:**  
  1. Alumni opens “Post Opportunity” module.  
  2. Selects opportunity type (e.g., Internship, Job, Research, Guest Lecture, Sponsorship).  
  3. Enters details: title, description, eligibility, location, duration, application deadline.  
  4. Optionally attaches documents or links.  
  5. Submits for review or direct publishing (based on role).

- **Alternative Flows:**  
  - 5a. If moderation is enabled, opportunity enters approval queue.

- **Postconditions:**  
  - Opportunity is published and visible to target audience.

---

#### Use Case 11.2: Faculty Review and Approve Opportunities  

- **Actors:** Faculty, Admin, System  
- **Preconditions:**  
  - Opportunity moderation is enabled.

- **Basic Flow:**  
  1. Faculty/Admin opens “Opportunity Review” dashboard.  
  2. Reviews pending submissions.  
  3. Approves, rejects, or requests edits.  
  4. System updates status and notifies alumni.

- **Alternative Flows:**  
  - 3a. Faculty links opportunity to curriculum or department goals.

- **Postconditions:**  
  - Approved opportunities are published for student access.

---

#### Use Case 11.3: Student Browse and Apply to Opportunities  

- **Actors:** Student, System  
- **Preconditions:**  
  - Student is logged in and eligible.

- **Basic Flow:**  
  1. Student opens “Opportunity Board”.  
  2. Applies filters (type, domain, location, alumni host).  
  3. Views opportunity details.  
  4. Submits application or expression of interest.  
  5. System logs application and notifies alumni.

- **Alternative Flows:**  
  - 4a. Student uploads resume or portfolio.  
  - 5a. Student tracks application status.

- **Postconditions:**  
  - Student application is recorded and routed to alumni.

---

#### Use Case 11.4: Admin Tracks Opportunity Engagement  

- **Actors:** Admin, System  
- **Preconditions:**  
  - Opportunities and applications are logged.

- **Basic Flow:**  
  1. Admin opens “Opportunity Analytics” dashboard.  
  2. Views metrics: posted opportunities, applications, approvals, conversions.  
  3. Filters by type, department, alumni host.  
  4. Exports reports for institutional review.

- **Postconditions:**  
  - Admin gains insights into alumni-driven collaboration.

---

#### Use Case 11.5: Alumni Manage Applications  

- **Actors:** Alumni, System  
- **Preconditions:**  
  - Alumni has posted opportunities.

- **Basic Flow:**  
  1. Alumni opens “My Opportunities” dashboard.  
  2. Views list of applicants per opportunity.  
  3. Reviews profiles and documents.  
  4. Shortlists, accepts, or declines candidates.  
  5. System updates application status and notifies students.

- **Postconditions:**  
  - Alumni manages opportunity lifecycle and candidate selection.

---

#### Use Case 11.6: Link Opportunities to Alumni Profiles and Goals  

- **Actors:** Faculty, Admin, System  
- **Preconditions:**  
  - Opportunities and alumni profiles are linked.

- **Basic Flow:**  
  1. Faculty/Admin opens “Opportunity Mapping” module.  
  2. Links opportunity to alumni profile, department, or strategic goal.  
  3. System displays connections in dashboards and reports.

- **Postconditions:**  
  - Institutional impact of alumni contributions is traceable.

---

### Implementation Notes & Dependencies  

- This epic is **Phase 2 / Strategic Enhancement**  
- Dependencies (optional):  
  - Epic 1 (Profile): Alumni identity and verification  
  - Epic 4 (Contribution): Opportunity as a form of contribution  
  - Epic 7 (Analytics): Opportunity metrics  
  - Epic 3 (Communication): Notifications and application updates  
- Suggested schema tables:  
  - `opportunities`  
  - `opportunity_applications`  
  - `opportunity_reviews`  
  - `opportunity_metrics`  
  - `opportunity_mappings`

---

**Priority:** Phase 2 / Strategic  
**Version:** 1.0  
**Maintained by:** Requirements Documentation Team  
