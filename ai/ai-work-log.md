# AI Work Log

## 1. How I Used AI

I used ChatGPT as a supporting tool while working on the Library Reservation System Component Diagram.

I asked for help with checking the project, understanding the teacher's comments, finding possible mistakes, and improving the documentation.

I did not use AI to make all decisions for me. I checked the suggestions and decided which changes were suitable for my project.

## 2. First Version of the Project — 21 November 2026

I started working on the Component Diagram on 21 November 2026.

The first version included the main project files:
- `model/component-diagram.mmd` — the component diagram source;
- `model/component-diagram.png` — the rendered diagram;
- `audit/component-audit.md` — the component audit;
- `README.md` — project description;
- `DEFENSE.md` — defense notes;
- `ai/ai-work-log.md` — the AI work log.

The first version was added to the repository in commit `250d59f` with the message "Add UML component diagram and documentation".

At this stage, I had created the initial component structure and documentation. Later, I continued checking and improving the project.

## 3. Checking the Previous Laboratory Work

**My question:**
I already have the previous laboratory work for the Library Reservation System. How can I check that the new component diagram is consistent with the earlier models?

**ChatGPT's response:**
ChatGPT suggested comparing the components and their responsibilities with the entities, requirements, use cases, sequence diagrams, and activity diagrams from the previous laboratory work.

**My decision and actions:**
I checked the existing project materials and compared them with the component diagram. I decided to keep the previous laboratory work unchanged because it had already been accepted. I made the necessary corrections only in Lab 5.

## 4. Working with the Teacher's Comments

**My question:**
The teacher left comments about my component diagram. How can I correct the work without changing the parts that were already accepted?

**ChatGPT's response:**
ChatGPT suggested reviewing the comments one by one, checking the relationships between components, their responsibilities, interfaces, and the way external services are represented.

**My decision and actions:**
I used the teacher's comments as a checklist. I reviewed the diagram and documentation and made changes where they were needed. I kept the earlier laboratory tasks unchanged.

## 5. Improving the Component Audit

**My question:**
How can I make the component audit clearer and show how the components are supported by the previous project materials?

**ChatGPT's response:**
ChatGPT suggested making the audit more specific and showing the connection between the components and the requirements or models from the previous laboratory work.

**My decision and actions:**
I reviewed the existing `audit/component-audit.md` file and improved its explanations. I also checked that the responsibilities of the components matched the project structure.

## 6. Adding the Traceability Matrix

**My question:**
Should I create a separate file for the traceability matrix, or can I add it to the existing component audit?

**ChatGPT's response:**
ChatGPT suggested placing the matrix in the existing component audit so that the audit and the links to the previous project materials would stay together.

**My decision and actions:**
I decided to keep the matrix in `audit/component-audit.md`. I added it to the existing file instead of creating another document.

## 7. Checking Authentication, Notification and Loan Services

**My question:**
How can I check whether Authentication, Notification, and Loan Services are properly supported by the previous laboratory materials?

**ChatGPT's response:**
ChatGPT suggested checking each service against the available requirements, entities, use cases, and diagrams, and avoiding claims that were not supported by the project materials.

**My decision and actions:**
I checked the available materials and adjusted the explanations in the audit. I considered the authentication requirements, the notification activity, and the loan-related entities and use cases. I made sure not to describe details that were not present in the earlier models.

## 8. Choosing the Architecture Style

**My question:**
Which architecture style would be suitable for the structure of my Library Reservation System?

**ChatGPT's response:**
ChatGPT explained that a layered architecture could be used to separate the presentation, API and security, business logic, and data responsibilities.

**My decision and actions:**
I chose Layered Architecture because it matched the structure of my system. I documented this decision in `adr/001-architecture-style.md`.

## 9. Correcting the Component Diagram

**My question:**
How can I improve the component diagram according to the teacher's comments about notation, connections, and the external service?

**ChatGPT's response:**
ChatGPT suggested reviewing the component relationships, making the labels clearer, and representing the external Email Provider separately from the internal system components.

**My decision and actions:**
I reviewed the Mermaid diagram and improved its layout and labels. I also marked the Email Provider as an external component using the `«external»` stereotype. I kept Mermaid as the diagram format and continued improving the existing diagram instead of changing the whole project to another notation.

## 10. Updating the Documentation

**My question:**
What should I update in the project documentation after correcting the diagram and the audit?

**ChatGPT's response:**
ChatGPT suggested checking that the README, audit, architecture decision, and defense notes describe the same final architecture.

