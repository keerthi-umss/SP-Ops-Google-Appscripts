# Attendance Tracker — Documentation Index

> **Last Updated:** 2026-12-07 | **Version:** `1.001764` (`2026-12-07T08:01:37.2568933Z`)
> **App Name / ID:** `Attendance Tracker` (`Untitledspreadsheet-1001449784` / `1b3ed991-7df8-45bd-bb9b-ab97aac1883d`)
> **Primary Owner:** Corporate Workspace Owner (Plan 6, Subscription 7; identity redacted)

---

## What This App Does

Attendance Tracker manages daily volunteer and participant attendance across Seva departments and categories (`STV`, `LTV`, `SPAS`, `SPPD`). Scheduled Apps Scripts archive yesterday's data, import daily rosters, generate slot-based attendance rows, and produce multi-day reports. POCs, coordinators, and follow-up staff mark attendance (`Present`, `Absent`, `Late`, `Sick`), log absence reasons/actions, assign `BH` volunteers, and administer master data.

---

## User Roles & Access Levels

Platform `UserRoles`: `User` (default), `Admin`. App `Role` (`Role_Name`) is checked via `Users_Auth_ReadOnly`:

|Role|Who Uses It|What They Can Do|What They Cannot Do|
|---|---|---|---|
|`Admin`|Administrators|Access `Admin Ops`, mark anytime, WhatsApp, Reports, edit all `Users`|Bypass Google login|
|`FollowUp`|Follow-up leads|`Observations`, summaries, WhatsApp, Reports, mark after `Start_Time`|Edit `System Lookups`/`App Menu`/`Belongs To Group`, assign `Admin`|
|`Coordinator`|Coordinators|`Home`, mark in slot windows, `My Team`, edit `POC`/`Cluster-POC`|Override slot windows, view `Observations`|
|`POC` / `Cluster-POC`|Dept POCs|Mark in slot windows, log `Reason`, `My Profile`, tomorrow roster|Mark outside slot window, manage `Users`/`Role`|
|Inactive/Unlisted|Other users|Routed to `Unauthorized Access`|Access `Home`, attendance, admin views|

---

## Critical Dependencies

