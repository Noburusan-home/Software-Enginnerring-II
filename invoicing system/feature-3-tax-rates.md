# Feature: Tax Rates

**Feature ID:** 3  
**Branch pattern:** `feature/3-tax-rates`  
**Status:** Draft  
**Created:** 2026-12-01  
**Input:** Billing staff need named tax rates so an invoice can apply one rate to its subtotal.  
**Depends on:** None  
**Related:** [Feature 4 — Draft Invoices](./feature-4-draft-invoices.md)

---

## User Stories

### US-3.1: Add a tax rate
**As a** billing staff member  
**I want to** save a named tax rate as a percent  
**So that** invoices can calculate tax from a known rate

**Priority:** P1  
**Independent test:** Create a rate of `8.25` percent and read it back  
**Acceptance scenarios:** see ### US-3.1 under Gherkin AC

### US-3.2: View tax rates
**As a** billing staff member  
**I want to** see the tax rates  
**So that** I can choose one when I prepare an invoice

**Priority:** P1  
**Independent test:** List rates and open one by id  
**Acceptance scenarios:** see ### US-3.2 under Gherkin AC

### US-3.3: Update a tax rate
**As a** billing staff member  
**I want to** correct a rate's name or percent  
**So that** new invoices use the current rate

**Priority:** P1  
**Independent test:** Change a percent and read the new value  
**Acceptance scenarios:** see ### US-3.3 under Gherkin AC

### US-3.4: Retire a tax rate
**As a** billing staff member  
**I want to** mark a tax rate inactive  
**So that** it is not offered on new invoices but remains for history

**Priority:** P2  
**Independent test:** Set a rate inactive and confirm `active` is false  
**Acceptance scenarios:** see ### US-3.4 under Gherkin AC

---

## Functional Requirements

- **FR-001**: Billing staff MUST be able to create a tax rate.
- **FR-002**: A tax rate MUST have a name.
- **FR-003**: Tax rate name MUST be unique, compared case-insensitively.
- **FR-004**: A tax rate MUST have a percent from `0` through `100`, with at most two decimal places.
- **FR-005**: A new tax rate MUST be active.
- **FR-006**: Billing staff MUST be able to list tax rates and open one by id.
- **FR-007**: Billing staff MUST be able to update the name and percent.
- **FR-008**: Billing staff MUST be able to set `active` to false without deleting the row.
- **FR-009**: Changing a percent MUST NOT recalculate invoices that already stored a tax amount. Invoice tax amounts are specified in Feature 4.
- **FR-010**: The system MUST NOT save a rate when the name is missing, the name is in use, or the percent is outside `0` to `100`.

---

## Assumptions

- Signed-in billing staff identity is available. Login UI is out of scope.
- Tax rates are shared by the business.
- One invoice uses at most one tax rate. Per-line tax and compound taxes are out of scope.
- Applying a rate to an invoice subtotal is specified in [Feature 4](./feature-4-draft-invoices.md).

---

## Edge Cases

- Missing name → `400`.
- Percent below `0` or above `100` → `400`.
- Percent `0.00` → allowed (a named zero-tax rate).
- Duplicate name with different letter case → `400`.
- Unknown tax rate id → `404`.
- Unauthenticated request → `401`.

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge.
- **SC-002**: Staff can add a tax rate and read back its name and percent.
- **SC-003**: A second rate cannot reuse an existing name.
- **SC-004**: Staff can change the percent and retire a rate without deleting it.

---

## Key Entities

- **Tax rate**: A named percent applied later to an invoice subtotal. Has an active flag.
- **Billing staff member**: The signed-in person who maintains rates, recorded as `createdBy`.

---

## Initial Data Model

### `tax_rates` table

| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `name` | VARCHAR(100) | Required, unique case-insensitively |
| `percent` | DECIMAL(5,2) | Required; `0` through `100` |
| `active` | BOOLEAN | Required; default `true` |
| `createdBy` | INTEGER | Set from `req.user.id` on create |

### Associations

- A tax rate may be chosen by many invoices in Feature 4. This feature does not create the invoice table.

---

## Gherkin AC

### US-3.1 — Add a tax rate

#### Scenario: Add a valid tax rate
*   **Given** I am a signed-in billing staff member
*   **When** I add a tax rate named `State sales` with percent `8.25`
*   **Then** the API returns `201` with that name, percent `8.25`, and `active` true

#### Scenario: Percent is out of range
*   **Given** I am adding a tax rate named `Too high`
*   **When** I enter percent `101`
*   **Then** the API returns `400` with `{ "message": "Tax percent must be between 0 and 100." }`
*   **And** the rate is not saved

#### Scenario: Tax rate name already exists
*   **Given** a tax rate named `State sales` exists
*   **When** I try to add another rate named `state sales`
*   **Then** the API returns `400` with `{ "message": "A tax rate with this name already exists." }`

---

### US-3.2 — View tax rates

#### Scenario: List tax rates
*   **Given** rates `State sales` and `City sales` exist
*   **When** I request the tax rate list
*   **Then** the API returns `200` with both rates

#### Scenario: Tax rate id does not exist
*   **Given** no tax rate has id `9999`
*   **When** I request tax rate `9999`
*   **Then** the API returns `404` with `{ "message": "Not found." }`

---

### US-3.3 — Update a tax rate

#### Scenario: Change the percent
*   **Given** `State sales` is `8.25` percent
*   **When** I update the percent to `8.50`
*   **Then** the API returns `200`
*   **And** reading the rate shows percent `8.50`

---

### US-3.4 — Retire a tax rate

#### Scenario: Mark a tax rate inactive
*   **Given** `City sales` is active
*   **When** I set `active` to false
*   **Then** the API returns `200` with `active` false
*   **And** the rate can still be read by id

---

## Data Ownership

Tax rates are **shared** among signed-in billing staff.

| Rule | Requirement |
|------|-------------|
| **Read scope** | Signed-in staff MAY list and view every tax rate |
| **Write scope** | Signed-in staff MAY create and update every tax rate |
| **Create scope** | `createdBy` is set from `req.user.id`; ignore `createdBy` in the body |
| **Unknown id** | `404` `{ "message": "Not found." }` |
| **UI scope** | Screens show only tax rates returned by the API |
| **Unauthenticated** | `401` |

---

## API Requirements

| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `GET` | `/invoicing/tax-rates` | Yes | List tax rates |
| `POST` | `/invoicing/tax-rates` | Yes | Create a tax rate |
| `GET` | `/invoicing/tax-rates/:taxRateId` | Yes | Get one tax rate |
| `PUT` | `/invoicing/tax-rates/:taxRateId` | Yes | Update a tax rate, including `active` |

**Create request body:**
```json
{
  "name": "State sales",
  "percent": "8.25"
}
```

**Error response:** `{ "message": "Human-readable explanation." }`  
**Not found:** `404`. **Validation:** `400`.

---

## Screen Requirements

### [View: Tax Rates] — route name `tax-rates`
*   Heading: **Tax Rates**
*   Primary action: **+ New Tax Rate**
*   List columns: name, percent, active
*   Create and edit fields: name, percent, active
*   Row action: **Edit tax rate**
*   **Empty state:** `"No tax rates yet. Add your first tax rate."`
*   **Loading / error:** progress while loading; error alert on failure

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

*   Applying tax to an invoice ([Feature 4](./feature-4-draft-invoices.md))
*   Per-line tax, tax-exempt customers, and compound tax
*   Filing or remitting tax to a government
*   Deleting a tax rate row
