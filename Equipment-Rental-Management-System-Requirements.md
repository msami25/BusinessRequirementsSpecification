# Equipment Rental Management System
## Business Analysis & Software Requirements Specification

**Document Version:** 1.0
**Date:** July 2026
**Prepared For:** Business Analysis & Requirements Engineering Assignment

---

## Table of Contents

1. [Business Understanding](#1-business-understanding)
2. [User Stories](#2-user-stories)
3. [Use Case Diagram](#3-use-case-diagram)
4. [Acceptance Criteria (Gherkin)](#4-acceptance-criteria-gherkin)
5. [Technical Specification](#5-technical-specification)
6. [REST API Design](#6-rest-api-design)
7. [Frontend Component Architecture](#7-frontend-component-architecture)
8. [Gap Analysis & QA Review](#8-gap-analysis--qa-review)
9. [Readiness Assessment](#9-readiness-assessment)

---

## 1. Business Understanding

### 1.1 Business Problem

A company rents equipment such as cameras, drones, projectors, sound systems, camping gear, and construction tools. Bookings are currently managed manually through phone calls, spreadsheets, and paper invoices. This manual process leads to:

- Scheduling conflicts and double-bookings
- Lost or misplaced inventory
- Delayed and error-prone invoicing
- No centralized visibility into equipment status or rental history
- Poor customer experience with no self-service options

### 1.2 Proposed Solution

A web-based **Equipment Rental Management Platform** that digitizes the end-to-end rental lifecycle — from browsing and booking, through pickup, active rental, return inspection, and invoicing — while giving staff and administrators centralized tools for inventory, pricing, maintenance, and reporting.

### 1.3 Primary Stakeholders

| Stakeholder | Interest |
|---|---|
| **Customer** | Browse, reserve, and track rental equipment easily |
| **Rental Staff** | Approve/reject requests, manage pickups/returns, inspections |
| **Inventory Manager** | Maintain accurate equipment stock and categorization |
| **Maintenance Technician** | Track servicing, repairs, and equipment condition |
| **Administrator** | Configure pricing, users, policies, and view reports |
| **Accountant** | Manage invoices, payments, refunds, and financial reporting |
| **Company Owner/Management** | Business growth, reduced losses, operational efficiency |

### 1.4 Business Objectives

- Eliminate scheduling conflicts and double-bookings
- Improve equipment utilization and reduce idle/lost inventory
- Accelerate invoice generation and payment collection
- Provide a self-service customer experience
- Maintain complete, auditable rental and financial history
- Enable data-driven decisions through reporting and analytics

### 1.5 Key Assumptions

- The business operates from one or more physical locations where equipment is picked up/returned (delivery is out of scope for MVP unless stated otherwise).
- Each equipment *model* (e.g., "Canon EOS R6") can have multiple physical *units/assets*, each tracked individually via a unique asset code/serial number.
- Payment gateway provider will be selected during technical design; the platform will be built to integrate with one via an abstraction layer.
- Customers are required to register and verify identity before renting.
- English is the primary language for MVP; multi-language support is not required initially.

### 1.6 Scope

**In Scope (MVP):**
- Customer registration, authentication, and profile management
- Equipment catalog browsing, search, and filtering
- Real-time availability checking and double-booking prevention
- Rental request submission, approval/rejection workflow
- Identification document upload and verification
- Pickup and return inspections with photo evidence
- Late fee and damage charge calculation
- Invoice generation and payment recording
- Equipment inventory and maintenance scheduling
- Notifications (email/SMS/WhatsApp) for key rental events
- Role-based access control (Customer, Rental Staff, Inventory Manager, Maintenance Technician, Administrator, Accountant)
- Reporting: revenue, utilization, overdue rentals, damages, maintenance costs
- Audit logging of key actions

**Out of Scope (MVP):**
- Equipment delivery/logistics management (courier integration)
- Multi-currency / multi-language support
- Native mobile applications (web-responsive only)
- Dynamic/surge pricing algorithms
- Third-party marketplace integrations (e.g., listing equipment on external rental marketplaces)
- Customer loyalty/rewards programs

---

## 2. User Stories

| # | User Story |
|---|---|
| **US-01** | As a **Customer**, I want to browse and filter available equipment by category, price, and availability dates, so that I can quickly find equipment suited to my needs. |
| **US-02** | As a **Customer**, I want to submit a rental request for specific dates, so that I can reserve equipment before it becomes unavailable. |
| **US-03** | As a **Customer**, I want to upload my identification documents during registration or booking, so that my identity can be verified before rental approval. |
| **US-04** | As a **Customer**, I want to view my rental history and invoices, so that I can track past and current rentals and payments. |
| **US-05** | As a **Rental Staff** member, I want to review and approve or reject rental requests, so that only valid, available bookings are confirmed. |
| **US-06** | As a **Rental Staff** member, I want to record equipment condition with photos at pickup and return, so that any damage can be identified and attributed accurately. |
| **US-07** | As an **Inventory Manager**, I want to manage equipment items, categories, and stock levels, so that the catalog accurately reflects what is available to rent. |
| **US-08** | As a **Maintenance Technician**, I want to schedule and log maintenance activities for equipment, so that faulty or worn items are serviced and marked unavailable when needed. |
| **US-09** | As an **Administrator**, I want to configure pricing rules, late fee policies, and security deposits, so that charges are applied consistently across all rentals. |
| **US-10** | As an **Accountant**, I want to generate invoices and record payments, so that all financial transactions related to rentals are accurately tracked. |
| **US-11** | As a **Customer**, I want to receive a notification before my rental's due date, so that I can return equipment on time and avoid late fees. |
| **US-12** | As an **Administrator**, I want to view operational and financial reports, so that I can make informed business decisions. |

---

## 3. Use Case Diagram

```mermaid
graph TB
    Customer((Customer))
    Staff((Rental Staff))
    InvMgr((Inventory Manager))
    Tech((Maintenance Technician))
    Admin((Administrator))
    Accountant((Accountant))

    subgraph "Equipment Rental Management System"
        UC1[Register / Login]
        UC2[Browse & Search Equipment]
        UC3[Check Availability]
        UC4[Submit Rental Request]
        UC5[Upload ID Documents]
        UC6[View Rental History]
        UC7[Approve / Reject Request]
        UC8[Perform Pickup Inspection]
        UC9[Perform Return Inspection]
        UC10[Calculate Late Fees]
        UC11[Assess Damage Charges]
        UC12[Manage Equipment & Categories]
        UC13[Manage Inventory Stock]
        UC14[Schedule Maintenance]
        UC15[Log Repairs]
        UC16[Configure Pricing & Fees]
        UC17[Manage Users & Roles]
        UC18[Generate Invoice]
        UC19[Record Payment]
        UC20[Process Refund]
        UC21[View Reports & Analytics]
        UC22[Send Notifications]
        UC23[View Audit Logs]
    end

    Customer --> UC1
    Customer --> UC2
    Customer --> UC3
    Customer --> UC4
    Customer --> UC5
    Customer --> UC6

    Staff --> UC1
    Staff --> UC7
    Staff --> UC8
    Staff --> UC9
    Staff --> UC10
    Staff --> UC11

    InvMgr --> UC1
    InvMgr --> UC12
    InvMgr --> UC13

    Tech --> UC1
    Tech --> UC14
    Tech --> UC15

    Admin --> UC1
    Admin --> UC16
    Admin --> UC17
    Admin --> UC21
    Admin --> UC23

    Accountant --> UC1
    Accountant --> UC18
    Accountant --> UC19
    Accountant --> UC20
    Accountant --> UC21

    UC4 -.include.-> UC3
    UC7 -.include.-> UC10
    UC9 -.include.-> UC11
    UC7 -.include.-> UC22
    UC18 -.include.-> UC19
```

---

## 4. Acceptance Criteria (Gherkin)

### US-01: Browse and filter equipment

```gherkin
Feature: Equipment browsing and filtering

  Scenario: Customer filters equipment by category and availability
    Given the customer is on the equipment catalog page
    When the customer selects the "Cameras" category
    And filters by availability between "2026-08-01" and "2026-08-05"
    Then only camera equipment available for those dates is displayed

  Scenario: No equipment matches the filter criteria
    Given the customer applies filters with no matching equipment
    When the search is executed
    Then a "No equipment found" message is displayed
```

### US-02: Submit rental request

```gherkin
Feature: Rental request submission

  Scenario: Customer submits a rental request
    Given equipment is available for the selected dates
    When the customer submits a rental request
    Then the request is created with a "Pending" status
    And the rental staff are notified

  Scenario: Customer attempts to book unavailable equipment
    Given the equipment is not available for the selected dates
    When the customer attempts to submit a rental request
    Then the system rejects the request
    And displays an "Equipment unavailable for selected dates" error
```

### US-03: Upload identification documents

```gherkin
Feature: Identification document upload

  Scenario: Customer uploads a valid ID document
    Given the customer is completing registration or a rental request
    When the customer uploads a government-issued ID in an accepted format
    Then the document is stored with a "Pending" verification status
    And staff are able to review it

  Scenario: Customer uploads an unsupported file type
    Given the customer attempts to upload a document
    When the file format is not in the accepted list (e.g., .exe)
    Then the upload is rejected
    And an error message specifies the accepted formats
```

### US-04: View rental history and invoices

```gherkin
Feature: Rental history

  Scenario: Customer views past rentals
    Given the customer has completed rentals
    When the customer navigates to "My Rentals"
    Then a list of past and current rentals is displayed
    And each entry links to its corresponding invoice
```

### US-05: Approve or reject rental requests

```gherkin
Feature: Rental request approval

  Scenario: Staff approves a valid rental request
    Given a rental request has "Pending" status
    And the equipment remains available for the requested dates
    When staff approves the request
    Then the request status changes to "Approved"
    And the customer is notified
    And the equipment is reserved for those dates

  Scenario: Staff rejects a rental request
    Given a rental request has "Pending" status
    When staff rejects the request with a reason
    Then the request status changes to "Rejected"
    And the customer is notified with the rejection reason
```

### US-06: Record pickup/return inspections

```gherkin
Feature: Equipment condition inspection

  Scenario: Staff records a return inspection with photos
    Given a rental is in "Active" status
    When staff performs the return inspection
    And uploads condition photos
    Then the inspection record is saved
    And any damage identified triggers a damage assessment

  Scenario: Staff records equipment returned late
    Given the return date has passed and the item has not been returned
    When staff completes the return inspection after the due date
    Then a late fee is automatically calculated
    And added to the customer's invoice
```

### US-07: Manage equipment and inventory

```gherkin
Feature: Equipment inventory management

  Scenario: Inventory Manager adds a new equipment item
    Given the Inventory Manager is on the equipment management page
    When they create a new equipment entry with category, pricing, and stock details
    Then the equipment becomes visible in the customer catalog
    And is available for booking
```

### US-08: Schedule maintenance

```gherkin
Feature: Maintenance scheduling

  Scenario: Technician schedules maintenance for an asset
    Given an equipment asset requires servicing
    When the technician schedules a maintenance record with a start date
    Then the asset status changes to "Under Maintenance"
    And it is excluded from availability search results
```

### US-09: Configure pricing and fees

```gherkin
Feature: Pricing and fee configuration

  Scenario: Administrator sets a late fee rule
    Given the Administrator is on the fee configuration page
    When they set a late fee of a fixed amount per day
    Then all future overdue rentals are charged according to the new rule
```

### US-10: Generate invoices and record payments

```gherkin
Feature: Invoicing and payments

  Scenario: Invoice is generated upon rental approval
    Given a rental request has been approved
    When the system processes the approval
    Then an invoice is generated with the rental charges and deposit amount

  Scenario: Accountant records a partial payment
    Given an invoice has an outstanding balance
    When the accountant records a partial payment
    Then the invoice balance is reduced accordingly
    And the invoice status remains "Partially Paid" until fully settled
```

### US-11: Return date notifications

```gherkin
Feature: Return reminders

  Scenario: Customer receives a reminder before the due date
    Given a rental's return date is within the configured reminder window
    When the scheduled notification job runs
    Then the customer receives a reminder via their preferred channel
```

### US-12: View reports

```gherkin
Feature: Reporting and analytics

  Scenario: Administrator views the revenue report
    Given rentals and payments exist within a selected date range
    When the Administrator opens the revenue report
    Then total revenue, rental count, and breakdown by period are displayed
    And the report can be exported to Excel or PDF
```

---

## 5. Technical Specification

### Section 1 — Introduction

#### 1.1 Purpose

This document defines the technical specification for the Equipment Rental Management System (ERMS), a web-based platform that digitizes the rental lifecycle for equipment such as cameras, drones, projectors, sound systems, camping gear, and construction tools. It translates business requirements into system-level design guidance for engineering teams.

#### 1.2 Background

The company currently manages rentals manually via phone calls, spreadsheets, and paper invoices. This has resulted in double-bookings, inventory loss, and delayed payment collection. ERMS replaces this manual process with a centralized platform covering booking, inventory, inspections, invoicing, and reporting.

#### 1.3 Goals

- Provide a self-service booking experience for customers
- Prevent double-booking through real-time availability validation
- Automate late fee and damage charge calculation
- Streamline invoicing and payment tracking
- Give staff and administrators tools for inventory, maintenance, and reporting
- Maintain a complete, auditable history of all rental transactions

### Section 2 — System Overview

#### 2.1 Users

| Role | Description |
|---|---|
| Customer | Browses catalog, submits rental requests, uploads documents, tracks rentals |
| Rental Staff | Approves/rejects requests, performs inspections, handles pickups/returns |
| Inventory Manager | Manages equipment catalog, categories, and stock |
| Maintenance Technician | Schedules and logs equipment maintenance/repairs |
| Administrator | Configures pricing/fees, manages users, views reports and audit logs |
| Accountant | Manages invoices, payments, and refunds |

#### 2.2 Major Modules

- **Authentication & Authorization** — Registration, login, JWT-based session management, RBAC
- **Equipment Catalog & Inventory** — Categories, equipment models, individual asset tracking
- **Availability & Booking Engine** — Real-time availability checks, double-booking prevention, waitlist
- **Rental Lifecycle Management** — Request → approval → pickup → active → return → closed
- **Inspection Module** — Pickup/return condition checks with photo evidence
- **Financial Module** — Pricing, deposits, invoicing, payments, refunds, late fees, damage charges
- **Maintenance Module** — Scheduling, servicing, repair cost tracking
- **Notification Module** — Email/SMS/WhatsApp alerts for key lifecycle events
- **Reporting & Audit Module** — Operational/financial reports, full audit trail

#### 2.3 High-Level Workflow

1. Customer registers and uploads identification documents.
2. Customer browses the catalog and checks availability for desired dates.
3. Customer submits a rental request.
4. Rental Staff reviews the request and approves or rejects it.
5. On approval, an invoice is generated and the equipment is reserved.
6. Customer picks up equipment; staff performs a pickup inspection.
7. Rental is active; the system tracks the due date and sends reminders.
8. Customer returns equipment; staff performs a return inspection.
9. Late fees and/or damage charges are calculated if applicable.
10. Final invoice is settled; rental is closed and archived to history.

```mermaid
flowchart LR
    A[Browse & Check Availability] --> B[Submit Rental Request]
    B --> C{Staff Review}
    C -->|Approve| D[Invoice Generated]
    C -->|Reject| E[Customer Notified]
    D --> F[Pickup Inspection]
    F --> G[Active Rental]
    G --> H[Return Inspection]
    H --> I{Late or Damaged?}
    I -->|Yes| J[Calculate Fees/Charges]
    I -->|No| K[Close Rental]
    J --> K
    K --> L[Rental History]
```

### Section 3 — Functional Requirements

| Req ID | Description | Priority | Related User Story |
|---|---|---|---|
| FR-01 | The system shall allow customers to register and authenticate using email and password. | High | US-03 |
| FR-02 | The system shall allow customers to browse and filter equipment by category, price, and date availability. | High | US-01 |
| FR-03 | The system shall validate equipment availability in real time and prevent double-booking for overlapping date ranges. | High | US-02 |
| FR-04 | The system shall allow customers to submit rental requests with a "Pending" status. | High | US-02 |
| FR-05 | The system shall allow customers to upload identification documents for verification. | High | US-03 |
| FR-06 | The system shall allow Rental Staff to approve or reject rental requests. | High | US-05 |
| FR-07 | The system shall notify customers and staff of key rental status changes. | High | US-05, US-11 |
| FR-08 | The system shall allow staff to record equipment condition with photos at pickup and return. | High | US-06 |
| FR-09 | The system shall automatically calculate late fees for overdue returns based on configurable rules. | High | US-06 |
| FR-10 | The system shall allow staff to assess and record damage charges during return inspection. | High | US-06 |
| FR-11 | The system shall allow Inventory Managers to create, update, and archive equipment and categories. | High | US-07 |
| FR-12 | The system shall track individual equipment assets (serial/asset code) and their status (Available, Reserved, Rented, Under Maintenance, Damaged, Retired). | High | US-07 |
| FR-13 | The system shall allow Maintenance Technicians to schedule and log maintenance and repair activities. | Medium | US-08 |
| FR-14 | The system shall exclude equipment under maintenance from availability search results. | High | US-08 |
| FR-15 | The system shall allow Administrators to configure pricing models, security deposits, late fee rules, and tax rates. | High | US-09 |
| FR-16 | The system shall generate an invoice automatically upon rental approval. | High | US-10 |
| FR-17 | The system shall allow Accountants to record full or partial payments against invoices. | High | US-10 |
| FR-18 | The system shall allow customers to view their complete rental history and associated invoices. | Medium | US-04 |
| FR-19 | The system shall send automated reminder notifications before a rental's due date. | Medium | US-11 |
| FR-20 | The system shall provide Administrators with operational and financial reports, exportable to Excel and PDF. | Medium | US-12 |
| FR-21 | The system shall maintain a complete audit trail of approvals, inventory changes, and pricing updates. | High | US-09, US-12 |
| FR-22 | The system shall enforce role-based access control across all modules. | High | All |

---

## 6. REST API Design

### 6.1 Authentication

| Method | URL | Description |
|---|---|---|
| POST | `/api/v1/auth/register` | Register customer account |
| POST | `/api/v1/auth/login` | Authenticate user |
| POST | `/api/v1/auth/refresh-token` | Refresh JWT token |
| POST | `/api/v1/auth/logout` | Logout user |
| GET | `/api/v1/auth/me` | Get current user profile |
| POST | `/api/v1/auth/forgot-password` | Initiate password reset |
| POST | `/api/v1/auth/reset-password` | Complete password reset |

**Example Request**
```json
{
  "firstName": "Ali",
  "lastName": "Khan",
  "email": "ali@example.com",
  "phoneNumber": "+923001112233",
  "address": "Lahore",
  "password": "Password123!"
}
```

**Example Response**
```json
{
  "id": "a1b2c3",
  "email": "ali@example.com",
  "role": "Customer"
}
```

### 6.2 Users & Roles

| Method | URL | Description |
|---|---|---|
| GET | `/api/v1/users` | List users |
| GET | `/api/v1/users/{id}` | Get user details |
| PUT | `/api/v1/users/{id}` | Update user |
| PATCH | `/api/v1/users/{id}/activate` | Activate user |
| PATCH | `/api/v1/users/{id}/deactivate` | Deactivate user |
| GET | `/api/v1/roles` | List roles |

### 6.3 Equipment Categories

| Method | URL | Description |
|---|---|---|
| GET | `/api/v1/categories` | List categories |
| GET | `/api/v1/categories/{id}` | Get category |
| POST | `/api/v1/categories` | Create category |
| PUT | `/api/v1/categories/{id}` | Update category |
| DELETE | `/api/v1/categories/{id}` | Delete category |

### 6.4 Equipment

| Method | URL | Description |
|---|---|---|
| GET | `/api/v1/equipment` | List equipment |
| GET | `/api/v1/equipment/{id}` | Get equipment details |
| POST | `/api/v1/equipment` | Create equipment |
| PUT | `/api/v1/equipment/{id}` | Update equipment |
| DELETE | `/api/v1/equipment/{id}` | Archive equipment (soft delete) |
| GET | `/api/v1/equipment/search` | Search equipment |
| POST | `/api/v1/equipment/{id}/photos` | Upload equipment photos |
| GET | `/api/v1/equipment/{id}/photos` | List equipment photos |
| DELETE | `/api/v1/equipment/photos/{id}` | Delete a photo |

### 6.5 Equipment Assets

| Method | URL | Description |
|---|---|---|
| GET | `/api/v1/assets` | List assets |
| GET | `/api/v1/assets/{id}` | Get asset |
| POST | `/api/v1/assets` | Create asset |
| PUT | `/api/v1/assets/{id}` | Update asset |
| PATCH | `/api/v1/assets/{id}/status` | Change asset status |

### 6.6 Availability

| Method | URL | Description |
|---|---|---|
| GET | `/api/v1/availability` | Check equipment availability |

```
GET /api/v1/availability?equipmentId=eq-001&startDate=2026-08-01&endDate=2026-08-05
```

```json
{
  "equipmentId": "eq-001",
  "available": true,
  "availableUnits": 3
}
```

### 6.7 Rental Requests

| Method | URL | Description |
|---|---|---|
| GET | `/api/v1/rental-requests` | List requests |
| GET | `/api/v1/rental-requests/{id}` | Get request |
| POST | `/api/v1/rental-requests` | Submit request |
| PUT | `/api/v1/rental-requests/{id}` | Modify request |
| DELETE | `/api/v1/rental-requests/{id}` | Cancel request |
| POST | `/api/v1/rental-requests/{id}/approve` | Approve request |
| POST | `/api/v1/rental-requests/{id}/reject` | Reject request |

### 6.8 Rentals

| Method | URL | Description |
|---|---|---|
| GET | `/api/v1/rentals` | List rentals |
| GET | `/api/v1/rentals/{id}` | Rental details |
| POST | `/api/v1/rentals/{id}/pickup` | Mark pickup (with inspection) |
| POST | `/api/v1/rentals/{id}/return` | Mark returned (with inspection) |
| POST | `/api/v1/rentals/{id}/cancel` | Cancel an approved rental (with cancellation fee) |
| GET | `/api/v1/customers/{id}/rentals` | Rental history |

### 6.9 Waitlist

| Method | URL | Description |
|---|---|---|
| POST | `/api/v1/waitlist` | Join waitlist |
| GET | `/api/v1/waitlist` | View waitlist |
| DELETE | `/api/v1/waitlist/{id}` | Leave waitlist |
| POST | `/api/v1/waitlist/{id}/accept` | Accept availability offer |
| POST | `/api/v1/waitlist/{id}/decline` | Decline availability offer |

### 6.10 Customer Documents

| Method | URL | Description |
|---|---|---|
| POST | `/api/v1/documents` | Upload ID document |
| GET | `/api/v1/documents/{id}` | View document |
| POST | `/api/v1/documents/{id}/verify` | Verify document |
| POST | `/api/v1/documents/{id}/reject` | Reject document |

### 6.11 Inspections (Pickup & Return)

| Method | URL | Description |
|---|---|---|
| POST | `/api/v1/inspections` | Create inspection (pickup or return) |
| GET | `/api/v1/inspections/{id}` | Get inspection |
| POST | `/api/v1/inspections/{id}/photos` | Upload inspection photos |

```json
{
  "rentalId": "rent-001",
  "inspectionType": "Return",
  "conditionNotes": "Minor scratches"
}
```

### 6.12 Damage Assessments

| Method | URL | Description |
|---|---|---|
| POST | `/api/v1/damages` | Create damage assessment |
| GET | `/api/v1/damages/{id}` | View assessment |
| POST | `/api/v1/damages/{id}/approve` | Approve charge |
| POST | `/api/v1/damages/{id}/reject` | Reject charge |

### 6.13 Maintenance

| Method | URL | Description |
|---|---|---|
| GET | `/api/v1/maintenance` | List maintenance records |
| POST | `/api/v1/maintenance` | Schedule maintenance |
| PUT | `/api/v1/maintenance/{id}` | Update maintenance |
| POST | `/api/v1/maintenance/{id}/start` | Start maintenance |
| POST | `/api/v1/maintenance/{id}/complete` | Complete maintenance |
| GET | `/api/v1/vendors` | List maintenance vendors |
| POST | `/api/v1/vendors` | Create vendor |

### 6.14 Invoices & Payments

| Method | URL | Description |
|---|---|---|
| GET | `/api/v1/invoices` | List invoices |
| GET | `/api/v1/invoices/{id}` | Invoice details |
| POST | `/api/v1/payments` | Record payment |
| GET | `/api/v1/payments/{id}` | Payment details |
| POST | `/api/v1/refunds` | Process refund |
| GET | `/api/v1/refunds/{id}` | Refund details |

### 6.15 Reports

| Method | URL | Description |
|---|---|---|
| GET | `/api/v1/reports/revenue` | Revenue report |
| GET | `/api/v1/reports/utilization` | Equipment utilization |
| GET | `/api/v1/reports/maintenance` | Maintenance report |
| GET | `/api/v1/reports/damages` | Damage report |
| GET | `/api/v1/reports/payments` | Payments report |
| GET | `/api/v1/reports/refunds` | Refunds report |
| GET | `/api/v1/reports/audit` | Audit report |
| GET | `/api/v1/reports/export/excel` | Export report to Excel |
| GET | `/api/v1/reports/export/pdf` | Export report to PDF |
| GET | `/api/v1/dashboard/admin` | Admin dashboard summary |
| GET | `/api/v1/dashboard/staff` | Staff dashboard summary |

### 6.16 Notifications & Audit

| Method | URL | Description |
|---|---|---|
| GET | `/api/v1/notifications` | Notification history |
| POST | `/api/v1/notifications/send` | Send notification |
| GET | `/api/v1/notifications/templates` | List templates |
| GET | `/api/v1/audit-logs` | View audit trail |
| GET | `/api/v1/audit-logs/{id}` | Audit details |

### 6.17 API Design Notes

- Authentication via **JWT Bearer tokens**, with refresh tokens persisted server-side.
- **Role-based authorization**: Customer, Rental Staff, Inventory Manager, Maintenance Technician, Administrator, Accountant.
- **Pagination** on all list endpoints.
- **Soft-delete/archiving** for retired equipment (no hard deletes on historical data).
- Standard error response format:
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Rental dates are required"
  }
}
```
- API versioning via URL path: `/api/v1/...`

---

## 7. Frontend Component Architecture

React SPA component hierarchy for the equipment browsing home page:

```mermaid
flowchart TD
    App --> MainLayout
    MainLayout --> Header
    MainLayout --> Sidebar
    MainLayout --> HomePage
    MainLayout --> Footer

    HomePage --> EquipmentFilterBar
    EquipmentFilterBar --> SearchBox
    EquipmentFilterBar --> CategoryFilter
    EquipmentFilterBar --> AvailabilityFilter
    EquipmentFilterBar --> PriceRangeFilter
    EquipmentFilterBar --> SortDropdown

    HomePage --> EquipmentList
    EquipmentList --> EquipmentCard
    EquipmentCard --> EquipmentImage
    EquipmentCard --> EquipmentName
    EquipmentCard --> PricingInfo
    EquipmentCard --> AvailabilityStatus
    EquipmentCard --> ViewDetailsButton
    EquipmentCard --> RequestRentalButton

    HomePage --> Pagination
```

This structure supports the primary customer workflow: **browse equipment → filter/search → view availability → request rental.**

---

## 8. Gap Analysis & QA Review

A QA review of the specification against original requirements identified the following gaps, ambiguities, and risks. These are incorporated as **required refinements** before implementation begins.

### 8.1 Missing Functional Features

- **Waitlist acceptance workflow** — original design lacked accept/decline/expire/next-in-line logic. *Resolved via* `POST /api/v1/waitlist/{id}/accept` and `/decline` endpoints and a defined 24-hour response window.
- **Pending request expiration** — no mechanism existed to auto-expire unapproved requests after 2 days. *Requires* a background `RentalRequestExpirationService`.
- **Cancellation fee workflow** — approved bookings can be cancelled with a percentage-based fee, but no data fields or endpoint existed. *Resolved via* `POST /api/v1/rentals/{id}/cancel` plus new fields `CancellationFeeAmount`, `CancellationDate`, `CancellationReason`.
- **Pickup inspection** — only return inspections were modeled; pickup photos are also mandatory. *Resolved* by generalizing `Inspection` with an `InspectionType` (Pickup/Return).

### 8.2 Data Model Gaps

- **Security deposit tracking** — `Equipment.SecurityDeposit` existed, but `Rental` lacked `DepositAmount`, `DepositPaid`, `DepositRefunded`, `DepositStatus` (needed since historical deposits must be preserved even if pricing changes later).
- **Damage approval audit** — `DamageAssessment.ApprovedBy` existed without `ApprovedDate`, `RejectionReason`, `ApprovalNotes`.
- **Document verification detail** — missing `VerifiedBy`, `VerifiedDate`, `RejectionReason` alongside `VerificationStatus`.
- **Notification history entity** — referenced in requirements but not modeled; added `Notification` entity (`Id`, `UserId`, `Channel`, `Type`, `Status`, `SentAt`).
- **Audit log entity** — referenced in architecture but no ERD entity existed; added `AuditLog`.

### 8.3 API Gaps

- Missing **user management** endpoints (`GET/PUT /api/v1/users`, activate/deactivate).
- Missing **role management** endpoints.
- Missing **equipment photo** endpoints (upload/list/delete).
- Missing **maintenance vendor** management — only a free-text `VendorName` field existed; a proper `Vendor` entity and endpoints are needed.
- Missing **dashboard summary** endpoints for admin/staff.
- **Refund** handling was oversimplified as a single sub-resource on invoices; expanded to dedicated `/api/v1/refunds` endpoints.

### 8.4 Security Gaps

- **Refresh token storage** — no persisted `RefreshToken` model to support token revocation/rotation.
- **Password reset flow** — `forgot-password` / `reset-password` endpoints were missing.
- **Account lockout protection** — no `FailedLoginAttempts` / `LockoutUntil` fields to mitigate brute-force attacks.
- **File upload security** — allowed file types, max size, virus scanning, and storage strategy were undefined for ID and inspection photo uploads.
- **Authorization matrix** — roles were named but permissions were not explicitly mapped (e.g., can an Accountant view customer ID documents? Can a Technician view financial data?). An explicit RBAC matrix is required.

### 8.5 Business Rule Ambiguities

- **Remaining balance due date** — unclear whether outstanding balances must be settled before pickup or before return. *Recommendation:* require full settlement before pickup.
- **Damage charge calculation** — unclear whether charges reflect repair cost, replacement cost, or admin override. Needs explicit policy definition.
- **Late fee configurability** — unclear whether the flat daily rate can be modified by admins. If yes, requires a configuration entity rather than a hardcoded value.
- **Equipment deletion vs. archiving** — deleting equipment risks breaking rental history integrity. *Recommendation:* enforce soft-delete/archive only, never hard delete.

### 8.6 Reporting Gaps

- **Custom/ad-hoc reporting** was mentioned as a future capability with no design consideration; documented as a future extension point.
- Missing **audit report** endpoint (`GET /api/v1/reports/audit`).
- Missing **financial reports** for payments and refunds specifically.

### 8.7 Notification Gaps

- **Reminder scheduling** (e.g., 3/2/1 days before due date, daily overdue reminders) had no defined scheduler architecture. Requires a background job service (e.g., Hangfire, Quartz.NET, or Azure Functions).
- **Notification retry/failure handling** was undefined (e.g., WhatsApp API downtime) — requires a retry policy and dead-letter handling.

### 8.8 Architecture Gaps

- **Background processing layer** was entirely absent despite multiple requirements depending on it (reminders, waitlist offers, request expiration, invoice generation, refunds). *Recommendation:* introduce Hangfire (or equivalent) backed by SQL Server.
- **File storage strategy** was undefined for ID documents, inspection photos, and repair invoices. *Recommendation:* Azure Blob Storage or AWS S3 for production; local file storage acceptable for MVP only.

### 8.9 Summary of Critical Gaps

**High Priority**
- Pickup inspection workflow
- Deposit lifecycle tracking
- Waitlist acceptance workflow
- Pending request expiration
- Background job processing
- Notification scheduling
- `AuditLog` entity
- `Notification` history entity
- User management APIs
- Password reset flow
- File upload security requirements

**Medium Priority**
- Vendor entity and management
- Refund workflow completeness
- Dashboard endpoints
- Custom reporting extension point
- Damage approval metadata

**Low Priority**
- Report extensibility
- Notification retry strategy
- Advanced RBAC refinement

---

## 9. Readiness Assessment

| Area | Status |
|---|---|
| Functional Coverage | 🟡 ~85% |
| Data Model Completeness | 🟡 ~80% |
| API Coverage | 🟡 ~82% |
| Security Design | 🟡 ~75% |
| Operational Readiness | 🔴 ~65% |
| Architecture Completeness | 🟡 ~80% |

**Overall Specification Readiness: ~80–85% complete.**

The most significant outstanding items before detailed design and implementation are:

1. Background/asynchronous processing layer (reminders, expirations, waitlist offers)
2. Deposit lifecycle management
3. Pickup inspection workflow
4. Notification scheduling and retry handling
5. File storage and upload security
6. Remaining administrative capabilities (user/role/vendor management, dashboards)

---

*End of Document*
