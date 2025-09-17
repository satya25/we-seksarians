# SGSITS Alumni Global Network  
## Epic 3: Communication & Notifications  
### Requirements Specification: Refined User Stories and Use Cases  

---

### Epic Overview  
The **Communication & Notifications** epic enables multi-channel engagement with SGSITS alumni through targeted, personalized, and automated messaging. The system supports Email, WhatsApp, SMS, and in-platform notifications to facilitate announcements, event invites, milestone greetings, and community updates—while honoring alumni preferences and privacy settings.

---

### User Stories  

**User Story 3.1**  
As an **Admin**, I want to send broadcast messages via Email, WhatsApp, and SMS to filtered alumni groups so that communication is targeted and efficient.

**User Story 3.2**  
As an **Alumni**, I want to receive event notifications through my preferred contact method so that I stay informed and engaged.

**User Story 3.3**  
As an **Alumni**, I want to opt out of specific communication channels or message types so that my privacy and preferences are respected.

**User Story 3.4**  
As an **Event Coordinator**, I want to send invitations and reminders to registered attendees so that event participation improves.

**User Story 3.5**  
As an **Admin**, I want to automate sequences of messages (e.g., welcome notes, birthday wishes) so that alumni feel appreciated and connected.

**User Story 3.6**  
As an **Admin**, I want to track delivery status, open rates, and engagement metrics so that I can evaluate and improve outreach effectiveness.

---

### Use Cases  

#### Use Case 3.1: Admin Broadcast Messaging to Filtered Alumni Groups  

- **Actors:** Admin, System, External Messaging Services  
- **Preconditions:**  
  - Admin is authenticated.  
  - Alumni contact and preference data is available.  
  - Messaging services (Email, WhatsApp API, SMS gateway) are configured.

- **Basic Flow:**  
  1. Admin opens messaging module.  
  2. Defines recipient group using filters (e.g., batch year, location, contribution type).  
  3. Composes message or selects a template.  
  4. Chooses one or more channels: Email, WhatsApp, SMS.  
  5. Reviews and sends broadcast.  
  6. System queues and dispatches messages via respective APIs.  
  7. Logs delivery status, failures, and engagement metrics.

- **Alternative Flows:**  
  - 2a. Admin uploads a CSV list of recipients.  
  - 6a. Failed messages are retried or logged for review.

- **Postconditions:**  
  - Messages delivered to target alumni.  
  - Metrics available for analysis.

---

#### Use Case 3.2: Alumni Event Notification Delivery  

- **Actors:** Alumni, System  
- **Preconditions:**  
  - Alumni has set communication preferences.  
  - Event details are available.

- **Basic Flow:**  
  1. System identifies registered alumni for an event.  
  2. Composes and schedules notifications.  
  3. Sends via preferred channels.  
  4. Alumni receives timely reminders.

- **Alternative Flows:**  
  - 3a. If preferred channel fails, fallback channel is used.  
  - 4a. Alumni can snooze or mark notifications as read.

- **Postconditions:**  
  - Alumni are informed and reminded of event participation.

---

#### Use Case 3.3: Alumni Communication Preference Management  

- **Actors:** Alumni, System  
- **Preconditions:**  
  - Alumni is logged in.

- **Basic Flow:**  
  1. Alumni accesses “Communication Preferences”.  
  2. Views current opt-in status for Email, WhatsApp, SMS, and in-app notifications.  
  3. Toggles preferences for each channel and message category.  
  4. Saves changes.  
  5. System enforces preferences in future communications.

- **Postconditions:**  
  - Alumni receives only opted-in messages.  
  - Preferences are respected across all modules.

---

#### Use Case 3.4: Event Coordinator Sends Invitations and Reminders  

- **Actors:** Event Coordinator, System, Alumni  
- **Preconditions:**  
  - Event is created and invitees identified.

- **Basic Flow:**  
  1. Coordinator prepares invitation and reminder templates.  
  2. Selects invitee list or filters.  
  3. Schedules messages.  
  4. System sends messages via selected channels.  
  5. Alumni responds to RSVP.  
  6. Coordinator monitors responses and attendance.

- **Alternative Flows:**  
  - 4a. Coordinator sends personalized follow-ups to non-respondents.  
  - 5a. Alumni updates RSVP after receiving reminders.

- **Postconditions:**  
  - Invitations and reminders delivered.  
  - RSVP data updated.

---

#### Use Case 3.5: Automate Alumni Messaging Sequences  

- **Actors:** Admin, System  
- **Preconditions:**  
  - Alumni milestone data (e.g., birthdays, anniversaries) is available.

- **Basic Flow:**  
  1. Admin defines message sequences (e.g., welcome series, birthday greetings).  
  2. Configures timing, recurrence, and templates.  
  3. System triggers messages automatically on schedule.  
  4. Alumni receives personalized messages.  
  5. System logs delivery and engagement.

- **Postconditions:**  
  - Alumni receive timely, automated messages.  
  - Engagement data is tracked.

---

#### Use Case 3.6: Track Communication Delivery and Engagement Metrics  

- **Actors:** Admin, System  
- **Preconditions:**  
  - Messages have been sent.

- **Basic Flow:**  
  1. Admin opens “Communication Analytics” dashboard.  
  2. Views metrics: delivery rate, open rate, click-throughs, bounce rate, opt-outs.  
  3. Filters by date, channel, audience segment.  
  4. Exports reports for review or presentation.

- **Postconditions:**  
  - Admin gains insights to optimize future messaging.

---

### Implementation Notes & Dependencies  

- This epic is **MVP-critical** and must be implemented in Phase 1.  
- Dependencies:  
  - Epic 1 (Profile): Contact info and preferences  
  - Epic 5 (Events): RSVP and reminder workflows  
  - Epic 8 (Integration): Messaging APIs and delivery tracking  
  - Epic 7 (Analytics): Communication metrics  
- Suggested schema tables:  
  - `messages`  
  - `message_templates`  
  - `communication_preferences`  
  - `delivery_logs`  
  - `message_sequences`  
  - `communication_analytics`

---

**Priority:** Phase 1 / MVP  
**Version:** 1.1 (Refined)  
**Maintained by:** Requirements Documentation Team  
