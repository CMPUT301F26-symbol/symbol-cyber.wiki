# CRC Cards - Object-Oriented Analysis

The current UML class diagram is maintained separately in [UML Class Diagrams](UML).

[Home](https://github.com/CMPUT301F26-symbol/symbol-cyber/wiki)

## 1. Overview

This page contains the Class-Responsibility-Collaborator (CRC) cards for our CMPUT 301 project.

Each card includes:

- **Class Name:** The name of the class.
- **Responsibilities:** The actions the class performs.
- **Collaborators:** Other classes it interacts with.
- **Parent Class:** The class it inherits from, if applicable.
- **Related User Stories:** The user stories supported by the class.

## 2. CRC Cards

<img width="817" height="418" alt="Screenshot 2026-11-30 at 12 09 16 PM" src="https://github.com/user-attachments/assets/10941918-2b57-43df-af1f-8d73cb93b369" />

<img width="817" height="418" alt="Screenshot 2026-11-30 at 12 09 43 PM" src="https://github.com/user-attachments/assets/8a521a27-d61a-4352-9e0c-e1067138e17a" />

<img width="817" height="418" alt="Screenshot 2026-11-30 at 12 10 05 PM" src="https://github.com/user-attachments/assets/44337a65-a8ad-4075-bab9-6d5308bb3aaa" />

<img width="817" height="418" alt="Screenshot 2026-11-30 at 12 10 35 PM" src="https://github.com/user-attachments/assets/38736426-8522-41ab-b182-03391f907f7f" />

<img width="767" height="395" alt="Screenshot 2026-10-18 at 10 45 50 PM" src="https://github.com/user-attachments/assets/a4cd6b7f-facf-400f-bad4-db6fe239f1b0" />

<img width="857" height="448" alt="Screenshot 2026-10-27 at 3 58 19 PM" src="https://github.com/user-attachments/assets/018681fe-ef53-4873-b85a-2781cd1c390c" />

<img width="767" height="395" alt="Screenshot 2026-10-18 at 10 46 49 PM" src="https://github.com/user-attachments/assets/2bd016ab-21ee-4ddd-b0de-49a8e3832794" />

<img width="767" height="395" alt="Screenshot 2026-10-18 at 10 47 11 PM" src="https://github.com/user-attachments/assets/1e969111-90df-4246-bb36-56b71c35de17" />

<img width="767" height="395" alt="Screenshot 2026-10-18 at 10 47 37 PM" src="https://github.com/user-attachments/assets/c1f4e4ac-45b1-45f5-9282-5b8b4cfe81a9" />

<img width="838" height="428" alt="Screenshot 2026-10-20 at 3 24 29 PM" src="https://github.com/user-attachments/assets/d7392913-7d18-4d8d-9910-27be9c12e34f" />

<img width="817" height="418" alt="Screenshot 2026-11-30 at 12 12 02 PM" src="https://github.com/user-attachments/assets/ef472dbe-3da9-4deb-a361-f6c5deb98b00" />

<img width="767" height="395" alt="Screenshot 2026-10-18 at 10 48 40 PM" src="https://github.com/user-attachments/assets/d0a3e76b-6efa-46a0-bdf5-a9159cb6b3da" />

<img width="838" height="428" alt="Screenshot 2026-10-20 at 3 25 03 PM" src="https://github.com/user-attachments/assets/b5d9c042-5392-4cda-aa80-e7ae6bad7147" />

<img width="767" height="395" alt="Screenshot 2026-10-18 at 10 49 20 PM" src="https://github.com/user-attachments/assets/789ca9f7-ba1d-47ae-aa64-cc0bd1fb5c51" />

<img width="767" height="395" alt="Screenshot 2026-10-18 at 10 49 36 PM" src="https://github.com/user-attachments/assets/0c0e5e93-54d2-4618-83b3-ffb285c31242" />


## 3. User Class Relationship 

In our code, the relationship between User and the other classes (Admin, Entrant, and campsiteOwner) follows a role based relationship. All 4 are separate classes, however User has a set of roles that holds Admin, Entrant, and campsiteOwner. Once a User is instantiated, it will get assigned a specific Role that will either be Admin, Entrant, or campsiteOwner. A special method is provided in the User class for when role is Admin and let's it have special permission to swap between roles


## 4. Team Responsibility

**Assigned Member:** Noor Alam

**Deliverable:** Object-Oriented Analysis (CRC Cards)

**Status:** Finished for now. Gonna wait for TA to check

**Last Updated:** October 18, 2026