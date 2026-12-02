# Feature: Draft Invoices

**Feature ID:** 4  
**Branch pattern:** `feature/4-draft-invoices`  
**Status:** Draft  
**Created:** 2026-12-01  
**Input:** Billing staff need to build a draft invoice for a customer, with line items and a tax total, before it is sent.  
**Depends on:** [Feature 1 — Customer Management](./feature-1-customer-management.md), [Feature 2 — Item Catalog](./feature-2-item-catalog.md), [Feature 3 — Tax Rates](./feature-3-tax-rates.md)  
**Related:** [Feature 5 — Send and Void Invoices](./feature-5-send-and-void-invoices.md)

---

## User Stories

### US-4.1: Create a draft invoice
**As a** billing staff member  
**I want to** start an invoice for an active customer with an issue date, due date, and invoice number  
**So that** I have a draft to add charges to

**Priority:** P1  
**Independent test:** Create a draft for an active customer and read status `draft`  
**Acceptance scenarios:** see ### US-4.1 under Gherkin AC

### US-4.2: Add line items
**As a** billing staff member  
**I want to** add lines with a description, quantity, and unit price, optionally from the catalog  
**So that** the invoice lists what the customer is being billed for

**Priority:** P1  
**Independent test:** Add a line to a draft and see the line total  
**Acceptance scenarios:** see ### US-4.2 under Gherkin AC

### US-4.3: See invoice totals
**As a** billing staff member  
**I want to** see subtotal, tax, and total on the draft  
**So that** I know the amount before the invoice is sent

**Priority:** P1  
**Independent test:** Add lines and a tax rate and read subtotal, tax total, and total  
**Acceptance scenarios:** see ### US-4.3 under Gherkin AC

### US-4.4: Edit a draft
**As a** billing staff member  
**I want to** change draft header fields and remove a line  
**So that** I can correct the invoice before it is sent

**Priority:** P1  
**Independent test:** Remove a line and confirm the total changes  
**Acceptance scenarios:** see ### US-4.4 under Gherkin AC

---

## Functional Requirements

- **FR-001**: Billing staff MUST be able to create an invoice in status `draft`.
- **FR-002**: A draft MUST reference an existing active customer.
- **FR-003**: A draft MUST have an invoice number, an issue date, and a due date.
- **FR-004**: Invoice number MUST be unique.
- **FR-005**: The due date MUST be on or after the issue date.
- **FR-006**: Billing staff MUST be able to add a line to a draft with description, quantity, and unit price.
- **FR-007**: Quantity MUST be greater than zero. Unit price MUST be zero or greater. Both MUST have at most two decimal places for money, and quantity at most two decimal places.
- **FR-008**: Line total MUST equal quantity times unit price, rounded to two decimal places.
- **FR-009**: When a catalog item is chosen, the line MUST store that item id and copy the item's current name into the description and its current unit price, unless the request supplies a different description or unit price.
- **FR-010**: An inactive catalog item MUST NOT be added to a new line.
- **FR-011**: Subtotal MUST equal the sum of line totals.
- **FR-012**: A draft MAY reference one active tax rate. If none is set, tax total MUST be `0.00`.
- **FR-013**: Tax total MUST equal subtotal times the tax percent divided by 100, rounded to two decimal places.
- **FR-014**: Total MUST equal subtotal plus tax total.
- **FR-015**: Billing staff MUST be able to update draft header fields and delete a line while status is `draft`.
- **FR-016**: The system MUST recalculate subtotal, tax total, and total after every line or tax-rate change.
- **FR-017**: An inactive customer MUST NOT be used on a new invoice.
- **FR-018**: An inactive tax rate MUST NOT be applied to a draft.

---

## Assumptions

- Features 1, 2, and 3 are available: customers, items, and tax rates exist.
- Signed-in billing staff identity is available. Login UI is out of scope.
- This feature only creates and edits drafts. Sending, voiding, and payments are later features.
- One tax rate applies to the whole subtotal. Tax is not calculated per line.
- Money is decimal currency with two fractional digits. No multi-currency.

---

## Edge Cases