|Dependency|Type|Purpose|Impact if Unavailable|
|---|---|---|---|
|[Attendance Tracker - Backend](https://docs.google.com/spreadsheets/d/1___eri8q2vVwmwrh0jq_iYJFKtCgLa9qee7KIOS42TU)|Google Sheet|Primary datastore (17 tables + `Sheet Lookups`)|Full app/script outage|
|`Attendance_Tracker_All_Scripts_Combined.txt`|Apps Script|6 time triggers + `onOpen` sync/archive/reports|Daily rows/reports halt|
|`1H_HjlC8PK8_V-HdjWuh-hl53Y1tn8PE8g0VX5j-COkG2OBJqRZDliB2P`|Apps Script|Bot tasks: user/dept emails & `BH` update|Bot emails/`BH` sync fail|
|[Search Records + Reports](https://docs.google.com/spreadsheets/d/1nX9r5Va8cvdDOe5cP-EDMWj8UxdLYFKYSf9tf61nzkM/edit?usp=drivesdk)|Google Sheet|Opened via `Home` (`Admin`/`FollowUp`)|Search/reports link breaks|
|180-Day Archive (`11uP1gzrOHWiFHVHVOHFxFs_jv3_57nZyOMdP4X6MnYk`)|Google Sheet|Target for >180-day archiving|Historical archiving fails|
|Google Sign-In (`google`)|Auth|Authenticates `USEREMAIL()`|Login/auth checks fail|

_(`googleCalendars` is empty.)_

---

## Documentation File Map

|File|Covers|Load When...|
|---|---|---|
|`01_APP_OVERVIEW.md`|Business context, users, journeys, integrations|Understanding purpose/workflows|
|`02_DATA_ARCHITECTURE.md`|Sheets inventory, `QUERY`, external sheets, cadence|Checking data origin/flow|
|`03_APPSHEET_SCHEMA.md`|18 tables, columns, virtuals, 19 slices, 87 views|Checking schema/views|
|`04_LOGIC_AND_AUTOMATION.md`|57 actions, 4 bots, 3 tasks, 25 rules, Risk Map|Checking automations/risks|
|`05_SCRIPTS.md`|26 `.gs` files, triggers, I/O, helpers, Risk Map|Checking Apps Scripts|

---

## Quick Glossary

|Term|Definition|
|---|---|
|`STV` / `LTV`|Short-Term / Long-Term Volunteers (`STA Attendance Tracking`)|
|`SPAS` / `SPPD`|Ashram Support / Permanent-Duty Volunteers (`SP Attendance Tracking`)|
|`BH` / `BHS` / `BHNS`|Biksha Hall unassigned (`BH`) vs. assigned (`BHS`/`BHNS`) `SPPD` areas|
|`Belongs_To`|Group key routing menus, filters, and sync scripts|
|`Users_Auth_ReadOnly`|Read-only `=QUERY(Users!A:M)` mirror for auth checks|
|`Sheet Lookups`|Script-only tab holding `Operation_Type` and `Should_Run` flags|
|`Alert Action`|Script error/fallback log purged after 3 days|

---

## Known Gotchas & Non-Obvious Behaviours

- **`Mark Present SP` / `Mark Sick SP` bugs:** `Mark Present SP` uses `IF([Attendance_Status]="Present","Present","Not Marked")` (cannot mark `"Present"` from `"Not Marked"`); `Mark Sick SP` uses `IF([Attendance_Status]="Absent","Absent","Not Marked")` and `IF([Reason]="Sick","Sick","")`.
- **Daily row wipes:** `mainAttendanceTrackingRunner` deletes rows 2+ in `STA`/`SP Attendance Tracking` after archiving and clears/repopulates `Participants` by `Belongs_To`.
- **`Users_Auth_ReadOnly` quirk:** Keyed on `_RowNumber` via `=QUERY(Users!A:M)`; col M is `Email_Notify_To_Admin` in `Users` vs. `Is_Manual_Read` here.
- **External bot script missing:** `1H_HjlC8PK8_V-HdjWuh-hl53Y1tn8PE8g0VX5j-COkG2OBJqRZDliB2P` is absent from `Attendance_Tracker_All_Scripts_Combined.txt`.
- **Internal tables:** Never edit `_Per User Settings` or the 8 `Process for ...` / `... Output` tables.

---

## How to Use This Documentation (Instructions for LLMs)

You are reading the master index for Attendance Tracker AppSheet documentation.

**Step 1:** Read this entire file before doing anything else.

**Step 2:** Based on the task, load the relevant files:
|Task type|Load these files|
|---|---|
|Understanding the app|`01_APP_OVERVIEW.md`|
|Data source / IMPORTRANGE questions|`02_DATA_ARCHITECTURE.md`|
|Column / table / view questions|`03_APPSHEET_SCHEMA.md`|
|Automation / action / bot questions|`04_LOGIC_AND_AUTOMATION.md`|
|Script / background code questions|`05_SCRIPTS.md`|
|New feature or change|ALL files|

**Step 3 — Before proposing any change:**
1. Identify affected tables/columns from `03_APPSHEET_SCHEMA.md`
2. Check `02_DATA_ARCHITECTURE.md` for upstream IMPORTRANGE sources
3. Check `04_LOGIC_AND_AUTOMATION.md` for automations referencing affected fields
4. Check `05_SCRIPTS.md` for scripts reading/writing affected sheets
5. Flag ALL risks before proposing implementation steps
6. State assumptions explicitly

**Do NOT:**
- Modify computed columns without checking their formula source
- Modify IMPORTRANGE source sheets without checking all downstream consumers
- Assume a column is unused just because it has no AppSheet formula — check scripts too
