# Product Backlog — Campsite Reservation System

CMPUT 301 (F26) · Team **symbol-cyber**

The authoritative backlog lives in **[GitHub Issues](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues)** — one issue per user story. This page mirrors them; each **US #** links to its issue.

## How we estimate

Story points compare stories against each other — **they are not hours**. Our scale:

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

| US # | Story | SP | Risk | ½ |
|------|-------|----|------|---|
| [US 01.01.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/1) | As an entrant, I want to search for campsites. | 3 | M | ✓ |
| [US 01.01.02](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/2) | As an entrant, I want to filter campsites by location, date, and number of guests. | 3 | M | ✓ |
| [US 01.01.03](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/3) | As an entrant, I want to see a list of campsites based on my filters. | 2 | L | ✓ |
| [US 01.01.04](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/4) | As an entrant, I want to see campsite summary information (name, location, max occupancy, rating). | 2 | L | ✓ |
| [US 01.01.05](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/5) | As an entrant, I want to see details of a campsite. | 2 | L | ✓ |
| [US 01.01.06](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/6) | As an entrant, I want to join an active lottery from the campsite details screen. | 2 | M | ✓ |
| [US 01.02.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/7) | As an entrant, I want to join the waiting list for a campsite lottery. | 3 | M | ✓ |
| [US 01.02.02](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/8) | As an entrant, I want to leave the waiting list for a campsite lottery. | 2 | L | ✓ |
| [US 01.03.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/9) | As an entrant, I want to receive a notification when I win the campsite lottery. | 3 | H | ✓ |
| [US 01.03.02](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/10) | As an entrant, I want to receive a notification when I lose the campsite lottery. | 2 | M | – |
| [US 01.04.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/11) | As an entrant, if I win the lottery, I want to see available dates I can reserve. | 3 | M | – |
| [US 01.04.02](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/12) | As an entrant, if I win a multi-campsite lottery, I want to choose which campsite/dates to reserve. | 5 | H | – |
| [US 01.04.03](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/13) | As an entrant, if I win the lottery, I want to decline a reservation. | 2 | M | – |
| [US 01.05.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/14) | As an entrant, I want to receive confirmation of my campsite reservation. | 2 | L | – |
| [US 01.05.02](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/15) | As an entrant, I want to receive reservation by notification or downloadable CSV. | 3 | M | – |
| [US 01.06.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/16) | As an entrant, I want to view a list of my active reservations. | 2 | L | ✓ |
| [US 01.06.02](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/17) | As an entrant, I want to view a list of my past reservations. | 2 | L | – |
| [US 01.07.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/18) | As an entrant, I want to cancel my campsite reservation. | 2 | M | – |
| [US 01.07.02](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/19) | As an entrant, I want confirmation of my cancellation by notification or downloadable CSV. | 2 | M | – |
| [US 01.07.03](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/20) | As an entrant, I want to update my personal information (name, email, phone) on my profile. | 2 | L | ✓ |
| [US 01.08.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/21) | As an entrant, I want to delete my profile. | 2 | L | – |
| [US 01.09.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/22) | As an entrant, I want to be identified by my device, so I don't need a username/password. | 3 | H | ✓ |
| [US 01.10.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/23) | As an entrant, I want to opt out of receiving notifications. | 2 | L | – |
| [US 01.11.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/24) | As an entrant, I want to see the app policy and guidelines. | 1 | L | – |
| [US 01.12.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/25) | As an entrant, I want to view campsite details by scanning the promotional QR code. | 5 | H | ✓ |
| [US 01.13.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/26) | As an entrant, I want to give a rating for a campsite. | 2 | M | – |

## Campsite Owner (US 02)

| US # | Story | SP | Risk | ½ |
|------|-------|----|------|---|
| [US 02.01.01](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/27) | As a campsite owner, I want to register my campsite with the app. | 3 | M | ✓ |
| [US 02.01.02](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/28) | As a campsite owner, I want to provide campsite details (name, location, amenities, max occupancy, map location, optional image, tags). | 5 | M | ✓ |
| [US 02.01.03](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/29) | As a campsite owner, I want to update details about my campsite. | 2 | L | – |
| [US 02.01.04](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues/30) | As a campsite owner, I want to view details of my campsite. | 1 | L | ✓ |

## Summary

| Actor | Stories | Points | Halfway (½) |
|-------|---------|--------|-------------|
| Entrant (US 01) | 26 | 64 | 13 |
| Campsite Owner (US 02) | 4 | 11 | 3 |
| **Total** | **30** | **75** | **16** |
