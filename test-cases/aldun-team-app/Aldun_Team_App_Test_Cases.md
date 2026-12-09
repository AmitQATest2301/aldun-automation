# Aldun Team Android App - Test Cases

App: Aldun Team (`com.aldun.hops`), v1.0.1, installed 9 Dec 2026
Device: Samsung SM-M075F (Android 16), USB. Tester: Claude (adb) with the QA owner.
Scope of this run: first-run onboarding, permissions, login, forgot password, report an issue.
Everything after login (shifts, check-in/out, patients, admissions, performance) needs real credentials and is listed as NOT EXECUTED.

Status key: PASS = executed and matched expectation, NOT RUN = designed, needs credentials/hand action.

## 1. Positive cases

| ID | Area | Steps | Expected | Status |
|---|---|---|---|---|
| ALD001 | Onboarding | Fresh install, open app | Welcome screen with "Before you begin" rules and permission list (Camera, Notifications, Location, Background location optional) | PASS |
| ALD002 | Permissions | Tap Continue | Step-by-step explainer for Camera, then Location, each with Continue/Cancel | PASS |
| ALD003 | Permissions | Allow Camera (While using the app) | Camera row shows "Allowed" | PASS |
| ALD004 | Permissions | Continue on Location, choose Precise + While using the app | Location row shows "Allowed" | PASS |
| ALD005 | Permissions | Tap Allow on Notifications | Row shows "Allowed" | PASS |
| ALD006 | Permissions | Tap (i) icon beside a permission | Reason for the permission is shown | NOT RUN |
| ALD007 | Login | Open login screen | Logo, "Welcome back", email, password, Log in, Forgot password, first-time hint | PASS |
| ALD008 | Login | Tap eye icon on password | Text becomes visible; icon label changes to "Hide password"; tap again masks it | PASS |
| ALD009 | Forgot password | Tap "Forgot password?" | "Step 1 of 3 - Find your account" with email-or-phone field and Send code | PASS |
| ALD010 | Forgot password | Tap "Back to login" | Returns to login screen | PASS |
| ALD011 | Report an issue | Tap warning icon on login | Dialog with description field, Submit, explains no password is sent | PASS |
| ALD012 | Login | Valid work email + correct password | Home/dashboard opens | PASS (typed by the QA owner; Home shows "Hello, Test", Checked in, shift 12:00-18:00, hospital) |
| ALD013 | Forgot password | Valid email/phone, Send code, enter 4-digit code, set new password | Step 2 and 3 complete, can log in with new password | NOT RUN |
| ALD014 | Shift | Check in at assigned hospital with photo and location | Check-in recorded with time, photo, location | PASS (status "Checked in since 12:48" with live timer; photo/location capture not observed) |
| ALD015 | Shift | Check out at end of shift | Check-out recorded, hours calculated | NOT RUN |
| ALD016 | Notifications | Shift reminder fires before shift | Notification received and opens the app | NOT RUN |
| ALD017 | Session | Log out then log in again | Returns to login; re-login works | NOT RUN |

## 2. Negative cases

