# Dropped from the prototype (9 Dec 2026)

The prototype was reset to mirror the live portal (lecturers.cubbes.app) exactly, using the Under-Graduate / bsc context. These are the not-yet-built ideas taken out so they can be rebuilt. Each one is still in git history. The commit after each item is where to find the old version (`git show <commit>:index.html`). The written spec for items 1–6 is in `SPEC-dashboard-onboarding-and-material-requests.md`, which stays in the repo as-is.

> **Update, 9 Dec 2026:** item 3 (Add course) and item 4 (End semester) are now replaced by the V1 re-design spec builds: the Add Course wizard and the new Session Management. See the table at the end of `LIVE-PORTAL-REFERENCE.md`.

## From the lecturer-flow spec (commits 52b9c59 → 144d2cf)

1. **New-course setup checklist** (spec §1). Covered the "Complete setup for {course}" card (dashboard, later a collapsible item in Action Needed), 3 steps (outline, schedule a class, upload resources) with a progress bar, "New · Setup needed / n of 3 done / Next: …" on the Courses page, a setup card on the course page, "{course} is ready" with auto-dismiss, and the first-time per-course onboarding flow. *Commits 52b9c59, 680ddab, 5775109.*
2. **Material-request alerts** (spec §2). Covered the "Students are requesting materials for {course}" item in Action Needed, Upload materials opening that course's Resources with the upload dialog, the "✓ Request for {course} addressed" state, and the email, grouping and backend rules. *Commit 680ddab.*
   - Note: the live Action Needed empty state already says "No material requests, ungraded submissions or draft announcements", so live has some notion of material requests. I couldn't see what a live item looks like, so none is shown.
3. **Add course redesign** (spec §3). Covered multi-select with checkboxes, the "carry over" list of last semester's courses, a Review box, greying out "Already in your courses", the optional "When does this semester end?" date, "Add N courses", and the post-save "Add another new record / Pick from course list / Done". *Commits 680ddab, 144d2cf.* Live is a single searchable dropdown, one course at a time.
4. **End semester** (spec §4). This replaced Session Management. It covered Finish my teaching, End for everyone with co-lecturer approval (Pending, Rejected → Resubmit, Cancel request), the approver's "Dr. X asked to end {course} for everyone" item with the impact preview, the "⚠ N things left" blockers, the one-line-per-course confirmation, "Teach this course again" as a new offering, Past semesters, and the card states (You finished / Ended / Closure pending / Closure rejected). *Commits 680ddab, ec4a25b, 144d2cf.* Live still has **Session Management** (End & Archive, Delete, Start New Session, View Previous Sessions), and the prototype now shows that.
5. **Semester prompts on the dashboard** (spec §4). Covered "Semester ending" (from 3 days before the expected end, with End semester / Remind me later) and "Semester ended" (Add courses). *Commits 680ddab, 144d2cf.*
6. **Demo chips** on the dashboard: "Demo: add a new course", "Demo: co-lecturer closure request", "Demo: semester ending soon", "Reset: material requests", "Reset Exam Prep demo data".
7. **Exam prep** (spec §5). Covered the sidebar item and course-page entry; the home screen with the exam date (set by lecturer or timetable); Prepare your students (diagnostic quiz → "Your diagnostic quiz is live" → recommendations with evidence, Dismiss reasons, connected actions with "Back to Exam Prep"); and Prepare your exam paper (Set up → Choose sources → Build and review → Check and export, saved progress). *Commits fa05ec4, d5bf3a7, e6f6b99.*
8. **Insights brief** under AI Intelligence (replaced by Exam prep before this reset). *Commit a338a39.*

## From the original prototype (commit 1d2fc26) that isn't on live

