# AIM Lift — Changelog

## 2.0.0+39 — Dec 25, 2026

- Every built-in exercise now has an animation showing how it's done
- 28 new exercises
- Exercise descriptions rewritten
- Search finds exercises by common nicknames
- Exercises is back in the bottom bar, with Analytics inside
- Swipe or tap arrows to flip through exercises
- Exercises can have a second body part
- Forgot to end a workout? Fix its end time in History
- Fixed an issue related to failed Google sign-ins
- The back button now asks before discarding workout edits

## 1.7.0+38 — Nov 23, 2026

- Fixed: editing a past workout no longer wipes personal records it had genuinely earned
- Fixed: bodyweight exercises now earn personal records when you beat your reps
- The navigation tabs have been reordered, with History and Analytics now side by side
- The Lift tab now shows your day: it glows when a workout is waiting, celebrates when you finish, and tracks your sets while you train
- An active workout's progress is now a filling circle that tops off on your last set
- New exercise: Hip Adductor
- Failure sets are easier to read on dark themes
- New sets ease into place instead of appearing
- On rest days, the Lift tab shows a moon
- New: rest timers. Turn them on in Settings and a countdown starts when you log a set, with your own length for any exercise
- New: a Timers & Alerts page. Keep your workout on your lock screen with its clock and your rest countdown (pause, +15s, and skip right there), get an alert when a rest ends, and a daily reminder of today's lift
- Reminders and rest alerts now arrive on time on phones that freeze idle apps, like Samsung's, once you allow Alarms & reminders for AIM Lift
- A "Ready for next set" sign appears when a rest runs out
- Profile is now a tab of its own
- Smoother navigation: a cleaner nav bar and quicker transitions between screens
- Updated Privacy Policy: on Android, the app now checks age with Google Play before an account is created
- New: Backup & Restore (Profile & Settings) saves your training to a file you keep and restores it later on a signed-out phone

## 1.6.1+36 — Nov 5, 2026

- Removed an irrelevant row in Settings

## 1.6.0+33 — Sep 26, 2026

- New app icon
- "Home" is now in the center and renamed to "Lift"
- Redesigned Lift screen, bolder cards, and the navigation tab lights up
- Settings was getting crowded, so it has been tidied up
- Logging a set traces the row and pops, and PRs are a lot more fun than before
- A new progress bar in an active workout counts your working sets
- Vibration is now an on/off toggle in Settings (off by default)
- Fitness disclaimer and sign-in screens now work correctly with large font device settings

## 1.5.0+31 — Sep 22, 2026

- New Display setting: Prevent screen timeout during workout (off by default)
- Profile sync dot now also appears when only part of your data is failing to sync
- Fixed a data drift issue related to switching between kg and lbs
- Fixed issue with History preview showing old numbers right after switching units
- If sign-in can't verify your device, you now get a clear message instead of a vague error

## 1.4.0+30 — Sep 14, 2026

- Cloud Status moved to Account in Settings; tap it to retry sync
- Sync now retries automatically when you return to the app
- Profile icon shows a small dot when sync needs attention
- New "Before You Continue" screen for Terms/Privacy agreement at sign-in
- Crash and usage data now collected only while signed in
- Removed the first-launch data popup and its Settings toggle
- Sign-in card simplified: new header, no checkboxes

## 1.3.0+29 — Sep 11, 2026

- Resized the Edit "pencil" icon (for renaming) in Active Workout
- Added Green (Light) and Green (Dark) themes
- Added a Cloud Status row in Settings to show cloud sync status
- Fixed sync failures that could hang silently instead of being caught
- Sign-in now requires agreeing to the Terms of Service, Privacy Policy, and indicating age 13+ status
- Fixed the "Password updated" confirmation not showing after a password change

## 1.2.0+28 — Sep 5, 2026

- Added a 30-day safety window to the account deletion process. You can now sign back in during this window in order to fully restore your account and all of its data
- Added a "Change Password" function in Settings -> Account
- Fixed a small issue related to past days in "Today's Session"
- Added an edit button to the header of the active workout screen for changing the workout name
- Fixed an issue where deleting your account could discard workouts that hadn't finished syncing yet

## 1.1.1+27 — 2026-09-02

- Fixed several unit-conversion syncing issues, including one that could show past workout weights incorrectly after a switch
- Fixed a crash that could occur when leaving a workout detail screen
- Various smaller stability and accuracy fixes (exercise library, Analytics)

## 1.1.0+25 — 2026-08-30

- Split day-number labels no longer clip at large font sizes
- Settings reorganized; last section is now "Privacy & About"
- Sign-in button fully visible on every theme
- My Splits: routine cards get a Move/Edit/Delete menu, not a trash icon
- Quick Start no longer affects the Today's Session card
- Profile name now saves reliably however you close the sheet
- Settings toggles no longer stutter when tapped
- Settings from Profile now slides up instead of in from the side

## 1.0.1+24 — 2026-08-27

