# TW-ARCH-001 — TORQWORX Admin System Architecture

- **Project:** TORQWORX Internal
- **Document ID:** TW-ARCH-001
- **Version:** 1.0
- **Status:** Draft for Product Owner review
- **Date:** 2026-12-30
- **Application:** Private, single-shop internal operating system
- **Technology baseline:** Python + Django

---

## 1. Purpose

Define the initial architecture for the TORQWORX internal admin/workshop system. This document establishes module boundaries, authority, access control, approvals, audit requirements, and the recommended implementation sequence.

This is an architecture baseline, not a claim that these features have already been implemented.

## 2. Product boundary

### 2.1 TORQWORX Internal

The current `torqworx` repository is the private operating system for the user's own motorcycle business.

- One shop/business in the initial system.
- One internal database and deployment.
- Internal users and business records only.
- No multi-tenant customer-shop platform in this codebase.

### 2.2 Future commercial product

A future product sold to other motorcycle shops must be a separate product with its own repository, deployment, database, credentials, and security boundaries. It may reuse proven design patterns, but it must not depend on the internal TORQWORX system.

## 3. Architecture principles

1. **Owner authority:** The Owner retains final authority over ownership, sensitive business settings, and approval policy.
2. **Least privilege:** Users receive only the permissions required for their work.
3. **No self-escalation:** A user cannot grant permissions to themselves or grant permissions they are not authorized to delegate.
4. **Approval before effect:** Changes requiring approval must not take effect until approved.
5. **Mandatory audit:** Business and administrative changes are recorded, including changes made by the Owner.
6. **Traceable work:** Work orders identify the mechanic(s), parts, services, timestamps, and completion details.
7. **Single source of truth:** Products, stock, customers, motorcycles, and transactions are represented once and referenced by other modules.
8. **Incremental delivery:** Build and test the foundation before implementing operational modules.

## 4. Initial admin modules

| Module | Responsibility | Initial priority |
|---|---|---:|
| Dashboard | Daily operational overview and alerts | Later |
| Accounts | Authentication, users, sessions, account status | P0 |
| Governance | Roles, permissions, delegation rules | P0 |
| Approvals | Approval policies, requests, decisions, queue | P0 |
| Audit | Append-only business and admin event history | P0 |
| Customers | Customer profiles and contact records | P1 |
| Motorcycles | Customer motorcycle profiles and mileage records | P1 |
| Catalogue | Products, parts, services, categories and compatibility | P1 |
| Inventory | Stock, receiving, adjustments and stock movements | P2 |
| POS | Sales, payments, receipts and returns | P2 |
| Work Orders | Diagnostics, repair jobs, assigned mechanics, parts and services | P2 |
| Appointments | Booking, rescheduling and service calendar | P2 |
| Workforce | Employee records, attendance, shifts and leave | P3 |
| Reports | Operational and financial reporting | P3 |
| Settings | Shop configuration and controlled system preferences | P1 |

Priority key: P0 = foundation; P1 = core records; P2 = daily operations; P3 = later expansion.

## 5. Roles and authority model

The initial preset roles are:

| Role | Intended responsibility |
|---|---|
| Owner | Ultimate business authority and approval-policy control |
| Super Admin | Delegated system and operational administration |
| Manager | Day-to-day shop supervision within assigned permissions |
| Cashier | POS and permitted transaction tasks |
| Mechanic | Assigned work orders and service records |
| Inventory Staff | Receiving, counting and stock tasks within assigned permissions |

Roles are permission bundles, not hard-coded guarantees. The system must support custom roles and granular permissions.

### 5.1 Permission rules

- A permission must be explicitly granted.
- Role membership alone must not bypass approval policies.
- Only an authorized user may assign or revoke permissions.
- Users cannot assign permissions to themselves.
- A user cannot delegate a permission they do not possess the authority to delegate.
- Permission changes must be audited.
- Owner authority and ownership transfer protections must not be removable by ordinary role configuration.

### 5.2 Initial authority defaults

| Action | Default authority |
|---|---|
| Change product selling price or cost | Owner approval |
| Change financial settings | Owner approval |
| Change roles or permissions | Owner approval by default |
| Manage employee role assignments | May be delegated to Super Admin |
| Approve inventory adjustments | May be delegated to Super Admin |
| Create product records | Super Admin or authorized catalogue role |
| Routine POS transactions | Authorized cashier; no approval by default |
| Update assigned work order | Assigned mechanic or authorized manager |
| Transfer ownership | Owner-only, protected process |

The Owner may delegate selected approval powers. Delegation must be explicit, scoped, revocable, and audited. Delegating authority to make a change does not automatically grant authority to approve every other category.

## 6. Approval Policy Engine

The Approval module must support configurable policies by action/category.

### 6.1 Required workflow

1. An authorized user proposes a change.
2. The system captures the proposed change and a snapshot of the affected record.
3. The policy engine determines whether approval is required and who may approve it.
4. If approval is required, the change remains pending and the live business record is unchanged.
5. An authorized approver approves or rejects the proposal and supplies a reason where required.
6. On approval, the system applies the approved proposal.
7. The decision and resulting change are written to the audit trail.

### 6.2 Controls

- No requester may approve their own request by default.
- Approval authority must be checked server-side.
- Approval requests must preserve the original proposal and decision history.
- A proposal must be revalidated if the underlying record changed while awaiting approval.
- Rejected and expired proposals remain auditable.
- The Owner can revoke delegated approval authority.

