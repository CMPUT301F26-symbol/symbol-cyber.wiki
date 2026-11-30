# CMPUT 301 - Symbol

Welcome to our team project wiki. This wiki contains the planning and design deliverables for our CMPUT 301 project Symbol

**Part 3 checkpoint:** November 6, 2026, at 5:00 PM (America/Edmonton)

**Latest sprint record:** [November 24](Sprint-2026-11-24) - TA demo, outstanding issues, and plans to finish stories, UML, and documentation.

**Historical Sprint 1 lab review:** October 27, 2026

**Repository:** [symbol-cyber](https://github.com/CMPUT301F26-symbol/symbol-cyber.git)
**GitHub Project board:** [Symbol Project](https://github.com/orgs/CMPUT301F26-symbol/projects/2/views/1)

## 1. Wiki Navigation

### Weekly sprint planning

- [Sprint Planning and Reviews](Sprint-Planning-and-Reviews) - weekly plans, story owners and lab review records.
- [November 24 sprint](Sprint-2026-11-24) - TA demo, reservation and QR code issues, and planned deadlines.
- [November 17 sprint](Sprint-2026-11-17) - team meeting, story assignments, and the three-story minimum.
- [November 2-8 sprint and November 3 review](Sprint-2026-11-02) - weekly plan and lab progress check.
- [Sprint 1](Sprint-1) - historical October 27 story scope and demo checks.

### Project-part feedback and deliverables

- [Project Part 2 Feedback](Project-Part-2-Feedback) - recorded TA feedback, corrections, owners and outstanding follow-ups.
- [Project Part 3 Feedback](Project-Part-3-Feedback) - checkpoint observations and follow-up actions.

- [[Product-Backlog|Product Backlog]] - GitHub Issues for user stories, acceptance criteria, estimates, risks, and halfway checkpoint planning.
- | [[UI Mockups]] · [[Storyboards]] · [[US to Screen Traceability]] |  - Annotated screen designs, labelled transitions, and user flows.
- [[CRC-Cards|CRC Cards]] - Domain classes, responsibilities, collaborators, and user story coverage.
- [UML Class Diagrams](UML) - the current team-provided diagram, with earlier implementation views retained below.
- [[Tool-Use|Tool Use]] - Repository organization, GitHub workflow, and contribution tracking.

## 2. Team Members and Responsibilities

| Team Member | Assigned Responsibility | Work Owned |
| --- | --- | --- |
| Fahad Khan | Product Backlog | Issues, Project board, backlog wiki summary. Set up Firebase and documented the Firestore data model. Built the campsite owner features for registering, describing, editing and listing campsites, plus shared lotteries between owners. Built admin tools for browsing campsites, profiles and images, and for removing campsites, ratings and reviews. |
| Amr Soliman | Product Backlog | Issues, Project board, backlog wiki summary. Built device-based identity so users don't need a password, the editable user profile and switching between entrant, owner and admin modes. Connected the first campsite registration and browsing screens to Firestore. Built lottery winner and non-winner notifications and the notification opt-out. |
| Aalok Mishra | UI Mockups and Storyboards | Screen mockups, flows, labelled transitions, PNGs in wiki. Kept the mockups, storyboards and user story to screen traceability up to date as new stories were added. Built the navigation shell and accessibility mode. Built the automatic lottery draw, reservation lists for entrants and owners (active, past and cancelled), booked dates, rejecting reservations, the campsite rules check before reserving, and messaging between owners and entrants. |
| Abhishek Mishra | UI Mockups and Storyboards | Screen mockups, flows, labelled transitions, PNGs in wiki. Set up the Android project skeleton. Built joining and leaving lottery waiting lists, the owner's waiting list view and notifications to waitlisted entrants, and the owner's sent notification history. Built the winner's reservation flow (choosing dates and campsites, or declining) and cancelling a reservation. |
| Noor Alam | CRC Cards | Domain-class CRC cards and consistency checks. Created the first model classes and updated the UML. Built lottery creation for owners (registration and booking periods, number of winners, waitlist capacity), lotteries with multiple campsites and editing a lottery. Built entrant campsite ratings. |
| Dean Elbery | Wiki Structure and Tool Use | Wiki home and navigation, README, `.gitignore`, contribution and issue checks. Recorded sprint planning, reviews and Part 2 feedback, and set up the UML page. Built campsite search, filters, summary cards and details, owner campsite details, and QR code generation and scanning. Built entrant reviews and admin tools for removing profiles, images and campsite owners, plus notification and message logs. |

All team members are expected to review one another's work and make their own contributions visible in GitHub.

## 3. Deliverable Requirements

### 3.1 Product Backlog

**Owners:** Fahad Khan and Amr Soliman

- Create one GitHub Issue for each required user story.
- Include the story number, original description, explanation in your own words, acceptance criteria, story points, and risk level.
- Mark stories planned for the halfway checkpoint (Part 3, November 6).
- Put every issue on the GitHub Project board.
- Provide a wiki summary listing each story's number, points, risk, and halfway status.

### 3.2 UI Mockups and Storyboards

**Owners:** Aalok Mishra and Abhishek Mishra

- Create mockups of the main screens and major dialogs.
- Label screens with the user story numbers they cover.
- Label **every storyboard transition arrow** with the action that causes it.
- Cover the main flows for entrants, campsite owners, and administrators.
- Embed mockups and storyboards directly in the wiki as PNG images, not external design links.
- Provide a user-story-to-screen mapping.

### 3.3 CRC Cards

**Owner:** Noor Alam

- Create one card for each important anticipated domain class.
- State its class name, responsibilities, collaborators, and parent class where applicable.
- Describe class actions rather than just listing fields.
- Check collaborator relationships for consistency.
- Ensure every user story is supported by at least one class.

See [[CRC-Cards|CRC Cards]] for the working template and cards. See [UML Class Diagrams](UML) for the separate implementation diagrams.

### 3.4 Wiki Structure and Tool Use

**Owner:** Dean Elbery

- Maintain this home page and navigation links to all four deliverables.
- Check the README and `.gitignore`.
- Verify every member has commits or wiki edits under their **own** GitHub account.
- Verify every member has at least one assigned issue on the GitHub Project board and keeps its status updated.
- Ensure the README discloses AI tool use and an approximate amount **if AI was used**.
- Confirm shared branches are not force-pushed or rebased.

## 4. Team Progress

Update these entries as the team finishes its work; they are placeholders, not verified statuses.

| Deliverable | Owner(s) | Status |
| --- | --- | --- |
| Product Backlog | Fahad, Amr | **Completed - Final Review**: All 66 product backlog issues have been created and reviewed to ensure they include the required information. The Product Backlog wiki page has been updated to mirror all 66 stories, with each completed story linked to its merged PR, and the summary totals have been verified. |
| UI Mockups and Storyboards | Aalok, Abhishek | **Completed:** 28 annotated mockups (E00–E13, O01–O09, A01–A05), 4 storyboards (S1–S4) with labelled transitions, and a user story to screen traceability table covering all 66 stories. Updated per TA feedback (E00 device sign-in only, price and refund removed, names matched to CRC classes). |
| CRC Cards | Noor | Completely finished the CRC cards and fixed up the loose ends |
| Wiki Structure and Tool Use | Dean | **Completed - Final Review:** The GitHub Wiki structure and Tool Use documentation have been completed. The wiki home page has been organized with links to all four project deliverables, and the README has been updated to include team responsibilities, collaboration guidelines, important deadlines, and AI tool usage disclosures. All six team members have been assigned at least one GitHub Issue. |

## 5. Important Dates

| Event | Deadline |
| --- | --- |
| In-lab team meeting | October 13 or 14, 2026 (regular lab section) |
| Project Part 2 submission | **October 20, 2026, 5:00 PM** |
| Individual peer review on Canvas | **October 21, 2026, 5:00 PM** |

All final Part 2 materials must be in the team GitHub repository and wiki by the submission deadline.

## 6. Collaboration Guidelines

- Each person commits or edits the wiki from their own GitHub account.
- Each member has at least one assigned GitHub Issue with an up-to-date board status.
- Do not rebase or force-push shared branches.
- Keep user story IDs consistent across the backlog, UI designs, and CRC cards.
- Check that all four deliverable pages and embedded images render correctly in the wiki.

## 7. Sprint Planning and Reviews

The [Sprint Planning and Reviews](Sprint-Planning-and-Reviews) index links the [November 24 TA demo](Sprint-2026-11-24), the [November 17 planning meeting](Sprint-2026-11-17), the [November 2-8 plan and November 3 progress check](Sprint-2026-11-02), and the [October 27 snapshot](Sprint-1). Dean coordinates the records, and each story owner supplies progress and evidence.

## 8. Project Part 2 Feedback

[Project Part 2 Feedback](Project-Part-2-Feedback) records the October 20 feedback and the corrections/evidence recorded October 27, with named owners and outstanding follow-ups. It is separate from weekly sprint planning. Moving the record does not imply a new TA review or that later corrections existed before the Part 2 deadline.

---

*Wiki structure and tool-use coordination: Dean Elbery.*
