## Context Specification

### **Project Scope**

**Problem Description**

Itestra hosts various internal events to foster connection across its distributed workforce of over 160 employees across 15 European locations. However, informal networking often remains limited, with employees interacting only within familiar roles, locations, or project teams. Manual seating arrangements for events such as Exchange Days or Year-End Parties are time-consuming, inflexible, and consistently fail to achieve diverse interaction. Additionally, maintaining an overview of past matches and applying complex constraints—like avoiding repeated pairings or balancing affiliations—is unmanageable without technical support.

**Statement of Intent**

This project aims to develop an innovative event seating tool that automates optimal match generation based on configurable constraints. The system will support importing employee and event data, defining rules, and visualising seating plans through an intuitive interface. It will enhance employee engagement by promoting meaningful connections across roles, locations, and projects.

### Objectives and Goals

**Business Goals**

- Strengthen internal collaboration across locations, departments, and roles.
- Enhance employee engagement and satisfaction through more inclusive event experiences.
- Reduce manual effort and improve efficiency in event planning and execution.

**Usage Goals**

- Allow event organizers to import and manage employee and event data easily.
- Enable flexible configuration of matching rules tailored to each event's needs.
- Provide event organisers with clear visualisations of seating plans.

**System Goals**

- Ensure high usability through an intuitive user interface accessible to non-technical users.
- Guarantee reliable performance, regardless of participant number and seating constraints.
- Support maintainability, scalability, and data security to ensure long-term adaptability.

### Stakeholder Model

| **Stakeholder** | **Description** | **Interests** | **Additional Information** |
| --- | --- | --- | --- |
| **Event Organizers (Anne Zülke)** | Staff responsible for planning and executing internal events | Efficiently create diverse and engaging seating/pairing arrangements; save time | Primary users of the tool; provide input data and constraints. Ensures strategic alignment with company goals |
| **System Administrators (Stefan Haas)** | Maintains infrastructure and systems hosting the tool | Reliable, secure, and maintainable application integration | Handles deployment, access control, and updates |
| **Employees / Event Participants** | All Itestra employees participating in events | Meet new colleagues, engage in diverse conversations, and feel more connected | Indirect users; profiles and preferences are used by the system |

### Domain Model

| **Business Object** | **Description** |
| --- | --- |
| **Employee** | An employee of itestra. |
| **Event Organizer** | The employee of itestra responsible for planning an itestra event. |
| **System Administrator**  | The employee of itestra responsible for maintaining and hosting the system. |
| **Event** | An event (e.g. Summer/Winter, End of year) that is being organised for itestra employees. |
| **Constraint** | Potential attributes that are used by matching algorithm and constrain its outputs. For example: only employees with families should be matched together. |
| **Matching Result** | The one to one matching of employee to a specific seat of a table of a event. |
| **Table / Seat** | The tables and seats available at itestra events. One table has a limited amount of seats associated to it.
 |

