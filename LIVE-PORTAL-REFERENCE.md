# Live lecturer portal: reference for the prototype

Walkthrough of https://lecturers.cubbes.app on 9 Dec 2026, read-only (nothing created, edited or submitted). Account: a University of Lagos lecturer, Under-Graduate context. No student names or emails are recorded here.

Use this to keep `index.html` in step with what is live. "Prototype" below means `index.html` at commit 5184f05.

---

## 1. Shell

| | Live | Prototype |
|---|---|---|
| Sidebar | Avatar, name, university · CONTEXT card ("Under-Graduate", Switch program type) · TEACHING PORTAL: Dashboard, Courses, Calendar, Resources, Announcements · ACCOUNT: Settings, Logout · Cubbes logo | Same pattern, plus **Exam prep** and **AI Intelligence** in the nav; context shows "Full-time · Group A" |
| Top bar | Page title, bell with unread count | Same |
| Routes | `/`, `/courses`, `/courses/detail?course=ID&pt=bsc&el=Under-Graduate&ay=2025%2F2026&tab=…`, `/calendar`, `/resources`, `/announcements`, `/settings?tab=…`, `/analytics` (not in nav), `/login` | Single page, `showPage()` |
| Login | "Welcome to Your Lecturer Portal" · "Enter your details to access your account" · Email, Password, **Continue**, Forgot your password? · Left panel: "All-in-One Platform for Lecturers", "Manage lectures, attendance, courses, and assessment, all in one place.", "Trusted by 12,000+ lecturers" | Sign In button, demo copy, then a program-type step |
| Context | Program types are bachelor-level ("bsc", "Under-Graduate") | Full-time / Part-time / Sandwich + Group A/B/C |

Notifications panel: "Notifications · N unread · Mark all read · ×". Items like **Attendance summary**: "You held {course} today and {n} students were in your class." · "4 hr ago · CAT 101". Footer: **Manage notification settings**.

## 2. Dashboard

- "Welcome back, {Full name}" · "Here's what's happening in your classes today." (photo avatar)
- Stat cards: **Current Courses · Current Students · Total Announcements · Topics Left**. Prototype uses Needs Grading and Avg. Attendance instead of the last two.
- Alert card: "Average attendance is 34%" · "Below the recommended 70% threshold" · **Send reminder** · dismiss ×.
- No "Live Now" banner (the prototype has one).
- **Today's Teaching Plan** (View Calendar): row = course title, "CODE • 1:00 PM – 2:00 PM • Venue Room", button **View Course**.
- **Action Needed** (link **View Insights**, goes to /analytics). Empty state: ✅ "Nothing pending" · "No material requests, ungraded submissions or draft announcements". The empty-state copy already names material requests, so the spec's material-request item fits here.
- **Need help?** card: "If you need help setting up your account or have any questions, our support team is here for you." · **Contact Support**.

## 3. Courses

- Subtitle: "All courses you are teaching. Active sessions are open for engagement." · **+ Add Course**
- Filters: search "Search by course title or code", **All Levels** (100–800), **All Status** (Active / Ended).
- Card: code · status chip · session year · ⋮ menu · title · 👥 N students · 🏛 DEPARTMENT · 🗓 N attendance sessions · Syllabus Progress bar + %.
- ⋮ menu has one item: **Remove Course**.

### Add Course (live today)
- Modal "+ Add Course": "Select an existing course to review its details before adding it."
- **Use existing department course**: one searchable dropdown ("Search department courses...") of every department course as "CODE — Title". It lists courses the lecturer already teaches and has duplicate records (e.g. two CSC 324s; "CSC320" and "CSC 320"). One course at a time.
- Footer: "Can't find your course? **Enter new record**"
- New record view: "+ Add Course — New Record", "← Back to course list", "Enter the details of your course. Fields marked * are required."
  - Course Title*, Course Code* ("e.g. CSC 401"), Course Units* (default 3), Academic Year* (2026/2027 … 2022/2023), Program Type* (Bachelors), Department*, Level* (100–800), Semester* (1st/2nd), **At Risk Threshold (%)** (default 70; "Students below this attendance % are flagged "At Risk" on the Students tab. Default is 70%."), Course Description.
  - Button: **Confirm and add course**.
- Spec differences: the spec adds multi-select, a "carry over" list, greying out courses already taught, and an optional end date. **At Risk Threshold** and **Level** are live but missing from the spec/prototype form.

## 4. Course page