- Under-the-hood technical update for Google Play compliance
- "Custom Workouts" are now called Routines
- Some navigation changes in My Splits
- Dragging a split in My Splits no longer disturbs its routines on screen

## 1.0.1+23 — 2026-08-25

- Fixed an issue with email sign-up
- Google sign-up no longer risks pre-signup data
- Fixed a bug where diagnostic data could be sent very briefly before the privacy prompt was answered

## 1.0.0+22 — 2026-08-24

- Behind-the-scenes: better diagnostics for account restore and sync issues
- Fixed: tapping near the "Crash and usage data" switch in Settings could toggle it by accident
- The checkmark for logging a set is bigger and easier to hit mid-workout
- Removing a set has moved: tap the set number, next to the set types
- Personal records get a star flash and a highlighted row; the checkmark looks fresher
- Swipe a set right to log it, left to remove it — Remove set is still in the menu too

## 1.0.0+21 — 2026-08-20

- Behind-the-scenes: added usage analytics (anonymous, no personal data collected)
- New: an "About the app" screen in Settings, with a note from the developer and a link to the full changelog
- Behind-the-scenes: sync efficiency and reliability improvements
- Fixed: the Analytics screen could show outdated exercise info after editing or deleting a workout
- Fixed: a very long note could make parts of the workout screen impossible to scroll
- Fixed: the app icon was clipped/cut off on some launchers

## 1.0.0+18 — 2026-08-16

- Completed days on the Split Progress line now show a workout icon
- Today's dot now shows a stopwatch while that day's split workout is running
- Today's dot is now larger once that day is complete
- Programming a new split no longer shows the previous split's days on the progress line
- Undo Rest Day is now a button
- Exercises tab is now Analytics
- Exercise Library now opens from a button on Analytics, not its own tab

## 1.0.0+17 — 2026-08-14

- Create Split now stays disabled until the split has a name
- "Choose a Split" now explains when a split has no workouts yet, instead of saying none exist
- History cards now read "1 set" instead of "1 sets"
- Signing in now points at the field that needs fixing when an email or password is missing, mistyped or too short

## 1.0.0+16 — 2026-08-14

- Today's Session card now shows a 7-day split progress line with day numbers
- The Start button now names the day and workout it starts
- The workout-complete card now names the workout and day completed
- "Program new split" moved below the progress line
- Recent Workouts removed from Home
- Analytics now opens from a card on Home, not a button on History
- Changing a set to a warmup now clears its PR badge
- Privacy Policy and Terms of Service links added to Settings → Privacy

## 1.0.0+15 — 2026-08-12

- 16 KB library update for newer Android devices

## 1.0.0+13 — 2026-08-12

- Workout summary copy change
- Layout fixes for phones running Android 15 and 16

## 1.0.0+12 — 2026-08-10

- New Analytics screen for each exercise: weight, volume and estimated 1RM over time, plus a personal records timeline
- Open it from the Analytics button on an exercise, or from Analytics on the History tab
- Records are now part of Analytics
- History and Analytics load their data more efficiently. Little difference at small history sizes; more as your history grows

## 1.0.0+11 — 2026-08-07

- Renamed the My Workouts tab to My Splits
- The Cancel Workout button in the active workout is now smaller and less prominent
- Button and badge outlines are now more visible on the light themes

## 1.0.0+10 — 2026-08-05

- The Previous column in the active workout no longer cuts off values at large font sizes
- Weight, time and reps boxes no longer cut off what you entered at large font sizes
- Fixed the highlight on a selected value not covering the whole value at large font sizes

## 1.0.0+9 — 2026-08-04

- Set row column headers no longer cut off at large font sizes
- Shortened the Previous column header to PREV in the active workout
- Fixed a duplicate SET header on the workout creation and edit screens
- The PR badge on the workout summary now stays inside the exercise card at large font sizes
- Fixed the My Workouts, History and Exercises titles stacking one letter per line at large font sizes
- Fixed the app name eyebrow text wrapping to three lines at large font sizes

## 1.0.0+8 — 2026-08-04

- Fixed the bottom navigation bar pushing the Profile button off screen at large system font sizes, which made Settings unreachable
- Settings now scrolls when its content does not fit the screen
- Fixed the Settings title overlapping the screen edge at large system font sizes

## 1.0.0+7 — 2026-08-03

- Red, Blue and Yellow dark themes now use a matte dark grey background instead of near black
- Cards are now clearly separated from the background on all dark themes
- Reduced the yellow tint on the Yellow dark theme background
- Added a View Summary button to the home screen after completing a split workout

## 1.0.0+6 — 2026-08-03

- No release notes recorded for this version

## 1.0.0+5 — 2026-08-02

- Welcome to the AIM Lift closed test! Thanks for helping us test before launch — log workouts, try the split scheduler, and let us know if anything feels off or breaks

## 1.0.0+4 — date not recorded

- No release notes recorded for this version
.
