
# Component Diagram Audit

## 1. Purpose and Scope

This audit evaluates the consistency of the Library Reservation System Component Diagram with the available models and requirements from Labs 1–4.

The review covers data entities, functional and non-functional requirements, use cases, sequence diagrams, activity processes, component responsibilities, and dependencies.

The audit distinguishes between responsibilities explicitly represented in previous models and architectural responsibilities introduced in the component architecture.

## 2. Findings and Corrections

### 2.1 ER Data Model (Lab 1)

The ER model defines eight entities: Reader, Author, Category, Book, BookCopy, Reservation, Loan, and Librarian.

The Library Database stores these entities. The Data Access Layer provides access to their data.

Reservation and BookCopy have separate status attributes. Reservation.status and BookCopy.copy_status represent different aspects of the reservation process and must not be treated as interchangeable.

The ER model does not define authentication credentials, passwords, or user roles.

**Correction:** The component architecture assigns authentication and authorization responsibilities to a separate service. However, the storage and management of credentials and roles remain unspecified in the current ER model.

**Result:** The architectural responsibility is identified, and the data-model limitation is documented.

### 2.2 Requirements and Use Cases (Lab 2)

NFR-03 requires access to personal reservation and loan information to be denied to unauthenticated users.

NFR-04 requires librarian management functions to be denied to authenticated users without the Librarian role.

UC-01 describes catalog browsing, physical copy selection, availability checking, and reservation creation.

The original component architecture did not assign authentication and authorization to a dedicated component.

**Correction:** Authentication and Authorization Service was added to the API and Security Layer. The API / Backend requires its authentication and authorization interface before protected operations are performed.

The current ER model contains Reader and Librarian entities, but does not define credential storage or role attributes. Therefore, the implementation source of authentication data and role information requires further specification.

**Result:** Security responsibilities are assigned to a component, while the missing data-model details are explicitly identified.

### 2.3 Sequence Diagrams (Lab 3)

The Lab 3 sequence diagrams describe reservation interactions involving ReservationUI, ReservationService, BookCopy, and Reservation.

The successful reservation sequence creates a Reservation with status Active.

The reviewed sequence diagrams do not include NotificationService and do not show an update of BookCopy.copy_status.

**Correction:** Notification Service is not attributed to the Lab 3 sequence diagrams. Its architectural responsibility is traced to the Lab 4 activity diagram, which includes sending a confirmation message.

The component architecture keeps the Reservation and BookCopy status responsibilities separate.

**Result:** The component model distinguishes between behavior represented in Lab 3 and additional behavior represented in Lab 4.

### 2.4 Activity Diagram (Lab 4)

The Lab 4 activity diagram describes the actions following a successful reservation:

- Create a Reservation record.
- Update the BookCopy status to reserved.
- Send a confirmation message to the Reader.
- Display confirmation in the User Interface.

**Correction:** Reservation Service coordinates reservation creation and the update of the selected physical copy. Data Access Layer persists these changes. Notification Service sends the confirmation request through the external Email Provider.

**Result:** The component responsibilities cover the reservation actions represented in the activity diagram.

## 3. Top 3 Findings from the Consistency Review

| Finding | Evidence | Architectural correction or limitation |
|---|---|---|
| Authentication data is not defined in the ER model | Reader and Librarian entities exist, but credential and role attributes are absent | Authentication and Authorization Service is assigned at architecture level. Credential and role storage remain unspecified. |
| Notification behavior is not present in Lab 3 sequence diagrams | Lab 3 reservation sequences do not contain NotificationService; Lab 4 activity diagram includes a confirmation action | Notification Service is traced to Lab 4, not presented as an existing Lab 3 sequence participant. |
| Loan Service has limited behavioral traceability in the reviewed reservation models | The ER model defines Loan and its relationship with Reader, BookCopy, and Librarian. Lab 2 includes borrowing, loan registration, and return use cases, but the reviewed reservation sequence diagrams do not describe a separate loan workflow | Loan Service is included for loan and return responsibilities. Its detailed interactions require separate behavioral modeling. |

## 4. Component Traceability Matrix

| Component | ER Entity | Use Case / Requirement | Sequence Diagram | Activity Diagram |
|---|---|---|---|---|
| User Interface | Reader, Librarian | UC-01 | ReservationUI | Receives request and displays confirmation |
| API / Backend | — | Routes system requests | — | Receives request from the UI |
| Authentication and Authorization Service | Reader, Librarian | NFR-03, NFR-04 | — | Security responsibility introduced at architecture level |
| Catalog Service | Book, Author, Category, BookCopy | UC-01: catalog browsing and copy selection | BookCopy | Reader selects a book copy |
| Reservation Service | Reader, Reservation, BookCopy | UC-01, FR-01–FR-04 | ReservationService, Reservation, BookCopy | Checks availability, creates Reservation, coordinates copy status update |
| Loan Service | Reader, Loan, BookCopy, Librarian | Request to Borrow a Book; Register a Book Loan; Register a Book Return | No separate loan sequence in the reviewed reservation scenarios | No loan action in the reviewed reservation activity diagram |
| Notification Service | Reader | Reservation confirmation from Lab 4 activity | Not present in reviewed Lab 3 reservation sequences | Sends confirmation message |
| Data Access Layer | All eight entities | Data access for system operations | — | Persists reservation and copy status changes |
| Library Database | All eight entities | Data persistence | — | Stores system data |

## 5. Interfaces and Dependencies

The component diagram identifies interfaces and contracts required by component dependencies.

The main dependencies are:

- User Interface → API / Backend: REST API.
- API / Backend → Authentication and Authorization Service: Authentication API.
- API / Backend → Catalog Service: Catalog API.
- API / Backend → Reservation Service: Reservation API.
- API / Backend → Loan Service: Loan API.
- - Credential and role persistence is not represented because the current ER model does not define their storage.
- Catalog Service → Data Access Layer: Data Access Interface.
- Reservation Service → Catalog Service: Catalog API.
- Reservation Service → Data Access Layer: Data Access Interface.
- Reservation Service → Notification Service: Notification API.
- Loan Service → Data Access Layer: Data Access Interface.
- Data Access Layer → Library Database: SQL Database Interface.
- Notification Service → SMTP Output Port: SMTP delivery contract.

The system boundary contains internal components. HTTPS is used for incoming requests, and SMTP is used for outgoing email delivery.

The Email Provider is represented as an external system outside the system boundary.

## 6. Architecture Gaps and Scope

The reviewed models do not provide a separate detailed loan sequence diagram. Loan Service is included because the ER model defines the Loan entity and its relationships, while Lab 2 includes borrowing, loan registration, and return use cases.

Authentication and Authorization Service is introduced to satisfy NFR-03 and NFR-04 at architecture level. However, the current ER model does not specify credential storage or role attributes.

Notification Service is based on the confirmation action in the Lab 4 activity diagram. It is not represented as a participant in the reviewed Lab 3 reservation sequence diagrams.

These limitations are documented rather than presented as completed behavior in the previous models.

## 7. Conclusion

The consistency review identified three important architecture issues:

1. Authentication and authorization responsibilities require a dedicated component, but credential and role storage are not defined in the current ER model.
2. Notification behavior is represented in the Lab 4 activity diagram, but not in the reviewed Lab 3 reservation sequence diagrams.
3. Loan Service is supported by the Loan entity and borrowing and return use cases, but its detailed behavior is not represented in the reviewed reservation scenarios.

The component architecture assigns responsibilities to the corresponding components and documents the boundaries of the available models.

The traceability matrix connects components to entities, requirements, use cases, sequence diagrams, and activity processes without claiming that missing behavioral details have already been modeled.