# Feature: Item Catalog

**Feature ID:** 2  
**Branch pattern:** `feature/2-item-catalog`  
**Status:** Draft  
**Created:** 2026-12-01  
**Input:** Billing staff need a catalog of products and services so invoice lines can reuse a name and unit price.  
**Depends on:** None  
**Related:** [Feature 4 — Draft Invoices](./feature-4-draft-invoices.md)

---

## User Stories

### US-2.1: Add an item
**As a** billing staff member  
**I want to** add a product or service with a name, description, and unit price  
**So that** I can place it on invoices without retyping the price each time

**Priority:** P1  
**Independent test:** Create an item and read back its name and unit price  
**Acceptance scenarios:** see ### US-2.1 under Gherkin AC

### US-2.2: View items
**As a** billing staff member  
**I want to** see the catalog  
**So that** I can choose an item when I bill a customer

**Priority:** P1  
**Independent test:** List items and open one by id  
**Acceptance scenarios:** see ### US-2.2 under Gherkin AC

### US-2.3: Update an item
**As a** billing staff member  
**I want to** change an item's name, description, or unit price  
**So that** new invoices use the current price

**Priority:** P1  
**Independent test:** Change a unit price and read the new price  
**Acceptance scenarios:** see ### US-2.3 under Gherkin AC

### US-2.4: Retire an item
**As a** billing staff member  
**I want to** mark an item inactive  
**So that** it stays in history but is not offered on new invoice lines

**Priority:** P2  
**Independent test:** Set an item inactive and confirm `active` is false  
**Acceptance scenarios:** see ### US-2.4 under Gherkin AC

---

## Functional Requirements

- **FR-001**: Billing staff MUST be able to create a catalog item.
- **FR-002**: An item MUST have a name.
- **FR-003**: Item name MUST be unique, compared case-insensitively.
- **FR-004**: Description MUST be optional.
- **FR-005**: An item MUST have a unit price that is zero or greater, with at most two decimal places.
- **FR-006**: A new item MUST be active.
- **FR-007**: Billing staff MUST be able to list items and open one item by id.
- **FR-008**: Billing staff MUST be able to update name, description, and unit price.
- **FR-009**: Billing staff MUST be able to set `active` to false without deleting the row.
- **FR-010**: Changing a unit price MUST NOT change prices already copied onto invoice lines. Invoice lines do not exist yet; this rule applies once Feature 4 stores a price on the line.
- **FR-011**: The system MUST NOT save an item when the name is missing, the name is already in use, or the unit price is negative.

---

## Assumptions

- Signed-in billing staff identity is available. Login UI is out of scope.
- Catalog data is shared by the business.
- An item is either a product or a service. This feature does not store a separate type, inventory quantity, or SKU.
- Invoice lines that copy an item's price are specified in [Feature 4](./feature-4-draft-invoices.md).

---

## Edge Cases

- Missing name → `400`.
- Negative unit price, or more than two decimal places → `400`.
- Unit price `0.00` → allowed.
- Duplicate name with different letter case → `400`.
- Unknown item id → `404`.
- Unauthenticated request → `401`.

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge.
- **SC-002**: Staff can add an item and read back its name, description, and unit price.
- **SC-003**: A second item cannot reuse an existing name.
- **SC-004**: Staff can change the unit price and retire an item without deleting it.

---

## Key Entities

- **Item**: A billable product or service. Has a name, optional description, unit price, and an active flag.
- **Billing staff member**: The signed-in person who maintains the catalog, recorded as `createdBy`.

---

## Initial Data Model

### `items` table

| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `name` | VARCHAR(200) | Required, unique case-insensitively |
| `description` | VARCHAR(500) | Optional |
| `unit_price` | DECIMAL(10,2) | Required; MUST be `>= 0` |
| `active` | BOOLEAN | Required; default `true` |
| `createdBy` | INTEGER | Set from `req.user.id` on create |

### Associations

- An item may be referenced by many invoice lines in Feature 4. This feature does not create that table.

---

## Gherkin AC

### US-2.1 — Add an item

#### Scenario: Add a valid catalog item
*   **Given** I am a signed-in billing staff member
*   **When** I add an item named `Consulting hour` with description `On-site consulting` and unit price `150.00`
*   **Then** the API returns `201` with that name, description, unit price `150.00`, and `active` true

#### Scenario: Item name is missing
*   **Given** I am a signed-in billing staff member
*   **When** I try to add an item with an empty name and unit price `10.00`
*   **Then** the API returns `400` with `{ "message": "Name is required." }`
*   **And** no item is saved

#### Scenario: Unit price is negative
*   **Given** I am adding an item named `Widget`
*   **When** I enter unit price `-1.00`
*   **Then** the API returns `400` with `{ "message": "Unit price must be zero or greater." }`

#### Scenario: Item name already exists
*   **Given** an item named `Consulting hour` exists
*   **When** I try to add another item named `consulting hour`
*   **Then** the API returns `400` with `{ "message": "An item with this name already exists." }`

---

### US-2.2 — View items

#### Scenario: List catalog items
*   **Given** items `Consulting hour` and `Travel fee` exist
*   **When** I request the item list
*   **Then** the API returns `200` with both items

#### Scenario: Item id does not exist
*   **Given** no item has id `9999`
*   **When** I request item `9999`
*   **Then** the API returns `404` with `{ "message": "Not found." }`

---

### US-2.3 — Update an item

#### Scenario: Change the unit price
*   **Given** `Consulting hour` has unit price `150.00`
*   **When** I update the unit price to `175.00`
*   **Then** the API returns `200`
*   **And** reading the item shows unit price `175.00`

---

### US-2.4 — Retire an item

#### Scenario: Mark an item inactive
*   **Given** `Travel fee` is active
*   **When** I set `active` to false
*   **Then** the API returns `200` with `active` false
*   **And** the item can still be read by id

---

## Data Ownership

Catalog items are **shared** among signed-in billing staff.

| Rule | Requirement |
|------|-------------|
| **Read scope** | Signed-in staff MAY list and view every item |
| **Write scope** | Signed-in staff MAY create and update every item |
| **Create scope** | `createdBy` is set from `req.user.id`; ignore `createdBy` in the body |
| **Unknown id** | `404` `{ "message": "Not found." }` |
| **UI scope** | Screens show only items returned by the API |
| **Unauthenticated** | `401` |

---

## API Requirements

| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `GET` | `/invoicing/items` | Yes | List catalog items |
| `POST` | `/invoicing/items` | Yes | Create an item |
| `GET` | `/invoicing/items/:itemId` | Yes | Get one item |
| `PUT` | `/invoicing/items/:itemId` | Yes | Update an item, including `active` |

**Create request body:**
```json
{
  "name": "Consulting hour",
  "description": "On-site consulting",
  "unit_price": "150.00"
}
```

**Error response:** `{ "message": "Human-readable explanation." }`  
**Not found:** `404`. **Validation:** `400`.

---

## Screen Requirements

### [View: Items] — route name `items`
*   Heading: **Items**
*   Primary action: **+ New Item**
*   List columns: name, unit price, active
*   Create and edit fields: name, description, unit price, active
*   Row action: **Edit item**
*   **Empty state:** `"No items yet. Add your first product or service."`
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

*   Inventory quantity on hand
*   SKU or item categories
*   Tax rates ([Feature 3](./feature-3-tax-rates.md))
*   Placing an item on an invoice ([Feature 4](./feature-4-draft-invoices.md))
*   Deleting an item row
