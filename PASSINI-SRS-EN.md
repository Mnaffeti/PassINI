# Software Requirements Specification — PASSINI

**Project:** PASSINI — Online Ticketing Platform
**Domain:** Sports and Cultural Events (Tunisia)
**Version:** 1.0
**Date:** May 2026

---

## Table of Contents

1. Project Overview
2. Context and Objectives
3. Functional Scope
4. System Actors
5. Functional Requirements
6. Non-Functional Requirements
7. Technical Constraints
8. Proposed Technical Architecture
9. Security
10. Deliverables
11. Project Timeline
12. Budget Estimate
13. Acceptance Criteria
14. Glossary

---

## 1. Project Overview

### 1.1 Client (Project Owner)
[Client organization name] — Tunisia

### 1.2 Service Provider
[Development team / company]

### 1.3 General Description
**PASSINI** is an online ticketing platform dedicated to the Tunisian market. It allows users to purchase tickets for two categories of events:
- **Sports events** (matches, competitions, tournaments)
- **Cultural events** (concerts, theater, festivals, exhibitions)

Tickets are delivered digitally as **QR codes**. At the event venue, a **gate agent** scans the QR code using a dedicated mobile application to validate the ticket holder's access.

---

## 2. Context and Objectives

### 2.1 Context
The Tunisian event ticketing market still relies heavily on manual practices: long queues at box offices, paper tickets, fraud risks, and lack of real-time statistics. PASSINI aims to digitize the entire process, from purchase to access control.

### 2.2 General Objectives
- Provide a **simple, fast, and secure** purchasing experience.
- **Secure** transactions and tickets through unique QR codes.
- **Automate** access control at event entrances.
- Provide organizers with a **real-time dashboard** (sales, entries, revenue).
- Reduce **fraud** related to duplicate or counterfeit tickets.

### 2.3 Measurable Objectives
| Indicator | Target |
|---|---|
| Average ticket purchase time | < 3 minutes |
| QR code validation time | < 2 seconds |
| Platform availability | ≥ 99.5% |
| Detected fraud rate | < 0.1% |

---

## 3. Functional Scope

### 3.1 In Scope
- Public website (showcase + purchase).
- Mobile application for gate agents (QR scanning).
- Administration back-office (event, user, and report management).
- Integration with an online payment gateway (Flouci, Konnect, Clictopay, or equivalent).
- Automatic ticket delivery via email and/or SMS.

### 3.2 Out of Scope (V1)
- Native mobile application for end customers (responsive web version is sufficient).
- Peer-to-peer ticket resale (secondary marketplace).
- Loyalty program.
- Integration with external platforms (Ticketmaster, Eventbrite, etc.).

---

## 4. System Actors

| Actor | Role |
|---|---|
| **Customer** | End user who browses events and purchases tickets. |
| **Gate Agent** | On-site staff member equipped with the mobile scanning app at venue entrances. |
| **Administrator** | Platform manager: creates events, manages users, consults reports. |
| **Organizer** *(optional)* | Partner who lists events on the platform. |
| **Payment Gateway** | External service handling monetary transactions. |
| **Email / SMS Service** | External service delivering tickets to customers. |

---

## 5. Functional Requirements

### 5.1 Customer Module (Web Site)

| Ref. | Requirement | Priority |
|---|---|---|
| FR-01 | View list of upcoming events | High |
| FR-02 | Filter events by category (Sports / Culture), date, location | High |
| FR-03 | View event details (description, photos, seating map, prices) | High |
| FR-04 | Create an account (email, password, phone number) | High |
| FR-05 | Log in and manage profile | High |
| FR-06 | Select a ticket category and quantity | High |
| FR-07 | Process payment via secure online gateway | High |
| FR-08 | Receive ticket (QR code) via email and/or SMS | High |
| FR-09 | View ticket history in personal account area | Medium |
| FR-10 | Request a refund (subject to event policy) | Medium |
| FR-11 | Reset password | High |

### 5.2 Gate Agent Module (Mobile Application)

| Ref. | Requirement | Priority |
|---|---|---|
| FR-12 | Authenticate with an agent account | High |
| FR-13 | Select the event to control | High |
| FR-14 | Scan a QR code using the smartphone camera | High |
| FR-15 | Display validation result (VALID / ALREADY USED / INVALID / WRONG EVENT) | High |
| FR-16 | Automatically mark ticket as "used" | High |
| FR-17 | View real-time entry count | High |
| FR-18 | Operate in offline mode with sync upon reconnection | Medium |

### 5.3 Administration Module (Back-Office)

| Ref. | Requirement | Priority |
|---|---|---|
| FR-19 | Create, modify, publish, and cancel an event | High |
| FR-20 | Define ticket categories and available seats per category | High |
| FR-21 | Manage user accounts (customers, agents, administrators) | High |
| FR-22 | View real-time sales dashboard | High |
| FR-23 | Export reports (sales, attendance) in Excel / PDF format | Medium |
| FR-24 | Process refunds and cancellations | High |
| FR-25 | Configure payment gateways | High |

---

## 6. Non-Functional Requirements

### 6.1 Performance
- Page load time < 2 seconds.
- Capacity to handle **5,000 concurrent users** during ticket releases.
- QR code validation < 2 seconds.

### 6.2 Availability
- Platform availability ≥ **99.5%** (excluding scheduled maintenance).
- Scheduled maintenance announced 48 hours in advance.

### 6.3 Security
- **HTTPS / TLS 1.3** encryption for all communications.
- Passwords stored using **bcrypt** algorithm (or equivalent).
- **PCI-DSS** compliance for payment processing (via the gateway).
- Compliance with **Tunisian Law No. 2004-63** on personal data protection.
- Cryptographically signed QR codes (HMAC or JWT) to prevent counterfeiting.

