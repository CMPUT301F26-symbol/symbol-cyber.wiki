
# Firestore Data Model

## 1. Overview

Symbol Campsite stores all shared app data in Google Firebase Cloud Firestore, a NoSQL document database.

This page describes the collections and fields **as the app on `main` actually reads and writes them**. Every field below was taken from the Kotlin repositories and controllers, not from a plan. The class that owns each collection is listed so the code and this page can be checked against each other.

### Firebase Configuration

| Property | Value |
|---|---|
| Firebase Project | `symbol-campsite` |
| Database | Cloud Firestore |
| Edition | Standard |
| Database ID | `(default)` |
| Location | Toronto, Canada |
| Android Package | `com.example.code` |
| Firebase Plan | Spark |

### Identity

- Users are identified by their **device ID** (the Android ID from `rememberDeviceId()` in `DeviceId.kt`). There is no username or password.
- The device ID is the document ID in `users`, and it is the value stored in every `ownerId`, `entrantId`, `senderId` and `recipientId` field.
- `MainActivity` still signs in to Firebase Authentication anonymously. Administrator actions are only allowed when the signed-in account's ID token has the custom claim `admin: true` (`FirebaseAdminAuthorization`).
- Device IDs are not secret, so they should not be treated as secure credentials.

---

## 2. Collection Summary

