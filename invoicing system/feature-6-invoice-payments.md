# Feature: Invoice Payments

**Feature ID:** 6  
**Branch pattern:** `feature/6-invoice-payments`  
**Status:** Draft  
**Created:** 2026-12-01  
**Input:** Billing staff need to record money received against a sent invoice and see when it is paid in full.  
**Depends on:** [Feature 5 — Send and Void Invoices](./feature-5-send-and-void-invoices.md)  
**Related:** [Feature 7 — Overdue Invoices](./feature-7-overdue-invoices.md), [Feature 8 — Invoice Reports](./feature-8-invoice-reports.md)

---

## User Stories

### US-6.1: Record a payment
**As a** billing staff member  
**I want to** record a payment against a sent invoice  
**So that** the amount still owed goes down

**Priority:** P1  
**Independent test:** Record a payment on a sent invoice and read a lower balance  
**Acceptance scenarios:** see ### US-6.1 under Gherkin AC

### US-6.2: Accept a partial payment
**As a** billing staff member  
**I want to** apply a payment smaller than the total  
**So that** the invoice stays open for the remaining balance

**Priority:** P1  
**Independent test:** Pay part of the total and see status stay `sent` with the remaining balance  
**Acceptance scenarios:** see ### US-6.2 under Gherkin AC

### US-6.3: Mark an invoice paid
**As a** billing staff member  
**I want to** see the invoice become paid when payments cover the total  
**So that** I know nothing is left to collect

**Priority:** P1  
**Independent test:** Pay the remaining balance and read status `paid` and balance `0.00`  
**Acceptance scenarios:** see ### US-6.3 under Gherkin AC

### US-6.4: Reject a payment that does not apply
**As the** application  
**I want to** refuse payments on drafts, void invoices, paid invoices, and amounts above the balance  
**So that** collected money stays tied to an open sent invoice

**Priority:** P1  
**Independent test:** Attempt each rejected payment and confirm no payment row is saved  
**Acceptance scenarios:** see ### US-6.4 under Gherkin AC

---

## Functional Requirements

- **FR-001**: Billing staff MUST be able to record a payment on an invoice whose status is `sent`.
- **FR-002**: A payment MUST have an amount, a payment date, and a method of `cash`, `check`, `card`, or `other`.
- **FR-003**: A reference note MUST be optional.
- **FR-004**: Payment amount MUST be greater than zero and MUST have at most two decimal places.
- **FR-005**: Payment amount MUST NOT exceed the invoice balance due.
- **FR-006**: The system MUST store `amount_paid` as the sum of payment amounts on that invoice.
- **FR-007**: Balance due MUST equal invoice total minus `amount_paid`.
- **FR-008**: When balance due is greater than zero after a payment, status MUST stay `sent`.
- **FR-009**: When balance due is `0.00`, status MUST become `paid`.
- **FR-010**: A `paid` invoice MUST NOT accept another payment.
- **FR-011**: A `draft` or `void` invoice MUST NOT accept a payment.
- **FR-012**: A `sent` invoice that has `amount_paid` greater than `0.00` MUST NOT be voided.
- **FR-013**: A `paid` invoice MUST NOT be voided and MUST NOT be edited.
- **FR-014**: Payments MUST NOT be deleted or edited in this feature.
- **FR-015**: Staff MUST be able to list payments for one invoice.

---

## Assumptions

- Feature 5 is available. An invoice is collectible only when status is `sent`.
- Signed-in billing staff identity is available. Login UI is out of scope.
- The business records payments that were already received. This feature does not charge a card or call a payment gateway.
- One payment applies to one invoice. Splitting one payment across invoices is out of scope.
- Existing sent invoices gain `amount_paid` `0.00` and balance equal to `total`.

---

## Edge Cases

- Amount `0` or negative → `400`.
- Amount greater than balance, including by one cent → `400`.
- Payment on draft, void, or paid → `400`.
- Unknown method → `400`.
- Missing payment date → `400`.
- Void requested after any payment → `400`.
- Unknown invoice id → `404`.
- Unauthenticated request → `401`.

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge.
- **SC-002**: A payment on a sent invoice reduces the balance by that amount.
- **SC-003**: A partial payment leaves status `sent`.
- **SC-004**: A payment that brings the balance to zero sets status `paid`.
- **SC-005**: Overpayments and payments on draft, void, or paid invoices are rejected.

---

## Key Entities

- **Payment**: Money recorded against one invoice. Has amount, date, method, and optional reference.
- **Invoice**: Gains amount paid, balance due, and status `paid` when the balance reaches zero.

---

## Initial Data Model

### `payments` table

| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `invoiceId` | INTEGER FK | Required; references `invoices.id` |
| `amount` | DECIMAL(10,2) | Required; greater than zero; not above balance due |
| `payment_date` | DATE | Required |
| `method` | VARCHAR(20) | Required; `cash`, `check`, `card`, or `other` |
| `reference` | VARCHAR(100) | Optional |
| `createdBy` | INTEGER | Set from `req.user.id` on create |

