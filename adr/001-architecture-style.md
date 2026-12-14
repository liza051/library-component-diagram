
# ADR-001: Selection of the System Architecture Style

## Status

Accepted

## Context

The Library Reservation System contains a user interface, request handling, business services, data access, a database, and an external email provider.

The component diagram must show clear responsibilities, dependencies, and interfaces between these parts.

Two architecture styles were considered: layered architecture (Layers) and modular architecture (Modules).

## Decision

The layered architecture (Layers) was selected.

The system is divided into four layers:

1. Presentation Layer — User Interface.
2. API and Security Layer — API / Backend and Authentication and Authorization Service.
3. Business Layer — Catalog Service, Reservation Service, Loan Service, and Notification Service.
4. Data Layer — Data Access Layer and Library Database.

## Alternatives Considered

### Option 1: Layered Architecture (Layers)

**Advantages:**
- Separates presentation, security, business logic, and data access.
- Makes dependencies easier to understand.
- Supports clear component responsibilities.
- Simplifies maintenance and testing of individual layers.

**Disadvantages:**
- A change in a lower layer may affect components in higher layers.
- Components may depend on shared services and interfaces.

### Option 2: Modular Architecture (Modules)

**Advantages:**
- Groups functionality into independent modules.
- Allows modules to be developed and maintained separately.
- Can support independent evolution of system features.

**Disadvantages:**
- Requires additional coordination between modules.
- Shared functionality and data access may be duplicated or require additional interfaces.
- Cross-module dependencies can become difficult to manage.

## Consequences

The selected layered architecture provides a clear separation of responsibilities.

The User Interface communicates with the API / Backend. The API / Backend uses the Authentication and Authorization Service and routes requests to business services.

Business services access stored data through the Data Access Layer. The Notification Service communicates with the external Email Provider through the SMTP delivery contract.

The architecture makes dependencies explicit and supports the requirements for security, reservation processing, and data management.

## Verification

The decision is reflected in:

- `model/component-diagram.puml`
- `model/component-diagram.png`
- `spec.md`
- `audit/component-audit.md`

The component diagram groups components into four layers and labels their interfaces and dependencies.
