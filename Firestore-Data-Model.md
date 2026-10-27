
# Firestore Data Model

## 1. Overview

Symbol Campsite uses Google Firebase Cloud Firestore, a NoSQL document database, to store and manage application data.

The Firestore data model is based on our project's CRC cards and Kotlin classes.

Currently, four collections have been created:

- `users`
- `entrant`
- `campsites`
- `campsiteOwner`

Additional collections will be added as development progresses.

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

The Android application has been registered with Firebase. The `google-services.json` configuration file and Firebase SDK dependencies have been added to the Android Studio project.

Gradle synchronization has completed successfully.

---

## 2. Collection Summary

The current Firestore database contains four collections.

| Collection | Document ID | Kotlin Class | Purpose |
|---|---|---|---|
| `users` | `user_001` | User | Stores user profiles, roles, and notification preferences |
| `entrant` | `entrant_001` | Entrant | Stores entrant references and participation information |
| `campsites` | `camp_001` | Campsite | Stores campsite details, location, and ownership |
| `campsiteOwner` | `owner_001` | CampsiteOwner | Connects campsite owners with their user accounts and campsites |

Each collection contains documents with fields corresponding to the responsibilities defined in our CRC cards.

The collections currently contain sample data for testing and development.

---

## 3. Users Collection

**Collection Path:** `users/{userId}`

**Associated Kotlin Class:** `User.kt`

The `users` collection stores user profile information, notification settings, and application roles.

### 3.1 Fields

| Field | Firestore Type | Description |
|---|---|---|
| `deviceId` | string | Identifier associated with the user's device |
| `name` | string | User's full name |
| `email` | string | User's email address |
| `phoneNumber` | string | User's phone number |
| `profilePhotoUrl` | string or null | Optional profile image URL |
| `notificationsEnabled` | boolean | Notification opt-in or opt-out preference |
| `roles` | array of strings | Application roles assigned to the user |

### 3.2 Example Document

**Document ID:** `user_001`

    {
      "deviceId": "device_001",
      "name": "Test User",
      "email": "test@example.com",
      "phoneNumber": "1234567890",
      "profilePhotoUrl": null,
      "notificationsEnabled": true,
      "roles": ["ENTRANT"]
    }

### 3.3 Supported Roles

The Kotlin `UserRole` enum defines three roles:

- `ENTRANT`
- `CAMPSITE_OWNER`
- `ADMIN`

A user may hold multiple roles.

The `canUseRole()` method allows administrators to access entrant, campsite-owner, and administrator functionality.

### 3.4 CRC Responsibilities

The User class is responsible for:

- Updating and managing personal information.
- Managing profile image references.
- Managing notification opt-in and opt-out preferences.
- Maintaining user roles.
- Checking whether a user can access a particular application role.
- Supporting profile-related functionality.

The current Kotlin class contains methods such as `updateProfile()`, `updateNotificationPreference()`, and `canUseRole()`.

Profile deletion and device identification functionality will require additional implementation.

---

## 4. Entrant Collection

**Collection Path:** `entrant/{entrantId}`

**Associated Kotlin Class:** `Entrant.kt`

The `entrant` collection stores references associated with users participating as entrants in campsite lotteries and reservations.

The Entrant class references an existing User object.

### 4.1 Fields

| Field | Firestore Type | Description |
|---|---|---|
| `userId` | string | References the corresponding user document |
| `deviceId` | string | Identifier associated with the entrant's device |
| `joinedLotteryIds` | array of strings | References lotteries joined by the entrant |
| `reservationIds` | array of strings | References reservations associated with the entrant |

### 4.2 Example Document

**Document ID:** `entrant_001`

    {
      "userId": "user_001",
      "deviceId": "device_001",
      "joinedLotteryIds": [],
      "reservationIds": []
    }

### 4.3 Relationships

The `userId` field references the corresponding document in the `users` collection.

For example:

    entrant/entrant_001
        |
        +-- userId: user_001
                    |
                    +-- users/user_001

The `joinedLotteryIds` and `reservationIds` fields are planned references to lottery and reservation documents.

