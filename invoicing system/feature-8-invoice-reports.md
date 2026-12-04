# Feature: Invoice Reports

**Feature ID:** 8  
**Branch pattern:** `feature/8-invoice-reports`  
**Status:** Draft  
**Created:** 2026-12-01  
**Input:** Billing staff need summary totals for what is still owed and what was collected in a date range.  
**Depends on:** [Feature 6 — Invoice Payments](./feature-6-invoice-payments.md)  
**Related:** [Feature 7 — Overdue Invoices](./feature-7-overdue-invoices.md)

---

## User Stories

### US-8.1: See outstanding balances
**As a** billing staff member  
**I want to** see how much is still owed, overall and by customer  
**So that** I know the open receivables

**Priority:** P1  
**Independent test:** Request the outstanding report and match the sum of sent-invoice balances  
**Acceptance scenarios:** see ### US-8.1 under Gherkin AC

### US-8.2: See payments in a date range
**As a** billing staff member  
**I want to** see payments whose payment date falls in a range I choose  
**So that** I can tell what was collected in that period

**Priority:** P1  
**Independent test:** Request a range that includes one payment and excludes another  
**Acceptance scenarios:** see ### US-8.2 under Gherkin AC

### US-8.3: Ignore void and draft amounts
**As a** billing staff member  
**I want to** draft and void invoices left out of outstanding totals  
**So that** the report does not count bills that were never sent or were cancelled

**Priority:** P1  
**Independent test:** A void invoice with an old total does not increase outstanding  
**Acceptance scenarios:** see ### US-8.3 under Gherkin AC

---

## Functional Requirements

- **FR-001**: The outstanding report MUST sum `balance` for invoices whose status is `sent`.
- **FR-002**: The outstanding report MUST group those balances by customer and include the customer name and that customer's total balance.
- **FR-003**: Paid, draft, and void invoices MUST NOT be included in the outstanding total.
- **FR-004**: The payments report MUST accept a start date and an end date, both inclusive.
- **FR-005**: The payments report MUST include only payments whose `payment_date` is inside that range.
- **FR-006**: The payments report MUST return the total amount and one row per payment with date, amount, method, invoice number, and customer name.
- **FR-007**: The end date MUST be on or after the start date.
- **FR-008**: Reports MUST be calculated from current invoices and payments. This feature MUST NOT store report snapshots.
- **FR-009**: An empty result MUST return totals of `0.00` and an empty row list, with status `200`.

---

## Assumptions

- Feature 6 is available. Payments, `amount_paid`, and `balance` exist.
- Signed-in billing staff identity is available. Login UI is out of scope.
- Reports are for the whole business, not one staff member's own invoices.
- Currency is the same decimal money used on invoices. No export file is required in this feature.

---

## Edge Cases

- No sent invoices → outstanding total `0.00` and no customer rows.
- End date before start date → `400`.
- Missing start or end date → `400`.
- Payment on the start date or the end date → included.
- Payment one day outside the range → excluded.
- Unauthenticated request → `401`.

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge.
- **SC-002**: Outstanding total equals the sum of balances on sent invoices.
- **SC-003**: Payments in a chosen date range total only the payments inside that range, including the end dates.
- **SC-004**: Draft and void invoices do not increase the outstanding total.

---

## Key Entities

- **Invoice**: Source of open balance when status is `sent`.
- **Payment**: Source of collected amount by payment date.
- **Customer**: Grouping key for outstanding balances, and a label on payment rows.

---

## Initial Data Model

No new tables and no new columns.

### Outstanding report

- Include invoices where `status` is `sent`.
- Customer total is the sum of those invoices' `balance` for one `customerId`.
- Grand total is the sum of all included balances.

### Payments report

- Include payments where `payment_date` is between the start date and the end date, inclusive.
- Join each payment to its invoice and that invoice's customer for the labels.

### Associations

- Unchanged from Features 4 and 6.

---

## Gherkin AC

### US-8.1 — See outstanding balances

#### Scenario: Outstanding total matches open sent invoices
*   **Given** I am a signed-in billing staff member
*   **And** `North Supply` has sent invoice `INV-1001` with balance `224.75`
*   **And** `Oak Clinic` has sent invoice `INV-1008` with balance `50.00`
*   **And** `INV-1009` is `paid` with balance `0.00`
*   **When** I request the outstanding report
*   **Then** the API returns `200` with grand total `274.75`
*   **And** `North Supply` shows `224.75` and `Oak Clinic` shows `50.00`

---

### US-8.2 — See payments in a date range

#### Scenario: Range includes only payments inside the dates
*   **Given** a `100.00` payment on `2026-12-10` for `INV-1001`
*   **And** a `50.00` payment on `2026-12-18` for `INV-1008`
*   **When** I request payments from `2026-12-01` through `2026-12-10`
*   **Then** the API returns `200` with total `100.00`
*   **And** the only row is the `2026-12-10` payment for `INV-1001`

#### Scenario: End date is before the start date
*   **When** I request payments from `2026-12-18` through `2026-12-01`
*   **Then** the API returns `400` with `{ "message": "End date must be on or after the start date." }`

---

### US-8.3 — Ignore void and draft amounts

#### Scenario: Void and draft invoices are not outstanding
*   **Given** `INV-4001` is `void` with total `500.00`
*   **And** `INV-4002` is `draft` with total `80.00`
*   **And** no invoice is `sent`
*   **When** I request the outstanding report
*   **Then** the grand total is `0.00`
*   **And** there are no customer rows

---

## Data Ownership

Reports are **shared** among signed-in billing staff. This feature is read-only.

| Rule | Requirement |
|------|-------------|
| **Read scope** | Signed-in staff MAY run both reports for the whole business |
| **Write scope** | Reports do not create or update invoices or payments |
| **UI scope** | Screens show only figures returned by the API |
| **Unauthenticated** | `401` |

---

## API Requirements

| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `GET` | `/invoicing/reports/outstanding` | Yes | Open balances by customer |
| `GET` | `/invoicing/reports/payments?start=YYYY-MM-DD&end=YYYY-MM-DD` | Yes | Payments in an inclusive date range |

**Outstanding success** (`200`):
```json
{
  "total": "274.75",
  "customers": [
    { "customerId": 1, "customer_name": "North Supply", "balance": "224.75" }
  ]
}
```

**Payments success** (`200`):
```json
{
  "start": "2026-12-01",
  "end": "2026-12-10",
  "total": "100.00",
  "payments": [
    {
      "payment_date": "2026-12-10",
      "amount": "100.00",
      "method": "check",
      "invoice_number": "INV-1001",
      "customer_name": "North Supply"
    }
  ]
}
```

**Error response:** `{ "message": "Human-readable explanation." }`  
**Validation:** `400`.

---

## Screen Requirements

### [View: Reports] — route name `reports`
*   Heading: **Reports**
*   Section **Outstanding**: grand total, then a table of customer and balance
*   **Outstanding empty state:** `"Nothing is currently owed."`
*   Section **Payments received**: start date, end date, and action **Run report**
*   After a successful run: total collected and a table of date, invoice number, customer, method, and amount
*   **Payments empty state:** `"No payments in this date range."`
*   **Loading / error:** progress while a report runs; error alert on failure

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

*   PDF, CSV, or spreadsheet export
*   Sales tax filing reports
*   Cashier or register session reports
*   Overdue-only list ([Feature 7](./feature-7-overdue-invoices.md))
*   Saved report definitions
