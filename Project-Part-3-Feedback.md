# Project Part 3 Feedback

This page records feedback on the Part 3 checkpoint build and the work to follow up on it. Weekly plans and lab reviews are recorded in [Sprint Planning and Reviews](Sprint-Planning-and-Reviews).

| Record | Detail |
| --- | --- |
| Checkpoint | Project Part 3 |
| Feedback source | Part 3 observations shared by Dean Elbery |
| Follow-up status | The table records checkpoint observations. Later fixes should be linked with the build or test evidence that verifies them. |

## Recorded feedback and follow-ups

| Feedback | Correction and evidence to collect | Suggested follow-up lead |
| --- | --- | --- |
| The UI needed more polish. | Review the main entrant, owner, and admin screens for consistent labels, layout, and navigation. Walk through the updated screens on an emulator. | UI and feature contributors |
| Reservation flows were unreliable. | Reproduce the failing paths and verify that the app shows the correct reservation status after each action and after reopening the app. Record the scenarios that pass. | Reservation flow owners |
| Firebase behavior was unreliable. | Trace how affected features save and load data. Check that both sides use the same Firestore paths and fields, then verify that changes persist and appear on the appropriate screens. | Firebase and affected feature owners |
| Some GitHub stories were closed before the work was complete. | Compare closed stories with their acceptance criteria. Reopen stories with missing behavior and attach the merged PR and test or demo evidence when the criteria pass. | Story owners |
| The checkpoint build lacked a sign-in flow. | Implement the planned device-based entry flow and verify that first-time users can set up a profile and returning users reach the correct profile. See the [sign-in mockup](UI-Mockups#e00-sign-in). | Identity and profile owners |
| Some branches had merge conflicts. | Resolve the conflicts against the current `main` branch with the affected contributors. Build and run the affected flows after resolving them. | Contributors on the affected branches |
