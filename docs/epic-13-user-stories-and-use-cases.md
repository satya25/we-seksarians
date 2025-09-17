# SGSITS Alumni Global Network  
## Epic 13: Alumni Identity & Legacy Mapping  
### Requirements Specification: User Stories and Use Cases  

---

### Epic Overview  
The **Alumni Identity & Legacy Mapping** epic celebrates the long-term contributions and influence of SGSITS alumni. It enables the creation of visual timelines, recognitions, badges, and institutional memory artifacts that reflect alumni journeys, impact, and affiliations.  
This epic supports legacy tracking across events, contributions, mentorship, and recognitions—strengthening the emotional and historical connection between alumni and the institute.

---

### User Stories  

**User Story 13.1**  
As an **Alumni**, I want to view a timeline of my contributions and recognitions so that I can reflect on my journey with SGSITS.

**User Story 13.2**  
As an **Admin**, I want to assign legacy badges and honors to alumni so that their impact is formally acknowledged.

**User Story 13.3**  
As a **Faculty Member**, I want to visualize alumni influence across industries and geographies so that we can showcase institutional reach.

**User Story 13.4**  
As an **Alumni**, I want my legacy profile to include events, mentorships, donations, and recognitions so that my full engagement is visible.

**User Story 13.5**  
As an **Admin**, I want to curate and publish legacy stories so that future generations are inspired by alumni impact.

**User Story 13.6**  
As an **Admin**, I want to link legacy data to analytics and archives so that institutional memory is preserved and searchable.

---

### Use Cases  

#### Use Case 13.1: Alumni View Personal Legacy Timeline  

- **Actors:** Alumni, System  
- **Preconditions:**  
  - Alumni has recorded contributions, recognitions, or event history.

- **Basic Flow:**  
  1. Alumni opens “My Legacy” dashboard.  
  2. System displays timeline of key milestones: events attended, mentorships, donations, recognitions.  
  3. Alumni filters by year or activity type.  
  4. Alumni downloads or shares legacy summary.

- **Postconditions:**  
  - Alumni has a visual record of their institutional journey.

---

#### Use Case 13.2: Admin Assign Legacy Badges and Honors  

- **Actors:** Admin, System  
- **Preconditions:**  
  - Alumni profile exists and meets criteria.

- **Basic Flow:**  
  1. Admin opens “Legacy Recognition” panel.  
  2. Selects alumni and badge type (e.g., Distinguished Mentor, Founding Donor).  
  3. Adds citation or description.  
  4. System updates alumni profile and notifies recipient.

- **Alternative Flows:**  
  - 2a. Admin bulk assigns badges via CSV.  
  - 3a. Recognition appears in public alumni directory.

- **Postconditions:**  
  - Alumni receives formal recognition; badge is visible.

---

#### Use Case 13.3: Visualize Alumni Influence Across Industries  

- **Actors:** Faculty, Admin, System  
- **Preconditions:**  
  - Alumni profiles contain professional data.

- **Basic Flow:**  
  1. Actor opens “Alumni Influence Map”.  
  2. Filters by industry, location, graduation year.  
  3. System displays charts or maps showing alumni distribution and impact.  
  4. Actor exports visuals for presentations or reports.

- **Postconditions:**  
  - Institutional reach is visualized and shareable.

---

#### Use Case 13.4: Alumni Legacy Profile Aggregation  

- **Actors:** Alumni, System  
- **Preconditions:**  
  - Alumni has engagement data across modules.

- **Basic Flow:**  
  1. System aggregates data from events, contributions, mentorships, recognitions.  
  2. Displays unified legacy profile with badges, timeline, and metrics.  
  3. Alumni reviews and updates visibility preferences.

- **Postconditions:**  
  - Alumni legacy profile reflects holistic engagement.

---

#### Use Case 13.5: Curate and Publish Legacy Stories  

- **Actors:** Admin, System  
- **Preconditions:**  
  - Alumni consent and story content available.

- **Basic Flow:**  
  1. Admin opens “Legacy Stories” module.  
  2. Adds story title, narrative, media (photos, videos), and tags.  
  3. Links story to alumni profile and relevant events.  
  4. Publishes to legacy gallery or homepage.

- **Alternative Flows:**  
  - 2a. Admin invites alumni to submit stories directly.

- **Postconditions:**  
  - Legacy stories are published and accessible to the community.

---

#### Use Case 13.6: Link Legacy Data to Analytics and Archives  

- **Actors:** Admin, System  
- **Preconditions:**  
  - Legacy data is structured and tagged.

- **Basic Flow:**  
  1. Admin opens “Legacy Data Mapping” panel.  
  2. Links legacy records to analytics dashboards and archive modules.  
  3. System enables search, filtering, and reporting on legacy metrics.

- **Postconditions:**  
  - Legacy data is integrated into institutional memory systems.

---

### Implementation Notes & Dependencies  

- This epic is **Phase 2 / Institutional Enrichment**  
- Dependencies (optional):  
  - Epic 1 (Profile): Alumni identity and visibility  
  - Epic 4 (Contribution): Donation and mentorship records  
  - Epic 5 (Events): Participation history  
  - Epic 7 (Analytics): Legacy metrics and visualizations  
  - Epic 6 (Security): Privacy and consent controls  
- Suggested schema tables:  
  - `legacy_profiles`  
  - `legacy_badges`  
  - `legacy_timeline_events`  
  - `legacy_stories`  
  - `legacy_metrics`

---

**Priority:** Phase 2 / Institutional Enrichment  
**Version:** 1.0  
**Maintained by:** Requirements Documentation Team  
