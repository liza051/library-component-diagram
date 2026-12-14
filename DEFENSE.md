# Defense — Library Reservation System Component Diagram
## 1. Purpose and Acceptance Criteria

I created a layered component diagram for the Library Reservation System. It shows four layers, component responsibilities, dependencies, security, database access, and external email integration.

The verifiable acceptance criteria are defined in `spec.md`, Section 8. They cover component responsibilities, named interfaces, security responsibilities, external communication through ports, and traceability to previous project models.

## 2. Main Architecture

The diagram contains four layers:
- **Presentation:** User Interface.
- **API and Security:** API / Backend, Authentication and Authorization Service.
- **Business:** Catalog, Reservation, Loan, and Notification Services.
- **Data:** Data Access Layer and Library Database.

The Notification Service sends confirmation requests to the external Email Provider through SMTP.

## 3. Top-3 Discrepancies and Resolutions

| Discrepancy | Evidence → Resolution | Commit |
|---|---|---|
| Authentication data is not defined in the ER model. | Reader and Librarian entities have no credential or role attributes → I added the Authentication and Authorization Service and documented the data-model limitation. | `2ab7ed9`, `e14f158` |
| Notification is absent from Lab 3 sequence diagrams. | Lab 4 activity diagram includes a confirmation action → I traced Notification Service to Lab 4, not to Lab 3. | `2ab7ed9`, `e14f158` |
| Loan behavior has limited traceability. | The ER model contains Loan and Lab 2 includes borrowing and return use cases → I mapped these responsibilities to Loan Service and documented the need for detailed behavioral modeling. | `2ab7ed9`, `e14f158` |

## 4. Traceability

The component architecture builds on the models developed in Labs 1–4. It uses the ER model for data structure, previous use cases and sequence diagrams for business responsibilities, and the activity diagram for reservation confirmation. The detailed mapping is provided in `spec.md`, Section 7, and `audit/component-audit.md`, Section 4.
## 5. Architecture Decision

I chose Layered Architecture to separate presentation, API and security, business logic, and data access. The decision and alternatives are documented in `adr/001-architecture-style.md`.

## 6. Verification

I generated the component diagram using PlantUML and exported it as PNG. I checked the four architectural layers, component names, interfaces, dependencies, and the external Email Provider. I also ran `git diff --check` after documentation changes to check for whitespace errors.

## 7. Artifacts and Commit References

The project includes the diagram source and PNG, `spec.md`, `audit/component-audit.md`, the ADR, `README.md`, and this defense document.

- `2ab7ed9` — updated the specification and layered component diagram, including the separate Reservation and BookCopy statuses.
- `b3dc561` — added the initial audit corrections and traceability matrix.
- `245b601` — improved diagram notation and layout.
- `e14f158` — corrected audit findings and component traceability.
- `bdd48f1` — updated the README.