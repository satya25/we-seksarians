# SGSITS Alumni Global Network  
## Epic 12: Admin Tools & Workflow Automation  
### Requirements Specification: User Stories and Use Cases  

---

### Epic Overview  
The **Admin Tools & Workflow Automation** epic equips SGSITS administrators and coordinators with advanced backend capabilities to manage the portal efficiently. It includes role delegation, bulk operations, scheduled jobs, audit logging, and notification routing.  
This epic ensures that administrative workflows are scalable, traceable, and responsive to institutional needs—especially as alumni engagement grows.

---

### User Stories  

**User Story 12.1**  
As an **Admin**, I want to delegate specific roles and permissions to sub-admins so that responsibilities can be distributed securely.

**User Story 12.2**  
As an **Admin**, I want to perform bulk actions (e.g., approve profiles, send invites) so that repetitive tasks are completed faster.

**User Story 12.3**  
As an **Admin**, I want to schedule recurring jobs (e.g., birthday messages, monthly reports) so that routine tasks are automated.

**User Story 12.4**  
As an **Admin**, I want all backend actions to be logged with timestamps and actor IDs so that we maintain full auditability.

**User Story 12.5**  
As an **Admin**, I want to configure notification routing rules so that alerts and updates reach the right stakeholders.

**User Story 12.6**  
As an **Admin**, I want to view system health and job status dashboards so that I can monitor operations proactively.

---

### Use Cases  

#### Use Case 12.1: Delegate Roles and Permissions  

- **Actors:** Admin, System  
- **Preconditions:**  
  - Admin has master access.

- **Basic Flow:**  
  1. Admin opens “User Roles” panel.  
  2. Creates sub-admin accounts or assigns roles to existing users.  
  3. Selects modules and permissions (view/edit/delete).  
  4. Saves configuration.  
  5. System enforces permissions across UI and API.

- **Alternative Flows:**  
  - 2a. Admin imports role assignments via CSV.  
  - 3a. Role changes are logged for audit.

- **Postconditions:**  
  - Sub-admins have scoped access to assigned modules.

---

#### Use Case 12.2: Perform Bulk Actions  

- **Actors:** Admin, System  
- **Preconditions:**  
  - Bulk action module is enabled.

- **Basic Flow:**  
  1. Admin opens “Bulk Operations” dashboard.  
  2. Selects action type (e.g., approve profiles, send invites).  
  3. Uploads list or applies filters.  
  4. Reviews preview and confirms execution.  
  5. System processes batch and logs results.

- **Alternative Flows:**  
  - 3a. Admin schedules bulk action for later execution.  
  - 5a. Failed items are flagged for retry or manual review.

- **Postconditions:**  
  - Bulk tasks are completed efficiently and logged.

---

#### Use Case 12.3: Schedule Recurring Jobs  

- **Actors:** Admin, System  
- **Preconditions:**  
  - Scheduler module is active.

- **Basic Flow:**  
  1. Admin opens “Scheduled Jobs” panel.  
  2. Defines job type (e.g., birthday messages, monthly reports).  
  3. Sets recurrence (daily, weekly, monthly).  
  4. Configures content or parameters.  
  5. System executes job on schedule and logs outcome.

- **Alternative Flows:**  
  - 3a. Admin pauses or modifies job schedule.  
  - 5a. Job failures trigger alerts.

- **Postconditions:**  
  - Routine tasks are automated and monitored.

---

#### Use Case 12.4: Audit Logging of Admin Actions  

- **Actors:** Admin, System  
- **Preconditions:**  
  - Logging module is enabled.

- **Basic Flow:**  
  1. System logs all admin actions (e.g., approvals, edits, role changes) with timestamp, actor ID, IP address.  
  2. Admin accesses “Audit Logs” dashboard.  
  3. Filters logs by user, module, date.  
  4. Exports logs for compliance or review.

- **Postconditions:**  
  - Full traceability of backend actions is maintained.

---

#### Use Case 12.5: Configure Notification Routing Rules  

- **Actors:** Admin, System  
- **Preconditions:**  
  - Notification engine is active.

- **Basic Flow:**  
  1. Admin opens “Notification Routing” panel.  
  2. Defines rules (e.g., profile approval alerts to verification team).  
  3. Selects channels (email, SMS, in-app).  
  4. Saves configuration.  
  5. System routes alerts as per rules.

- **Alternative Flows:**  
  - 2a. Admin sets escalation paths for unresolved alerts.

- **Postconditions:**  
  - Notifications reach appropriate stakeholders automatically.

---

#### Use Case 12.6: Monitor System Health and Job Status  

- **Actors:** Admin, System  
- **Preconditions:**  
  - Monitoring module is enabled.

- **Basic Flow:**  
  1. Admin opens “System Dashboard”.  
  2. Views job status, queue lengths, error logs, uptime metrics.  
  3. Filters by module or time range.  
  4. Takes corrective actions if needed.

- **Postconditions:**  
  - Admin has real-time visibility into backend operations.

---

### Implementation Notes & Dependencies  

- This epic is **Phase 1.5 / Operational Backbone**  
- Dependencies:  
  - Epic 1 (Profile): Role assignments  
  - Epic 3 (Communication): Scheduled messages  
  - Epic 6 (Security): RBAC and audit logging  
  - Epic 7 (Analytics): Job metrics and logs  
- Suggested schema tables:  
  - `admin_roles`  
  - `bulk_actions`  
  - `scheduled_jobs`  
  - `audit_logs`  
  - `notification_rules`  
  - `system_health_metrics`

---

**Priority:** Phase 1.5 / Operational  
**Version:** 1.0  
**Maintained by:** Requirements Documentation Team  
