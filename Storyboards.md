# Storyboards

Each box is a screen from [UI Mockups](UI-Mockups) with its id and user stories (white boxes are dialogs). **Every arrow is labelled with the user action or system event** that causes the transition. Dashed arrows and yellow notes are system events, such as the automatic draw.

## S1: Entrant: find a campsite, join the waiting list, win, reserve or decline

The entrant reaches a campsite by filtering (E02 → E03 → E02 → E05) or by scanning a poster (E02 → E04 → E05). Joining flips the button to Leave. Nothing happens until registration closes; then the system draws and a notification arrives (E06). A winner opens E07 and either reserves (E08, then E09) or declines. From E09 the entrant can cancel (E10) or rate a past stay (E11).

![S1](images/ui/storyboards/S1-entrant.png)

## S2: Profile, app policy, delete profile and switching roles

From Profile (E12) the user edits personal info, turns notifications on or off, reads the app policy (E13), deletes the profile (back to E01), or switches to Owner (O01) or Admin (A01) mode.

![S2](images/ui/storyboards/S2-profile-and-roles.png)
