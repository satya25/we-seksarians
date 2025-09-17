# SGSITS Alumni Global Network  
## Epic 4: Contribution & Engagement Tracking  
### Requirements Specification: Refined User Stories and Use Cases  

---

### Epic Overview  
The **Contribution & Engagement Tracking** epic manages and records alumni involvement with SGSITS—financially, professionally, and socially. It enables alumni to express willingness to contribute, allows administrators and faculty to match contributions with relevant opportunities, and provides visibility into engagement history such as events attended, volunteer hours, and mentoring activities. It also supports reporting and trend analysis for strategic planning.

---

### User Stories  

**User Story 4.1**  
As an **Alumni**, I want to indicate my willingness to contribute funds, mentorship, or skills so that I can be matched with relevant opportunities.

**User Story 4.2**  
As an **Admin**, I want to track all contribution types and engagement activities so that I can generate accurate reports and engagement metrics.

**User Story 4.3**  
As an **Alumni**, I want to view my personal history of contributions and participation so that I can reflect on my involvement with the institute.

**User Story 4.4**  
As an **Admin**, I want to search and filter alumni by contribution capacity so that I can identify potential donors, mentors, or event supporters.

**User Story 4.5**  
As a **Faculty/Coordinator**, I want to match alumni expertise to mentorship or collaboration requests so that students and the institute benefit from alumni experience.

---

### Use Cases  

#### Use Case 4.1: Alumni Indicate Contribution Willingness  

- **Actors:** Alumni, System  
- **Preconditions:**  
  - Alumni is logged in with an active profile.

- **Basic Flow:**  
  1. Alumni navigates to the “Contribution Preferences” section.  
  2. Selects contribution types (e.g., Financial, Mentorship, Technical Expertise, Fundraising, Event Sponsorship).  
  3. Provides details (e.g., donation capacity, domain expertise, availability slots).  
  4. Saves preferences.  
  5. System updates alumni profile and indexes for matching.

- **Alternative Flows:**  
  - 3a. Alumni modifies preferences anytime.  
  - 3b. Alumni sets expiry dates or availability windows.

- **Postconditions:**  
  - Contribution preferences are stored and searchable.

---

#### Use Case 4.2: Admin Tracks Contributions and Engagement Activities  

- **Actors:** Admin, System  
- **Preconditions:**  
  - Alumni have recorded contributions or engagement history.

- **Basic Flow:**  
  1. Admin opens “Contribution & Engagement Tracker”.  
  2. Views individual and aggregated records.  
  3. Logs new contributions or confirms completed activities.  
  4. Updates statuses (e.g., pledged, received, completed).  
  5. System updates records and analytics.

- **Alternative Flows:**  
  - 3a. Admin bulk imports data via CSV.  
  - 4a. Admin attaches supporting documents or notes.

- **Postconditions:**  
  - Contribution records are complete and report-ready.

---

#### Use Case 4.3: Alumni Views Personal Contribution & Engagement History  

- **Actors:** Alumni, System  
- **Preconditions:**  
  - Alumni has prior contributions or participation logged.

- **Basic Flow:**  
  1. Alumni logs in and navigates to “My Engagement History”.  
  2. System displays timeline of contributions, events, mentorships, recognitions.  
  3. Alumni filters by activity type or date range.  
  4. Downloads summary report.

- **Postconditions:**  
  - Alumni has visibility into personal impact and involvement.

---

#### Use Case 4.4: Admin Searches Alumni by Contribution Capacity  

- **Actors:** Admin, System  
- **Preconditions:**  
  - Contribution preferences are populated.

- **Basic Flow:**  
  1. Admin opens “Contribution Search” tool.  
  2. Applies filters (e.g., donation capacity > ₹50,000, mentors in AI, event volunteers).  
  3. System returns matching alumni profiles.  
  4. Admin views contact details per access permissions.

- **Postconditions:**  
  - Admin identifies alumni for targeted outreach.

---

#### Use Case 4.5: Match Alumni Expertise to Mentorship/Projects  

- **Actors:** Admin, Faculty/Coordinator, System  
- **Preconditions:**  
  - Alumni have declared expertise and availability.  
  - Matching requests exist in the system.

- **Basic Flow:**  
  1. Admin/Faculty opens “Opportunity Matching” module.  
  2. Defines criteria (e.g., domain: Robotics, experience > 5 years).  
  3. System searches alumni database.  
  4. Displays matching profiles.  
  5. Sends invitations to selected alumni.  
  6. Alumni accepts or declines.

- **Postconditions:**  
  - Opportunities are matched and responses tracked.

---

### Implementation Notes & Dependencies  

- This epic is **MVP-critical** and must be implemented in Phase 1.  
- Dependencies:  
  - Epic 1 (Profile): Alumni identity and contact  
  - Epic 5 (Events): Participation tracking  
  - Epic 7 (Analytics): Contribution metrics  
  - Epic 3 (Communication): Outreach and invitations  
- Suggested schema tables:  
  - `contribution_preferences`  
  - `engagement_records`  
  - `contribution_log`  
  - `opportunity_requests`  
  - `opportunity_matches`  
  - `recognitions`

---

**Priority:** Phase 1 / MVP  
**Version:** 1.1 (Refined)  
**Maintained by:** Requirements Documentation Team  
