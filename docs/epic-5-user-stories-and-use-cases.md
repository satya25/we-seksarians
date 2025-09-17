# SGSITS Alumni Global Network  
## Epic 5: Events Management  
### Requirements Specification: Refined User Stories and Use Cases  

---

### Epic Overview  
The **Events Management** epic covers the end-to-end lifecycle of alumni-related events—both online and offline. It enables event creation, publishing, RSVP handling, reminders, attendance tracking, and post-event feedback. The goal is to maximize alumni engagement through structured, timely, and personalized event workflows.

---

### User Stories  

**User Story 5.1**  
As an **Event Coordinator**, I want to create and publish event details so that alumni can register and participate.

**User Story 5.2**  
As an **Alumni**, I want to RSVP to events and receive confirmation so that I can plan my attendance.

**User Story 5.3**  
As an **Admin**, I want to monitor attendance and collect post-event feedback so that we can evaluate success and improve future planning.

**User Story 5.4**  
As an **Event Coordinator**, I want to send scheduled reminders to registered alumni so that participation rates improve.

**User Story 5.5**  
As an **Admin**, I want to maintain an archive of past events so that alumni and staff can review previous activities.

**User Story 5.6**  
As an **Alumni**, I want to view upcoming and past events so that I can engage with relevant activities.

---

### Use Cases  

#### Use Case 5.1: Create and Publish Events  

- **Actors:** Event Coordinator, Admin, System  
- **Preconditions:**  
  - Coordinator is authenticated and authorized to create events.

- **Basic Flow:**  
  1. Coordinator opens “Create Event” form.  
  2. Enters event details: title, description, date/time, venue (physical/online), registration deadline, capacity, banner image.  
  3. Sets event privacy: public, invite-only, or group-specific.  
  4. Saves and publishes event.  
  5. System adds event to calendar and triggers announcements (if configured).

- **Alternative Flows:**  
  - 2a. System prompts for missing mandatory fields.  
  - 4a. Coordinator saves draft for later publishing.

- **Postconditions:**  
  - Event is live and visible to intended audience.

---

#### Use Case 5.2: Alumni RSVP to Event  

- **Actors:** Alumni, System  
- **Preconditions:**  
  - Event is published and RSVP window is open.

- **Basic Flow:**  
  1. Alumni views event detail page.  
  2. Clicks “RSVP” and selects status: Attending, Maybe, Not Attending.  
  3. System records RSVP and sends confirmation via preferred channel.

- **Alternative Flows:**  
  - 2a. If capacity is full, alumni is added to waitlist.  
  - 3a. Alumni modifies RSVP before deadline.

- **Postconditions:**  
  - RSVP is stored and confirmation sent.

---

#### Use Case 5.3: Monitor Attendance and Collect Feedback  

- **Actors:** Admin, Event Coordinator, System  
- **Preconditions:**  
  - Event has concluded.

- **Basic Flow:**  
  1. Admin/Coordinator accesses “Attendance” module.  
  2. Marks attendance manually or via QR check-in.  
  3. Sends feedback form to attendees.  
  4. Collects responses and analyzes satisfaction and suggestions.

- **Alternative Flows:**  
  - 2a. Attendance inferred from RSVP if no check-in used.  
  - 3a. Feedback sent via multiple channels.

- **Postconditions:**  
  - Attendance and feedback data stored for reporting.

---

#### Use Case 5.4: Send Scheduled Event Reminders  

- **Actors:** Event Coordinator, System  
- **Preconditions:**  
  - Alumni have RSVPed or been invited.

- **Basic Flow:**  
  1. Coordinator schedules reminders (e.g., 7 days, 1 day, 2 hours before event).  
  2. System sends reminders via preferred channels.  
  3. Alumni receives timely notifications.

- **Alternative Flows:**  
  - 2a. Coordinator sends ad-hoc reminders.  
  - 3a. Fallback channel used if preferred one fails.

- **Postconditions:**  
  - Alumni are reminded, increasing participation likelihood.

---

#### Use Case 5.5: Maintain Event Archive  

- **Actors:** Admin, System  
- **Preconditions:**  
  - Event has concluded.

- **Basic Flow:**  
  1. System flags event as completed and moves to archive.  
  2. Admin views, filters, and searches archived events.  
  3. Optionally links media (photos, videos) and feedback summaries.

- **Postconditions:**  
  - Archive serves as institutional memory and reference.

---

#### Use Case 5.6: Alumni View Upcoming and Past Events  

- **Actors:** Alumni, System  
- **Preconditions:**  
  - Alumni has portal access.

- **Basic Flow:**  
  1. Alumni opens “Events” section.  
  2. System displays upcoming and past events with filters (type, date, location).  
  3. Alumni views details or RSVPs (if applicable).

- **Postconditions:**  
  - Alumni can explore and engage with events.

---

### Implementation Notes & Dependencies  

- This epic is **MVP-critical** and must be implemented in Phase 1.  
- Dependencies:  
  - Epic 3 (Communication): Invitations and reminders  
  - Epic 4 (Engagement): Participation tracking  
  - Epic 7 (Analytics): Feedback and attendance metrics  
  - Epic 6 (Security): Role-based access for coordinators  
- Suggested schema tables:  
  - `events`  
  - `event_rsvps`  
  - `event_reminders`  
  - `event_attendance`  
  - `event_feedback`  
  - `event_archive`

---

**Priority:** Phase 1 / MVP  
**Version:** 1.1 (Refined)  
**Maintained by:** Requirements Documentation Team  
