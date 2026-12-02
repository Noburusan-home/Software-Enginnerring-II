# Feature: Customer Management

**Feature ID:** 1  
**Branch pattern:** `feature/1-customer-management`  
**Status:** Draft  
**Created:** 2026-12-01  
**Input:** Billing staff need a customer record before any invoice can be issued.  
**Depends on:** None  
**Related:** [Feature 4 — Draft Invoices](./feature-4-draft-invoices.md)

---

## User Stories

### US-1.1: Create a customer
**As a** billing staff member  
**I want to** save a customer with a name, email, phone, and billing address  
**So that** invoices can be addressed to a real customer

**Priority:** P1  
**Independent test:** Create a customer with valid fields and read the same record back  
**Acceptance scenarios:** see ### US-1.1 under Gherkin AC

### US-1.2: View customers
**As a** billing staff member  
**I want to** see the list of customers and open one customer  
**So that** I can find who to bill

**Priority:** P1  
**Independent test:** List customers and open one by id  
**Acceptance scenarios:** see ### US-1.2 under Gherkin AC

### US-1.3: Update a customer
**As a** billing staff member  
**I want to** correct a customer's contact details  
**So that** later invoices use the current billing address

**Priority:** P1  
**Independent test:** Change a customer's billing address and read the updated value  
**Acceptance scenarios:** see ### US-1.3 under Gherkin AC

### US-1.4: Deactivate a customer
**As a** billing staff member  
**I want to** mark a customer inactive  
**So that** the customer is kept for history but is not offered on new invoices

**Priority:** P2  
**Independent test:** Set a customer inactive and confirm `active` is false  
**Acceptance scenarios:** see ### US-1.4 under Gherkin AC

---

## Functional Requirements

- **FR-001**: Billing staff MUST be able to create a customer.
- **FR-002**: A customer MUST have a name.
- **FR-003**: A customer MUST have an email address.
- **FR-004**: Email MUST be unique among customers, compared case-insensitively.
- **FR-005**: Email MUST be stored in lowercase.
- **FR-006**: A customer MUST have a billing address.
- **FR-007**: Phone MUST be optional.
- **FR-008**: A new customer MUST be active.
- **FR-009**: Billing staff MUST be able to list customers and open one customer by id.
- **FR-010**: Billing staff MUST be able to update name, email, phone, and billing address.
- **FR-011**: Billing staff MUST be able to set `active` to false.
- **FR-012**: Deactivating a customer MUST NOT delete the customer row.
- **FR-013**: The system MUST NOT save a customer when a required field is missing or the email is already in use.

---

## Assumptions

- A signed-in billing staff identity is available (`req.user.id`). Login and registration UI are out of scope.
- Customer records are shared by the business, not private to the staff member who created them.
- One email identifies one customer. Multiple contacts at the same company are separate customers if they have different emails.
- Invoices that reference a customer are added in [Feature 4](./feature-4-draft-invoices.md). This feature does not check for existing invoices.

---

## Edge Cases

- Missing name, email, or billing address → `400` and do not save.
- Email with different letter case than an existing customer → treat as a duplicate.
- Blank phone → save the customer with phone empty.
- Unknown customer id → `404`.
- Unauthenticated request → `401`.

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge.
- **SC-002**: Staff can create a customer and read back the same name, email, phone, and billing address.
- **SC-003**: A second customer cannot be saved with an email that already exists.
- **SC-004**: Staff can update contact details and deactivate a customer without deleting the row.

---

## Key Entities

- **Customer**: The party that receives invoices. Has a name, email, optional phone, billing address, and an active flag.
- **Billing staff member**: The signed-in person who creates or updates the customer. Not a separate table in this feature; stored as `createdBy`.

---

## Initial Data Model

### `customers` table

| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `name` | VARCHAR(200) | Required |
| `email` | VARCHAR(255) | Required, unique, stored lowercase |
| `phone` | VARCHAR(40) | Optional |
| `billing_address` | VARCHAR(500) | Required |
| `active` | BOOLEAN | Required; default `true` |
| `createdBy` | INTEGER | Set from `req.user.id` on create; not a login table in this feature |

### Associations

- A customer will have many invoices in Feature 4. This feature does not create that table.

---

## Gherkin AC

### US-1.1 — Create a customer

