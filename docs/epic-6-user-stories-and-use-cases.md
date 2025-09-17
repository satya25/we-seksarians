# SGSITS Alumni Global Network  
## Epic 6: Security & Access Control  
### Requirements Specification: Refined User Stories and Use Cases  

---

### Epic Overview  
The **Security & Access Control** epic ensures that the SGSITS Alumni Networking Portal is secure, compliant, and accessible only to authorized users based on their roles. It enforces Role-Based Access Control (RBAC), supports multi-factor authentication (MFA), protects sensitive data through encryption, logs critical actions for auditability, and aligns with data protection regulations (e.g., GDPR-like standards). This epic underpins trust, privacy, and operational integrity across the platform.

---

### User Stories  

**User Story 6.1**  
As a **System Administrator**, I want to enforce role-based access control so that users can only access functions authorized for their role.

**User Story 6.2**  
As an **Alumni**, I want to securely log in with multi-factor authentication so that my personal and professional data is protected.

**User Story 6.3**  
As an **Admin**, I want all sensitive system actions to be logged so that I can maintain compliance and traceability.

**User Story 6.4**  
As a **Faculty** or **Event Coordinator**, I want scoped access to specific modules so that I can perform my duties without accessing unrelated or sensitive data.

**User Story 6.5**  
As an **Admin**, I want to enforce secure password policies so that user accounts are more resistant to attacks.

**User Story 6.6**  
As a **System Administrator**, I want encrypted storage and secure transmission of sensitive data so that the risk of data breaches is minimized.

---

### Use Cases  

#### Use Case 6.1: Enforce Role-Based Access Control (RBAC)  

- **Actors:** System Administrator, Admin, Alumni, Faculty, Event Coordinator, System  
- **Preconditions:**  
  - User accounts have assigned roles and permissions.

- **Basic Flow:**  
  1. Admin/System Admin defines roles and associated permissions (view, edit, delete per module).  
  2. On login, system checks user role.  
  3. System enables/disables UI and API features based on permissions.  
  4. User accesses only authorized modules.

- **Alternative Flows:**  
  - 3a. Unauthorized access attempts are denied and logged.

- **Postconditions:**  
  - Least-privilege access is enforced across the platform.

---

#### Use Case 6.2: Secure Login with Multi-Factor Authentication (MFA)  

- **Actors:** Alumni, Admin, Faculty, Event Coordinator, System  
- **Preconditions:**  
  - User account is active.  
  - MFA is enabled in system settings.

- **Basic Flow:**  
  1. User enters username and password.  
  2. System validates credentials.  
  3. System sends OTP via email/SMS/authenticator app.  
  4. User enters OTP.  
  5. System grants access upon successful verification.

- **Alternative Flows:**  
  - 2a. Invalid credentials trigger access denial.  
  - 3a. Expired OTP prompts resend option.

- **Postconditions:**  
  - Only verified users with MFA can access their accounts.

---

#### Use Case 6.3: Audit Logging of Sensitive Actions  

- **Actors:** Admin, System Administrator, System  
- **Preconditions:**  
  - Logging module is active.

- **Basic Flow:**  
  1. System logs sensitive actions (e.g., profile edits, role changes, financial approvals) with timestamp, actor ID, IP address.  
  2. Admin/System Admin views, filters, and exports logs.  
  3. Logs stored in tamper-proof, encrypted storage.

- **Alternative Flows:**  
  - 1a. Log failures trigger system alerts.

- **Postconditions:**  
  - Complete audit trail is maintained for compliance and review.

---

#### Use Case 6.4: Enforce Password Security Policies  

- **Actors:** All Users, System  
- **Preconditions:**  
  - Password policy settings are defined.

- **Basic Flow:**  
  1. System enforces password rules (length, complexity, history).  
  2. On password change or account setup, system validates password.  
  3. Prompts user to update if policy is violated.

- **Alternative Flows:**  
  - 2a. Weak passwords are rejected with guidance.

- **Postconditions:**  
  - Strong passwords are enforced across all accounts.

---

#### Use Case 6.5: Data Encryption in Storage and Transmission  

- **Actors:** System Administrator, System  
- **Preconditions:**  
  - Encryption protocols (AES-256, TLS 1.3) are configured.

- **Basic Flow:**  
  1. Sensitive data (e.g., passwords, contact info, transactions) stored in encrypted databases.  
  2. All data transmission secured via HTTPS/TLS.  
  3. Decryption occurs only for authorized internal operations.

- **Postconditions:**  
  - Data confidentiality and integrity are preserved.

---

#### Use Case 6.6: Restrict Module Access for Specific Roles  

- **Actors:** Faculty, Event Coordinator, Admin, System  
- **Preconditions:**  
  - Role definitions and access rules are configured.

- **Basic Flow:**  
  1. System checks access rules when user opens a module.  
  2. Grants or denies access based on role.  
  3. Logs access attempt for audit.

- **Postconditions:**  
  - Users access only their relevant modules.

---

### Implementation Notes & Dependencies  

- This epic is **MVP-critical** and must be implemented in Phase 1.  
- Dependencies:  
  - Epic 1 (Profile): Role assignment and login  
  - Epic 3 (Communication): Secure messaging and notifications  
  - Epic 7 (Analytics): Audit log reporting  
  - Epic 8 (Integration): Secure API handling  
- Suggested schema tables:  
  - `users`  
  - `roles`  
  - `permissions`  
  - `audit_logs`  
  - `password_policies`  
  - `encryption_config`

---

**Priority:** Phase 1 / MVP  
**Version:** 1.1 (Refined)  
**Maintained by:** Requirements Documentation Team  
