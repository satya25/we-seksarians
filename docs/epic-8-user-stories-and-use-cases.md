# SGSITS Alumni Global Network  
## Epic 8: Integration & External Services  
### Requirements Specification: Refined User Stories and Use Cases  

---

### Epic Overview  
The **Integration & External Services** epic ensures the SGSITS Alumni Portal can securely connect with third-party platforms and APIs to enhance functionality. This includes messaging services (WhatsApp, Email SMTP, SMS gateways), payment gateways for donations, LinkedIn for professional data sync, and other modular tools.  
The goal is to enable seamless, maintainable, and swappable integrations that support communication, financial transactions, and profile enrichment—while preserving security and performance.

---

### User Stories  

**User Story 8.1**  
As a **System Administrator**, I want the system to integrate with WhatsApp Business API so that admins can send WhatsApp messages directly from the platform.

**User Story 8.2**  
As an **Admin**, I want donation payments processed securely via a payment gateway so that alumni can contribute financially without risk.

**User Story 8.3**  
As an **Alumni**, I want to sync my LinkedIn profile information to my alumni profile so that my professional data remains updated.

**User Story 8.4**  
As an **Admin**, I want email campaigns to be sent via a reliable email service provider (ESP) so that deliverability rates are maximized.

**User Story 8.5**  
As a **System Administrator**, I want integrations to be modular and swappable so that provider changes can be made without major code changes.

**User Story 8.6**  
As an **Admin**, I want to monitor integration health/status so that I can proactively address failures.

---

### Use Cases  

#### Use Case 8.1: Send WhatsApp Messages via Business API  

- **Actors:** Admin, System, WhatsApp API  
- **Preconditions:**  
  - WhatsApp Business API is configured and authenticated.  
  - Admin has messaging permissions.

- **Basic Flow:**  
  1. Admin selects recipients (individual alumni or filtered groups).  
  2. Composes message or selects template.  
  3. System sends request to WhatsApp API.  
  4. API delivers message and returns delivery receipt.  
  5. System logs delivery status.

- **Alternative Flows:**  
  - 3a. If API limit exceeded, system queues and retries.  
  - 4a. Failed deliveries are logged with error reason.

- **Postconditions:**  
  - Messages delivered and tracked via WhatsApp.

---

#### Use Case 8.2: Process Donations via Payment Gateway  

- **Actors:** Alumni (Donor), Admin, System, Payment Gateway  
- **Preconditions:**  
  - Payment gateway is active and secure (HTTPS/TLS).

- **Basic Flow:**  
  1. Alumni opens “Make a Contribution” page.  
  2. Enters donation amount and selects payment method (e.g., UPI, card, net banking).  
  3. System initiates transaction via gateway.  
  4. Alumni completes payment on secure hosted page.  
  5. Gateway returns success/failure response.  
  6. System logs transaction and sends receipt.

- **Alternative Flows:**  
  - 5a. Failed transactions prompt retry option.  
  - 6a. Admin notified for manual reconciliation.

- **Postconditions:**  
  - Donations recorded with transaction ID; donor receives receipt.

---

#### Use Case 8.3: Sync LinkedIn Profile Data  

- **Actors:** Alumni, System, LinkedIn API  
- **Preconditions:**  
  - LinkedIn API key configured.  
  - Alumni grants OAuth permissions.

- **Basic Flow:**  
  1. Alumni clicks “Sync with LinkedIn” in profile settings.  
  2. Redirected to LinkedIn OAuth consent screen.  
  3. Grants permission to retrieve profile data.  
  4. System fetches headline, company, position, skills.  
  5. Alumni reviews and confirms imported data.  
  6. System updates profile.

- **Alternative Flows:**  
  - 3a. Permission denied—sync canceled.  
  - 4a. API failure triggers error notification.

- **Postconditions:**  
  - Alumni profile enriched with LinkedIn data.

---

#### Use Case 8.4: Send Email Campaigns via External ESP  

- **Actors:** Admin, System, ESP  
- **Preconditions:**  
  - ESP account and API configured.  
  - Templates available in system.

- **Basic Flow:**  
  1. Admin selects recipient segment.  
  2. Chooses email template.  
  3. System pushes campaign to ESP via API.  
  4. ESP sends emails and returns delivery/open/click stats.

- **Postconditions:**  
  - Campaign sent and performance metrics logged.

---

#### Use Case 8.5: Modular Integration Management  

- **Actors:** System Administrator, System  
- **Preconditions:**  
  - System supports abstraction layer for integrations.

- **Basic Flow:**  
  1. Admin opens “Integration Settings”.  
  2. Enables/disables or swaps service provider (e.g., payment gateway, ESP).  
  3. System validates configuration and runs test connection.

- **Postconditions:**  
  - Integrations updated without core code changes.

---

#### Use Case 8.6: Monitor Integration Health  

- **Actors:** Admin, System Administrator, System  
- **Preconditions:**  
  - Health-check monitoring is enabled.

- **Basic Flow:**  
  1. Actor opens “Integration Status” dashboard.  
  2. System displays live status of each integration (up/down).  
  3. Alerts triggered via email/SMS if service fails.

- **Postconditions:**  
  - Admins can respond quickly to integration issues.

---

### Implementation Notes & Dependencies  

- This epic is **MVP-critical** and must be implemented in Phase 1.  
- Dependencies:  
  - Epic 3 (Communication): Messaging APIs  
  - Epic 4 (Contribution): Payment gateway  
  - Epic 1 (Profile): LinkedIn sync  
  - Epic 7 (Analytics): Integration metrics  
  - Epic 6 (Security): API authentication and encryption  
- Suggested schema tables:  
  - `integration_settings`  
  - `delivery_logs`  
  - `payment_transactions`  
  - `linkedin_sync_logs`  
  - `integration_health_checks`

---

**Priority:** Phase 1 / MVP  
**Version:** 1.1 (Refined)  
**Maintained by:** Requirements Documentation Team  