- "Course Details" · "← Back to Courses" · title + status chip · code · description · "👥 31 students · 2025/2026 · 3 units"
- Buttons: **Edit Course** · **Session Management**
- KPI strip: Course Progress · Average Attendance · Attendance Sessions · Next Class ("Not scheduled")
- Tabs: Overview · Students · Attendance · Assignments · Assessments · Resources · Announcements. The prototype also has **Outcomes (OBE)**.

**Overview:** "Syllabus Progress Tracker" + **+ Add Topic**. Summary: Overall Progress %, Topics Completed (3/4), Hours Completed (6/8h). Topic rows: completion ✓, title, **+ Assign lecturer**, subtopics with ✓, hours, edit / delete. Right column **Course Information**: description, Department, Instructor, Status, Session, Program, Credits.

**Students:** KPIs Total Enrolled · Active · At Risk (below 70%). "Current Students" · ↓ Export CSV · All Status (Active/Inactive) · Risk Filter (At Risk (below 70%) / Not At Risk). Columns: Student (name + email) · Matric No. · Level · Department · Status (Active/Inactive + "At Risk" chip) · Attendance ("3 of 11") · Attendance % · Assessment Avg · Action (**Remove**). Pagination "Showing 1–10 of 31", Rows 10/25/50/100.

**Attendance:** "Attendance Management" · "Track and manage student attendance" · **Upload Past Attendance** · **+ Start Class**. Sub-tabs Session History / Current Session. "Attendance History · N sessions recorded" · All Status (Ended/Active) · ↓ Export CSV. Columns: Date · Topic · Type (Physical) · Present · On time · Late · Status · Created By ("You") · Action(s) (···).

**Start Class dialog** (from "+ Start Class"; taken from a screenshot of the live dialog, 9 Dec 2026):
- Title "Start Class". A banner for the mode: **Virtual Class.** "A meeting link will be generated automatically. Students can join via the app."
- Fields: Class Topic (from the syllabus) · Class Mode (e.g. "Virtual (Online Call)") · Class Platform (e.g. Zoom) · Class Duration (e.g. "30 mins") · Attendance Duration (e.g. "30 minutes") · Late Threshold ("No late marking", …).
- ☐ **Record this class**: "Recording starts when the class begins. When the class ends, Cubbes saves the recording so you and your students can watch or listen to it in Cubbes." **Recording is not available on free personal accounts.** Google Meet needs paid Google Workspace (Business Standard or higher, or Education Plus / Teaching & Learning), not @gmail.com. Zoom needs a paid plan (Pro or higher), not free Basic. Microsoft Teams classes can't be recorded in Cubbes yet.
- If Zoom isn't connected: **Connect your Zoom account.** "Zoom classes are hosted on your own Zoom account (personal or your school's Zoom)." · **Connect Zoom account** · ▸ "Using your school's Zoom account?" The Start Class button looks disabled until Zoom is connected.
- Not seen yet; the prototype guesses these, so check them against live: the label for the physical option ("Physical (In Class)") and its banner (the original geolocation wording); the full option lists for platform and durations; what shows for Google Meet and Teams; the text behind "Using your school's Zoom account?"; and the button label (cut off in the screenshot; prototype uses "Start Class").
- The attendance history Type column shows "Virtual" for online classes.
- **The prototype differs here on purpose (proposal, 9 Dec 2026):** the prototype's Start Class is a calmer redesign, with no yellow banner or boxes and everything shown in full. Order: Class Topic → Class Duration · Attendance Duration · Late Threshold (one row) → "How are you teaching?" cards (In person: "Students check in from the classroom"; Online: "We create the meeting link for you") → for online, a Platform dropdown whose options show their connection status ("Google Meet · Connected", "Zoom · Not connected"), one grey "Zoom isn't connected yet. Connect Zoom" line when needed, then a Record this class switch with a one-line hint for that platform (off for Teams) → Cancel / Start Class, with a note when Start Class is disabled. The live layout above is what's actually shipped.

**Assignments:** "Assignments · N assignments total" · **+ Create Assignment**. Empty: 📝 "No assignments added yet" · "Add your first theory assignment to get started. You can choose between typed answers or handwritten snap-and-submit options." · **+ Create Your First Assignment**.
- Create Assignment modal: **Publish** / **Save Draft** at the top · Assignment Title* ("e.g. Memory Management Essay") · Due Date & Time* · Total Points (auto-calculated) · Late Submission (Allow with penalty / Do not allow) · Late Submission Penalty (% deducted per late submission)* · Instructions · Questions (+ Add Question; Q1 with Points, Remove).