**My decision and actions:**
I updated the README and checked the other documentation files. I also reviewed the defense notes so that they reflected the current project structure and the decisions I had made.

## 11. Final Review

**My question:**
How can I make a final check before submitting the laboratory work?

**ChatGPT's response:**
ChatGPT suggested checking the diagram, audit, traceability matrix, architecture decision, README, and defense notes together to make sure they were consistent.

**My decision and actions:**
I reviewed the project files and checked that the main documentation matched the final component diagram. I also checked the Git changes and commits related to the corrections.

## 12. My Own Work and Final Decisions

I was responsible for creating and updating the project files, checking the previous laboratory materials, editing the component diagram, and preparing the documentation.

I used ChatGPT to help me understand the teacher's comments, review possible problems, and consider different solutions.

I made the final decisions myself. I chose which suggestions to use and made the corresponding changes in the project.

The previous laboratory tasks remained unchanged. The corrections and additional explanations were made as part of Lab 5.
## 2026-12-14 — Component Diagram Conversion and Documentation Updates

### 1. Initial Problem

The teacher reviewed the Library Reservation System component diagram and identified several issues that needed to be addressed:

- The diagram used Mermaid flowchart notation instead of a proper UML Component Diagram.
- Provided and required interfaces were not represented clearly.
- System boundary ports and delegation connections needed improvement.
- The documentation still referred to Mermaid as the modeling notation.
- The diagram needed to show the communication between internal components and the external Email Provider more clearly.

### 2. Work Completed

**Step 1 — Reviewed the teacher's feedback**

I reviewed the teacher's comments and identified the changes required for the component diagram and project documentation.

**Step 2 — Converted the diagram to PlantUML**

- Created a new source file: `model/component-diagram.puml`.
- Recreated the architecture using PlantUML component notation.
- Preserved the four architectural layers: Presentation, API and Security, Business, and Data.
- Added the system components, including User Interface, API / Backend, Authentication and Authorization Service, Catalog Service, Reservation Service, Loan Service, Notification Service, Data Access Layer, and Library Database.
- Added interface representations and connections between components.
- Added HTTPS Input Port and SMTP Output Port.
- Connected the HTTPS Input Port to the API / Backend.
- Connected the Notification Service through the SMTP Output Port to the external Email Provider.

**Step 3 — Generated the diagram image**

- Used the PlantUML online editor to render the new diagram.
- Exported the result as `model/component-diagram.png`.
- Saved the generated image in the project's `model` directory.

**Step 4 — Updated project documentation**

Updated the following files:

- `spec.md` — clarified the modeling notation, interface notation, ports, delegation, and the fact that credential storage and role assignment are outside the scope of the current ER model.
- `README.md` — changed the modeling tool description from Mermaid to PlantUML and added the new source and image paths.
- `adr/001-architecture-style.md` — updated the diagram file references.
- `DEFENSE.md` — updated the explanation of diagram generation and verification.

**Step 5 — Checked the changes**

- Searched the repository for references to the old Mermaid diagram.
- Identified historical Mermaid references in the AI work log and preserved them as part of the previous work history.
- Added the changed documentation files, PlantUML source, and PNG image to Git staging.
- Ran `git diff --cached --check`; no whitespace errors were reported.

### 3. AI Assistance

ChatGPT was used as an assistant during this work to:

- Interpret the teacher's feedback.
- Help translate the requirements into PlantUML diagram changes.
- Suggest component, interface, and port connections.
- Help update the project documentation.
- Review the consistency of file references and the staged Git changes.

The user worked with the repository in VS Code and Git Bash, applied the proposed changes, generated the diagram image, and checked the resulting files and Git status.

### 4. Prompts and Interaction Summary

The following topics were discussed with ChatGPT during this work:

- Converting the existing Mermaid component diagram to PlantUML.
- Correcting the UML component diagram according to the teacher's comments.
- Adding provided and required interfaces and system boundary ports.
- Correcting the HTTPS and SMTP delegation connections.
- Updating the specification, README, ADR, and defense documentation.
- Checking for outdated references to the previous diagram format.

*Note: This section summarizes the topics discussed. It is not presented as a verbatim transcript of the original prompts.*
- "Help me correct the component audit according to the teacher's comments."
- Updated `DEFENSE.md` with the PlantUML diagram generation and verification process.

### 5. Current Result

The new PlantUML source and rendered PNG are present in the `model` directory. The related documentation has been updated and the changes have been staged in Git.

The commit and push of these changes have not yet been verified.