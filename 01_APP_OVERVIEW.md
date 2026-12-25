# Attendance Tracker — Application Overview

---

## Purpose & Business Context

Attendance Tracker is a volunteer and participant attendance management application built for coordinating daily Seva operations across multiple volunteer programs, including Short-Term Volunteers (STV), Long-Term Volunteers (LTV), Ashram Support (SPAS), and Permanent Duty volunteers (SPPD). It replaces manual attendance spreadsheets by automatically pulling daily participant assignments from external program rosters, generating slot-specific attendance records each morning, enforcing department time windows for attendance marking, and feeding multi-day follow-up summaries and historical archives.

---

## Primary Users

| User Type | AppSheet Role | Primary Goal | Frequency of Use |
|---|---|---|---|
| System Administrator | Admin | Manage master tables, monitor live counts across all categories, review observations, access reports, and override slot restrictions | Daily |
| Follow-Up Coordinator | User (App role: FollowUp) | Monitor marked and unmarked counts across groups, review absence observations, contact POCs or volunteers, and inspect reports | Daily |
| Area Coordinator | User (App role: Coordinator) | Mark attendance within department slot windows, coordinate team members, and manage POC/Cluster-POC user entries | Daily |
| Department / Cluster POC | User (App role: POC / Cluster-POC) | Mark daily volunteer attendance during assigned department slots, log absence reasons, and preview next-day volunteer rosters | Daily |
| Unregistered / Inactive User | User (Blocked) | Sees the Unauthorized Access screen explaining they lack active access | Ad-hoc |

---

## Key User Journeys

### Journey 1: Daily Attendance Marking by Department POCs
Before the workday begins, automated background scripts archive the prior day's records, import today's participant assignments, and generate blank attendance rows per department time slot. When a Department POC opens the app, the system verifies their active status; if their user directory record was updated within the past 24 hours, they first see the Manual screen summarizing their department's slot cutoff times before continuing to the Home menu (otherwise they land directly on Home). From Home, the POC selects their volunteer category card, which opens either a card deck or a table view depending on record volume. During the active slot time window, the POC taps inline actions to toggle each volunteer's status as Present, Absent, Late, or Sick. If someone is absent or requires follow-up details, the POC opens the Mark Reason form to record a reason, explanation, and action taken, or uses the WhatsApp action when enabled for that department.

### Journey 2: Follow-Up Monitoring and Exception Handling
Follow-Up leads and Admins land directly on the Home menu, where summary cards display live counts for all active records as well as totals for Present, Absent, Late, and Not Marked participants. Selecting any status card routes them to the corresponding filtered attendance list, where they also see the assigned POC's contact details so they can follow up immediately. To review detailed feedback, they open the Observations view, which groups participants with logged reasons or actions taken by volunteer category and department. When deeper historical lookup is needed, Admins and Follow-Up leads tap Search Records + Reports on Home to open the linked reporting workbook.

### Journey 3: Assigning Unassigned Biksha Hall Permanent Volunteers
Permanent Duty (`SPPD`) volunteers initially placed in the general Biksha Hall (`BH`) pool appear in the SP Unassigned view. Authorized coordinators or admins review these cards and choose to assign a volunteer either to Biksha Hall South (`BHS`) or Biksha Hall North/Support (`BHNS`). Confirming the prompt updates the volunteer's department, reassigns their slot records in the SP attendance tracking sheet, and triggers an automated script notification so downstream records stay synchronized.

### Journey 4: Master Administration and Roster Preview
Admins and Coordinators open Admin Ops to maintain roles, department areas, time slots, volunteer categories, and team member records. Adding a new Seva department automatically creates a default "Today" slot (07:00 AM to 02:00 PM) and sends an email alert to administrators; adding or updating a user's email or department assignments likewise triggers an admin email alert. Separately, POCs can open Tomorrow Participants Roster from Home each evening after the roster import runs to review incoming volunteers for the next day.

---

## External Integrations

| Integration | Type | Direction | Purpose |
|---|---|---|---|
| Google Sheets (`Attendance Tracker - Backend`) | Cloud Spreadsheet | Both | Stores all operational, master, menu, and tracking tables used by the app and scripts |
| Google Sign-In | Authentication Provider | Inbound | Authenticates users via their Google email address before role and status verification |
| External Search Records + Reports Workbook | Google Sheet | Outbound | Opens an external spreadsheet directly from the Home screen for Admins and Follow-Up staff |
| External Roster, Export & 180-Day Archive Workbooks | Google Sheets (via Apps Script) | Both | Supplies source participant rosters and receives exported attendance views, 3/7/30-day reports, and records older than 180 days |
| External Apps Script Automation Project | Apps Script | Outbound | Executes bot-triggered email alerts to administrators and Biksha Hall department sync updates |
| WhatsApp Web / App (`wa.me`) | External URL Link | Outbound | Launches direct WhatsApp chats with participants or roster members when enabled for a department |

---

## App Lifecycle & Maturity

Attendance Tracker is a mature, production-ready operational system (version `1.001764`), originally created on August 10, 2026 and actively maintained as recently as December 7, 2026. It runs on a corporate Google Workspace subscription with 4 licensed subscriber seats and includes full lifecycle automation covering daily attendance generation, external sheet synchronization, multi-window reporting, 180-day archiving, and periodic data purging.

> **Note:** Total historical revision edit count and active end-user headcount beyond the 4 platform subscriber seats are not present in the cleaned metadata export; inspecting the AppSheet editor version history and the user directory spreadsheet would be required to obtain those metrics.

---

## Deployment & Access Details

| Attribute | Value |
|---|---|
| Deployment Status | Ready (Corporate Workspace subscription, private app) |
| Access Type | Specific authorized users (Google authentication required; public access, all-signed-in access, and blanket domain access are all disabled) |
| Editor Access | Corporate Workspace app owner / platform Administrators |
| End User Access | Active users registered in the user directory with an active role; inactive or unlisted accounts are redirected to the Unauthorized Access view |
| Platform | Web (desktop UI enabled) and mobile AppSheet clients (offline launch, sync-on-start, delayed sync, auto background update, and pull-to-sync enabled; full offline caching and local encryption disabled) |

---

## Related Apps & Systems

No sibling AppSheet applications are referenced in the exported app metadata. However, Attendance Tracker operates within a broader Google Sheets ecosystem comprising external volunteer roster spreadsheets (for STV, LTV, SPAS, and SPPD intake), an external Search Records + Reports workbook, a dedicated 180-day historical archive workbook, and a separate standalone Apps Script project that handles bot-driven administrative notifications and Biksha Hall updates.