### System Vision
![未命名绘图 drawio_(1)](https://github.com/user-attachments/assets/371df040-976a-4d27-aac1-2d0c7b7deff4)

---

## Functional Requirements

### Usage Model (OLD)

The purpose of this system is to facilitate employee matching at company events to improve connections within staff, help connect employees who do not know one another, and enable exchange between different roles, locations, etc..

- **User Story 1: Create New Event /**  **Edit Event Information**
    
    As an Event Organizer, I want to create, view, update, and delete records for events, employees, rooms, and tables, so that the data used for matching is current and accurate.
    
    **Acceptance Criteria:**
    
    - Input maximum event participants, event location, event date, and event type
    - Provide CRUD (Create, Read, Update, Delete) functionalities for events, employees, rooms, and tables
    - Changes made to these entities are reflected immediately for event planning.
    
- **User Story 2: Import / Input Event Data**
    
    As an Event Organizer, I want to import / input event participants data (with extendable parameters) and import a table distribution information. Additionally, a room / seating plan document can be uploaded as a reference for the event.
    **Acceptance Criteria:**
    
    - The system allows the import / input of event participants, including attributes such as affiliation, project, gender and location
    - The system allows import of room data, including table details and capacities.
    - The system supports importing data from common file formats (e.g., CSV, Excel).
    - Imported data can be reviewed and validated within the system.

- **User Story 3: Define Matching Constraints**
    
    As an Event Organizer, I want to add and manage a variety of constraints for the matching algorithm, so that the generated matches align with the specific goals and rules of each event.
    
    - The system can aim to minimize pairs of individuals who share the same (previous) location.
    - The system can aim to maximize the difference in affiliation among matched individuals or distribute affiliations across tables.
    - The system can aim to minimize pairs from the same project or distribute different projects across tables.
    - The system can aim to minimize participant movement between rounds.
    - The system can optimize to minimize empty seats at each table.
    - The system allows defining that families or partners should be seated together.
    - The system can aim to maximize different (previous) locations per table.
    - The system can distribute participants by gender at tables or in matches.
    - The system can accommodate constraints for exact seating arrangements at long tables.
    - Defined constraints can be activated or deactivated for different matching runs.
    
- **User Story 4: Generate Employee Matches**
    
    As an Event Organizer, I want the system to use an algorithm (e.g., SAT Solver ) to generate optimal employee matches or seating plans based on the provided data and active constraints, so that networking is effectively facilitated.
    
    - The system executes a matching algorithm to produce a set of pairs or table assignments.
    - The algorithm adheres to all mandatory (hard) constraints defined by the Event Organizer.
    - The algorithm attempts to optimize the solution based on preferential (soft) constraints.
    - The Event Organizer can review the generated matches/seating plan before finalizing.
    - The system provides feedback if no solution can be found that satisfies all hard constraints.
    
- **User Story 5: Track Match History**
    
    As an Event Organizer, I want the system to keep track of past matches from previous events or rounds, so that this information can be used as a constraint to ensure new connections are made in subsequent events.
    
    - The system stores a history of who has been matched with whom in past events or rounds.
    - The Event Organizer can view past matching data if needed.
    


### EPIC: Past Events Management

**Description:**
As an **Event Organizer**, I want the system to **track and manage historical match data** across events and rounds, so that participants can be paired with new people — improving networking opportunities and avoiding repeat connections.

---

#### User Story 1: Store Match History

**As a** system,
**I want to** automatically store who has been matched with whom in each event and round,
**so that** historical match data is available for future pairing decisions.

**Acceptance Criteria:**

* The system stores match data after each round/event.
* Match data includes participant IDs and event/round timestamps.

---

#### User Story 2: View Match History

**As an** Event Organizer,
**I want to** view historical match data for any past event,
**so that** I can analyze patterns or verify past connections.

**Acceptance Criteria:**

* A dashboard or report lists matches by event and round.
* Matches can be filtered by participant or event.

---

#### User Story 3: Prevent Repeat Matches

**As an** Event Organizer,
**I want** the matching algorithm to avoid pairing people who have met in past events,
**so that** new connections are prioritized.

**Acceptance Criteria:**

* The matching logic references stored match history.
* Repeat pairings are only allowed if no alternative matches exist.

---

#### User Story 4: Export Match History

**As an** Event Organizer,
**I want to** export match history to a file (e.g., CSV or Excel),
**so that** I can share or archive the data externally.

**Acceptance Criteria:**

* Export includes participant names, event/round details, and match timestamps.
* Export is downloadable from the admin interface.

---

#### User Story 5: Delete or Anonymize Old Match Data

**As an** Event Manager/System Administrator,
**I want to** delete or anonymize old match history after a certain period,
**so that** we comply with data retention policies and privacy requirements.

**Acceptance Criteria:**

* A setting allows configuration of data retention duration.
* Data is either purged or anonymized after expiration.


### **Data Model**

![UMLClassDiagram](https://github.com/user-attachments/assets/86983eee-d1e1-4575-9c97-60ffdf9be4b8)

---

## Non-Functional Requirements

### **Quality Requirements**

| **ID** | **Description** |
| --- | --- |
| **QR01** | The system must generate seating or pairing matches within 30 minutes for events with up to 500 participants to ensure timely usability. |
| **QR02** | UI interactions (e.g., saving constraints, loading data) must respond within 200 milliseconds to support a smooth user experience. |
| **QR03** | In the event of data corruption or invalid input, the system should trigger a fail-safe mechanism to preserve system integrity. |
| **QR04** | The system should follow a modular architecture to allow future enhancements, such as new constraint types, without major redesign. |
| **QR05** | The UI must be intuitive enough for non-technical users (e.g., HR staff) to configure events and manage data without training. |
| **QR06** | The UI and documentation must be written in english to be understandable to all stakeholders. |

### System Constraints

| **ID** | **Description** |
| --- | --- |
| **SC01** | The system must adhere to the General Data Protection Regulation (GDPR) when processing personal employee data. |
| **SC02** | All data transmissions and storage operations must utilise secure protocols and standards, including HTTPS and 256-bit encryption. |

### Deployment Requirements

| **ID** | **Description** |
| --- | --- |
| **DR01** | The system must be deployable on itestra’s on-premises server infrastructure. Deployment should be executable via a docker-compose project to ensure a consistent and containerised setup. |

### Risk List

| **ID** | **Description** | **Impact** |
| --- | --- | --- |
| **RL01** | The matching algorithm may fail to meet performance expectations, resulting in excessive computation times. | Degraded user experience and reduced usability of the platform. |
| **RL02** | The user interface may not adequately visualise seating plans or provide sufficient interactivity. | Limited usability and reduced clarity regarding the spatial arrangement of participants. |
| **RL03** | Misalignment within the project team regarding system requirements and objectives. | Increased coordination overhead and potential rework due to inconsistent implementation approaches. |
| RL04 | Users misconfigure constraints due to unclear UI | Algorithm failure or poor quality seating outcomes |
