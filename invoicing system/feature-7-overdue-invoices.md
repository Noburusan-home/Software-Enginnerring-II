# Feature: Overdue Invoices

**Feature ID:** 7  
**Branch pattern:** `feature/7-overdue-invoices`  
**Status:** Draft  
**Created:** 2026-12-01  
**Input:** Billing staff need to see sent invoices whose due date has passed and that still have a balance.  
**Depends on:** [Feature 5 — Send and Void Invoices](./feature-5-send-and-void-invoices.md), [Feature 6 — Invoice Payments](./feature-6-invoice-payments.md)  
**Related:** [Feature 8 — Invoice Reports](./feature-8-invoice-reports.md)

---

## User Stories

### US-7.1: See overdue invoices
**As a** billing staff member  
**I want to** see sent invoices that are past due and still have a balance  
**So that** I know what to collect

**Priority:** P1  
**Independent test:** Open the overdue list and see a sent invoice whose due date is before today and whose balance is greater than zero  
**Acceptance scenarios:** see ### US-7.1 under Gherkin AC

### US-7.2: Exclude invoices that are not collectible
**As a** billing staff member  
**I want to** draft, void, and paid invoices left off the overdue list  
**So that** I do not chase bills that are not open

**Priority:** P1  
**Independent test:** Confirm draft, void, and paid invoices are absent from the overdue list  
**Acceptance scenarios:** see ### US-7.2 under Gherkin AC

### US-7.3: Treat the due date as still on time
**As a** billing staff member  
**I want to** keep an invoice that is due today off the overdue list  
**So that** the customer has the due date itself to pay

**Priority:** P1  
**Independent test:** A sent invoice due today does not appear as overdue  
**Acceptance scenarios:** see ### US-7.3 under Gherkin AC

---

## Functional Requirements

- **FR-001**: The system MUST list an invoice as overdue only when status is `sent`, balance is greater than `0.00`, and `due_date` is before the current date in the server's local calendar day.
- **FR-002**: An invoice due on the current date MUST NOT be overdue.
- **FR-003**: Draft, void, and paid invoices MUST NOT be overdue.
- **FR-004**: A partial payment MUST NOT remove an invoice from the overdue list while status stays `sent` and the due date is past.
- **FR-005**: When a payment changes status to `paid`, that invoice MUST drop off the overdue list.
- **FR-006**: The overdue list MUST include invoice number, customer name, due date, and balance.
- **FR-007**: Overdue MUST be calculated when the list is requested. The system MUST NOT store a separate overdue status.
- **FR-008**: The invoice detail for an overdue invoice MUST show that it is overdue.

---

## Assumptions

- Features 5 and 6 are available. Balance and status `sent` / `paid` exist.
- "Today" is the server date, not a date typed by the user.
- No reminder email is sent. This feature only identifies overdue invoices.
- Signed-in billing staff identity is available. Login UI is out of scope.

---

## Edge Cases

- Sent, past due, balance `0.00` → not listed (that invoice should already be `paid`).
- Sent, due today, balance greater than zero → not listed.
- Sent, due yesterday, partial payment, remaining balance → listed with the remaining balance.
- Void or draft with an old due date → not listed.
- No overdue invoices → empty list and `200`.
- Unauthenticated request → `401`.

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge.
- **SC-002**: Staff can open one list that contains only sent, past-due invoices with a balance.
- **SC-003**: An invoice due today is not on that list.
- **SC-004**: Paying an overdue invoice in full removes it from that list.

---

## Key Entities

- **Invoice**: Existing invoice. Overdue is a derived condition, not a new status value.
- **Customer**: Shown by name on the overdue list through the invoice's customer.

---

## Initial Data Model

No new tables and no new columns.

An invoice is overdue when all of the following are true:

- `status` is `sent`
- `balance` is greater than `0.00`
- `due_date` is earlier than the server's current date

### Associations

- Unchanged. The list reads invoices and the related customer name.

---

## Gherkin AC