These arrays are additional persistence fields. They are not explicitly declared as properties in the current Entrant Kotlin class.

### 4.4 CRC Responsibilities

The Entrant class is responsible for:

- Searching for campsites by name.
- Filtering campsites by location, dates, and guest count.
- Viewing campsite summaries and detailed information.
- Joining and leaving lottery waiting lists.
- Viewing campsite options after winning a lottery.
- Viewing available reservation dates.
- Accepting or declining lottery booking opportunities.
- Making campsite reservations.
- Viewing active and past reservations.
- Cancelling existing reservations.
- Viewing campsite details through QR codes.
- Submitting campsite ratings.

The current Kotlin class defines the methods for these responsibilities. Most implementations are commented out until the corresponding classes and data sources are integrated.

---

## 5. Campsites Collection

**Collection Path:** `campsites/{campsiteId}`

**Associated Kotlin Class:** `Campsite.kt`

The `campsites` collection stores campsite information registered by campsite owners.

### 5.1 Fields Currently Stored in Firestore

| Field | Firestore Type | Description |
|---|---|---|
| `id` | string | Unique campsite identifier |
| `ownerId` | string | Identifier of the campsite owner |
| `name` | string | Campsite name |
| `description` | string | Campsite description |
| `location` | geopoint | Geographic coordinates |
| `maxOccupancy` | int64 | Maximum number of guests |
| `amenities` | array of strings | Available campsite amenities |
| `tags` | array of strings | Campsite categories |
| `lotteryId` | string | Associated lottery identifier |
| `averageRating` | double | Average campsite rating |
| `ratingCount` | int64 | Total number of ratings |
| `imageIds` | array of strings | References to campsite images |

### 5.2 Example Document

**Document ID:** `camp_001`

    {
      "id": "camp_001",
      "ownerId": "device_002",
      "name": "Test Campsite",
      "description": "Campsite near a lake",
      "location": {
        "latitude": 53.5461,
        "longitude": -113.4938
      },
      "maxOccupancy": 6,
      "amenities": ["Parking", "Fire Pit"],
      "tags": ["Lake", "Family"],
      "lotteryId": "lottery_001",
      "averageRating": 0.0,
      "ratingCount": 0,
      "imageIds": []
    }

The location object above illustrates the coordinates. The actual Firestore field uses the native GeoPoint data type.

The `lottery_001` value is currently a placeholder. The corresponding lottery document has not yet been created.

### 5.3 Alignment With Campsite.kt

The Kotlin Campsite class was added after the initial Firestore document was created.

The Kotlin class contains the following properties:

| Kotlin Property | Kotlin Type | Expected Firestore Type |
|---|---|---|
| `id` | String | string |
| `ownerId` | String | string |
| `name` | String | string |
| `location` | String | string |
| `description` | String | string |
| `maximumOccupancy` | Int | int64 |
| `latitude` | Double | double |
| `longitude` | Double | double |
| `tags` | Set<String> | array of strings |

The existing Firestore document requires the following updates:

| Existing Firestore Field | Required Update |
|---|---|
| `location` (geopoint) | Replace with a string describing the location |
| `maxOccupancy` | Rename to `maximumOccupancy` |
| `latitude` | Add as double |
| `longitude` | Add as double |

These updates are required before implementing direct mapping between Firestore data and the current Campsite class.

Additional fields such as amenities, images, lottery IDs, and rating summaries can be retained if the application requires them.

### 5.4 CRC Responsibilities

The Campsite class is responsible for:

- Storing campsite names, descriptions, and locations.
- Maintaining maximum occupancy information.
- Storing geographic coordinates.
- Supporting campsite searches.
- Supporting filtering by location and guest count.
- Checking campsite availability.
- Maintaining associated lottery references.
- Managing optional campsite images.
- Maintaining campsite ratings.
- Calculating average ratings.

The class currently includes methods such as `updateDetails()`, `matchesSearch()`, and `matchesFilters()`.

Lottery, image, rating, and availability schedule functionality will be connected when the corresponding classes are implemented.

