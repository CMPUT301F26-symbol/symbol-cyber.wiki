# Product Backlog — Campsite Reservation System

CMPUT 301 (F26) · Team **symbol-cyber**

The authoritative backlog lives in **[GitHub Issues](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues)** — one issue per user story. This page mirrors them; each **US #** links to its issue.

## Current weekly record

See [November 2-8 sprint and November 3 lab review](Sprint-2026-11-02) for the updated team work split, November 6 GitHub evidence and confirmed meeting attendance. The owner/status rows below were updated on November 30, 2026 from GitHub Issues: **Owner** is the issue assignee and **Done** means the issue is closed. Each Done row links to its merged PR (or merge commit, for stories merged without a PR). At this update, 59 of 66 stories are Done and 7 are still Todo.

## Historical Sprint 1 progress

Historical sprint plan and ownership: [Sprint 1](Sprint-1). Status snapshot: October 27, 2026. **Todo** includes work awaiting a dependency; **In Progress** means active work; **Done** requires merged implementation and verified acceptance criteria. Every story was still open at that snapshot. T1/T4 are completed foundation tasks, not completed user stories. T7 covers research only for #9, #25, #61, and #77.

When a story is complete, close its GitHub issue, move its Project card to Done, and update its row here with a link to the merged PR and verification evidence. Future-sprint stories may remain unassigned.

## How we estimate

Story points compare stories against each other. Our scale:

| Points | Meaning |
|--------|---------|
| 1 | A very small tasks with no unknowns|
| 2 | A small task. Simple to implement using familiar tooks |
| 3 | A moderate task. Involves multiple steps or some complexity |
| 5 | A large tasks with multiple components and some unknowns |
| 8 | A very complex and large task. Has significant uncertainty or technology the team has not used before |

(Our current stories top out at 5.)

**Risk** reflects technical uncertainty, not effort:
- **High**: relies on a technology no one on the team has used yet, such as push notifications, QR scanning/generation, device-based identity, or the scheduled lottery draw.
- **Medium**: Requires Firestore data structures we have not designed yet.
- **Low**: a straightforward screen over data we already store.

## Labels used on issues

| Label | Meaning |
|-------|---------|
| `user story` | A product-backlog user story |
| `role: entrant` / `role: campsite owner` / `role: admin` | Which actor the story is for |
| `points: 1` … `points: 5` | Story points |
| `risk: low` / `risk: medium` / `risk: high` | Risk level |
| **Milestone: `Halfway (Part 3)`** | Planned for the Part 3 Halfway checkpoint (tracked as a milestone, shown as ✓ below) |

## Why these stories are in the halfway release

Part 3 (the Halfway checkpoint) requires roughly half the requirements working against a live Firestore connection. Our halfway set is the **shortest complete path through the core lottery flow**: a device-identified user registers a campsite, lists it in a lottery, other entrants find it (by search or by scanning its QR code), join the waiting list, the system draws winners, and winners are notified and can confirm or decline. Everything else — reservation history, CSV export, cancellations, ratings, messaging, and most admin moderation — comes after the checkpoint.

---

