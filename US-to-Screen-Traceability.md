# User Story to Screen Traceability

Every user story is shown on at least one mockup and one storyboard. Mockup ids (E00-E14, O01-O10, A01-A07, plus the Part 4 screens E05b, E09b, E12b and A01b) are on [UI Mockups](UI-Mockups); storyboards are on [Storyboards](Storyboards): S1 Entrant, S2 Profile and roles, S3 Campsite owner, S4 Admin.

| US | Story (short) | Mockups | Storyboards |
|---|---|---|---|
| 01.01.01 | Search campsites | E02 | S1 |
| 01.01.02 | Filter by location, date, guests | E02, E03 | S1 |
| 01.01.03 | Filtered campsite list | E02, E03 | S1 |
| 01.01.04 | Campsite summary info | E02 | S1 |
| 01.01.05 | Campsite details | E02, E05 | S1 |
| 01.01.06 | Join lottery from details | E02, E05 | S1 |
| 01.02.01 | Join waiting list | E05 | S1 |
| 01.02.02 | Leave waiting list | E05 | S1 |
| 01.03.01 | Win notification | E02, E06 | S1 |
| 01.03.02 | Lose notification | E06 | S1 |
| 01.04.01 | See available dates after winning | E07 | S1 |
| 01.04.02 | Choose campsite in multi-campsite lottery | E07 | S1 |
| 01.04.03 | Decline reservation | E07 | S1 |
| 01.05.01 | Reservation confirmation | E06, E07, E08 | S1 |
| 01.05.02 | Reservation by notification or CSV | E08, E09 | S1 |
| 01.06.01 | Active reservations | E02, E08, E09 | S1 |
| 01.06.02 | Past reservations | E09, E11 | S1 |
| 01.07.01 | Cancel reservation | E09, E10 | S1 |
| 01.07.02 | Cancellation confirmation / CSV | E06, E10 | S1 |
| 01.07.03 | Update profile | E01, E12 | S1, S2 |
| 01.08.01 | Delete profile | E12 | S2 |
| 01.08.02 | Add, update or remove profile image | E12b | S2 |
| 01.09.01 | Device identification | E00, E01, E12 | S1, S2 |
| 01.10.01 | Opt out of notifications | E06, E12 | S1, S2 |
| 01.11.01 | App policy and guidelines | E01, E12, E13 | S1, S2 |
| 01.12.01 | Scan QR code | E02, E04 | S1 |
| 01.13.01 | Rate campsite | E09, E11 | S1 |
| 01.13.02 | Post a review | E05b | S1 |
| 01.14.01 | Message the campsite owner | E09b, E14 | S1 |
| 02.01.01 | Register campsite | O01, O02 | S3 |
| 02.01.02 | Campsite details (name, location, amenities, map, image, tags) | O02 | S3 |
| 02.01.03 | Update campsite | O02, O03 | S3 |
| 02.01.04 | View campsite | O01, O03 | S3 |
| 02.02.01 | Generate unique QR code | E04, O03 | S1, S3 |
| 02.03.01 | List my campsites | O01 | S3 |
| 02.04.01 | List campsite in lottery | O03, O04 | S3 |
| 02.04.02 | Multi-campsite lottery | O04 | S3 |
| 02.04.03 | Registration period | O04 | S3 |
| 02.04.04 | Booking period | O04 | S3 |
| 02.04.05 | Number of winners | O04 | S3 |
| 02.04.06 | Update lottery | O04, O05 | S3 |
| 02.04.07 | Waiting list capacity | O04 | S3 |
| 02.04.08 | Share a lottery with other owners | O10 | S3 |
| 02.05.01 | Automatic draw | O04, O05 | S3 |
| 02.06.01 | View booked dates | O03 | S3 |
| 02.07.01 | Active reservations | O03, O06 | S3 |
| 02.07.02 | Past reservations | O06 | S3 |
| 02.07.03 | Cancelled reservations | O06, O08 | S3 |
| 02.08.01 | Reject reservation | E06, E09, O06, O08 | S1, S3 |
| 02.09.01 | View waiting list entrants | O05 | S3 |
| 02.10.01 | Notify waiting list | E06, O05, O07 | S1, S3 |
| 02.10.02 | View sent notifications | O05, O07 | S3 |
| 02.11.01 | Entrants confirm rules before reserving | E05, E07, O02 | S1, S3 |
| 02.12.01 | Message entrant | E06, O06, O09 | S1, S3 |
| 03.01.01 | Remove campsites | A01, A05 | S4 |
| 03.02.01 | Remove profiles | A02 | S4 |
| 03.03.01 | Remove images | A03 | S4 |
| 03.04.01 | Browse campsites | A01 | S4 |
| 03.05.01 | Browse profiles | A01, A02 | S4 |
| 03.06.01 | Browse images | A01, A03 | S4 |
| 03.07.01 | Remove policy-violating owners | A02 | S4 |
| 03.08.01 | Notification logs | A01, A04 | S4 |
| 03.09.01 | Remove policy-violating ratings | A01b, A06 | S4 |
| 03.10.01 | Remove policy-violating reviews | A01b, A07 | S4 |
| 03.11.01 | Admin can be owner/entrant | A01, E12, O01 | S2, S3, S4 |
| 03.12.01 | Message logs | A04, O09 | S3, S4 |