## 7. Mandatory audit trail

Audit records are required for business and administrative changes, including:

- Product creation and edits, especially cost and selling-price changes.
- Inventory receiving, adjustment, transfer and stock correction.
- User, role and permission changes.
- Approval-policy and settings changes.
- Customer and motorcycle record changes.
- Work-order assignment, status, parts, service and completion changes.
- POS transactions, voids, refunds and corrections.
- Owner actions and delegated-admin actions.

### 7.1 Minimum audit event fields

- Event ID
- Event type and affected module
- Actor/user ID
- Server-generated timestamp
- Affected entity type and ID
- Previous value and proposed/new value where applicable
- Related approval request and approver, if applicable
- Decision, reason and outcome
- Request/session context where appropriate

Audit history must not be editable or deletable through ordinary admin screens. Application-level append-only controls, restricted database permissions, backup, and integrity monitoring should be designed. “Append-only” is a security objective that must be enforced and tested; it should not be treated as guaranteed merely because records are called audit logs.

## 8. Core data boundaries

Initial domain ownership:

- **Accounts/Governance:** User, Role, Permission, RoleAssignment, Delegation.
- **Approvals:** ApprovalPolicy, ApprovalRequest, ApprovalDecision.
- **Audit:** AuditEvent.
- **Customers:** Customer.
- **Motorcycles:** Motorcycle, MileageRecord.
- **Catalogue:** Product, ProductCategory, Service, MotorcycleCompatibility.
- **Inventory:** StockLocation (if needed), StockBalance, StockMovement, StockAdjustment.
- **POS:** Sale, SaleItem, Payment, Refund.
- **Work Orders:** WorkOrder, WorkOrderItem, WorkOrderAssignment, WorkOrderEvent.
- **Appointments:** Appointment, AppointmentStatusEvent.
- **Workforce:** EmployeeProfile, AttendanceEvent, Shift, LeaveRequest.

Avoid duplicating product, customer, motorcycle, or employee master records inside other modules. Operational records should reference the relevant master record.

## 9. Recommended Django project structure

Start with a modular monolith: one Django project and one database, with clear app boundaries. Do not split into microservices at this stage.

```text
torqworx/
├── config/
│   ├── settings.py
│   ├── urls.py
│   └── ...
├── core/
├── accounts/
├── governance/
├── approvals/
├── audit/
├── customers/
├── motorcycles/
├── catalogue/
├── inventory/
├── pos/
├── workorders/
├── appointments/
├── workforce/
├── reports/
├── docs/
│   └── architecture/
└── manage.py
```

Create apps incrementally. Do not generate every app and migrate all models at once.

## 10. Implementation sequence

### Phase 0 — Architecture and repository hygiene
- Confirm this architecture baseline.
- Add architecture decision records.
- Confirm Django version, Python version, and dependency management.
- Add environment-variable handling and ensure secrets are not committed.
- Add a basic test and formatting workflow.

### Phase 1 — Security foundation
- Accounts and authentication.
- Custom user model decision before the first project-owned user migration.
- Roles and permissions.
- Delegation controls.
- Approval request and policy foundations.
- Audit event foundation.
- Tests for unauthorized access, self-escalation, approval bypass and audit coverage.

### Phase 2 — Core records
- Customers.
- Motorcycles and mileage records.
- Product and service catalogue.
- Motorcycle compatibility.

### Phase 3 — Workshop operations
- Inventory and stock movement.
- POS.
- Work orders and mechanic attribution.
- Appointments and service reminders.

### Phase 4 — Workforce and reporting
- Employee records and attendance.
- Shifts and leave.
- Reports and management dashboard.

## 11. Security and engineering requirements

- Enforce authorization on the server for every protected operation.
- Do not rely on hiding buttons or menu items as access control.
- Use Django's password hashing and secure session mechanisms.
- Store secrets in environment variables or an appropriate secret store.
- Validate all prices, quantities, mileage and state transitions server-side.
- Use database transactions for operations that must succeed or fail together, especially approvals, stock movements and sales.
- Add automated tests for permission boundaries and critical business workflows.
- Back up the database and test restoration before production use.
- Do not store payment-card data unless a compliant payment provider integration requires and supports it.

## 12. Decisions still requiring Product Owner confirmation

These are deliberately not assumed as final:

1. **Owner accounts:** One primary Owner account with delegated administrators, or multiple equal Owner accounts? Recommended: one primary Owner with explicitly delegated authority.
2. **Approval defaults:** Confirm whether role/permission changes always require Owner approval, with a specific delegation option for Super Admin.
3. **Inventory valuation:** Decide later whether the shop needs moving-average, FIFO, or another cost method before implementing accounting-grade reports.
4. **Work order sign-off:** Decide whether mechanic completion requires Manager or Owner sign-off for selected job types.

## 13. Acceptance criteria for TW-ARCH-001

This architecture milestone is ready to close when:

- The private/internal and future commercial product boundaries are documented.
- Initial modules and responsibilities are agreed.
- Role and permission invariants are agreed.
- Approval workflow and default approval categories are agreed.
- Mandatory audit requirements are agreed.
- The implementation sequence is agreed.
- Open decisions are recorded rather than silently assumed.

**End of document.**
