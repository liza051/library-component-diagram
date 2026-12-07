
# Component Diagram Audit

## 1. Purpose

This audit verifies the consistency of the UML Component Diagram with the Library Reservation System models from Labs 1–4.

It checks data entities, requirements, use cases, sequence diagrams, activity processes, component responsibilities, and dependencies.

## 2. Findings and Corrections

### 2.1 ER Data Model (Lab 1)

The ER model defines eight entities: Reader, Author, Category, Book, BookCopy, Reservation, Loan, and Librarian.

The Library Database stores these entities. The Data Access Layer provides access to their data.

The Reservation and BookCopy entities have separate status attributes. A successful reservation has Reservation.status = Active, while the corresponding physical copy has BookCopy.copy_status = reserved. These values describe different aspects of the process and are not interchangeable.

**Result:** Consistent after explicitly documenting the separate statuses.

### 2.2 Requirements and Use Cases (Lab 2)

UC-01 describes browsing the catalog, selecting a physical copy, checking availability, and creating a reservation.

NFR-03 requires access to personal reservation and loan information to be denied to unauthenticated users.

NFR-04 requires librarian management functions to be denied to authenticated users without the Librarian role.

The original component model did not assign these security responsibilities to a dedicated component.

**Correction:** Authentication and Authorization Service has been added. The API / Backend uses it to verify authentication and authorization before granting access to protected operations. The service uses the Data Access Layer to access the relevant Reader and Librarian data.

**Result:** Security responsibilities are now assigned to an explicit component.

### 2.3 Sequence Diagrams (Lab 3)

The Lab 3 sequence diagrams describe reservation interactions involving ReservationUI, ReservationService, BookCopy, and Reservation.

The successful reservation sequence creates a Reservation with status Active. The sequence diagrams do not include NotificationService and do not show an update of BookCopy.copy_status.

The previous audit incorrectly stated that Notification Service supports a confirmation step in the Lab 3 sequence diagrams.

**Correction:** The component model does not claim that notifications are present in Lab 3. Notification Service is included because the Lab 4 activity diagram explicitly describes sending a confirmation message.

**Result:** The difference between the sequence and activity models is documented instead of being incorrectly described as full consistency.

### 2.4 Activity Diagram (Lab 4)

The Lab 4 activity diagram describes the following actions after a successful reservation:

- Create a Reservation record.
- Update the BookCopy status to reserved.
- Send a confirmation message to the Reader.
- Display confirmation in the User Interface.

The original audit did not clearly distinguish the Reservation status from the BookCopy status.

**Correction:** The Reservation Service coordinates reservation creation and the update of the selected physical copy. The Data Access Layer persists these changes. The Notification Service sends the confirmation message through the external Email Provider.

**Result:** The component responsibilities cover the actions shown in the activity diagram.

## 3. Top 3 Discrepancies and Resolutions

### Discrepancy 1: Missing Security Responsibility

**Evidence:** Lab 2 defines NFR-03 and NFR-04, but the original component diagram did not contain an authentication or authorization component.

**Resolution:** Authentication and Authorization Service was added. The API / Backend requires its authentication and authorization interface. The service accesses Reader and Librarian data through the Data Access Layer.

### Discrepancy 2: Notification Is Missing from Lab 3 Sequence Diagrams

**Evidence:** Lab 3 sequence diagrams do not contain a NotificationService participant. Lab 4 activity diagram includes a notification action after successful reservation.

**Resolution:** Notification Service is included in the component architecture based on the Lab 4 process. The audit explicitly records that this responsibility is absent from the Lab 3 sequence diagrams. The earlier sequence diagrams are not changed.

### Discrepancy 3: Reservation and BookCopy Statuses Were Not Distinguished

**Evidence:** Lab 3 creates a Reservation with status Active. Lab 4 separately updates the BookCopy status to reserved. The ER model defines separate status attributes for these entities.

**Resolution:** The component specification distinguishes Reservation.status and BookCopy.copy_status. Reservation Service coordinates both changes, and Data Access Layer persists them.

## 4. Component Traceability Matrix

| Component | ER Entity | Use Case / Requirement | Sequence Participant | Activity Process Action |
|---|---|---|---|---|
| User Interface | Reader, Librarian | UC-01 | ReservationUI | Receives request and displays confirmation |
| API / Backend | — | Routes UC-01 requests | — | Receives request from the UI |
| Authentication and Authorization Service | Reader, Librarian | NFR-03, NFR-04 | — | Security responsibility added at architecture level |
| Catalog Service | Book, Author, Category, BookCopy | UC-01: browsing and copy selection | BookCopy | Reader selects a book copy |
| Reservation Service | Reader, Reservation, BookCopy | UC-01, FR-01–FR-04 | ReservationService, Reservation, BookCopy | Validates request, checks availability, creates Reservation |
| Loan Service | Reader, Loan, BookCopy, Librarian | Loan domain requirements | — | No loan action in the reservation activity diagram |
| Notification Service | Reader | Reservation confirmation | — | Sends confirmation message |
| Data Access Layer | All eight entities | Data access for system operations | — | Stores Reservation and updates BookCopy status |
| Library Database | All eight entities | Data persistence | — | Stores system data |

## 5. Interfaces and Dependencies

The component diagram defines interfaces and contracts for dependencies between components.

The main dependencies are:

- User Interface → API / Backend: REST API.
- API / Backend → Authentication and Authorization Service: Authentication API.
- API / Backend → Catalog Service: Catalog API.
- API / Backend → Reservation Service: Reservation API.
- API / Backend → Loan Service: Loan API.
- Authentication and Authorization Service → Data Access Layer: Data Access Interface.
- Catalog Service → Data Access Layer: Data Access Interface.
- Reservation Service → Catalog Service: Catalog API for copy availability.
- Reservation Service → Data Access Layer: Data Access Interface.
- Reservation Service → Notification Service: Notification API.
- Loan Service → Data Access Layer: Data Access Interface.
- Data Access Layer → Library Database: SQL Database Interface.
- Notification Service → External Email Provider: SMTP delivery contract.

The system boundary contains the internal components and their interfaces. HTTPS is used for incoming requests, while SMTP is used for outgoing email delivery.

The Email Provider is an external system and is marked with the `<<external>>` stereotype.

## 6. Architecture Gaps and Scope

The reviewed Labs 1–4 do not contain a separate loan workflow or loan sequence diagram. Loan Service is mapped to the Loan entity and its relationships in the ER model, but a detailed loan process is outside the scope of the reviewed reservation scenarios.

The API / Backend, Authentication and Authorization Service, and Data Access Layer are architectural components introduced to organize the system. They are not separate participants in the earlier behavioral diagrams.

## 7. Conclusion

The audit identified three actual modeling gaps: missing security responsibilities, missing notification participation in Lab 3 sequence diagrams, and insufficient distinction between Reservation and BookCopy statuses.

The component architecture documents and addresses these gaps without modifying the previously completed Labs 1–4.

The traceability matrix connects the architectural components to the data model, requirements, use cases, sequence diagrams, and activity process.