#### Scenario: Create a customer with valid details
*   **Given** I am a signed-in billing staff member
*   **When** I create a customer named `North Supply`, email `ap@north.example`, phone `405-555-0100`, and billing address `12 Main St`
*   **Then** the API returns `201` with that name, email `ap@north.example`, phone, billing address, and `active` true
*   **And** the customer can be read by its id

#### Scenario: Required customer information is missing
*   **Given** I am a signed-in billing staff member
*   **When** I try to create a customer without a billing address
*   **Then** the API returns `400` with `{ "message": "Billing address is required." }`
*   **And** no customer is saved

#### Scenario: Email is already in use
*   **Given** a customer already exists with email `ap@north.example`
*   **When** I try to create another customer with email `AP@north.example`
*   **Then** the API returns `400` with `{ "message": "A customer with this email already exists." }`
*   **And** a second customer is not saved

---

### US-1.2 — View customers

#### Scenario: List and open a customer
*   **Given** customers `North Supply` and `Oak Clinic` exist
*   **When** I request the customer list
*   **Then** the API returns `200` with both customers
*   **And** opening `North Supply` by id returns `200` with that customer's details

#### Scenario: Customer id does not exist
*   **Given** no customer has id `9999`
*   **When** I request customer `9999`
*   **Then** the API returns `404` with `{ "message": "Not found." }`

---

### US-1.3 — Update a customer

#### Scenario: Update billing address
*   **Given** customer `North Supply` exists with billing address `12 Main St`
*   **When** I change the billing address to `40 Commerce Ave`
*   **Then** the API returns `200`
*   **And** reading the customer shows billing address `40 Commerce Ave`

#### Scenario: Update uses a duplicate email
*   **Given** customers exist with emails `ap@north.example` and `billing@oak.example`
*   **When** I change the Oak customer email to `ap@north.example`
*   **Then** the API returns `400` with `{ "message": "A customer with this email already exists." }`
*   **And** the Oak email stays `billing@oak.example`

---

### US-1.4 — Deactivate a customer

#### Scenario: Mark a customer inactive
*   **Given** customer `North Supply` is active
*   **When** I set `active` to false
*   **Then** the API returns `200` with `active` false
*   **And** the customer still appears when requested by id

---

## Data Ownership

Customer records are **shared** among signed-in billing staff.

| Rule | Requirement |
|------|-------------|
| **Read scope** | Signed-in staff MAY list and view every customer |
| **Write scope** | Signed-in staff MAY create and update every customer |
| **Create scope** | `createdBy` is set from `req.user.id`; ignore `createdBy` in the body |
| **Unknown id** | `404` `{ "message": "Not found." }` |
| **UI scope** | Screens show only customers returned by the API |
| **Unauthenticated** | `401` |

---

## API Requirements

| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `GET` | `/invoicing/customers` | Yes | List customers |
| `POST` | `/invoicing/customers` | Yes | Create a customer |
| `GET` | `/invoicing/customers/:customerId` | Yes | Get one customer |
| `PUT` | `/invoicing/customers/:customerId` | Yes | Update contact details or `active` |

**Create request body:**
```json
{
  "name": "North Supply",
  "email": "ap@north.example",
  "phone": "405-555-0100",
  "billing_address": "12 Main St"
}
```

**Success response** (`201` / `200`): the customer object, including `id`, `active`, and `createdBy`.  
**Error response:** `{ "message": "Human-readable explanation." }`  
**Not found:** `404`. **Validation:** `400`.

---

## Screen Requirements

### [View: Customers] — route name `customers`
*   Heading: **Customers**
*   Primary action: **+ New Customer**
*   List columns: name, email, phone, active
*   Create and edit fields: name, email, phone, billing address, active
*   Row action: **Edit customer**
*   **Empty state:** `"No customers yet. Add your first customer."`
*   **Loading / error:** progress while loading; error alert on failure

### [View: Customer detail] — route name `customer-detail`
*   Heading: the customer name
*   Shows email, phone, billing address, and active status
*   Primary action: **Edit customer**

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

*   User registration and login UI
*   Item catalog ([Feature 2](./feature-2-item-catalog.md))
*   Tax rates ([Feature 3](./feature-3-tax-rates.md))
*   Creating invoices for a customer ([Feature 4](./feature-4-draft-invoices.md))
*   Deleting a customer row
*   Multiple billing addresses or contacts on one customer