### US-7.1 — See overdue invoices

#### Scenario: Past-due sent invoice appears
*   **Given** I am a signed-in billing staff member
*   **And** today is `2026-12-20`
*   **And** invoice `INV-1001` is `sent`, due `2026-12-15`, with balance `224.75`, for customer `North Supply`
*   **When** I request the overdue list
*   **Then** the API returns `200` including `INV-1001` with customer `North Supply`, due date `2026-12-15`, and balance `224.75`

#### Scenario: No overdue invoices
*   **Given** every sent invoice is due today or later, or is paid
*   **When** I request the overdue list
*   **Then** the API returns `200` with an empty list

---

### US-7.2 — Exclude invoices that are not collectible

#### Scenario: Paid, void, and draft invoices are excluded
*   **Given** today is `2026-12-20`
*   **And** `INV-2001` is `paid` and was due `2026-12-01`
*   **And** `INV-2002` is `void` and was due `2026-12-01`
*   **And** `INV-2003` is `draft` and is due `2026-12-01`
*   **When** I request the overdue list
*   **Then** none of `INV-2001`, `INV-2002`, or `INV-2003` is included

#### Scenario: Full payment removes an overdue invoice
*   **Given** `INV-1001` is on the overdue list with balance `224.75`
*   **When** a payment of `224.75` is recorded
*   **And** I request the overdue list
*   **Then** `INV-1001` is not included

---

### US-7.3 — Treat the due date as still on time

#### Scenario: Due today is not overdue
*   **Given** today is `2026-12-20`
*   **And** invoice `INV-3001` is `sent`, due `2026-12-20`, with balance `50.00`
*   **When** I request the overdue list
*   **Then** `INV-3001` is not included

#### Scenario: Invoice detail shows overdue
*   **Given** today is `2026-12-20`
*   **And** invoice `INV-1001` is `sent`, due `2026-12-15`, with balance `224.75`
*   **When** I open that invoice
*   **Then** the response shows it is overdue

---

## Data Ownership

Overdue results are **shared** among signed-in billing staff. This feature is read-only.

| Rule | Requirement |
|------|-------------|
| **Read scope** | Signed-in staff MAY list every overdue invoice |
| **Write scope** | This feature does not change invoices. Payments remain Feature 6. |
| **UI scope** | The overdue screen shows only rows returned by the API |
| **Unauthenticated** | `401` |

---

## API Requirements

| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `GET` | `/invoicing/invoices/overdue` | Yes | List sent invoices past due with a balance |

**Success response** (`200`): an array of `{ "id", "invoice_number", "customer_name", "due_date", "balance", "overdue": true }`.

`GET /invoicing/invoices/:invoiceId` MUST include `"overdue": true` or `"overdue": false`.

**Unauthenticated:** `401`.

This route MUST be registered so `overdue` is not treated as an invoice id.

---

## Screen Requirements

### [View: Overdue invoices] — route name `overdue`
*   Heading: **Overdue invoices**
*   Columns: invoice number, customer, due date, balance
*   Each invoice number opens the invoice detail
*   **Empty state:** `"No overdue invoices."`
*   **Loading / error:** progress while loading; error alert on failure

### [View: Invoice detail] — route name `invoice-detail`
*   When `overdue` is true, show the label **Overdue** next to status **Sent**

---

## Definition of Done

*   [ ] Backend and frontend implemented per this spec (**FR-00N** satisfied)
*   [ ] **Success Criteria (SC-00N)** met
*   [ ] All Gherkin scenarios have automated tests and `npm test` passes
*   [ ] `features/reference/data-model.md` updated (if schema changed)
*   [ ] `features/reference/api.md` updated (if API changed)
*   [ ] `features/reference/behavior.md` updated (if product rules changed)

---

## Out of Scope

*   Email or in-app reminders
*   Late fees and finance charges
*   Changing the stored status to `overdue`
*   Collection reports beyond this list ([Feature 8](./feature-8-invoice-reports.md) covers totals)
