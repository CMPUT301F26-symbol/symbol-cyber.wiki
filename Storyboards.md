# Storyboards

Each box is a screen from [UI Mockups](UI-Mockups) with its id and user stories (white boxes are dialogs). **Every arrow is labelled with the user action or system event** that causes the transition. Dashed arrows and yellow notes are system events, such as the automatic draw.

## S1: Entrant: find a campsite, join the waiting list, win, reserve or decline, review, message the owner

On Sign In (E00) the device is recognized and the entrant taps Continue with this device (no username or password); a new device goes to Welcome (E01) first. The entrant reaches a campsite by filtering (E02 → E03 → E02 → E05) or by scanning a poster (E02 → E04 → E05). Joining flips the button to Leave. Nothing happens until registration closes; then the system draws and a notification arrives (E06). A winner opens E07 and either reserves (E08, then E09) or declines. From E09 the entrant can cancel (E10), rate a past stay (E11), or message the campsite owner about an active reservation (E09b → E14). After a completed stay the entrant can post a review at the bottom of Campsite Details (E05b).

![S1](images/ui/storyboards/S1-entrant.png)

## S2: Profile, profile photo, app policy, delete profile and switching roles

From Profile (E12) the user edits personal info, adds, changes or removes a profile photo (E12b), turns notifications on or off, reads the app policy (E13), deletes the profile (back to E01), or switches to Owner (O01) or Admin (A01) mode.

![S2](images/ui/storyboards/S2-profile-and-roles.png)

## S3: Campsite owner: register a campsite, run or share a lottery, manage reservations

The owner registers a campsite (O02); publishing generates the QR code shown on O03. From O03 the owner creates a lottery (O04) and watches the waiting list (O05), optionally notifying it (O07). The draw is a system event with no owner action. Reservations are managed on O06, where the owner can reject (O08) or message (O09) an entrant. From the Lotteries tab the owner opens Shared Lotteries (O10) to add or remove their own campsites in another owner's lottery for the same stay.

![S3](images/ui/storyboards/S3-owner.png)

## S4: Admin: browse content, remove violations (including ratings and reviews), review logs

The admin switches to Admin mode from Profile and lands on the campsite list (A01). Every tab (campsites, profiles, images) has a Remove action; logs of notifications and messages are on A04. From a campsite on A01 (A01b) the admin opens its ratings (A06) or reviews (A07) and removes any that break the app policy.

![S4](images/ui/storyboards/S4-admin.png)
