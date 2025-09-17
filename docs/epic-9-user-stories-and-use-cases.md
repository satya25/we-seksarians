# SGSITS Alumni Global Network  
## Epic 9: Hobbies & Interests  
### Requirements Specification: Refined User Stories and Use Cases  

---

### Epic Overview  
The **Hobbies & Interests** epic enables alumni to share personal interests to foster informal networking, form special interest groups, and organize hobby-based events or activities.  
This feature is designated as a **Phase 2 / Post-MVP** enhancement to avoid delaying core functionality. It is designed to operate independently, with optional extension points into Profile Management, Search & Discovery, Events, and Analytics.

---

### User Stories  

**User Story 9.1**  
As an **Alumni**, I want to add and manage a list of my hobbies and interests so that I can connect with others who share them.

**User Story 9.2**  
As an **Admin**, I want to manage a master list of standardized hobby categories so that tagging remains consistent and searchable.

**User Story 9.3**  
As an **Alumni**, I want to search and browse other alumni by shared hobbies so that I can expand my informal network.

**User Story 9.4**  
As an **Event Coordinator**, I want to target events to hobby-specific groups so that invitations are more relevant and engaging.

**User Story 9.5**  
As an **Admin**, I want to report on hobby popularity and trends so that we can plan community activities accordingly.

---

### Use Cases  

#### Use Case 9.1: Alumni Manage Their Hobbies & Interests  

- **Actors:** Alumni, System  
- **Preconditions:**  
  - Alumni is logged in with an active profile.

- **Basic Flow:**  
  1. Alumni opens “Hobbies & Interests” section in profile.  
  2. Selects from standardized list and/or adds custom free-text interests.  
  3. Optionally arranges or prioritizes interests.  
  4. Saves changes.  
  5. System updates profile with selected tags.

- **Alternative Flows:**  
  - 2a. If custom entries are disabled, alumni can only select from predefined list.  
  - 3a. Alumni can delete or reorder entries anytime.

- **Postconditions:**  
  - Alumni profile reflects updated hobbies and interests.

---

#### Use Case 9.2: Admin Manage Master Hobby List  

- **Actors:** Admin, System  
- **Preconditions:**  
  - Admin has permission to manage taxonomy.

- **Basic Flow:**  
  1. Admin opens “Hobbies & Interests Management” console.  
  2. Adds, edits, merges, or deletes hobby categories.  
  3. System updates standardized list for all users.

- **Alternative Flows:**  
  - 2a. Admin bulk imports hobby list via CSV.  
  - 2b. Admin marks hobbies as “featured” for seasonal relevance.

- **Postconditions:**  
  - Hobby taxonomy remains clean, searchable, and consistent.

---

#### Use Case 9.3: Alumni Search by Hobbies & Interests  

- **Actors:** Alumni, System  
- **Preconditions:**  
  - Alumni profiles contain hobby tags.

- **Basic Flow:**  
  1. Alumni opens “Search” module.  
  2. Selects “Hobbies & Interests” filter.  
  3. Enters or selects tags.  
  4. System returns matching alumni profiles.

- **Alternative Flows:**  
  - 3a. Multiple tags can be combined for filtering.  
  - 4a. Search can be combined with other filters (e.g., location, batch year).

- **Postconditions:**  
  - Alumni discover peers with shared interests.

---

#### Use Case 9.4: Hobby-Based Event Targeting  

- **Actors:** Event Coordinator, System  
- **Preconditions:**  
  - Events module is active.  
  - Hobby data exists for target alumni.

- **Basic Flow:**  
  1. Coordinator creates or edits event.  
  2. Selects hobby tags as targeting criteria.  
  3. System identifies matching alumni.  
  4. Sends invitations via configured channels.

- **Alternative Flows:**  
  - 2a. Hobby targeting can be combined with other filters.  
  - 3a. Coordinator previews target audience before sending.

- **Postconditions:**  
  - Relevant alumni receive tailored event invitations.

---

#### Use Case 9.5: Hobby Popularity Reporting  

- **Actors:** Admin, System  
- **Preconditions:**  
  - Hobby data is collected from alumni profiles.

- **Basic Flow:**  
  1. Admin opens “Analytics & Reporting” module.  
  2. Selects “Hobbies & Interests” report.  
  3. System displays top hobbies, growth trends, and distribution.  
  4. Admin exports report for planning.

- **Alternative Flows:**  
  - 3a. Data can be filtered by demographics (e.g., location, batch).

- **Postconditions:**  
  - Admin gains insights into informal engagement patterns.

---

### Implementation Notes & Dependencies  

- This epic is **Phase 2 / Post-MVP** and can be deferred to later sprints.  
- Dependencies (optional):  
  - Epic 1 (Profile): Add hobbies section to alumni profile  
  - Epic 2 (Search): Enable hobby-based filters  
  - Epic 5 (Events): Enable hobby-based targeting  
  - Epic 7 (Analytics): Add hobby reporting module  
- Suggested schema tables:  
  - `hobby_tags`  
  - `alumni_hobbies` (many-to-many)  
  - `hobby_master_list`  
  - `hobby_reports`

- Data model should support a **tag-based flexible structure** to allow unlimited unique hobbies without schema changes.

---

**Priority:** Phase 2 / Post-MVP  
**Version:** 1.1 (Refined)  
**Maintained by:** Requirements Documentation Team  