**Assessments:** "Assessments · N assessments total" · **+ Create Assessment** · empty "No assessments yet."
- Create Assessment modal: **Save Draft** / **Publish** · TITLE ("e.g. Mid-Semester Quiz") · MODE: **In-class** (Physically present) / **Open** (Anywhere in time window) · 📍 CLASSROOM LOCATION ("Your current location will be captured when you publish this assessment. Not in class yet? Save as draft, or update your location after publishing.") · ASSESSMENT CODE (auto, e.g. "CSC 326-6TW4", "Auto-generated · share with students") · START / END DATE/TIME · DURATION (MINS) · TOTAL POINTS (auto) · INSTRUCTIONS · Randomize questions · Auto-submit on timeout · RESULT VISIBILITY (Hide until lecturer releases / Show after closes / Show immediately) · Bulk upload (↓ Template, ↑ Upload CSV) · Questions with "Points used: 10 / 10", MCQ (A–D) and True/False · + MCQ Question · + True / False.

**Resources (course):** "Course Resources · N resources" · **+ Upload Resource** · empty "No resources uploaded yet."

**Announcements (course):** "Course Announcements · N announcements for this course" · **+ New Announcement** · empty "No announcements for this course yet."

### Edit Course
Same fields as the new-record form, prefilled, with **Save Changes**. No course list.

### Session Management (live today)
"End and archive the active session for this course, or start a fresh one. Archived records become read-only and remain viewable but cannot be mixed with the next session." · CURRENT SESSION "2025/2026 · 2nd · bsc" · **End & Archive 2025/2026** · **Delete 2025/2026 (created by mistake / test)** · **Start New Session** · **View Previous Sessions**.
The spec replaces this with **End semester** (Finish my teaching / End for everyone). Live still has the Delete option, which the spec doesn't mention.

## 5. Calendar
"View scheduled classes and start attendance from your lecturer calendar." · Refresh · **Add Class** · Month / Week / Day · "December 2026 · N scheduled session" · Prev / Today / Next · a "+" on every day cell ("Add class on YYYY-MM-DD") · side list **Sessions in View**: "CODE — Title", "2026-12-09 · 1:00 PM - 2:00 PM", "Venue · Room", **Start Class**.
- Add New Class modal: "Schedule a new class session for your course." · Course · Topic (Optional, from the syllabus) · Date · Start Time · End Time · Venue ("e.g., Main Campus, Lab Building") · Room ("e.g., Room 101, Lab 3") · Notes (Optional) · ☐ "Make this a recurring class — Repeat this class at a set interval until an end date" · **Schedule Class** / Cancel.

## 6. Resources
"Upload files or add links. Students see resources immediately with no admin review required." · Refresh · **Upload Resource** · "All Resources · N Resources" · search · All types (Documents / YouTube / External Links).
Columns: Title · Type · Course ("CODE - Title") · Uploaded · Views ("0 students · 0 opens") · Size · Action (View, delete). Rows 5/10/25/50/100.
- Upload Resource modal: "Resources are visible to students immediately after uploading." · Course (**All courses (global)** or a course) · Resource Type (Upload PDF / YouTube Link / External Link) · file drop "Click to select a file · PDF only — max 25 MB" · Title* ("e.g. Week 3 Lecture Notes") · Description (Optional) · **Save Resource** / Cancel.

## 7. Announcements
"Publish now or save as a draft. Published announcements cannot be edited." · Refresh · **New Announcement** · filters All statuses / All courses / All types (General, Exam, Assignment, Schedule) · search. Card: title · course link · type chip · date · comment count · status (Published) · View · delete. Right **Summary**: Published N, Drafts N.
- New Announcement modal: **Publish Announcement** (top) · Course* · Title* · Type (General/Exam/Assignment/Schedule) · Message* · Images (Optional; JPG, PNG, GIF, max 5 MB each, up to 6) · ☐ **Add a poll** ("Ask students a quick multiple-choice question alongside this announcement.") · Priority (Low/Medium/High) · Publish Options (Publish now / Save as draft).

