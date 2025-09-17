# SGSITS Alumni Global Network  
## Epic 2: Search & Discovery  
### Requirements Specification: Refined User Stories and Use Cases  

---

### Epic Overview  
The **Search & Discovery** epic enables fast, flexible, and intelligent search across the SGSITS Alumni database. It empowers alumni, faculty, and administrators to locate and connect with alumni using multiple filters—such as name, batch year, location, expertise, skills, and contribution interests. The system supports fuzzy matching, dynamic filtering, and search analytics to foster meaningful connections and strategic engagement.

---

### User Stories  

**User Story 2.1**  
As an **Alumni**, I want to search for other alumni by name, batch year, or location so that I can reconnect with my peers.

**User Story 2.2**  
As an **Alumni**, I want to filter search results by field of expertise and contribution interests so that I can find relevant collaborators.

**User Story 2.3**  
As an **Alumni**, I want the search to support fuzzy matching so that I can find profiles even with typos or partial inputs.

**User Story 2.4**  
As a **Faculty Member**, I want to view analytics on popular search filters and terms so that we can tailor outreach and training programs.

**User Story 2.5**  
As an **Admin**, I want to configure which profile fields are searchable so that we maintain performance and privacy compliance.

---

### Use Cases  

#### Use Case 2.1: Alumni Search by Basic Criteria  

- **Actors:** Alumni, System  
- **Preconditions:**  
  - Alumni is logged in or has guest access.  
  - Alumni database contains searchable profiles.

- **Basic Flow:**  
  1. Alumni accesses the search interface.  
  2. Inputs keywords for Name, Batch Year, or selects Location filters.  
  3. System validates inputs and executes search query.  
  4. System returns matching profiles, paginated and ranked by relevance.  
  5. Alumni clicks a profile to view details.

- **Alternative Flows:**  
  - 3a. If no matches found, system suggests alternate spellings or broader filters.  
  - 4a. Alumni can reset filters or refine search.

- **Postconditions:**  
  - Alumni views relevant profiles and can initiate connection or messaging.

---

#### Use Case 2.2: Advanced Filtering and Multi-Criteria Search  

- **Actors:** Alumni, System  
- **Preconditions:**  
  - Alumni has access to advanced search.  
  - Profile fields are indexed for filtering.

- **Basic Flow:**  
  1. Alumni opens advanced search panel.  
  2. Selects filters: Field of Expertise, Skills, Year of Graduation, Contribution Interests, Location.  
  3. Applies filters and submits query.  
  4. System performs multi-criteria search using backend indexing.  
  5. Results update dynamically with matching profiles.

- **Alternative Flows:**  
  - 3a. Alumni clears filters to broaden results.  
  - 4a. System paginates large result sets and offers sorting options.

- **Postconditions:**  
  - Alumni identifies contacts with specific skills or contribution capacity.

---

#### Use Case 2.3: Fuzzy Search Support  

- **Actors:** Alumni, System  
- **Preconditions:**  
  - Search engine supports fuzzy matching algorithms.

- **Basic Flow:**  
  1. Alumni enters keywords with possible typos or partial names.  
  2. System applies fuzzy logic (e.g., Levenshtein distance, phonetic match).  
  3. System returns best-matching profiles with relevance scores.  
  4. Alumni reviews and selects profiles.

- **Alternative Flows:**  
  - 2a. Alumni refines search terms if results are unsatisfactory.  
  - 3a. System highlights closest matches and suggests corrections.

- **Postconditions:**  
  - Alumni locates intended contacts despite imperfect input.

---

#### Use Case 2.4: Search Analytics for Faculty  

- **Actors:** Faculty, System  
- **Preconditions:**  
  - System logs and aggregates search queries.  
  - Faculty has analytics access.

- **Basic Flow:**  
  1. Faculty logs into analytics dashboard.  
  2. Navigates to “Search Analytics”.  
  3. System displays reports on top filters, frequent keywords, and popular expertise areas.  
  4. Faculty uses insights to inform outreach and curriculum planning.

- **Alternative Flows:**  
  - 3a. Faculty filters analytics by time range or department.  
  - 4a. Exports reports in CSV or PDF format.

- **Postconditions:**  
  - Faculty gains actionable insights to improve alumni engagement.

---

#### Use Case 2.5: Admin Configures Searchable Fields  

- **Actors:** Admin, System  
- **Preconditions:**  
  - Admin has configuration access.

- **Basic Flow:**  
  1. Admin opens “Search Settings” panel.  
  2. Selects which profile fields are searchable (e.g., Skills, Location, LinkedIn).  
  3. System updates indexing and search UI accordingly.  
  4. Admin saves configuration.

- **Postconditions:**  
  - Search interface reflects updated field visibility and indexing.

---

### Implementation Notes & Dependencies  

- This epic is **MVP-critical** and must be implemented in Phase 1.  
- Dependencies:  
  - Epic 1 (Profile): Indexed fields and privacy settings  
  - Epic 6 (Security): Role-based access to search results  
  - Epic 7 (Analytics): Search logs and filter usage  
  - Epic 9 (Hobbies): Optional filter extension  
- Suggested schema tables:  
  - `search_logs`  
  - `search_filters`  
  - `search_config`  
  - `alumni_profiles` (indexed fields)  
  - `search_analytics`

---

**Priority:** Phase 1 / MVP  
**Version:** 1.1 (Refined)  
**Maintained by:** Requirements Documentation Team  
