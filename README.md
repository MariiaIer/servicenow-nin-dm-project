# ServiceNow Incident Management & Automation (NIN & DM)

## Overview
A ServiceNow ITSM customization project designed to streamline incident routing, specialized data capture, workflow automation, field-level security, and reporting for two technical production teams (**NIN** and **DM**), supporting both studio engineering and live concert operations.

## Business Challenge
Standard incident forms lack domain-specific attributes, automated live-event triage, and granular field-level access controls required by audio and production engineering teams. This project extends the `incident` table with tailored data structures, UI policies, flow automation, server-side scripting, ACL rules, custom views, and reporting to speed up triage and ensure critical technical details are captured upfront.

## Key Features Implemented

### 1. Organizational Structure & Data Model (`incident`)
- Configured dedicated assignment groups (`NIN` and `DM`) in `sys_user_group` with assigned team members (`sys_user_grmember`) and standard `itil` fulfillment access.
- Created a custom **Music Production & Gear** form section on the `incident` table with domain-specific fields:
  - `u_genre_style` (*Choice*): Industrial Rock, Synth-pop, Electronic, Live / Acoustic.
  - `u_equipment_type` (*Choice*): Synthesizer, Guitar / Bass, Studio Console, Stage Lighting.
  - `u_is_live_concert` (*True/False*): Flags urgent live performance incidents.
  - `u_sound_engineer` (*Reference* → `sys_user`): Links the responsible audio engineer.
  - `u_track_setlist_notes` (*String*): Captures setlist or track-specific technical notes.

### 2. UI Logic, Custom Views & View Rules
- **UI Policies:** Dynamically controls field visibility and mandatory rules based on group (`NIN` / `DM`) and `u_is_live_concert`.
- **Custom Form & List Views (`NIN_DM_Music_Production_View`):** Tailored form layout and list columns for production workflows, paired with a **View Rule** (`NIN & DM Music Production View`) to automatically apply the view for `NIN` and `DM` incidents.

### 3. Workflow Automation (Flow Designer & Business Rules)
- **Flow Designer (`NIN & DM Incident Triage Automation`):** Triggered on `incident` create/update for `NIN` or `DM` groups:
  - When `u_is_live_concert` is `true`: escalates `Impact` and `Urgency` to `1 - High` and posts a `LIVE CONCERT ALERT` entry to `Work notes`.
  - Otherwise (`Else`): posts a standard production triage note to `Work notes`.
- **Business Rule (`Set Assignment Group by Assignee`):** Runs `before` on `Insert`/`Update` when `Assigned to` is populated and `Assignment group` is empty, querying `sys_user_grmember` via `GlideRecord` to automatically assign the matching group.

### 4. Field-Level Security (ACL) & Reporting
- **Access Control (`incident.u_track_setlist_notes`):** Restricts write access (`operation = write`) based on group membership (`gs.getUser().isMemberOf(...)`).
- **Reporting (`NIN & DM`):** Stacked column report filtering `incident` by `NIN` and `DM` assignment groups and breaking down incident counts by `Live Concert` (`true` / `false`) or `State`.

## Screenshots
> Place your exported PNG screenshots inside `/screenshots` using the filenames below.

### Custom Form View & Dynamic UI Policy
![Custom Form View](screenshots/01_custom_form_ui_policy.jpg)

### Custom List View (`NIN_DM_Music_Production_View`)
![Custom List View](screenshots/02_custom_list_view.jpg)

### Flow Designer — Incident Triage Automation
![Flow Designer Overview](screenshots/03_flow_designer_overview.jpg)
![Live Concert Escalation Action](screenshots/04_flow_live_concert_escalation.jpg)

### Server-Side Business Rule (`GlideRecord`)
![Business Rule Script](screenshots/05_business_rule_script.jpg)

### Reporting & Analytics (`NIN` vs `DM`)
![NIN vs DM Report](screenshots/06_nin_dm_live_concert_report.png)

## Repository Structure
- `/update-sets` — Exported XML Update Sets:
  - `NIN_DM_Project_v1_DataModel_UIPolicies.xml` (core data model, choice values, UI policies)
  - `NIN_DM_Project_v2_Automation_Views_ACL_Reports.xml` (Flow Designer, Business Rule, views, View Rule, ACL, report)
- `/screenshots` — Visual walkthrough images referenced in this README.
- `/demo-data` — *(Optional)* Sample XML records for testing.

## How to Install in Your ServiceNow Instance
1. Navigate to **System Update Sets → Retrieved Update Sets**.
2. Click **Import Update Set from XML** and upload `NIN_DM_Project_v1_DataModel_UIPolicies.xml` first, then `NIN_DM_Project_v2_Automation_Views_ACL_Reports.xml`.
3. For each imported Update Set in order (`v1`, then `v2`), open the record, click **Preview Update Set**, resolve any preview items if prompted, and click **Commit Update Set**.
4. *(Optional)* Import sample XML test records via list context menu (**Import XML**) into `incident` or `sys_user_group`.

## Tech Stack
ServiceNow Platform • Incident Management • Form Builder • Dictionary & Choice Lists • UI Policies • UI Views & View Rules • Flow Designer • Business Rules (`GlideRecord`) • ACLs • Reporting