| ID | Area | Steps | Expected | Status |
|---|---|---|---|---|
| ALD025 | Login | Both fields empty | Log in button disabled | PASS |
| ALD026 | Login | Email `abcx`, any password, tap Log in | Inline "Enter a valid email address." | PASS |
| ALD027 | Login | Well-formed but non-existent email, wrong password | Generic error "One of the details entered doesn't look right", no hint whether email exists | PASS |
| ALD028 | Login | Valid email, wrong password | Same generic error | NOT RUN |
| ALD029 | Login | Repeated wrong passwords (5-10 times) | Lockout or throttling message | NOT RUN |
| ALD030 | Forgot password | Enter `abc`, Send code | "Enter a valid email or 10-digit phone number." | PASS |
| ALD031 | Forgot password | 9-digit and 11-digit phone numbers | Validation error | NOT RUN |
| ALD032 | Forgot password | Wrong 4-digit code | Error, attempts limited | NOT RUN |
| ALD033 | Forgot password | Expired code | Error, option to resend | NOT RUN |
| ALD034 | Report an issue | Submit with invalid email on login screen | Message "Enter a valid work email above before reporting"; nothing sent | PASS (message shown, not submitted) |
| ALD035 | Report an issue | Valid email, empty description, Submit | Blocked with required-field message | NOT RUN |
| ALD036 | Permissions | Deny Camera | Clear message; check-in blocked or guided to settings | NOT RUN |
| ALD037 | Permissions | Deny Location | Check-in blocked with explanation | NOT RUN |
| ALD038 | Check-in | Check in away from assigned hospital | Rejected as off-site | NOT RUN |
| ALD039 | Check-in | Mock location / GPS spoofing app on | Rejected or flagged | NOT RUN |
| ALD040 | Check-in | Cancel camera without taking photo | Check-in not recorded | NOT RUN |
| ALD041 | Network | Log in in airplane mode | Friendly offline error, no crash | NOT RUN |
| ALD042 | Role access | Log in as a user with limited role | Only permitted modules and patients visible | NOT RUN |

## 3. Functional cases

| ID | Area | Steps | Expected | Status |
|---|---|---|---|---|
| ALD052 | Onboarding | Complete onboarding once, close and reopen app | Onboarding not shown again after permissions are granted | FAIL - onboarding shown again on every cold start (see defects) |
| ALD053 | Login | Fill form, press Back when keyboard is closed | App closes without losing state or crashing | PASS (app exited; relaunch restarts at onboarding) |
| ALD054 | Login | Log in with first-time emailed password | Prompted to change password | NOT RUN |
| ALD055 | Session | Close app while logged in, reopen | Still logged in | PASS (reopened app after back/home, home screen shown without login) |
| ALD056 | Shift | View assigned shifts, hospital and times | Matches roster in backend | PASS on screen (12:00-18:00, hospital "another test"); backend match NOT RUN |
| ALD057 | Patients | Record a patient interaction | Saved and visible in history | NOT RUN |
| ALD058 | Admissions | Record an admission | Saved, counted in performance | NOT RUN |
| ALD059 | Performance | Open performance view | Numbers match records created | PASS on screen (Today/This month tabs, My and Hospital progress, Show incentive); numbers vs backend NOT RUN |
| ALD060 | Background location | Enable background location, lock phone | Presence stays accurate | NOT RUN |
| ALD061 | Notifications | Manager announcement | Delivered and shown in app | NOT RUN |
| ALD062 | Updates | Launch with a newer OTA bundle available | Update applied, no error (log shows "No compatible update for this binary" and a download HTTP error on launch) | NOT RUN |

## 4. Edge cases

| ID | Area | Steps | Expected | Status |
|---|---|---|---|---|
| ALD089 | Login | Email with leading/trailing spaces or capitals | Trimmed and case-insensitive, login works | NOT RUN |
| ALD090 | Login | Password with only spaces / stray spaces | Rejected; report flow notes stray spaces | NOT RUN |
| ALD091 | Login | Very long email (250+ chars) and emoji | Validation error, no crash or layout break | NOT RUN |
| ALD092 | Login | Paste email and password from clipboard | Accepted | NOT RUN |
| ALD093 | Login | Screen rotated to landscape | App stays portrait without layout damage | PASS |
| ALD094 | Login | Keyboard open on small screen | Fields and Log in remain reachable | PASS (layout scrolls up) |
| ALD095 | Login | Switch to another app mid-entry and return | Entered text kept | PASS (email and password kept after resume) |
| ALD096 | Login | Password visible, app backgrounded and resumed | Password hidden again for safety | FAIL - stayed visible on resume (observed once; confirm) |
| ALD097 | Forgot password | Phone with +91 prefix or spaces | Accepted or clear error | NOT RUN |
| ALD098 | Forgot password | Tap Send code repeatedly | Rate limited, one code sent | NOT RUN |
| ALD099 | Permissions | Choose "Approximate" location only | Warned that precise is required | NOT RUN |
| ALD100 | Permissions | Revoke permission in system settings, return to app | App notices and re-prompts | NOT RUN |
| ALD101 | Check-in | Phone clock changed manually | Server time used or rejected | NOT RUN |
| ALD102 | Check-in | Low battery / battery saver / data saver | Check-in still works | NOT RUN |
| ALD103 | Check-in | Poor network during upload of photo | Retry or queue, no duplicate check-in | NOT RUN |
| ALD104 | Shift | Check-in just before/after shift window or across midnight | Window rules enforced | NOT RUN |
| ALD105 | Device | Dark mode, large font size, other languages | Text readable, no truncation | NOT RUN |
| ALD106 | Device | Upgrade install over v1.0.1 | Data and login retained | NOT RUN |