### `invoices` columns added

| Field | Type | Rules |
|-------|------|-------|
| `amount_paid` | DECIMAL(10,2) | Required; default `0.00`; sum of payments |
| `balance` | DECIMAL(10,2) | Required; `total` minus `amount_paid` |

### `invoices.status` value added

| Value | Rules |
|-------|-------|
| `paid` | Balance is `0.00`. No further payments, edits, or void. |

### Associations

- An invoice has many payments.
- A payment belongs to one invoice.

---

## Gherkin AC

### US-6.1 — Record a payment

#### Scenario: Record a payment on a sent invoice
*   **Given** I am a signed-in billing staff member
*   **And** invoice `INV-1001` is `sent` with total `324.75` and balance `324.75`
*   **When** I record `100.00` by `check` on `2026-12-10` with reference `Check 440`
*   **Then** the API returns `201` with that amount, method, date, and reference
*   **And** the invoice balance is `224.75` and amount paid is `100.00`

---

### US-6.2 — Accept a partial payment

#### Scenario: Partial payment keeps the invoice sent
*   **Given** invoice `INV-1001` is `sent` with balance `324.75`
*   **When** I record a payment of `100.00`
*   **Then** the invoice status remains `sent`
*   **And** the balance is `224.75`

---

### US-6.3 — Mark an invoice paid

#### Scenario: Final payment marks the invoice paid
*   **Given** invoice `INV-1001` is `sent` with balance `224.75`
*   **When** I record a payment of `224.75`
*   **Then** the API returns `201`
*   **And** the invoice status is `paid`, amount paid is `324.75`, and balance is `0.00`

---

### US-6.4 — Reject a payment that does not apply

#### Scenario: Payment is larger than the balance
*   **Given** invoice `INV-1001` is `sent` with balance `224.75`
*   **When** I try to record a payment of `225.00`
*   **Then** the API returns `400` with `{ "message": "Payment exceeds the balance due." }`
*   **And** no payment is saved

#### Scenario: Draft invoice cannot be paid
*   **Given** invoice `INV-1004` is `draft`
*   **When** I try to record a payment of `10.00`
*   **Then** the API returns `400` with `{ "message": "Payments can only be recorded on sent invoices." }`

#### Scenario: Paid invoice cannot be voided
*   **Given** invoice `INV-1001` is `paid`
*   **When** I try to void it
*   **Then** the API returns `400` with `{ "message": "A paid invoice cannot be voided." }`

#### Scenario: Sent invoice with a payment cannot be voided
*   **Given** invoice `INV-1001` is `sent` and amount paid is `100.00`
*   **When** I try to void it
*   **Then** the API returns `400` with `{ "message": "An invoice with a payment cannot be voided." }`

---

## Data Ownership

Payments are **shared** among signed-in billing staff.

| Rule | Requirement |
|------|-------------|
| **Read scope** | Signed-in staff MAY list payments for any invoice |
| **Write scope** | Signed-in staff MAY record a payment on any `sent` invoice |
| **Create scope** | `createdBy` is set from `req.user.id`; ignore `createdBy` in the body |
| **Unknown invoice** | `404` `{ "message": "Not found." }` |
| **UI scope** | Payment history shows only payments returned for that invoice |
| **Unauthenticated** | `401` |

---

## API Requirements

| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `GET` | `/invoicing/invoices/:invoiceId/payments` | Yes | List payments on an invoice |
| `POST` | `/invoicing/invoices/:invoiceId/payments` | Yes | Record a payment and update balance |

**Create payment request body:**
```json
{
  "amount": "100.00",
  "payment_date": "2026-12-10",
  "method": "check",
  "reference": "Check 440"
}
```

**Success response** (`201`): the payment, plus the updated invoice `status`, `amount_paid`, and `balance`.  
**Error response:** `{ "message": "Human-readable explanation." }`  
**Not found:** `404`. **Validation:** `400`.

Invoice responses from Feature 4 MUST include `amount_paid` and `balance` after this feature.

---

## Screen Requirements

### [View: Invoice detail] — route name `invoice-detail`
*   Show amount paid and balance due next to the total
*   While status is **Sent** and balance is greater than zero: primary action **Record payment**
*   Payment fields: amount, payment date, method (`Cash`, `Check`, `Card`, `Other`), reference
*   Payment list: date, method, amount, reference
*   When status is **Paid**, show **"Paid in full"** and hide **Record payment** and **Void invoice**
*   **Empty payment list:** `"No payments recorded."`
*   Failed payment shows the API message in an error alert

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

*   Card authorization and payment gateways
*   Refunds and payment edits
*   Applying one payment to several invoices
*   Overdue lists ([Feature 7](./feature-7-overdue-invoices.md))
*   Summary reports ([Feature 8](./feature-8-invoice-reports.md))