**Table legend:** **SP** = story points · **Risk** = L/M/H · **½** = in the [Halfway (Part 3)](https://github.com/CMPUT301F26-symbol/symbol-cyber/milestone/1) milestone (✓ = yes).

## Entrant (US 01)

| US # | Story | SP | Risk | ½ | Owner | Status |
|------|-------|----|------|---| --- | --- |
| [US 01.01.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/1) | As an entrant, I want to search for campsites. | 3 | M | ✓ | Amr (@awsolim) | Done ([5fe3b10](https://github.com/CMPUT301F26-symbol/symbol-cyber/commit/5fe3b10)) |
| [US 01.01.02](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/2) | As an entrant, I want to filter campsites by location, date, and number of guests. | 3 | M | ✓ | Unassigned | Done ([#119](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/119)) |
| [US 01.01.03](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/3) | As an entrant, I want to see a list of campsites based on my filters. | 2 | L | ✓ | Noor (@nooralam15) | Done ([df49341](https://github.com/CMPUT301F26-symbol/symbol-cyber/commit/df49341)) |
| [US 01.01.04](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/4) | As an entrant, I want to see campsite summary information (name, location, max occupancy, rating). | 2 | L | ✓ | Dean (@EazyDean) | Done ([ea925a5](https://github.com/CMPUT301F26-symbol/symbol-cyber/commit/ea925a5)) |
| [US 01.01.05](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/5) | As an entrant, I want to see details of a campsite. | 2 | L | ✓ | Aalok (@Mishra411) | Done ([#2483272](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/2483272)) |
| [US 01.01.06](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/6) | As an entrant, I want to join an active lottery from the campsite details screen. | 2 | M | ✓ | Abhishek (@AByte-voyager) | Done ([#101](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/101)) |
| [US 01.02.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/7) | As an entrant, I want to join the waiting list for a campsite lottery. | 3 | M | ✓ | Abhishek (@AByte-voyager) | Done ([#102](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/102)) |
| [US 01.02.02](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/8) | As an entrant, I want to leave the waiting list for a campsite lottery. | 2 | L | ✓ | Abhishek (@AByte-voyager) | Done ([#103](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/103)) |
| [US 01.03.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/9) | As an entrant, I want to receive a notification when I win the campsite lottery. | 3 | H | ✓ | Unassigned | Done ([#134](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/134)) |
| [US 01.03.02](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/10) | As an entrant, I want to receive a notification when I lose the campsite lottery. | 2 | M | – | Noor (@nooralam15) | Done ([#150](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/150)) |
| [US 01.04.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/11) | As an entrant, if I win the lottery, I want to see available dates I can reserve. | 3 | M | – | Abhishek (@AByte-voyager) | Done ([#156](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/156), [#168](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/168)) |
| [US 01.04.02](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/12) | As an entrant, if I win a multi-campsite lottery, I want to choose which campsite/dates to reserve. | 5 | H | – | Abhishek (@AByte-voyager) | Done ([#170](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/170)) |
| [US 01.04.03](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/13) | As an entrant, if I win the lottery, I want to decline a reservation. | 2 | M | – | Abhishek (@AByte-voyager) | Done ([#167](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/167)) |
| [US 01.05.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/14) | As an entrant, I want to receive confirmation of my campsite reservation. | 2 | L | – | Amr (@awsolim) | Todo |
| [US 01.05.02](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/15) | As an entrant, I want to receive reservation by notification or downloadable CSV. | 3 | M | – | Amr (@awsolim) | Todo |
| [US 01.06.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/16) | As an entrant, I want to view a list of my active reservations. | 2 | L | ✓ | Aalok (@Mishra411) | Done ([#109](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/109)) |
| [US 01.06.02](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/17) | As an entrant, I want to view a list of my past reservations. | 2 | L | – | Aalok (@Mishra411) | Done ([#152](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/152)) |
| [US 01.07.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/18) | As an entrant, I want to cancel my campsite reservation. | 2 | M | – | Abhishek (@AByte-voyager) | Done ([#165](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/165)) |
| [US 01.07.02](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/19) | As an entrant, I want confirmation of my cancellation by notification or downloadable CSV. | 2 | M | – | Amr (@awsolim) | Todo |
| [US 01.07.03](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/20) | As an entrant, I want to update my personal information (name, email, phone) on my profile. | 2 | L | ✓ | Amr (@awsolim) | Done ([#133](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/133)) |
| [US 01.08.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/21) | As an entrant, I want to delete my profile. | 2 | L | – | Amr (@awsolim) | Todo |
| [US 01.08.02](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/141) | As an entrant, I want to add, update, or remove my profile image. | 3 | M | – | Amr (@awsolim) | Todo |
| [US 01.09.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/22) | As an entrant, I want to be identified by my device, so I don't need a username/password. | 3 | H | ✓ | Amr (@awsolim) | Done ([#113](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/113), [#127](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/127), [#130](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/130), [#131](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/131)) |
| [US 01.10.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/23) | As an entrant, I want to opt out of receiving notifications. | 2 | L | – | Noor (@nooralam15) | Done ([#149](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/149)) |
| [US 01.11.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/24) | As an entrant, I want to see the app policy and guidelines. | 1 | L | – | Amr (@awsolim) | Todo |
| [US 01.12.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/25) | As an entrant, I want to view campsite details by scanning the promotional QR code. | 5 | H | ✓ | Unassigned | Done ([#121](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/121)) |
| [US 01.13.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/26) | As an entrant, I want to give a rating for a campsite. | 2 | M | – | Noor (@nooralam15) | Done ([#171](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/171)) |
| [US 01.13.02](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/142) | As an entrant, I want to post a review for a campsite. | 2 | M | – | Dean (@EazyDean) | Done ([#157](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/157)) |
| [US 01.14.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/143) | As an entrant, I want to message the campsite owner for a reservation that I have. | 5 | H | – | Aalok (@Mishra411) | Done ([#169](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/169)) |

## Campsite Owner (US 02)

| US # | Story | SP | Risk | ½ | Owner | Status |
|------|-------|----|------|---| --- | --- |
| [US 02.01.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/27) | As a campsite owner, I want to register my campsite with the app. | 3 | M | ✓ | Fahad (@Fahada-code) | Done ([#115](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/115)) |
| [US 02.01.02](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/28) | As a campsite owner, I want to provide campsite details (name, location, amenities, max occupancy, map location, optional image, tags). | 5 | M | ✓ | Fahad (@Fahada-code) | Done ([#114](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/114), [#116](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/116)) |
| [US 02.01.03](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/29) | As a campsite owner, I want to update details about my campsite. | 2 | L | – | Fahad (@Fahada-code) | Done ([#147](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/147)) |
| [US 02.01.04](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/30) | As a campsite owner, I want to view details of my campsite. | 1 | L | ✓ | Unassigned | Done ([52ccbea](https://github.com/CMPUT301F26-symbol/symbol-cyber/commit/52ccbea)) |
| [US 02.02.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/61) | As a campsite owner, I want the system to generate a unique QR code that links to the campsite details. | 5 | H | ✓ | Unassigned) | Done ([#120](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/120)) |
| [US 02.03.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/62) | As a campsite owner, I want to view a list of my campsites. | 2 | L | ✓ | Fahad (@Fahada-code) | Done ([#117](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/117)) |
| [US 02.04.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/63) | As a campsite owner, I want to list my campsite in a lottery for a certain period. | 3 | M | ✓ | Noor (@nooralam15) | Done ([#108](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/108), [#124](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/124)) |
| [US 02.04.02](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/64) | As a campsite owner, I want to list multiple campsites in a lottery for a certain period. | 5 | H | – | Noor (@nooralam15) | Done ([#151](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/151)) |
| [US 02.04.03](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/65) | As a campsite owner, I want to set a registration period. | 2 | L | ✓ | Noor (@nooralam15) | Done ([#108](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/108)) |
| [US 02.04.04](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/66) | As a campsite owner, I want to set a booking period. | 2 | L | ✓ | Noor (@nooralam15) | Done ([#108](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/108)) |
| [US 02.04.05](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/67) | As a campsite owner, I want to set the number of lottery winners. | 2 | M | ✓ | Noor (@nooralam15) | Done ([#108](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/108)) |
| [US 02.04.06](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/68) | As a campsite owner, I want to update my campsite lottery listing. | 3 | M | – | Noor (@nooralam15) | Done ([#155](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/155)) |
| [US 02.04.07](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/69) | As a campsite owner, I want to optionally set a capacity for my lottery waitlist. | 3 | M | ✓ | Noor (@nooralam15) | Done ([#108](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/108)) |
| [US 02.04.08](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/144) | As a campsite owner, I want to list multiple campsites with other campsite owners in a lottery for a certain period. | 5 | H | – | Fahad (@Fahada-code) | Done ([#160](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/160)) |
| [US 02.05.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/70) | As a campsite owner, I want the system to automatically draw winners after the registration period ends. | 5 | H | ✓ | Aalok (@Mishra411) | Done ([#107](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/107)) |
| [US 02.06.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/71) | As a campsite owner, I want to view the currently booked dates for my campsite. | 2 | L | ✓ | Aalok (@Mishra411) | Done ([#111](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/111)) |
| [US 02.07.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/72) | As a campsite owner, I want to view a list of active reservations. | 2 | L | ✓ | Aalok (@Mishra411) | Done ([#110](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/110)) |
| [US 02.07.02](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/73) | As a campsite owner, I want to view a list of past reservations. | 2 | L | – | Aalok (@Mishra411) | Done ([#153](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/153)) |
| [US 02.07.03](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/74) | As a campsite owner, I want to view a list of cancelled reservations. | 2 | L | – | Aalok (@Mishra411) | Done ([#163](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/163)) |
| [US 02.08.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/75) | As a campsite owner, I want to reject a reservation. | 3 | M | ✓ | Aalok (@Mishra411) | Done ([#112](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/112)) |
| [US 02.09.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/76) | As a campsite owner, I want to view a list of entrants who have joined the waitlist for my campsite lottery. | 2 | L | ✓ | Abhishek (@AByte-voyager) | Done ([#105](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/105)) |
| [US 02.10.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/77) | As a campsite owner, I want to send notifications to entrants who have joined the waitlist for my campsite lottery. | 5 | H | ✓ | Abhishek (@AByte-voyager) | Done ([#106](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/106)) |
| [US 02.10.02](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/78) | As a campsite owner, I want to view a list of all notifications I have sent. | 2 | L | – | Abhishek (@AByte-voyager) | Done ([#166](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/166)) |
| [US 02.11.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/79) | As a campsite owner, I want entrants to confirm that they have read the campsite rules and policies before confirming their reservation. | 2 | L | – | Aalok (@Mishra411) | Done ([#154](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/154)) |
| [US 02.12.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/80) | As a campsite owner, I want to message a user who is reserving my campsite. | 5 | H | – | Aalok (@Mishra411) | Done ([#164](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/164)) |

## Admin (US 03)

| US # | Story | SP | Risk | ½ | Owner | Status |
|------|-------|----|------|---| --- | --- |
| [US 03.01.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/81) | As an admin, I want to remove registered campsites. | 3 | M | ✓ | Fahad (@Fahada-code) | Done ([#125](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/125)) |
| [US 03.02.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/82) | As an admin, I want to remove profiles. | 3 | M | – | Dean (@EazyDean) | Done ([#122](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/122)) |
| [US 03.03.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/83) | As an admin, I want to remove images. | 2 | M | – | Dean (@EazyDean) | Done ([#157](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/157)) |
| [US 03.04.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/84) | As an admin, I want to browse campsites. | 2 | L | – | Fahad (@Fahada-code) | Done ([#126](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/126)) |
| [US 03.05.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/85) | As an admin, I want to browse profiles. | 2 | L | - | Fahad (@Fahada-code) | Done ([#132](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/132)) |
| [US 03.06.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/86) | As an admin, I want to browse uploaded images so I can remove them if necessary. | 3 | M | - | Fahad (@Fahada-code) | Done ([#148](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/148)) |
| [US 03.07.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/87) | As an admin, I want to remove campsite owners that violate app policy. | 5 | H | – | Dean (@EazyDean) | Done ([#157](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/157)) |
| [US 03.08.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/88) | As an admin, I want to review logs of all notifications. | 3 | M | – | Dean (@EazyDean) | Done ([#157](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/157)) |
| [US 03.09.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/145) | As an admin, I want to remove campsite ratings that violate app policy. | 2 | M | – | Fahad (@Fahada-code) | Done ([#158](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/158)) |
| [US 03.10.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/146) | As an admin, I want to remove campsite reviews that violate app policy. | 2 | M | – | Fahad (@Fahada-code) | Done ([#159](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/159)) |
| [US 03.11.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/89) | As an admin, I should be able to be a campsite owner and/or entrant with my admin profile. | 5 | H | – | Unassigned | Done ([#138](https://github.com/CMPUT301F26-symbol/symbol-cyber/pull/138)) |
| [US 03.12.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/90) | As an admin, I want to review logs of all messages from campsite owners to entrants who reserved their campsite. | 3 | M | – | Dean (@EazyDean) | Todo |

## Summary

| Actor | Stories | Points | Halfway (½) | Done |
|-------|---------|--------|-------------|------|
| Entrant (US 01) | 29 | 74 | 13 | 23 |
| Campsite Owner (US 02) | 25 | 75 | 16 | 25 |
| Admin (US 03) | 12 | 35 | 1 | 11 |
| **Total** | **66** | **184** | **30** | **59** |