## Post-login results (9 Dec 2026, logged in by QA owner, read-only; no check-out, interaction, leave or report created)

| ID | Screen | Result | Status |
|---|---|---|---|
| ALD063 | Navigation drawer | Shows Test User, "Hops staff", Today, Interactions, Leads, Admissions, Master Search, Leave, Performance, Leaderboard, Reports, Report Issue (badge 37), Log out | PASS |
| ALD064 | Interactions | List with Adm Id, phone, creator, time, status chips, Profile button, filters, "Created by me", "New interaction" | PASS |
| ALD043 | Interactions search | "zzzz9" gives "No interactions found here / No interactions match this search" | PASS |
| ALD065 | Leads | Tabs New 246 / Assigned 3 / Converted 2 / Not converted 4, search, filter, Assign to me, Upload lead source | PASS |
| ALD107 | Admissions | Empty state "No admissions from the last 5 days yet" | PASS |
| ALD066 | Master Search | Search button disabled until text entered; hint "Enter a phone, Adm Id or UHID" | PASS |
| ALD067 | Leave | Balance 26 days, calendar with Pending/Approved/Rejected/Week Off colours, Apply for leave | PASS |
| ALD068 | Performance | Today / This month, My progress, Hospital progress dropdown, Show incentive | PASS |
| ALD069 | Leaderboard | Today / This month, own hospitals, ranked list | PASS with observation: rank 3 shows 118% above rank 4 at 119% (confirm ranking rule) |
| ALD070 | Reports | Report type, hospitals, date range; Generate Report disabled until date range chosen; past reports downloadable | PASS |
| ALD071 | Report Issue | Ticket list with filters (Raised by me, To do, Validating, Completed) and "Report a new issue" | PASS with observation: list shows other staff's tickets with patient names when "Raised by me" is off (check role access/privacy) |
| ALD072 | Post-login permissions | After login the app opens the phone's location settings for background location | PASS (optional; kept "Only while using the app") |
| ALD108 | UI inspection | Screen only readable by screenshot; uiautomator dump returns the launcher while app is in front (React Native overlay) | NOTE for automation |