---

## 6. CampsiteOwner Collection

**Collection Path:** `campsiteOwner/{ownerId}`

**Associated Kotlin Class:** `CampsiteOwner` in `campsiteOwner.kt`

The `campsiteOwner` collection stores references linking campsite owners to their user accounts and managed campsites.

### 6.1 Fields

| Field | Firestore Type | Description |
|---|---|---|
| `userId` | string | References the corresponding user document |
| `deviceId` | string | Identifier associated with the owner's device |
| `campsiteIds` | array of strings | References campsites registered by the owner |
| `lotteryIds` | array of strings | References lotteries managed by the owner |

### 6.2 Example Document

**Document ID:** `owner_001`

    {
      "userId": "user_002",
      "deviceId": "device_002",
      "campsiteIds": ["camp_001"],
      "lotteryIds": []
    }

### 6.3 Relationships

The `userId` field references the owner's profile in the `users` collection.

The `campsiteIds` array contains identifiers of campsites associated with that owner.

For example:

    campsiteOwner/owner_001
        |
        +-- userId: user_002
        |       |
        |       +-- users/user_002
        |
        +-- campsiteIds
                |
                +-- camp_001
                        |
                        +-- campsites/camp_001

The `lotteryIds` array will reference lottery documents once those are implemented.

The `campsiteIds` and `lotteryIds` arrays are additional persistence fields and are not directly declared as properties in the current Kotlin class.

### 6.4 CRC Responsibilities

The CampsiteOwner class is responsible for:

- Registering new campsites.
- Updating existing campsite information.
- Viewing owned campsites.
- Creating campsite lotteries.
- Updating lottery information.
- Setting the number of lottery winners.
- Setting optional waiting-list capacity.
- Viewing active, past, and cancelled reservations.
- Rejecting reservations.
- Sending notifications to lottery waiting-list entrants.
- Maintaining notification history.
- Messaging entrants about reservations.

The Kotlin class requires the associated user to have access to the `CAMPSITE_OWNER` role.

Most methods currently contain commented-out implementations until the corresponding application components are completed.

---

## 7. Collection Relationships

Firestore does not use traditional relational database foreign keys.

Instead, documents reference other documents through stored identifiers.

### 7.1 Current Database Structure

    Cloud Firestore
    |
    +-- users
    |   |
    |   +-- user_001
    |   |   +-- deviceId: device_001
    |   |   +-- roles: [ENTRANT]
    |   |
    |   +-- user_002
    |       +-- deviceId: device_002
    |       +-- roles: [CAMPSITE_OWNER]
    |
    +-- entrant
    |   |
    |   +-- entrant_001
    |       +-- userId: user_001
    |       +-- deviceId: device_001
    |       +-- joinedLotteryIds: []
    |       +-- reservationIds: []
    |
    +-- campsites
    |   |
    |   +-- camp_001
    |       +-- ownerId: device_002
    |       +-- name: Test Campsite
    |
    +-- campsiteOwner
        |
        +-- owner_001
            +-- userId: user_002
            +-- deviceId: device_002
            +-- campsiteIds: [camp_001]
            +-- lotteryIds: []

### 7.2 Relationship Summary

| Source Collection | Field | Related Collection | Relationship |
|---|---|---|---|
| `entrant` | `userId` | `users` | Entrant belongs to a user |
| `campsiteOwner` | `userId` | `users` | Campsite owner belongs to a user |
| `campsiteOwner` | `campsiteIds` | `campsites` | Owner manages campsites |
| `campsites` | `ownerId` | `users` | Campsite owner identified through deviceId |
| `entrant` | `joinedLotteryIds` | Future lotteries collection | Entrant joins lotteries |
| `entrant` | `reservationIds` | Future reservations collection | Entrant makes reservations |
| `campsiteOwner` | `lotteryIds` | Future lotteries collection | Owner manages lotteries |

Firestore does not automatically enforce these references. The application is responsible for maintaining consistency between related documents.

The current Kotlin design uses device identifiers for some user relationships. These identifiers should not be treated as secure authentication credentials.