- Unknown or inactive customer → `400` and do not create the invoice.
- Duplicate invoice number → `400`.
- Due date before issue date → `400`.
- Missing description, quantity `0`, or negative unit price → `400` and do not save the line.
- Inactive item or inactive tax rate → `400`.
- Draft with no lines → allowed; subtotal, tax total, and total are `0.00`.
- Unknown invoice or line id → `404`.
- Unauthenticated request → `401`.

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge.
- **SC-002**: Staff can create a draft invoice for an active customer.
- **SC-003**: Staff can add and remove lines and the line totals match quantity times unit price.
- **SC-004**: Subtotal, tax, and total on a draft match the lines and the selected tax rate.

---

## Key Entities

- **Invoice**: A bill for one customer. In this feature it stays in status `draft` and has dates, an invoice number, an optional tax rate, and totals.
- **Invoice line**: One charge on an invoice. Stores description, quantity, unit price, and line total. May point at a catalog item.
- **Customer**: The billed party. Must be active to start an invoice.
- **Tax rate**: Optional percent applied to the invoice subtotal.
- **Item**: Optional catalog source for a line. The line keeps its own price after it is saved.

---

## Initial Data Model

### `invoices` table

| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `invoice_number` | VARCHAR(40) | Required, unique |
| `customerId` | INTEGER FK | Required; references `customers.id` |
| `issue_date` | DATE | Required |
| `due_date` | DATE | Required; on or after `issue_date` |
| `status` | VARCHAR(20) | Required; this feature only writes `draft` |
| `taxRateId` | INTEGER FK | Optional; references `tax_rates.id` |
| `subtotal` | DECIMAL(10,2) | Required; sum of line totals |
| `tax_total` | DECIMAL(10,2) | Required; `0.00` when no tax rate |
| `total` | DECIMAL(10,2) | Required; subtotal plus tax total |
| `createdBy` | INTEGER | Set from `req.user.id` on create |

### `invoice_lines` table

| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `invoiceId` | INTEGER FK | Required; references `invoices.id` |
| `itemId` | INTEGER FK | Optional; references `items.id` |
| `description` | VARCHAR(500) | Required |
| `quantity` | DECIMAL(10,2) | Required; MUST be greater than zero |
| `unit_price` | DECIMAL(10,2) | Required; MUST be `>= 0` |
| `line_total` | DECIMAL(10,2) | Required; quantity times unit price, rounded to two decimals |

### Associations

- A customer has many invoices.
- An invoice belongs to one customer.
- An invoice has many invoice lines.
- An invoice may belong to one tax rate.
- An invoice line may belong to one item.

---

## Gherkin AC

### US-4.1 — Create a draft invoice

#### Scenario: Create a draft for an active customer
*   **Given** I am a signed-in billing staff member
*   **And** an active customer `North Supply` exists
*   **When** I create an invoice numbered `INV-1001` for that customer with issue date `2026-12-01` and due date `2026-12-15`
*   **Then** the API returns `201` with status `draft`, those dates, and total `0.00`

#### Scenario: Customer is inactive
*   **Given** customer `Oak Clinic` is inactive
*   **When** I try to create an invoice for `Oak Clinic`
*   **Then** the API returns `400` with `{ "message": "Customer must be active." }`
*   **And** no invoice is saved

#### Scenario: Invoice number is already used
*   **Given** invoice `INV-1001` already exists
*   **When** I try to create another invoice numbered `INV-1001`
*   **Then** the API returns `400` with `{ "message": "Invoice number is already in use." }`

#### Scenario: Due date is before the issue date
*   **Given** an active customer exists
*   **When** I create an invoice with issue date `2026-12-15` and due date `2026-12-01`
*   **Then** the API returns `400` with `{ "message": "Due date must be on or after the issue date." }`

---

### US-4.2 — Add line items

#### Scenario: Add a line from the catalog
*   **Given** draft invoice `INV-1001` exists
*   **And** an active item `Consulting hour` has unit price `150.00`
*   **When** I add that item with quantity `2`
*   **Then** the API returns `201` with description `Consulting hour`, quantity `2.00`, unit price `150.00`, and line total `300.00`

#### Scenario: Quantity is not greater than zero
*   **Given** draft invoice `INV-1001` exists
*   **When** I add a line with description `Travel` and quantity `0`
*   **Then** the API returns `400` with `{ "message": "Quantity must be greater than zero." }`
*   **And** the line is not saved