Not executed (would change data, need QA owner's OK): Check out, Log Interaction, New interaction, Apply for leave, Generate Report, Assign to me, Upload lead source, Change hospital, Log out.


## 5. Exploratory testing session (9 Dec 2026, 12:54-13:02)

Charter: explore every drawer module with test data on hospital "another test" (patient names New Test User / Dup.Test-User, phones 9000000077 / 9000000078, Adm Id QATEST0001). Method: adb taps + screenshot after every step.

| ID | Type | Area | Steps | Observed | Status |
|---|---|---|---|---|---|
| ALD073 | Functional | New interaction | Home > Log Interaction, enter attender phone | Step 1 asks only for phone; existing admissions/interactions for the phone are listed (2 / 308 for a known number) | PASS |
| ALD044 | Negative | New interaction | Phone with 5 digits | Create Interaction stays disabled (no inline message) | PASS (observation: no hint why) |
| ALD109 | Edge | New interaction | Type 12 digits | Field stops at 10 digits | PASS |
| ALD074 | Functional | New interaction | Unused phone 9000000077 | Counters show 0 / 0 and the full form opens | PASS |
| ALD045 | Negative | New interaction | Tap Create with Patient Name empty | "Patient name is required" plus banner "Please fix the highlighted fields before saving." | PASS |
| ALD046 | Negative | New interaction | Status Onboarding Now with no Adm Id and no UHID | "Provide either Adm Id or UHID" on both fields; blocked | PASS |
| ALD018 | Positive | New interaction | Name "New Test User", Adm Id QATEST0001, defaults, Create | Saved; Patient profile opens with name, +91 number, Onboarding Now, Adm Id, "No case yet" | PASS |
| ALD075 | Functional | Interactions list | Open list after create | New record is first in the list, creator Test User, time correct | PASS |
| ALD076 | Functional | Interaction detail | Open card | Shows status, mobile with Call and Profile, Adm Id, UHID, date, hospital, created at/by, source | PASS |
| ALD077 | Functional | Edit interaction | Open pencil | Phone is locked with a padlock; button reads "No changes yet" | PASS |
| ALD019 | Positive | Edit interaction | Append "Edited" to name, Save changes | Name updated on detail screen | PASS |
| ALD110 | Edge | New interaction | Name "Dup.Test-User_2 123" (punctuation, digits) | Accepted and saved correctly | PASS |
| ALD111 | Edge | New interaction | Same Adm Id QATEST0001 for a different patient and phone | Accepted with no duplicate warning | FAIL (see defects) |
| ALD078 | Functional | Interactions filters | Funnel = Case status list; second icon = All interactions / Follow ups | Both open sheets; active filter shows a green dot; "Created by me" chip highlights | PASS |
| ALD079 | Functional | Interactions search | Search by phone 9000000077 and by "dup" | Correct single record both times; case-insensitive partial name | PASS |
| ALD080 | Functional | Master Search | Search known phone 1234567890 | Admissions from another hospital (Care Test Branch) with Profile and Tasks; date-range filter shown | PASS |
| ALD047 | Negative | Master Search | Search Adm Id QATEST0001 / phone 9000000077 | "No matches" because they have no case (interactions are not searched) | PASS with observation: users may expect interactions to be found |
| ALD081 | Functional | Admission tasks | Tasks on an admission | Pipeline Admission details, Patient discharge, Upload document, Bill verification, Disbursal, Repayment, each "Not yet reached" | PASS |
| ALD020 | Positive | Leave | Apply for leave: Earned, 24 Dec, reason "QA test leave", Submit | Toast "Leave request submitted"; 24 Dec turns Pending; request card shows reason | PASS |
| ALD082 | Functional | Leave | Change start date to 24 Dec | End date follows start; "apply up to" limit moves from 3 Jan to 18 Jan; total days 1; balance 26 to 25 | PASS |
| ALD112 | Edge | Leave | Open start date picker | Past dates (1-8 Dec) are selectable; dates beyond balance greyed out | NOTE: confirm whether back-dated leave is allowed |
| ALD021 | Positive | Leave | Cancel the pending request | Confirmation "Cancel this leave request? This can't be undone."; toast "Leave request cancelled"; Cancelled count 3 to 4 | PASS |
| ALD113 | Edge | Leave | Pending tab with zero pending | Empty state says "You haven't applied for leave yet" although other requests exist | FAIL (wording) |
| ALD083 | Functional | Today | Open "Change" hospital | List of the 2 assigned hospitals with Save hospital; closed without change | PASS |
| ALD084 | Functional | Performance | This month tab and Show incentive | 11 interactions / 1 onboarding / 1 discharge for me; incentive page shows 13 of 50, pace 1.4/day, ~45 by month end (89%), 32 more for 90% slab | PASS (math verified) |
| ALD114 | Edge | Performance | Compare default hospital | Hospital progress defaults to "test carefi hospital delhi" while Today's hospital is "another test" | NOTE: confirm intended default |
| ALD085 | Functional | Leads | Open Leads | Counts New/Assigned/Converted/Not converted, search, filter, per-lead actions (Assign to me, Create interaction, Not converting, Unassign, edit) | PASS |
| ALD048 | Negative | Leads | Mis-tap on "Assign to me" (test lead TL002) | Counts moved 246/3 to 245/4; Unassign restored 246/3 | PASS (reversible); no confirmation before assigning |
| ALD115 | Edge | Leads data | Lead "Ram Sharma" | Phone shown as "220" (3 digits) | NOTE: data quality, invalid phone accepted |
| ALD022 | Positive | Reports | Interaction Report, hospital test carefi hospital delhi, date range Today, Generate Report | Toast "Report requested - it will appear below once ready"; new Interaction Report 9 Dec 1:03 pm listed as Ready at the top (download not tested) | PASS |
| ALD049 | Negative | Reports | Open date range list | Presets Today, Yesterday, Last 7 Days, Last 30 Days, more; choosing Today closes the picker and enables Generate Report | PASS |
| ALD086 | Functional | Leads | Upload lead source | Opens the system file picker (Recent, Images, Audio, Videos, Drive); cancelled with Back, no upload, Leads unchanged | PASS (observation: picker shows all file types, no visible restriction) |
| ALD087 | Functional | Today | Tap Check out | Dialog "Check out now?" with time on shift 16m and Checked in at 12:48 | PASS |
| ALD050 | Negative | Today | Check out dialog > Keep working | Dialog closes, still Checked in, timer continues | PASS |
| ALD051 | Negative | Today | Check out dialog > Check out while Developer options are on | Blocked with "Developer options are on. Turn off Developer options in your device settings before checking in." Back returns to Today, still checked in | FAIL (wording says "checking in" during a check-out; the block itself works) |
| ALD088 | Functional | Today | Check out completes and records end time | Not possible on this phone because Developer options must stay on for testing | NOT RUN (needs a phone with Developer options off) |
| ALD116 | Edge | Today | Live timer vs clock | 12:48 to 13:04 shows 16m (correct); at 13:05 it still showed 16m instead of 17m | NOTE: timer may refresh only at intervals, confirm |
| ALD023 | Positive | Session | Drawer > Log out > Cancel | Dialog "Log out? You'll need to sign in again to continue." Cancel keeps the session | PASS |
| ALD024 | Positive | Session | Drawer > Log out > Log out | Returns to login screen with email and password cleared | PASS |

### Exploratory observations (not formal cases)
- Samsung keyboard clipboard panel can open over login fields; not an app issue.
- The 2 interaction records with Adm Id QATEST0001 cannot be deleted from the app (no delete control seen); backend cleanup needed.
- Report Issue badge in the drawer changed between visits (37, then 1); confirm what it counts.
- Screens render only via screenshots (React Native); a UI dump returned the launcher, so automation needs Appium or accessibility ids.

## Summary of this run

116 test cases: 24 positive, 27 negative, 37 functional, 28 edge. Executed 77 (PASS 67, FAIL 5, NOTE/needs confirmation 5); NOT RUN 39.

## Defects found this run

1. **Onboarding repeats on every cold start** even when Camera, Notifications and Location are already Allowed (reproduced twice).
2. **Password stays visible after the app is backgrounded and resumed** (observed once; needs one more check).
3. **Observations to confirm**: leaderboard rank order vs percentage; Report Issue shows other staff's tickets with patient names.
4. **Duplicate Adm Id accepted** for a different patient and phone, no warning (ALD111).
5. **Leave Pending tab empty-state wording** says "You haven't applied for leave yet" when other requests exist (ALD113).
6. **No confirmation on "Assign to me"** in Leads, and no inline reason when Create Interaction is disabled (usability).
7. **Check-out block message says "before checking in"** when the user is checking out (ALD051).
8. **Launch log noise**: OTA update check fails with a download HTTP error and "No compatible update for this binary" on every launch (not user-visible; for developers).

## Not tested and why

- Anything that creates or changes data (see list above) until you say which to run.
- Report an issue Submit and Send code with real accounts: they message support or a real person.
