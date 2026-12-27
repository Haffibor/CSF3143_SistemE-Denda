
# Functional Requirements

| ID | Requirement | Module | Source (finding or problem) |
|---|---|---|---|
| FR-01 | The system shall provide login access restricted by authorised user roles with distinct permissions: Super Admin, Admin E-Denda, and Officer (view-only access to the fine registration list). | M1 | F1 |
| FR-02 | Officers and authorised staff shall be able to issue fines by recording the reason for the offence and uploading supporting evidence after investigation. | M1 | F2 |
| FR-03 | Students should be able to view their fines, make payments and upload payment receipts. | M2 | F3 |
| FR-04 | Students shall pay each fine separately via BILLPLZ (FPX) with collected funds channelled to the university's Treasurer Office and be able to upload payment receipts. | M2 | F3 |
| FR-05 | The system shall display payment confirmations and maintain records of any duplicate payments so students can request assistance from the office. | M2 | F3 |
| FR-06 | Students shall be able to submit fine appeals for review and consideration by the Director, Deputy Director, or relevant officers. | M2 | F4 |
| FR-07 | The system shall send reminders and system updates to students via email only. | M2 | F5 |
| FR-08 | Authorised administrators shall be able to manage fine information and perform system updates. | M4 | F1 |
| FR-09 | The system shall maintain complete fine and payment records including offence details, payment status, and the issuing officer's details to generate reports for financial monitoring, investigations, and auditing. | M4 | F5 |
| FR-10 | The system shall allow authorised officers to record an evaluation and comment for a fined student. | M3 | F6 |

---

# Non-Functional Requirements

| ID | Type | Description | How it will be checked |
|---|---|---|---|
| NFR-01 | Performance | The website should respond to user requests within 3 seconds or less. | Measure response time for agreed key user actions and check whether each is within 3 seconds. |
| NFR-02 | Capacity | The system shall support approximately 4000 residents with up to 1000 concurrent users, and allow future expansion of residential colleges, students, and fine categories. | Conduct or specify a load test with up to 1,000 concurrent users and document test conditions. |
| NFR-03 | Availability | Scheduled maintenance may occur at 12:00 AM (approximately 1 hour downtime), and unplanned downtime shall not exceed one day. | Review maintenance and outage records against the stated time and downtime limit. |
| NFR-04 | Data Integrity | The system shall ensure zero data loss and retain all fine records for up to seven (7) years. | Review retention settings and perform a documented backup-and-restore check. Clarify 'zero data loss' with the PTJ. |
| NFR-06 | Compatibility | The system shall be accessible via mobile phones (supporting Android and iOS) as well as Chrome and [other browser to be confirmed]. | Test core functions on representative Android and iOS devices and supported Chrome versions. Confirm whether other browsers are required. |
| NFR-07 | Maintainability | System issues shall be resolved based on severity levels: Low (3 days), Medium (5 days), High (7 days). | Review issue records and resolution dates against the targets. Confirm the severity targets with the PTJ. |
| NFR-08 | Language | The system shall support bilingual functionality in Bahasa Melayu and English, allowing users to switch between both languages. | Check key screens and user tasks in both languages and verify the language switch. |