#### Scenario: Inactive item cannot be added
*   **Given** item `Travel fee` is inactive
*   **When** I try to add `Travel fee` to draft `INV-1001`
*   **Then** the API returns `400` with `{ "message": "Item must be active." }`

---

### US-4.3 — See invoice totals

#### Scenario: Totals include tax
*   **Given** draft `INV-1001` has one line with line total `300.00`
*   **And** an active tax rate `State sales` is `8.25` percent
*   **When** I set that tax rate on the draft
*   **Then** the API returns `200` with subtotal `300.00`, tax total `24.75`, and total `324.75`

#### Scenario: No tax rate means zero tax
*   **Given** draft `INV-1001` has subtotal `300.00` and no tax rate
*   **When** I read the invoice
*   **Then** tax total is `0.00`
*   **And** total is `300.00`

---

### US-4.4 — Edit a draft

#### Scenario: Remove a line and recalculate
*   **Given** draft `INV-1001` has a `300.00` line and a `50.00` line and no tax rate
*   **When** I delete the `50.00` line
*   **Then** the API returns `200`
*   **And** the invoice subtotal and total are `300.00`

#### Scenario: Update the due date on a draft
*   **Given** draft `INV-1001` has due date `2026-12-15`
*   **When** I change the due date to `2026-12-31`
*   **Then** the API returns `200`
*   **And** the invoice still has status `draft` and due date `2026-12-31`

---

## Data Ownership

Invoices and lines are **shared** among signed-in billing staff.

| Rule | Requirement |
|------|-------------|
| **Read scope** | Signed-in staff MAY list and view every invoice and its lines |
| **Write scope** | Signed-in staff MAY create drafts and edit them while status is `draft` |
| **Create scope** | `createdBy` is set from `req.user.id`; ignore `createdBy` in the body |
| **Unknown id** | `404` `{ "message": "Not found." }` |
| **UI scope** | Screens show only invoices returned by the API |
| **Unauthenticated** | `401` |

---

## API Requirements

| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `GET` | `/invoicing/invoices` | Yes | List invoices |
| `POST` | `/invoicing/invoices` | Yes | Create a draft |
| `GET` | `/invoicing/invoices/:invoiceId` | Yes | Get one invoice with lines |
| `PUT` | `/invoicing/invoices/:invoiceId` | Yes | Update draft header or tax rate |
| `POST` | `/invoicing/invoices/:invoiceId/lines` | Yes | Add a line |
| `DELETE` | `/invoicing/invoices/:invoiceId/lines/:lineId` | Yes | Remove a line from a draft |

**Create invoice request body:**
```json
{
  "invoice_number": "INV-1001",
  "customerId": 1,
  "issue_date": "2026-12-01",
  "due_date": "2026-12-15"
}
```

**Add line request body:**
```json
{
  "itemId": 3,
  "quantity": "2.00"
}
```

A line may instead send `description` and `unit_price` without `itemId`.

**Error response:** `{ "message": "Human-readable explanation." }`  
**Not found:** `404`. **Validation:** `400`.

---

## Screen Requirements

### [View: Invoices] — route name `invoices`
*   Heading: **Invoices**
*   Primary action: **+ New Invoice**
*   List columns: invoice number, customer, issue date, due date, status, total
*   **Empty state:** `"No invoices yet. Create your first invoice."`
*   **Loading / error:** progress while loading; error alert on failure

### [View: Invoice detail] — route name `invoice-detail`
*   Heading: the invoice number
*   Header fields: customer, issue date, due date, tax rate, status
*   Lines table: description, quantity, unit price, line total
*   Primary action while draft: **Add line**
*   Line action while draft: **Remove line**
*   Totals shown as subtotal, tax, and total
*   Customer picker lists active customers only
*   Item picker and tax-rate picker list active records only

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

*   Sending or voiding an invoice ([Feature 5](./feature-5-send-and-void-invoices.md))
*   Payments and balance due ([Feature 6](./feature-6-invoice-payments.md))
*   Overdue highlighting ([Feature 7](./feature-7-overdue-invoices.md))
*   Emailing a PDF to the customer
*   Discounts, multiple tax rates, and multiple currencies
