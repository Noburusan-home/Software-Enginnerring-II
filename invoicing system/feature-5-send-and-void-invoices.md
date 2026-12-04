# Feature: Send and Void Invoices

**Feature ID:** 5  
**Branch pattern:** `feature/5-send-and-void-invoices`  
**Status:** Draft  
**Created:** 2026-12-01  
**Input:** Billing staff need to send a finished draft so it can be paid, and void an invoice that should not be collected.  
**Depends on:** [Feature 4 — Draft Invoices](./feature-4-draft-invoices.md)  
**Related:** [Feature 6 — Invoice Payments](./feature-6-invoice-payments.md)

---

## User Stories

### US-5.1: Send an invoice
**As a** billing staff member  
**I want to** mark a completed draft as sent  
**So that** the customer is billed and the invoice can no longer be edited

**Priority:** P1  
**Independent test:** Send a draft that has at least one line and read status `sent`  
**Acceptance scenarios:** see ### US-5.1 under Gherkin AC

### US-5.2: Block an incomplete send
**As a** billing staff member  
**I want to** be stopped if I try to send an invoice with no lines  
**So that** I do not bill a customer for nothing

**Priority:** P1  
**Independent test:** Attempt to send a draft with no lines and remain in `draft`  
**Acceptance scenarios:** see ### US-5.2 under Gherkin AC

### US-5.3: Void an invoice
**As a** billing staff member  
**I want to** void a draft or a sent invoice that has not been paid  
**So that** it is no longer collectible and stays in the record

**Priority:** P1  
**Independent test:** Void a sent invoice with no payments and read status `void`  
**Acceptance scenarios:** see ### US-5.3 under Gherkin AC

### US-5.4: Keep sent invoices unchanged
**As the** application  
**I want to** reject edits to lines and totals after an invoice is sent  
**So that** the billed amount stays the amount that was sent

**Priority:** P1  
**Independent test:** Try to add a line to a sent invoice and receive `400`  
**Acceptance scenarios:** see ### US-5.4 under Gherkin AC

---

## Functional Requirements

- **FR-001**: Billing staff MUST be able to change a `draft` invoice to `sent` when it has at least one line and total greater than `0.00`.
- **FR-002**: A draft with no lines MUST NOT become `sent`.
- **FR-003**: A draft whose total is `0.00` MUST NOT become `sent`.
- **FR-004**: After status is `sent`, line items, tax rate, customer, dates, and totals MUST NOT change.
- **FR-005**: Billing staff MUST be able to change a `draft` or `sent` invoice to `void` when no payment has been recorded against it.
- **FR-006**: A `void` invoice MUST NOT return to `draft` or `sent`.
- **FR-007**: Voiding MUST keep the invoice and its lines. The system MUST NOT delete them.
- **FR-008**: Sending or voiding an unknown invoice MUST return `404`.
- **FR-009**: This feature MUST NOT record a payment. Payments are Feature 6. Until that feature exists, every invoice has no payments, so a sent invoice may be voided.

---

## Assumptions

- Feature 4 is available. Invoices already have status `draft`, lines, and totals.
- Signed-in billing staff identity is available. Login UI is out of scope.
- "Sent" means the business has issued the invoice. This feature does not send email or generate a PDF.
- Payment rows do not exist until Feature 6. The void rule about payments applies as soon as payments exist: if `amount_paid` is ever greater than `0.00`, void is refused. This feature does not add that column.

---

## Edge Cases

- Send a draft with no lines → `400`; status stays `draft`.
- Send a draft with total `0.00` → `400`; status stays `draft`.
- Send an invoice that is already `sent` or `void` → `400`.
- Add or delete a line when status is not `draft` → `400`.
- Void an already void invoice → `400`.
- Unknown invoice id → `404`.
- Unauthenticated request → `401`.

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge.
- **SC-002**: A draft with at least one line and a positive total can be sent, and its status becomes `sent`.
- **SC-003**: A sent invoice rejects line and total changes.
- **SC-004**: A draft or unpaid sent invoice can be voided and still be read afterward.

---

## Key Entities