9. **Program-type step after sign-in.** "Step 1 of 2 — Program type" with Full-time / Part-time / Sandwich cards, student counts and Group A/B/C, plus "Full-time · Group A" across the app. Live signs straight in, and the context card reads "Under-Graduate".
10. **"Live Now" class banner** on the dashboard (Manage Attendance, "n of N checked in").
11. **Dashboard stat cards** Needs Grading and Avg. Attendance. Live shows Total Announcements and Topics Left.
12. **First-time / empty dashboard** with 4 setup steps and an empty stats row, plus the "Prototype state" switchers (returning / new) on the Dashboard, Courses and AI pages. Live's new-account state wasn't visible from this account.
13. **"Today's Class Mode" page** (focused classroom screen). It had no nav entry, and there's nothing like it on live.
14. **Outcomes (OBE) course tab**: institutional request banner, Course Learning Outcomes, per-topic practical applications with draft/approve/publish, and the generate / CLO / block-edit dialogs.
15. **AI Intelligence in the sidebar.** On live the page exists at /analytics but is reached only through Dashboard → Action Needed → View Insights. It stays in the prototype, reached the same way.
16. **Settings → Language & Timezone** tab. Live has **Integrations** (Google Meet, Zoom) in that slot.
17. **"Quick Actions" dialog** (Start Attendance, etc.). There's no entry point to it on live.
18. **Ended-course card with a session-picker overlay** on Courses. Live just filters by Ended status.
19. **"How students join your class"** dashboard card. Not on live.
20. **Sticky "Attendance / More" bar** at the bottom of the phone layout. Not on live.
21. **Create Assignment → "Submission Format" picker** (Typed answers / Handwritten — Snap & Submit, with the "How it works for students" note). The live dialog didn't show it. The live empty state still says "You can choose between typed answers or handwritten snap-and-submit options", so check where that choice lives now. The handwritten submissions review dialog is kept.
22. **Create Assessment → "Program Type" field and "Randomize options" toggle.** Live has only "Randomize questions" and "Auto-submit on timeout".
23. **New Announcement → "Schedule for later" and "Allow student comments".** Live Publish Options are only Publish now / Save as draft. Live adds Course, Type, Images and Add a poll, which are now in the prototype.
24. **Settings → Appearance "Sidebar Colour"** swatches. Live has Theme only.
25. **"View Previous Sessions" button on the course header.** On live it sits inside Session Management, which is where the prototype has it now.
26. **"Today's Class Mode" / Quick Actions** (see 13 and 17). Their entry points were the mobile bar and the dashboard.

## Live bugs noticed (not dropped, just flagged)
- /analytics shows a "PROTOTYPE VIEW: Has data / No data yet" toggle and greets every lecturer as "Hi Samson!". The rebuilt prototype greets the signed-in lecturer by name and has no toggle.
- The live department course list has duplicate records (two CSC 324s and two CSC 522s; "CSC320" and "CSC 320"; "CSC 120" and "CSC 120 .").

## Teaching groups: simplified (9 Dec 2026)

The first build of the spec's teaching-groups flow felt too heavy, so it was cut to a light version (list, one-field create/edit, one switch, one dropdown). Removed, to rebuild later if needed. The full version is in commit history just before this change.

1. **Group workspace:** opening a group gave its own stats and 8 "Teach this group" tiles that defaulted new activities to that group.
2. **Groups tab stat tiles** (Enrolled / Teaching groups / In a group / Not in a group).
3. **Create several groups at once** with capacity per group.
4. **Group details:** description, capacity, Active/Inactive status, group join code, several lecturers per group.
5. **Group settings dialog:** 5 join methods (students pick / pick with approval / lecturer assigns / group code / institution) and "Lock group choice". Replaced by one switch.
6. **Big "Who is this for?" card** (radio buttons + group checkboxes, several groups at once). Replaced by a single dropdown, one group or all students.
7. **Teaching progress by group** in the syllabus tracker, the "All groups" selector there, and "covered for Groups A, B" on topics.
8. **Group change requests** (student asks to transfer, lecturer approves). Lecturers now move students directly from the Students tab.