---

## 8. Kotlin and Firestore Data Type Mapping

Firestore supports strings, numbers, booleans, arrays, maps, timestamps, geographic coordinates, and other data types.

The current project uses the following mappings:

| Kotlin Type | Firestore Type | Example |
|---|---|---|
| `String` | string | `"Test Campsite"` |
| `Int` | int64 | `6` |
| `Double` | double | `53.5461` |
| `Boolean` | boolean | `true` |
| `Set<String>` | array | `["Lake", "Family"]` |
| `Set<UserRole>` | array | `["ENTRANT"]` |
| `String?` | string or null | `null` |

### Data Conversion

Firestore stores arrays, while some Kotlin classes use sets.

When reading Firestore documents, arrays must be converted into sets where required.

For example, the Firestore value:

    ["Lake", "Family"]

Corresponds to the Kotlin value:

    setOf("Lake", "Family")

The `UserRole` enum values are stored as strings and must be converted back to their corresponding enum values when loading user data.

Consistent field names and data types are important for reliable mapping between Firestore documents and Kotlin objects.

---

## 9. Firebase Integration Status

### 9.1 Completed

The following setup tasks have been completed:

- Created the Firebase project using a personal Google account.
- Created a Cloud Firestore database using Standard edition.
- Selected Toronto, Canada, as the database location.
- Created the initial four Firestore collections.
- Added sample documents to the collections.
- Registered the Android application with package name `com.example.code`.
- Downloaded and added `google-services.json` to the Android app module.
- Added the Google Services Gradle plugin.
- Added Firebase BoM and Cloud Firestore SDK dependencies.
- Successfully synchronized Gradle in Android Studio.
- Created the Firestore Data Model GitHub Wiki page.

### 9.2 Pending: Firestore Read/Write Verification

The Android application has been configured to use Firebase. However, a successful application-level Firestore read and write has not yet been demonstrated.

The planned test will:

1. Read the existing `users/user_001` document from Firestore.
2. Write or update test data from the Android application.
3. Verify the result through Android Studio Logcat.
4. Confirm the updated data appears in Firebase Console.
5. Confirm that the data persists after restarting the application.

Creating or editing documents manually in Firebase Console does not demonstrate an application-level Firestore read/write operation.

The read/write test must be completed to satisfy the T2 technical integration requirement.

---

## 10. Future Development

The current Firestore implementation covers four collections corresponding to the User, Entrant, Campsite, and CampsiteOwner classes.

As additional classes are developed, the database will be expanded.

### 10.1 Planned Collections

| Planned Collection | Purpose |
|---|---|
| `lotteries` | Manage campsite lottery registration, winner selection, and booking periods |
| `waitingLists` | Track entrants registered for lotteries |
| `reservations` | Store campsite bookings and reservation status |
| `ratings` | Store campsite ratings submitted by entrants |
| `notifications` | Store lottery and reservation notifications |
| `messages` | Store communication between campsite owners and entrants |
| `availabilitySchedules` | Track campsite booking availability |
| `images` | Store references and metadata for uploaded images |

These collections will be finalized after the corresponding Kotlin classes and CRC responsibilities are reviewed.

### 10.2 Planned Improvements

Future database development will include:

- Implementing Firestore repository classes for reading and writing data.
- Mapping Firestore documents to Kotlin objects.
- Updating existing Firestore fields to match finalized Kotlin classes.
- Maintaining consistent references between related collections.
- Implementing Firebase Authentication or an appropriate authentication mechanism.
- Configuring Firestore Security Rules.
- Protecting owner and administrator operations.
- Implementing lottery registration and winner selection.
- Implementing reservation availability checks.
- Testing database persistence and error handling.

The current database contains sample records for development purposes.

Before real user information is stored, the application will require appropriate authentication, authorization, and database access restrictions.

---

**Project:** Symbol Campsite

**Firebase Project:** `symbol-campsite`

**Current Firestore Collections:** 4

**Android Package:** `com.example.code`

**Last Updated:** October 27, 2026
