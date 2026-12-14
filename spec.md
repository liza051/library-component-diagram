
# Specification — Library Reservation System Architecture

## 1. Purpose and Scope

This specification describes the layered software architecture of the Library Reservation System using a UML Component Diagram.

The system supports Readers and Librarians. It provides catalog browsing, book copy reservations, loan management, and reservation notifications.

## 2. Architecture and Components

The architecture uses four layers:

- **Presentation Layer:** User Interface.
- **API and Security Layer:** API / Backend and Authentication and Authorization Service.
- **Business Layer:** Catalog Service, Reservation Service, Loan Service, and Notification Service.
- **Data Layer:** Data Access Layer and Library Database.

### Component Responsibilities

| Component | Responsibility |
|---|---|
| User Interface | Provides functions for Readers and Librarians |
| API / Backend | Receives requests and routes them to business services |
| Authentication and Authorization Service | Verifies user authentication and checks the Librarian role |
| Catalog Service | Provides books, authors, categories, and physical copy information |
| Reservation Service | Checks copy availability, creates active reservations, and coordinates status updates |
| Loan Service | Manages loans and returns |
| Notification Service | Sends reservation confirmation requests to the external email provider |
| Data Access Layer | Provides controlled database access |
| Library Database | Stores Readers, Authors, Categories, Books, BookCopies, Reservations, Loans, and Librarians |

## 3. Reservation and Security Rules

A successful reservation creates a Reservation record with status `Active`.

The selected BookCopy has its own status, which is updated to `reserved`. These are two separate statuses belonging to different entities.

Before accessing personal reservation or loan information, the system verifies that the user is authenticated.

Librarian management functions are available only to authenticated users with the `Librarian` role.

After a successful reservation, the Reservation Service requests the Notification Service to send a confirmation message. The Reader does not need to reply.
The current ER model does not define credential storage, password data, or a separate role-assignment mechanism. Therefore, the source of credentials and role information is outside the scope of the current data model and must be specified at implementation level.

## 4. Interfaces and External Ports

- **HTTPS Input Port:** Receives requests from Readers and Librarians.
- **REST API:** Connects the User Interface to the API / Backend.
- **Authentication API:** Allows the API / Backend to verify identity and user roles.
- **Catalog API:** Provides catalog and copy information.
- **Reservation API:** Provides reservation operations.
- **Loan API:** Provides loan and return operations.
- **Notification API:** Accepts notification requests.
- **Data Access Interface:** Connects business services to the Data Access Layer.
- **SQL Database Interface:** Connects the Data Access Layer to the Library Database.
- **SMTP Output Port:** Sends email requests to the external Email Provider.
Provided interfaces are represented using lollipop notation. Required interfaces are represented using socket notation. Ports are shown as small squares on the system boundary. The HTTPS Input Port delegates incoming requests to the API / Backend. The SMTP Output Port delegates outgoing email communication from the Notification Service to the external Email Provider.

## 5. External Integration

The Email Provider is outside the system boundary. The Notification Service communicates with it through the SMTP Output Port.

Payment and OAuth integrations are outside the current system scope.

## 6. Dependencies

The User Interface requires the REST API. The API / Backend requires authentication and business service interfaces. Business services require data access. The Reservation Service also requires catalog and notification interfaces. The Data Access Layer requires the SQL Database Interface.

## 7. Traceability to Previous Models

The component responsibilities are traced to the available project models:

- The Library Database stores the entities defined in the ER model.
- The Catalog Service supports catalog browsing and book copy selection in UC-01.
- The Reservation Service supports the reservation scenarios and the reservation interactions in Lab 3.
- The Notification Service supports the confirmation action in the Lab 4 activity diagram. It is an architectural responsibility added in this component model.
- The Loan Service is mapped to the Loan entity and the loan management responsibility of the Librarian. No separate loan sequence scenario is defined in the reviewed reservation models.
- The Authentication and Authorization Service supports NFR-03 and NFR-04 from Lab 2.

## 8. Acceptance Criteria

The architecture is accepted when all components have defined responsibilities, dependencies have named interfaces or contracts, security requirements are assigned to a component, external communication crosses the system boundary through ports, and component responsibilities are traceable to the project models.

## 9. Modeling Notation

The architecture is represented as a UML Component Diagram using PlantUML component notation.

The source file is maintained as text in model/component-diagram.puml. The rendered diagram is stored as model/component-diagram.png.

The diagram uses UML components, provided and required interfaces, ports, and dependency relationships. Lollipop and socket notation represent provided and required interfaces respectively.