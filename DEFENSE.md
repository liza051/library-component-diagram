
# Defense — Library Reservation System Component Diagram

## 1. Intent and Acceptance Criteria

The purpose of this laboratory work is to describe the software architecture of the Library Reservation System using a UML Component Diagram.

The diagram represents the system components, their responsibilities, interfaces, dependencies, system boundary, and external integrations.

The model is accepted when:

- All main components have clearly defined responsibilities.
- Component dependencies are labeled with interface contracts.
- Security responsibilities from NFR-03 and NFR-04 are represented.
- Incoming HTTPS and outgoing SMTP communication are shown at the system boundary.
- The external Email Provider is marked with the <<external>> stereotype.
- Components are traceable to the previous laboratory models.
- The diagram is consistent with the specification, audit, and architecture decision record.

## 2. Main Components

The component diagram contains four architectural layers:

### Presentation Layer
- **User Interface** — provides interaction for Readers and Librarians.

### API and Security Layer
- **API / Backend** — receives requests and routes them to business services.
- **Authentication and Authorization Service** — verifies user authentication and checks whether the user has the required role.

### Business Layer
- **Catalog Service** — provides book, author, category, and physical copy information.
- **Reservation Service** — checks copy availability, creates reservations, and coordinates copy status updates.
- **Loan Service** — represents loan and return management responsibilities.
- **Notification Service** — initiates reservation confirmation delivery.

### Data Layer
- **Data Access Layer** — provides controlled access to stored information.
- **Library Database** — stores the system's library data.

The Notification Service communicates with the external Email Provider through the SMTP delivery contract.

## 3. Top-3 Discrepancies and Resolutions

1. **Missing security responsibility:** Lab 2 defines NFR-03 and NFR-04, but the original component diagram did not contain an authentication and authorization component. Authentication and Authorization Service was added and connected to the API / Backend and Data Access Layer.

2. **Notification is absent from Lab 3 sequence diagrams:** Lab 3 does not include NotificationService as a participant, while Lab 4 activity diagram describes sending a confirmation message. The component architecture includes Notification Service based on Lab 4 and explicitly documents this difference. The previous sequence diagrams remain unchanged.

3. **Reservation and BookCopy statuses were not distinguished:** Lab 3 creates a Reservation with status Active, while Lab 4 updates the BookCopy status to reserved. The architecture now distinguishes Reservation.status from BookCopy.copy_status and assigns their coordination to Reservation Service.

## 4. Consistency with Previous Laboratory Work

- **Lab 1 — ER Data Model:** the database stores Reader, Author, Category, Book, BookCopy, Reservation, Loan, and Librarian entities.
- **Lab 2 — Requirements and Use Cases:** Reservation Service supports UC-01. Authentication and Authorization Service addresses NFR-03 and NFR-04.
- **Lab 3 — Sequence Diagrams:** Reservation Service represents the interactions for checking availability and creating an active reservation. Notification Service is not shown in these sequence diagrams.
- **Lab 4 — Activity Diagram:** Reservation Service coordinates reservation creation and BookCopy status updates. Notification Service handles confirmation delivery.

Loan Service is mapped to the Loan entity and its relationships in the ER model. A separate loan workflow is not included in the reviewed reservation scenarios.

The component traceability matrix is documented in `audit/component-audit.md`.

## 5. Key Architecture Decision

The selected architecture style is Layered Architecture (Layers).

The system is divided into Presentation, API and Security, Business, and Data layers.

This approach separates responsibilities and makes component dependencies easier to understand.

The alternatives, advantages, disadvantages, and consequences are documented in `adr/001-architecture-style.md`.

## 6. Verification

The following project artifacts are used to verify the result:

- `model/component-diagram.mmd` — component diagram source.
- `model/component-diagram.png` — rendered component diagram.
- `spec.md` — architecture specification.
- `audit/component-audit.md` — consistency audit and traceability matrix.
- `adr/001-architecture-style.md` — architecture decision record.
- `DEFENSE.md` — defense description and acceptance criteria.

The final diagram must be checked for readable layout, labeled dependency contracts, correct system boundary, and external integration.

## 7. Final Result

The UML Component Diagram describes the main architectural structure of the Library Reservation System.

The architecture assigns responsibilities for reservation processing, security, data access, loan management, and notification delivery.

The specification, audit, traceability matrix, and architecture decision record document the design choices and differences found during comparison with Labs 1–4.

## Commit References

1. Missing authentication and authorization responsibility: `2ab7ed9` — Update layered component architecture and ADR.
2. Notification gap in Lab 3 and correction of the component audit: `b3dc561` — Correct component audit and add traceability matrix.
3. Separation of Reservation status and BookCopy status: `b3dc561` — Correct component audit and add traceability matrix.
4. Architecture decision and updated specification: `2ab7ed9`.
5. AI prompts and review decisions: `09eba27` — Document AI prompts and review decisions.