| Collection path | Document ID | Kotlin model | Written / read by | Purpose |
|---|---|---|---|---|
| `users` | device ID | `User` | `FirestoreUserRepository`, `FirestoreAdminProfileRepository` | Profiles, roles, notification preference |
| `campsites` | auto ID | `Campsite` | `CampsiteController`, `FirestoreCampsiteRatingRepository` | Campsite details, owner, rating totals |
| `campsites/{campsiteId}/reviews` | reservation ID | `CampsiteReview` | `CampsiteReviewRepository` | Public reviews written by entrants after a stay |
| `lotteries` | auto ID | `Lottery`, `LotteryCampsite` | `FirestoreLotteryRepository`, `SharedLotteryRepository` | Lottery periods, winner count, status, included campsites |
| `lotteries/{lotteryId}/waitingList` | entrant device ID | `WaitingListEntry` | `FirestoreLotteryRepository` | Entrants who joined a lottery and their draw result |
| `reservations` | `{lotteryId}_{entrantId}` | `Reservation` | `FirestoreReservationRepository` | Bookings made by lottery winners |
| `ratings` | reservation ID | `Rating` | `FirestoreCampsiteRatingRepository`, `RatingController` | 1–5 star ratings, one per stay |
| `reviews` | — | `Review` | `ReviewController` (admin, read and delete only) | See [Known gaps](#9-known-gaps) |
| `notifications` | auto ID | `AppNotification` | `FirestoreNotificationRepository`, `FirestoreAdminLogs` | Lottery results and owner messages to waitlists |
| `messages` | auto ID | `Message` | `FirestoreMessageRepository` | Messages between an owner and an entrant about a reservation |
| `reservationMessages` | — | — | `FirestoreAdminLogs` (read only) | See [Known gaps](#9-known-gaps) |

The old `entrant` and `campsiteOwner` collections from the first version of this page are **no longer used** by the app. A user's roles are stored on their `users` document instead.

---

## 3. Users

**Path:** `users/{deviceId}` · **Model:** `User.kt` · **Repository:** `FirestoreUserRepository` (`data/UserRepository.kt`)

A profile is created the first time a device opens the app (`createUser`), with the `ENTRANT` role. The entrant can edit their name, email, phone and notification preference (`updateUser`).

| Field | Type | Description |
|---|---|---|
| `deviceId` | string | Same as the document ID |
| `name` | string | Display name |
| `email` | string | Email address |
| `phoneNumber` | string | Phone number |
| `profilePhotoUrl` | string or null | Optional profile image link |
| `notificationsEnabled` | boolean | `false` means the user opted out. Checked before any notification is saved for them |
| `roles` | array of strings | Any of `ENTRANT`, `CAMPSITE_OWNER`, `ADMIN` (the `UserRole` enum). Defaults to `ENTRANT` |
| `isActive` | boolean (optional) | Set to `false` when an admin removes the profile |
| `deletedAt` | timestamp (optional) | Server time the admin removed the profile |
| `ownerRevokedAt` | timestamp (optional) | Server time an admin removed the `CAMPSITE_OWNER` role |

A profile counts as removed when `isActive == false` or `deletedAt` is set. Removed profiles are hidden from the admin list and cannot sign back in, rate or review.

```json
{
  "deviceId": "owner-device-7f3a",
  "name": "Jordan Lee",
  "email": "jordan.lee@example.com",
  "phoneNumber": "780-555-0142",
  "profilePhotoUrl": null,
  "notificationsEnabled": true,
  "roles": ["ENTRANT", "CAMPSITE_OWNER"]
}
```

---

## 4. Campsites

**Path:** `campsites/{campsiteId}` · **Model:** `Campsite.kt` · **Controller:** `CampsiteController` (mapping in `CampsiteDocumentMapper.kt`)

| Field | Type | Description |
|---|---|---|
| `id` | string | Same as the document ID |
| `ownerId` | string | Owner's device ID |
| `name` | string | Campsite name |
| `location` | string | Readable location, for example `"Banff, AB"` |
| `description` | string | Description and amenities |
| `maxOccupancy` | int64 | Maximum number of guests |
| `latitude` | double | Map latitude, -90 to 90 |
| `longitude` | double | Map longitude, -180 to 180 |
| `imageUrl` | string or null | Optional promotional image link. An admin can clear it |
| `tags` | array of strings | Categories such as `"Lake"` |
| `price` | double or null | Optional price per night |
| `currency` | string or null | Currency of `price`, for example `"CAD"` |
| `rules` | string | Campsite rules a winner must accept before reserving |
| `cancellationPolicy` | string | Cancellation policy text |
| `rating` | double or null | Average star rating. Kept up to date by the rating repository |
| `ratingSum` | int64 | Sum of all scores in `ratings` for this campsite |
| `ratingCount` | int64 | Number of ratings for this campsite |

**Who writes what**

- Owner registers a campsite: `addCampsite` creates the document with an auto ID and saves every `Campsite` field.
- Owner edits a campsite: `updateCampsite` updates every field except `id`, `ownerId` and the rating fields.
- Admin removes a campsite: `removeCampsite` deletes the document.
- Admin removes an image: `removeCampsiteImage` sets `imageUrl` to null, in a transaction that checks the image has not changed.
- Entrant rates a stay, or an admin removes a rating: `ratingSum`, `ratingCount` and `rating` are recalculated in the same transaction.

**Older fields:** the mapper can still read early test documents that used a GeoPoint `location`, `amenities`, `maximumOccupancy`, `averageRating` or `pricePerNight`. New documents do not use them, and `averageRating` is deleted the next time a rating changes.

```json
{
  "id": "kX29fLq8",
  "ownerId": "owner-device-7f3a",
  "name": "Lake Louise Site 12",
  "location": "Banff, AB",
  "description": "Lakeside site with a fire pit and picnic table",
  "maxOccupancy": 6,
  "latitude": 51.4254,
  "longitude": -116.1773,
  "imageUrl": "https://example.com/lake-louise-12.jpg",
  "tags": ["Lake", "Family"],
  "price": 45.0,
  "currency": "CAD",
  "rules": "Quiet hours 10 pm to 7 am.",
  "cancellationPolicy": "Free cancellation up to 7 days before arrival.",
  "rating": 4.5,
  "ratingSum": 9,
  "ratingCount": 2
}
```

### 4.1 Campsite reviews (subcollection)

**Path:** `campsites/{campsiteId}/reviews/{reservationId}` · **Model:** `CampsiteReview.kt` · **Repository:** `CampsiteReviewRepository`

An entrant can post one review per completed stay. The repository checks in a transaction that the reservation belongs to the entrant, is for this campsite, is `ACTIVE` and has ended.

| Field | Type | Description |
|---|---|---|
| `authorName` | string | Entrant's name at the time of posting |
| `body` | string | Review text, 1 to 1000 characters |
| `createdAt` | timestamp | Server time the review was posted |

---

## 5. Lotteries

**Path:** `lotteries/{lotteryId}` · **Model:** `Lottery.kt` · **Repositories:** `FirestoreLotteryRepository`, `SharedLotteryRepository`

| Field | Type | Description |
|---|---|---|
| `campsiteId` | string | First (main) campsite in the lottery |
| `campsiteName` | string | Name of that campsite |
| `ownerId` | string | Device ID of the owner who created the lottery |
| `registrationStart` | int64 | Registration opens (epoch milliseconds) |
| `registrationEnd` | int64 | Registration closes; the draw runs after this |
| `bookingStart` | int64 | First day winners can book |
| `bookingEnd` | int64 | Last day winners can book |
| `winnerCount` | int64 | Number of winners to draw |
| `waitlistCapacity` | int64 (optional) | Maximum waiting list size. Missing means no limit |
| `waitingListCount` | int64 | Number of entrants on the waiting list, kept with `FieldValue.increment` |
| `status` | string | `OPEN` or `DRAWN` |
| `drawnAt` | int64 (optional) | When the draw ran |
| `campsites` | array of maps `{id, name}` | Every campsite in a multi-campsite lottery. Empty or missing for a single campsite |

**Multiple and shared campsites**

- An owner can include several of their own campsites when creating a lottery. Each one's ownership is checked in the create transaction.
- Other owners can add or remove **their own** campsites in a shared lottery (`SharedLotteryRepository`). Only `campsiteId`, `campsiteName` and `campsites` change; the dates and waiting list are left alone. Changes are locked once entrants have joined or registration has closed.
- When the creator edits the lottery, campsites added by other owners are kept.

```json
{
  "campsiteId": "kX29fLq8",
  "campsiteName": "Lake Louise Site 12",
  "ownerId": "owner-device-7f3a",
  "registrationStart": 1767225600000,
  "registrationEnd": 1767830400000,
  "bookingStart": 1782864000000,
  "bookingEnd": 1785456000000,
  "winnerCount": 2,
  "waitlistCapacity": 20,
  "waitingListCount": 5,
  "status": "OPEN",
  "campsites": [
    { "id": "kX29fLq8", "name": "Lake Louise Site 12" },
    { "id": "pQ71mZr3", "name": "Two Jack Lakeside 4" }
  ]
}
```

### 5.1 Waiting list (subcollection)

**Path:** `lotteries/{lotteryId}/waitingList/{entrantId}` · **Model:** `WaitingListEntry.kt`

Using the entrant's device ID as the document ID stops anyone joining the same lottery twice.

| Field | Type | Description |
|---|---|---|
| `entrantName` | string | Entrant's name when they joined |
| `joinedAt` | int64 | When they joined (epoch milliseconds) |
| `status` | string | `WAITING`, then `WON` or `NOT_SELECTED` after the draw |

The automatic draw (`completeDraw`) sets the lottery to `DRAWN` and updates every entry's status in one transaction, so a draw cannot run twice.

---

## 6. Reservations

**Path:** `reservations/{lotteryId}_{entrantId}` · **Model:** `Reservation.kt` · **Repository:** `FirestoreReservationRepository`

The document ID is built from the lottery and the winner, so each winner can only hold one reservation per lottery.

| Field | Type | Description |
|---|---|---|
| `lotteryId` | string | Lottery the entrant won |
| `campsiteId` | string | Reserved campsite |
| `campsiteName` | string | Name of that campsite |
| `entrantId` | string | Entrant's device ID |
| `entrantName` | string | Entrant's name |
| `ownerId` | string | Campsite owner's device ID |
| `startDate` | int64 | First night (epoch milliseconds) |
| `endDate` | int64 | Last day of the stay |
| `status` | string | `ACTIVE`, `REJECTED` or `CANCELLED` |
| `rejectionReason` | string | Owner's reason when `REJECTED` |
| `createdAt` | int64 | When the reservation was made |
| `rulesAccepted` | boolean | The entrant confirmed the campsite rules and policies |

Past reservations are `ACTIVE` reservations whose `endDate` has passed. They are worked out in the app, not stored as a separate status.

---

## 7. Ratings

**Path:** `ratings/{reservationId}` · **Model:** `Rating.kt` · **Repository:** `FirestoreCampsiteRatingRepository`; admin list in `RatingController`

An entrant can give one rating per completed stay, and can change it later. The document ID is the reservation ID, so a stay can never be rated twice.

| Field | Type | Description |
|---|---|---|
| `entrantId` | string | Entrant's device ID |
| `campsiteId` | string | Rated campsite |
| `reservationId` | string | The stay being rated |
| `score` | int64 | 1 to 5 stars |

Saving or removing a rating updates `ratingSum`, `ratingCount` and `rating` on the campsite in the **same transaction**, so the average shown on the campsite always matches the `ratings` collection. An admin can remove a rating that breaks app policy.

---

## 8. Notifications and Messages

### 8.1 Notifications

**Path:** `notifications/{notificationId}` · **Model:** `AppNotification.kt` · **Repository:** `FirestoreNotificationRepository`

| Field | Type | Description |
|---|---|---|
| `id` | string | Same as the document ID |
| `recipientId` | string | Entrant's device ID |
| `senderId` | string | Owner's device ID, or empty for system messages |
| `lotteryId` | string | Related lottery |
| `campsiteName` | string | Related campsite |
| `type` | string | `WAITLIST_MESSAGE`, `LOTTERY_WON` or `LOTTERY_NOT_SELECTED` |
| `title` | string | Short title |
| `message` | string | Body text |
| `createdAt` | int64 | When it was sent |

Before saving, the repository checks the recipient's `notificationsEnabled`. Nothing is saved for users who opted out. Owners see their sent notifications by `senderId`, and admins read the whole collection as a log.

### 8.2 Messages

**Path:** `messages/{messageId}` · **Model:** `Message.kt` · **Repository:** `FirestoreMessageRepository`

| Field | Type | Description |
|---|---|---|
| `reservationId` | string | Reservation the conversation is about |
| `campsiteName` | string | Campsite name |
| `senderId` | string | Sender's device ID |
| `senderName` | string | Sender's name |
| `recipientId` | string | Recipient's device ID |
| `fromOwner` | boolean | `true` when the owner sent it |
| `text` | string | Message text |
| `sentAt` | int64 | When it was sent |

A conversation is loaded with `whereEqualTo("reservationId", …)`.

---

## 9. Known Gaps

These were found while checking this page against the code on `main` (November 30, 2026) and still need to be fixed in the code.

| Gap | Effect |
|---|---|
| Entrant reviews are saved to `campsites/{campsiteId}/reviews` with `authorName` / `body` / `createdAt`. The admin review screen (`ReviewController`) reads a top-level `reviews` collection with `entrantId` / `campsiteId` / `text`, which nothing writes. | The admin cannot see or remove reviews entrants actually post. |
| Reservation messages are saved to `messages` with `senderId` / `recipientId` / `text` / `sentAt`. The admin message log (`FirestoreAdminLogs.reservationMessages`) reads a `reservationMessages` collection with `ownerId` / `entrantId` / `message` / `createdAt`, which nothing writes. | The admin message log is always empty. |
| Removing a profile overwrites the `users` document with only `deviceId`, `isActive` and `deletedAt`. | The removed user's name, email and roles are cleared (works as a soft delete, but the data is gone). |
| Removing a campsite does not remove its lotteries, reservations, ratings or reviews. | Those documents stay in Firestore and point at a missing campsite. |
| There are no Firestore Security Rules in the repository. | Access checks happen in the app only. |

---

## 10. Collection Relationships

Firestore has no foreign keys. Documents point to each other through stored IDs, and the app keeps them consistent, mostly inside transactions.

```
users/{deviceId}
  ▲  ▲  ▲
  │  │  └── campsites.ownerId, lotteries.ownerId, reservations.ownerId
  │  └───── waitingList doc ID, reservations.entrantId, ratings.entrantId
  └──────── notifications.recipientId / senderId, messages.senderId / recipientId

campsites/{campsiteId}
  ├── reviews/{reservationId}
  ▲
  └── lotteries.campsiteId and lotteries.campsites[].id,
      reservations.campsiteId, ratings.campsiteId

lotteries/{lotteryId}
  ├── waitingList/{entrantId}
  ▲
  └── reservations.lotteryId, notifications.lotteryId

reservations/{lotteryId_entrantId}
  ▲
  └── ratings doc ID, campsite reviews doc ID, messages.reservationId
```

| Source | Field | Points to |
|---|---|---|
| `campsites` | `ownerId` | `users` |
| `lotteries` | `ownerId` | `users` |
| `lotteries` | `campsiteId`, `campsites[].id` | `campsites` |
| `lotteries/…/waitingList` | document ID | `users` |
| `reservations` | `lotteryId` / `campsiteId` / `entrantId` / `ownerId` | `lotteries` / `campsites` / `users` / `users` |
| `ratings` | document ID = `reservationId`, `campsiteId`, `entrantId` | `reservations`, `campsites`, `users` |
| `campsites/…/reviews` | document ID | `reservations` |
| `notifications` | `recipientId`, `senderId`, `lotteryId` | `users`, `users`, `lotteries` |
| `messages` | `reservationId`, `senderId`, `recipientId` | `reservations`, `users`, `users` |

---

## 11. Kotlin and Firestore Type Mapping

| Kotlin type | Firestore type | Example |
|---|---|---|
| `String` | string | `"Lake Louise Site 12"` |
| `Int` | int64 | `6` |
| `Long` (dates and times) | int64, epoch milliseconds | `1767225600000` |
| `Double` | double | `51.4254` |
| `Boolean` | boolean | `true` |
| `String?`, `Double?`, `Int?` | value or null / missing | `null` |
| `List<String>` | array | `["Lake", "Family"]` |
| `List<LotteryCampsite>` | array of maps | `[{"id": "kX29fLq8", "name": "Lake Louise Site 12"}]` |
| `Set<UserRole>` | array of strings | `["ENTRANT"]` |
| server time | timestamp | `FieldValue.serverTimestamp()` (`deletedAt`, review `createdAt`) |

- Most dates are stored as `Long` epoch milliseconds, not Firestore timestamps. Only server-set times (`deletedAt`, `ownerRevokedAt`, review `createdAt`) use timestamps.
- Every mapper gives missing fields a safe default, so an incomplete test document does not crash the app.
- `UserRole` values are stored as their names and turned back into the enum when a user is loaded. Unknown names are ignored.

---

**Project:** Symbol Campsite · **Firebase Project:** `symbol-campsite` · **Android Package:** `com.example.code`

**Last Updated:** November 30, 2026, checked against `main`.
