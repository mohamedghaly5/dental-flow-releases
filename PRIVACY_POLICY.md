# Privacy Policy for Dental Flow

**Last Updated:** September 16, 2026  
**Developer / Publisher:** Dr.GHALY  
**Product:** Dental Flow (Windows Desktop Application)

---

## 1. Introduction

Dr.GHALY ("we," "our," or "developer") is committed to protecting the privacy and confidentiality of healthcare providers, dental clinics, and their patients. This Privacy Policy explains how the **Dental Flow** desktop application collects, stores, processes, and protects information when used on Windows devices.

By installing or using Dental Flow, you agree to the terms of this Privacy Policy.

---

## 2. Information Handled by Dental Flow

Dental Flow is a professional dental clinic practice management software. In the course of normal operation, authorized clinic personnel may enter and manage the following types of information:

### A. Patient Information
- **Demographic Information:** Patient names, dates of birth, age, gender, phone numbers, email addresses, and home addresses.
- **Clinical Records:** Dental charts (adult and pediatric odontograms), diagnosed conditions, treatment plans, clinical visit notes, prescription history, and dental lab orders.
- **Financial & Billing Data:** Invoices, payment installments, outstanding balances, receipts, and treatment cost estimates.

### B. Clinic & Staff Information
- Clinic names, branch locations, and contact details.
- Staff profiles, doctor names, schedules, and role-based access configurations.
- Consumables inventory and clinic expense logs.

---

## 3. Data Storage and Local-First Architecture

Dental Flow is engineered with an **Offline-First, Local-First Architecture**:

1. **Local SQLite Storage:** All patient clinical records, appointments, and financial data entered into the application are stored locally on your device in a protected local SQLite database.
2. **No Centralized Data Harvesting:** We do not collect, aggregate, browse, or store your patients' medical or personal records on any centralized external cloud servers.
3. **Data Ownership:** You (the healthcare provider or clinic administrator) maintain 100% exclusive ownership and custody of all data entered into Dental Flow.

---

## 4. Network Communications & Data Synchronization

Dental Flow requests network capabilities (`internetClient`) strictly for the following functional purposes:

1. **Local Area Network (LAN) Synchronization:**
   - If configured within your clinic, Dental Flow communicates with your on-premises Dental Flow Sync Server over your local network via secure TCP/WebSocket connections to keep reception and operatory workstations synchronized.
2. **Optional Remote Synchronization:**
   - If your clinic administrator configures an encrypted remote tunnel (e.g., Cloudflare Tunnel) to connect multiple clinic branches, transmission occurs exclusively over encrypted HTTPS/WSS channels directly between your authorized workstations and your private server instance.
3. **Application Updates & Licensing:**
   - The application may communicate with official distribution endpoints (such as the Microsoft Store or official GitHub release repositories) solely to query version release manifests and check for software updates or license validity. No patient records or clinical data are ever transmitted during update checks.

---

## 5. Third-Party Data Sharing & Advertising

- **Zero Advertising:** Dental Flow contains no third-party advertisements, behavioral trackers, or advertising SDKs.
- **No Data Selling:** We never sell, rent, lease, trade, or monetize patient or clinic data under any circumstances.
- **No Third-Party Analytics on Medical Data:** We do not embed third-party tracking scripts that monitor patient records or clinical actions.

---

## 6. Data Security and Healthcare Confidentiality

We recognize the sensitive nature of patient health information (PHI):
- Data transmitted between clinic devices across the network is restricted to authenticated clinic sessions.
- Tenant isolation mechanisms are built into the database layer to ensure strict separation of clinic operational data.
- Clinic administrators are advised to maintain device-level security (Windows BitLocker, secure operating system passwords, and regular local database backups).

---

## 7. Data Retention and Deletion

- **Retention:** All clinical records remain stored on your local workstation or clinic server for as long as you retain the application database or required by your local medical record retention laws.
- **Deletion:** You may delete patients, appointments, or the entire local database at any time from within the application or by removing the local database files located in your application user data directory.

---

## 8. Children's Privacy

Dental Flow is a clinic management application intended solely for use by professional healthcare providers and clinic staff. While dental clinics treat pediatric patients and store their dental charts, Dental Flow is never directed at children directly, and children do not directly interact with or access the software.

---

## 9. Changes to this Privacy Policy

We may update this Privacy Policy from time to time to reflect functional improvements or legal requirements. Any updates will be published with a revised "Last Updated" date.

---

## 10. Contact Information

If you have any questions, concerns, or requests regarding this Privacy Policy or the data practices of Dental Flow, please contact:

- **Developer / Publisher:** Dr.GHALY
- **Application:** Dental Flow
- **Email:** privacy@dentalflow.app *(or contact via official developer support channels)*
- **Website:** https://github.com/mohamedghaly5/dental-flow
