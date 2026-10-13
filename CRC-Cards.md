# CRC Cards - Object-Oriented Analysis

[[Home|Return to Wiki Home]]

## 1. Overview

This page contains the Class-Responsibility-Collaborator (CRC) cards for our CMPUT 301 project.

CRC cards identify the main classes in our application, their responsibilities, and how they interact with other classes.

Each card includes:

- **Class Name:** The name of the class.
- **Responsibilities:** The actions the class performs.
- **Collaborators:** Other classes it interacts with.
- **Parent Class:** The class it inherits from, if applicable.
- **Related User Stories:** The user stories supported by the class.

## 2. CRC Cards

**Important:** The cards below are draft examples. Noor should check all class names, responsibilities, collaborators, and user story references against the official project specification before submission.

<img width="859" height="439" alt="Screenshot 2026-10-13 at 5 23 57 PM" src="https://github.com/user-attachments/assets/b0a6a02b-0172-403c-95af-fbaee15eb8e0" />


<img width="859" height="439" alt="Screenshot 2026-10-13 at 5 24 25 PM" src="https://github.com/user-attachments/assets/ec7a3d8f-790c-4ee8-a45b-95813313397a" />

<img width="859" height="439" alt="Screenshot 2026-10-13 at 5 25 33 PM" src="https://github.com/user-attachments/assets/6a8aaa7f-63cb-494f-9d0a-dadba808bc82" />


### CRC Card 1: Entrant

**Class Name:** Entrant

**Parent Class:** None

| Responsibilities | Collaborators |
| --- | --- |
| Manage entrant profile information | |
| Join a campsite waiting list | WaitingList |
| Leave a campsite waiting list | WaitingList |
| Check waiting list participation | WaitingList |

**Related User Stories:** Add applicable user story numbers

### CRC Card 2: WaitingList

**Class Name:** WaitingList

**Parent Class:** None

| Responsibilities | Collaborators |
| --- | --- |
| Add entrants to a waiting list | Entrant |
| Remove entrants from a waiting list | Entrant |
| Maintain a list of interested entrants | Entrant |
| Provide eligible entrants for lottery selection | Lottery |

**Related User Stories:** Add applicable user story numbers

### CRC Card 3: Lottery

**Class Name:** Lottery

**Parent Class:** None

| Responsibilities | Collaborators |
| --- | --- |
| Perform random entrant selection | WaitingList |
| Determine selected entrants | WaitingList |
| Provide lottery selection results | WaitingList |

**Related User Stories:** Add applicable user story numbers

<!-- Add further CRC card sections here once the main domain classes have been identified. -->

## 3. User Story Coverage

The following table maps user stories to their supporting classes.

| User Story | Supporting Class(es) |
| --- | --- |
| Add US number | Add class name(s) |
| Add US number | Add class name(s) |
| Add US number | Add class name(s) |

All user stories from the project description must be represented by at least one class. Add more rows as needed.

## 4. Consistency Verification

Check the following before submission:

- [ ] Every important domain class has a CRC card.
- [ ] Each card specifies responsibilities and collaborators.
- [ ] Parent classes are identified where applicable.
- [ ] Responsibilities describe actions rather than attributes.
- [ ] Collaborator relationships are consistent across cards.
- [ ] Every user story is supported by at least one class.
- [ ] Class names and user story numbers agree with the Product Backlog and UI Mockups.

## 5. Team Responsibility

**Assigned Member:** Noor Alam

**Deliverable:** Object-Oriented Analysis (CRC Cards)

**Status:** Update status

**Last Updated:** Add date