### 6.4 Usability
- **Responsive** interface (desktop, tablet, mobile).
- Available in **French** and **Arabic** (V1), **English** in V2.
- Compliance with accessibility best practices (WCAG 2.1 Level AA).

### 6.5 Maintainability
- Documented and version-controlled source code (Git).
- Modular architecture allowing easy addition of new features.
- Automated tests (coverage > 70%).

### 6.6 Portability
- Agent mobile app: compatible with **Android 8+** and **iOS 13+**.
- Web site: compatible with the latest 2 versions of Chrome, Firefox, Safari, Edge.

---

## 7. Technical Constraints

| Constraint | Description |
|---|---|
| Hosting | Hosting in Tunisia or compliant with data transfer laws. |
| Currency | Tunisian Dinar (TND) only in V1. |
| Payment | Integration with at least one local gateway: Flouci, Konnect, or Clictopay. |
| Default language | French. |
| Time zone | UTC+1 (Africa/Tunis). |

---

## 8. Proposed Technical Architecture

### 8.1 Overview
**3-tier** API-oriented architecture:
- **Web frontend**: SPA application (React.js or Vue.js).
- **Agent mobile app**: Flutter or React Native.
- **Backend**: REST API (Node.js / Express, or Laravel, or Spring Boot).
- **Database**: PostgreSQL (relational) + Redis (cache).
- **File storage**: object storage service (S3-compatible) for images.

### 8.2 Architecture Diagram (logical)

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  Web Client  │     │ Mobile Agent │     │   Admin BO   │
│   (React)    │     │  (Flutter)   │     │   (React)    │
└──────┬───────┘     └──────┬───────┘     └──────┬───────┘
       │                    │                    │
       └────────────────────┼────────────────────┘
                            │
                    ┌───────▼────────┐
                    │   REST API     │
                    │   (Node.js)    │
                    └───┬────────┬───┘
                        │        │
            ┌───────────▼──┐  ┌──▼──────────┐
            │  PostgreSQL  │  │    Redis    │
            └──────────────┘  └─────────────┘
                        │
            ┌───────────┴────────────┐
            │                        │
     ┌──────▼──────┐         ┌───────▼───────┐
     │   Payment   │         │  Mail / SMS   │
     │   Gateway   │         │    Service    │
     └─────────────┘         └───────────────┘
```

### 8.3 QR Code Format
The QR code contains a **JWT signed** by the server, including:
- `ticket_id` (UUID)
- `event_id`
- `issued_at`
- HMAC-SHA256 signature

Validation at entry verifies the signature **and** queries the database to ensure the ticket has not already been used.

---

## 9. Security

| Risk | Mitigation |
|---|---|
| Account theft | Strong password required + optional 2FA. |
| Ticket duplication | Cryptographically signed QR + server-side "used" status. |
| DDoS attack | WAF / CDN deployment (Cloudflare). |
| SQL injection | Parameterized queries / ORM usage. |
| Data leakage | Encryption of sensitive data at rest. |
| Payment fraud | Delegation to PCI-DSS certified gateway. |

---

## 10. Deliverables

| Deliverable | Format |
|---|---|
| Complete source code | Git repository |
| Technical documentation | PDF + Markdown |
| User manual (customer, agent, admin) | PDF |
| Deployed web application | Production URL |
| Agent mobile application | APK + IPA + store publication |
| Automated test suite | Included in repository |
| Deployment procedure | Markdown / scripts |

---

## 11. Project Timeline

| Phase | Duration | Deliverables |
|---|---|---|
| **Phase 1 — Analysis & Design** | 4 weeks | Validated SRS, mockups, data model |
| **Phase 2 — Backend & Admin Development** | 6 weeks | REST API + back-office |
| **Phase 3 — Web Frontend Development** | 5 weeks | Operational customer site |
| **Phase 4 — Agent Mobile App Development** | 4 weeks | QR scanning app |
| **Phase 5 — Payment & QR Integration** | 2 weeks | Functional payment |
| **Phase 6 — Testing & QA** | 3 weeks | Unit, integration, UAT testing |
| **Phase 7 — Deployment & Training** | 2 weeks | Production rollout, user training |
| **Total** | **~26 weeks** | |

---

## 12. Budget Estimate

*Amounts below are indicative and to be refined based on the selected team.*

| Item | Estimated Cost (TND) |
|---|---|
| Design & UX/UI | 8,000 – 12,000 |
| Backend & API Development | 25,000 – 35,000 |
| Web Frontend Development | 15,000 – 22,000 |
| Mobile App Development | 18,000 – 25,000 |
| Testing & QA | 6,000 – 10,000 |
| Hosting (first year) | 3,000 – 6,000 |
| Payment gateway fees | Variable (~1.5% per transaction) |
| **Total** | **75,000 – 110,000 TND** |

---

## 13. Acceptance Criteria

The project will be considered delivered when:
1. All **High** priority functional requirements are implemented and tested.
2. Performance meets the defined thresholds (Section 6).
3. User Acceptance Testing (UAT) is validated by the client.
4. Technical and user documentation is delivered.
5. Training for administrators and agents has been completed.

---

## 14. Glossary

| Term | Definition |
|---|---|
| **SRS** | Software Requirements Specification |
| **QR Code** | Quick Response code — 2D scannable barcode |
| **JWT** | JSON Web Token — signed token for authentication |
| **Payment Gateway** | Third-party service processing online payments |
| **UAT** | User Acceptance Testing |
| **SPA** | Single Page Application |
| **WCAG** | Web Content Accessibility Guidelines |
| **PCI-DSS** | Payment Card Industry Data Security Standard |
| **WAF** | Web Application Firewall |
| **CDN** | Content Delivery Network |

---

*Document prepared for the PASSINI project — V1.0*