## 8. Settings
"Manage your lecturer profile, notification channels, and account security." Tabs (`?tab=`): **Profile · Notifications · Appearance · Integrations · Security**. Prototype has "Language & Timezone" instead of Integrations.
- Profile: "Profile Information · Your name and contact details as shown to students and your institution." · role chip "Lecturer" · Change Photo (JPG or PNG, up to 5MB) · Full Name, Email Address (locked), Phone Number, Birthday (optional), Staff ID, Designation, Specialization, Department (locked), Faculty, Institution, Address, Bio / Short Description · Save Changes / Discard.
- Notifications: "Notification Preferences · Choose your activity notifications and weekly report emails. Weekly reports arrive on Monday and recap the previous week." Table NOTIFICATION / WEB / EMAIL: Assignment submissions · Assessment completions · Upcoming class reminder · Post-class attendance summary · Scheduled announcement published · Low attendance alert · Student comments on announcements · Weekly activity report ("A Monday email covering attendance, new students, coursework, course progress, and announcement engagement from the previous week."). **Save Preferences**.
- Appearance: "Personalise the portal display for this browser." Theme Light / Dark / System.
- Integrations: "Accounts used to host your virtual classes." **Google Meet** (connected account, Change account, Disconnect) · **Zoom** (Not connected; "Using your school's Zoom account?"; Connect Zoom).
- Security: Change Password (Current, New, Confirm, Update Password) · Active Sessions ("Devices currently signed in to your account.").

## 9. AI Intelligence (/analytics, live but not in nav)
Reached only from Dashboard → Action Needed → **View Insights**. This is the prototype page shipped as-is: it shows a **"PROTOTYPE VIEW: Has data / No data yet"** toggle and greets **"Hi Samson!"** whoever is signed in. Has "Analysing {University} • {Context}", Switch Program Type, Chat with Cubbes (suggested prompts, History, New chat), and Generate material (Assignment, Assessment, Lecture notes, Announcement; "See all 8 types →"). **Flag for Samson: the demo toggle and hard-coded name are visible in production.**

---

## Gaps: prototype vs live (to update)

**Make the prototype match live (existing features):**
1. Dashboard stats → Current Courses, Current Students, Total Announcements, Topics Left. Add the attendance alert card (Send reminder / dismiss) and the Need help card. Drop or keep Live Now as a proposal.
2. Login copy (Continue, "Enter your details…", "Trusted by 12,000+ lecturers"). Decide whether the program-type step stays as a proposal.
3. Context labels: Under-Graduate / bsc rather than Full-time / Group A (or keep both as a proposal for schools with groups).
4. Course card ⋮ → Remove Course.
5. Add Course / Edit Course forms: add **Level** and **At Risk Threshold (%)**; units default to 3; button labels "Confirm and add course" / "Save Changes".
6. Course page: Overview topic rows with **+ Assign lecturer** and hours; Students table columns and Remove; Attendance sub-tabs, Upload Past Attendance; Assignment/Assessment modal fields above (mode In-class/Open, location capture, assessment code, result visibility, CSV bulk upload, late-submission penalty).
7. Calendar side list "Sessions in View" + Start Class; Add Class fields (Venue + Room, recurring).
8. Resources: "All courses (global)" option, Views column (students · opens), PDF-only max 25 MB.
9. Announcements: Add a poll, Images (up to 6), Priority, Publish Options, Summary card, comment counts.
10. Settings: Integrations tab (Google Meet / Zoom) instead of Language & Timezone; Notification Preferences list and weekly report.
11. Notifications: "Attendance summary" item type and "Manage notification settings".

**Proposals in the prototype that aren't live (keep, mark as new):** setup checklist; material-request alerts; multi-select Add Course with carry-over; End semester (replacing Session Management); semester-ending prompts; Exam prep; Outcomes (OBE) tab; Live Now banner.

**Spec questions the live app raises:**
- Live Session Management has "Delete {session} (created by mistake / test)". Should End semester keep a delete path for mistaken sessions?
- Live Add Course lists courses the lecturer already teaches and has duplicate department records. The spec's greying-out needs the offering key (code + year + semester + programme), and the duplicates need cleaning by Content Ops.
- The At Risk Threshold is per course on live. Should the semester-ending and material-request logic read it, or stay fixed?

## Built from the V1 re-design spec (Course enrolment & session flow), 9 Dec 2026

These screens go beyond live. They come from Morenike's "V1 RE-DESIGN COURSE ENROLMENT & SESSION FLOW" doc, built from its designs with some improvements. Everything else still mirrors live.