- **Invoice**: Same invoice as Feature 4. This feature changes `status` from `draft` to `sent` or `void`.
- **Invoice line**: Unchanged in structure. Lines cannot be added or removed unless status is `draft`.

---

## Initial Data Model

No new tables.

### `invoices.status` (existing column)

| Value | Rules |
|-------|-------|
| `draft` | Editable. May become `sent` or `void`. |
| `sent` | Not editable. May become `void` when no payment has been applied. |
| `void` | Not editable. Terminal in this feature. |

No other columns are added. Totals remain the values calculated in Feature 4.

### Associations

- Unchanged from Feature 4.

---

## Gherkin AC

### US-5.1 — Send an invoice

#### Scenario: Send a draft that has a charge
*   **Given** I am a signed-in billing staff member
*   **And** draft `INV-1001` has one line and total `324.75`
*   **When** I send the invoice
*   **Then** the API returns `200` with status `sent`
*   **And** the total remains `324.75`

---

### US-5.2 — Block an incomplete send

#### Scenario: Send a draft with no lines
*   **Given** draft `INV-1002` has no lines and total `0.00`
*   **When** I try to send `INV-1002`
*   **Then** the API returns `400` with `{ "message": "Invoice must have at least one line before it can be sent." }`
*   **And** the status remains `draft`

---

### US-5.3 — Void an invoice

#### Scenario: Void a sent invoice
*   **Given** invoice `INV-1001` has status `sent`
*   **And** no payment has been recorded
*   **When** I void the invoice
*   **Then** the API returns `200` with status `void`
*   **And** the invoice and its lines can still be read

#### Scenario: Void a draft
*   **Given** invoice `INV-1003` has status `draft`
*   **When** I void the invoice
*   **Then** the API returns `200` with status `void`

---

### US-5.4 — Keep sent invoices unchanged

#### Scenario: Reject a new line on a sent invoice
*   **Given** invoice `INV-1001` has status `sent`
*   **When** I try to add a line
*   **Then** the API returns `400` with `{ "message": "Only draft invoices can be changed." }`
*   **And** the line is not saved

#### Scenario: Reject sending an invoice twice
*   **Given** invoice `INV-1001` has status `sent`
*   **When** I try to send it again
*   **Then** the API returns `400` with `{ "message": "Only a draft invoice can be sent." }`

---

## Data Ownership

Same shared billing-staff rules as Feature 4.

| Rule | Requirement |
|------|-------------|
| **Read scope** | Signed-in staff MAY view every invoice, including `sent` and `void` |
| **Write scope** | Signed-in staff MAY send a draft and void a draft or unpaid sent invoice |
| **Unknown id** | `404` `{ "message": "Not found." }` |
| **UI scope** | The send and void actions are shown only when the current status allows them |
| **Unauthenticated** | `401` |

---

## API Requirements

| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `POST` | `/invoicing/invoices/:invoiceId/send` | Yes | Change `draft` to `sent` |
| `POST` | `/invoicing/invoices/:invoiceId/void` | Yes | Change `draft` or unpaid `sent` to `void` |

No request body.

**Success response** (`200`): the invoice, including `status`.  
**Error response:** `{ "message": "Human-readable explanation." }`  
**Not found:** `404`. **Invalid transition:** `400`.

Line create, line delete, and invoice update from Feature 4 MUST return `400` with `{ "message": "Only draft invoices can be changed." }` when status is not `draft`.

---

## Screen Requirements

### [View: Invoice detail] — route name `invoice-detail`
*   Status is visible: **Draft**, **Sent**, or **Void**
*   While status is draft and total is greater than zero: primary action **Send invoice**
*   While status is draft or sent: action **Void invoice**
*   After send, **Add line** and **Remove line** are not available
*   After void, send, void, and line edits are not available
*   Failed send shows the API message in an error alert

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

*   Email or PDF delivery
*   Recording payments ([Feature 6](./feature-6-invoice-payments.md))
*   Overdue status ([Feature 7](./feature-7-overdue-invoices.md))
*   Reopening a void invoice
*   Partial void of one line
