# Library Component Diagram

## About

This project describes the software architecture of the Library Reservation System using a UML Component Diagram.

## Purpose

The purpose is to identify the main system components, their responsibilities, interfaces, dependencies, and interactions with external services.

## System Architecture

The architecture is organized into four layers:

- Presentation Layer
- API and Security Layer
- Business Layer
- Data Layer

## Main Components

- User Interface
- API / Backend
- Authentication and Authorization Service
- Catalog Service
- Reservation Service
- Loan Service
- Notification Service
- Data Access Layer
- Library Database
- External Email Provider

## External Integration

The system uses an external Email Provider for sending reservation confirmation messages through SMTP.

## Project Structure

- `model/` — component diagram source and rendered image.
- `audit/` — architecture consistency audit.
- `ai/` — AI usage log.
- `adr/` — architecture decision records.
- `spec.md` — system architecture specification.
- `DEFENSE.md` — project defense documentation.


## Modeling Tool

The component diagram is created using PlantUML component diagram notation.

The source file is `model/component-diagram.puml`, and the rendered diagram is `model/component-diagram.png`.

The diagram uses UML components, provided and required interfaces, ports, and dependency relationships.