| Area | Where in the prototype | What changed vs the spec designs |
|---|---|---|
| 1. Add Course | Courses → + Add Course (3-step wizard) | Duplicate-record check while typing; "existing class" check offers *request to join* or *create a separate class with a reason* |
| 2. Courses list | Courses | Search + session / semester / status filters; cards show stats as number + label (Students · Lecturers · Groups when present · Classes held), no "You: role" line, progress aligned at the bottom |
| 3. Course header | Course page | Code + status chips, title, one meta line; Edit Course + "Class settings ▾" (Session management, Enrolment settings); stat row of four equal columns (ENROLLED · AVG ATTENDANCE with bar · TAUGHT with bar · GROUPS with "View groups →"); requests live only in the Requests tab (last tab, with a count). Overview: Course outline (one bar + one line, one status line per topic, subtopics fold, ⋯ menu) beside About this course (facts + lecturers) and Evaluation (empty state with Create). Groups appear only in the Groups tab; the tab shows an amber dot when a group has no lecturer or students aren't in a group |
| 4. Edit Course | Course page → Edit Course | Splits the shared course record from this class; academic period locked |
| 5. Enrolment settings | Course page → Enrolment Settings | Class code + link with copy/regenerate; institution-managed shown but disabled |
| 6. Students | Students tab | "Current Students": search by name, matric number or email; Group, Status (All / Active / Inactive / Withdrawal pending / Completed / Withdrawn / Removed) and Risk filters; columns Student (name + email), Matric No., Department · Level, Group, Status, Attendance (% with "x of 13 classes"), Assessment avg, ⋯ (Move to group, Remove from class). Inactive = hasn't attended a class yet; select students → Move to group (past attendance stays on their record); removal needs a reason; join and withdrawal requests (with history) in their own Requests tab |
| 7. Teaching team | Overview → About this course → Lecturers | Lecturers are onboarded by Cubbes, so there is no invite and no lecturer join requests; ⋯ on a co-lecturer: change role, remove from this class |
| 8. Session management | Course page → Session Management | Lifecycle strip; Closing → Archive with outstanding-work check and co-lecturer approval; previous sessions; reactivate needs a reason; coordinator handover before leaving; delete blocked once there is history |
| 9. Teaching groups | Groups tab | **Light version:** a card per group (name, Edit, lecturer or "No lecturer · Assign", Students · Attendance · Taught, View students →); a banner for students not in a group; create/edit is name + one lecturer; delete blocked while it has students. How students get a group (pick their own / lecturers assign) is a pill beside the group count, with "Change" opening a two-option dialog |
| 10. Audience picker | Start Class, Assignment, Assessment, Resource, Announcement, Evaluation | One "Who is this for?" dropdown (All students / each group, with counts); hidden when the course has no groups |
| 11. Learning context | Resource (linked topic), Announcement (attach item), attendance history (group column + filter) | — |
| 9b. Groups across teaching | Outline, Assignments, Assessments | **One rule everywhere: create once, choose who it's for, filter by group to follow up.** Outline is shared; ticking a topic asks which groups it was taught to (date + who taught it), topics show a chip per group and "Group C next", and progress counts each group's share. Assignments show "For:", filter by group, submissions have a Group column and filter, and a group assignment can be copied for another group with its own due date. Assessments have a For column, a group filter, and results with average score per group (tap to filter) |
| 12. Evaluations | Sidebar → Evaluations; Overview → Course evaluation | Templates with editable questions; release options; results hidden under 5 responses (and per group); results with distribution, comment samples and by-group view; release to students |

**Courses without groups.** Everything group-related is hidden: Groups tab, Teaching Groups card, Group columns and filters, "Who is this for?", per-group outline chips, assignment "For:", copy for another group, results by group. The roster shows "+ Split into groups" instead; creating the first group turns the group options on. In the prototype, open **CSC 305 · 2025/2026** from Courses to see this (it reuses CSC 401's sample data).

**Marking syllabus coverage (built 10 Dec 2026).** Lecturers tick subtopics; a topic is covered when all its subtopics are, "Partly covered · 1 of 3" otherwise, and ticking the topic box ticks all its subtopics. Every tick records who and when, shown beside the subtopic. Single class: any lecturer can tick; a topic shows "Assigned to …" or "+ Assign lecturer" (assigned is who's expected to teach it, not a lock). Grouped class: the tracker has a "Show progress for" selector. On one group, ticks count for that group and other groups show as chips. On "All groups", each subtopic shows A/B/C chips and ticking opens "Mark covered", with your groups pre-ticked, done groups greyed, and a date and "Taught by". A topic counts as done only when every group has covered it.
