# Storyboards

Each box is a screen from [UI Mockups](UI-Mockups) with its id and user stories (white boxes are dialogs). **Every arrow is labelled with the user action or system event** that causes the transition. Dashed arrows and yellow notes are system events, such as the automatic draw.

## S1: Entrant: find a campsite, join the waiting list, win, reserve or decline

The entrant signs in on E00 with email and password, or continues with the device; a new user taps Create account and goes to Welcome (E01). The entrant reaches a campsite by filtering (E02 → E03 → E02 → E05) or by scanning a poster (E02 → E04 → E05). Joining flips the button to Leave. Nothing happens until registration closes; then the system draws and a notification arrives (E06). A winner opens E07 and either reserves (E08, then E09) or declines. From E09 the entrant can cancel (E10) or rate a past stay (E11).

![S1](images/ui/storyboards/S1-entrant.png)

## S2: Profile, app policy, delete profile and switching roles

Signing in (E00) with an owner account opens My Campsites (O01); an admin account opens Admin (A01). From Profile (E12) the user edits personal info, turns notifications on or off, reads the app policy (E13), deletes the profile (back to E01), or switches to Owner (O01) or Admin (A01) mode.

![S2](images/ui/storyboards/S2-profile-and-roles.png)

## S3: Campsite owner: register a campsite, run a lottery, manage reservations

The owner registers a campsite (O02); publishing generates the QR code shown on O03. From O03 the owner creates a lottery (O04) and watches the waiting list (O05), optionally notifying it (O07). The draw is a system event with no owner action. Reservations are managed on O06, where the owner can reject (O08) or message (O09) an entrant.

![S3](images/ui/storyboards/S3-owner.png)

## S4: Admin: browse content, remove violations, review logs

The admin switches to Admin mode from Profile and lands on the campsite list (A01). Every tab (campsites, profiles, images) has a Remove action; logs of notifications and messages are on A04.

![S4](images/ui/storyboards/S4-admin.png)