## Reverse view: what each screen covers

| Screen | Name | User stories |
|---|---|---|
| E00 | Sign In | 01.09.01 |
| E01 | Welcome (first launch) | 01.09.01, 01.07.03, 01.11.01 |
| E02 | Explore | 01.01.01, 01.01.02, 01.01.03, 01.01.04, 01.01.05, 01.01.06, 01.12.01, 01.06.01, 01.03.01 |
| E03 | Filter | 01.01.02, 01.01.03 |
| E04 | Scan QR | 01.12.01, 02.02.01 |
| E05 | Campsite Details | 01.01.05, 01.01.06, 01.02.01, 01.02.02, 02.11.01 |
| E05b | Campsite Details: Reviews | 01.13.02 |
| E06 | Notifications | 01.03.01, 01.03.02, 01.05.01, 01.07.02, 02.08.01, 02.10.01, 02.12.01, 01.10.01 |
| E07 | Book (winner) | 01.04.01, 01.04.02, 02.11.01, 01.05.01, 01.04.03 |
| E08 | Reservation Confirmed | 01.05.01, 01.05.02, 01.06.01 |
| E09 | My Reservations | 01.06.01, 01.06.02, 01.07.01, 01.05.02, 01.13.01, 02.08.01 |
| E09b | My Reservations: Message Owner | 01.14.01, 01.07.01, 01.06.02 |
| E10 | Cancel Reservation | 01.07.01, 01.07.02 |
| E11 | Rate Campsite | 01.06.02, 01.13.01 |
| E12 | Profile | 01.07.03, 01.09.01, 01.10.01, 03.11.01, 01.11.01, 01.08.01 |
| E12b | Profile: Profile Photo | 01.08.02 |
| E13 | App Policy | 01.11.01 |
| E14 | Message Owner | 01.14.01, 02.12.01 |
| O01 | My Campsites | 03.11.01, 02.03.01, 02.01.04, 02.01.01 |
| O02 | Register / Edit Campsite | 02.01.02, 02.11.01, 02.01.01, 02.01.03 |
| O03 | Owner Campsite Details | 02.01.04, 02.01.03, 02.02.01, 02.06.01, 02.04.01, 02.07.01 |
| O04 | Create / Edit Lottery | 02.04.01, 02.04.02, 02.04.03, 02.04.04, 02.04.05, 02.04.07, 02.05.01, 02.04.06 |
| O05 | Lottery Dashboard | 02.05.01, 02.09.01, 02.10.02, 02.10.01, 02.04.06 |
| O06 | Reservations | 02.07.01, 02.07.02, 02.07.03, 02.12.01, 02.08.01 |
| O07 | Notify Waiting List | 02.10.02, 02.10.01 |
| O08 | Reject Reservation | 02.08.01, 02.07.03 |
| O09 | Message Entrant | 02.12.01, 03.12.01 |
| O10 | Shared Lotteries | 02.04.08 |
| A01 | Admin: Campsites | 03.11.01, 03.04.01, 03.01.01, 03.05.01, 03.06.01, 03.08.01 |
| A01b | Admin: Campsites: Ratings and Reviews | 03.04.01, 03.09.01, 03.10.01, 03.01.01 |
| A02 | Admin: Profiles | 03.05.01, 03.02.01, 03.07.01 |
| A03 | Admin: Images | 03.06.01, 03.03.01 |
| A04 | Admin: Logs | 03.08.01, 03.12.01 |
| A05 | Admin: Remove Campsite | 03.01.01 |
| A06 | Admin: Campsite Ratings | 03.09.01 |
| A07 | Admin: Campsite Reviews | 03.10.01 |

**Stories with no screen: 0.**
