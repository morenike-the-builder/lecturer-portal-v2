# Spec: lecturer portal flow improvements (v1)

Prototype: `index.html`. The "Demo" and "Reset" chips at the bottom of the dashboard replay each state.

Owner: Samson implements. Product owns the flow and design.

Four improvements:
1. New-course setup checklist
2. Material-request alerts
3. Add course (single flow, multiple courses)
4. End semester (lecturer-led) and the prompts around it

Principle for v1: keep it simple. Lecturers learn to add courses themselves. Nothing is ever ended or archived automatically.

---

## 1. New-course setup checklist

**Problem:** adding a course to an account that already has courses replaced the dashboard with setup prompts.

**When it appears:** only after a course is added (never on a fresh dashboard), for an account that already has at least one course. An account with zero courses still gets the full first-time onboarding.

**Where it shows (one source of truth, three places):**
- **Dashboard:** a card under the welcome row, "Complete setup for BIO 201". It has a progress bar and 3 numbered steps (Add course outline · Schedule a class · Upload resources). The next step is the primary button. All existing dashboard summaries stay below, unchanged.
- **Courses page:** the new course appears in the course list tagged "New · Setup needed", with "n of 3 done", a progress bar and a **Next: …** button.
- **Course page:** a setup card at the top for that course.

**Multiple new courses:** one card, one block per course. At most 3 are shown, with a "+N more" note.

**Step completion:** driven by data, not clicks: at least one outline topic, one scheduled class, one resource on the course. Completing a step anywhere ticks it.

**Disappears:**
- Dashboard: when all 3 steps are done ("BIO 201 is ready" for about 4 seconds, then removed), or when the lecturer taps ×. Hiding only hides the dashboard card. The Courses page and the course page keep showing the setup status. It returns on next sign-in if steps are incomplete.
- Courses page: the card stays in the list permanently and shows "✓ Setup complete" once done.

---

## 2. Material-request alerts

**Trigger:** a student opens a course with no materials and taps Request materials. As today, the request goes to Content Operations. It now also goes to the lecturer(s) linked to that course.

**Dashboard:** the first item in the **Action Needed** card:
- Title: "Students are requesting materials for BIO 201".
- Body: "Upload a resource to help them begin studying."
- Button: **Upload materials**, which opens that course's Resources tab with the upload dialog open.
- No counts or dates on the item (kept clean on purpose).

**Email:**
- Subject: "Students are requesting materials for BIO 201".
- Body: "Hi Samson, N students opened BIO 201 · Introduction to Cell Biology and asked for study materials. Upload a resource to help them begin studying. PDFs, slides and YouTube links are visible to students immediately."
- Button: **Upload materials**.
- Footer: the frequency rule below.

**Grouping (no email per student):**
- One alert and one email thread per course. Repeat requests from the same student are counted once.
- The first request sends an email immediately.
- Further requests only update the count. They are rolled into a digest of at most 1 email per course per day.
- If still unaddressed, a reminder after 3 days, up to 2 reminders. After that, only the dashboard alert remains.
- Co-taught courses: every linked lecturer is notified. One upload resolves it for all.

**No lecturer linked:**
- The request goes to Content Operations only, flagged "No lecturer linked".
- Notify the department admin or coordinator as a fallback (to confirm with Ops).
- Requests keep accumulating. When a lecturer is linked or claims the course, they see the open alert with the full count.

**Addressed when:**
- A resource is uploaded to that course for the requesting session and semester.
- The dashboard item shows "✓ Request for BIO 201 addressed" for a few seconds, then clears.
- The requesting students get "Materials are now available".
- Content Ops' request closes with it.
- Requests can only be made while a course has no materials, so no new request opens after an upload.

**Backend notes:**
- Match request → course → linked lecturer(s) by course ID and session.
- Store one `material_request` group per course and session: `student_count`, `first_requested_at`, `last_emailed_at`, `reminders_sent`, `status` (open/addressed).
- Resolve on resource-created for that course. Don't resolve on edits or deletes.
- This is separate from the missing-course request (a course doesn't exist), which stays Content Ops only.

---

## 3. Add course

**Problem:** existing-course selection and manual entry were shown together, which was confusing.

**Two paths, never shown together:**
1. **Pick existing courses (default):**
   - Courses taught last semester (just archived) are listed first, tagged "carry over".
   - A searchable list of department courses with checkboxes. The lecturer can tick several.
   - Ticked courses show in one Review box (title, code, units, department, year, semester). Nothing to type.
   - Academic year and semester selectors, and an optional date: "When does this semester end?", applied to all ticked courses.
   - One confirm: "Add course" or "Add N courses".
   - Courses the lecturer already teaches are greyed out ("Already in your courses"). An archived course becomes available again.
2. **Enter new record:** only after tapping "Can't find your course? **Enter new record**".
   - Required: course title, code, units, academic year, department, semester. Optional: description and the end date.
   - One course at a time. After saving: "Add another new record", "Pick from course list" or "Done".

**Acceptance criteria:**
- The manual form is hidden in the initial view.
- Selecting an existing course shows its details without asking for them again.
- Manual fields appear only after Enter new record.
- Both complete flows are never displayed at once.

**Edit Course** (course page) uses the same dialog, prefilled, with Save changes. It has no course list and no back link.

**Every added course** gets its own setup checklist (section 1).

---

## 4. End semester: personal archive vs shared closure (aligned with the Course lifecycle PRD v1, 8 Nov 2026)

The PRD separates three things: a lecturer's **personal archive**, a **shared closure** of the offering, and a **student session change**. The lecturer portal handles the first two. The student session change is a separate student flow.

**Principles:**
- Never automatic. The lecturer decides, because ungraded work may remain. Silence never counts as approval.
- An **offering** is course + academic year + semester + programme/group. A course code alone is never enough to identify one. (The exact group key is still to be verified with Jake before rollout.)
- Terminology: "Session Management" is retired. Use **End semester**, **Finish my teaching**, **End for everyone**, **Teach this course again** and **Past semesters**.
- Nothing is deleted. Archived records are view-only.

**Where:** Courses page **End semester** (all current courses), course page **End semester** (that course), and the dashboard prompts below.

**Dialog: one screen, then a short confirmation.** For each course:
- **Co-taught course** (other active lecturers on the same offering), with a choice (default is the first):
  - **Finish my teaching:** the lecturer's own record is archived. Other lecturers and the students are not affected. The course stays open for them. Pending work never blocks this.
  - **End for everyone:** asks the other lecturers to approve. The course stays open for students until all approve, then moves to their Archived Courses.
- **Sole lecturer:** one action. Ending the course closes it for its students (no peer approval).
- Unfinished items are collapsed under "⚠ N things left". Open submissions and unmarked work **block "End for everyone" and the sole-lecturer close** (proposed for decision D1), with a link to fix each one. Syllabus topics, scheduled announcements and unpublished results only warn.
- The dialog summarises what will happen ("finishing your teaching on 1 course, requesting closure on 1, ending 1 for its students") before the lecturer confirms.

**Confirmation:** one line per course ("your teaching is archived", "closure requested, waiting for Dr. Bello and Dr. Eze", "course ended, 76 students moved to Archived Courses"), with **Add next semester's courses** and **Not now**.

**Shared closure lifecycle:** Pending → Closed, or Rejected → (resubmit) → Pending. The requester can cancel while it is pending.
- **Courses page:** the card shows "Closure pending" with who we are waiting for and **Cancel request**, or "Closure rejected" with the reason and **Resubmit**. A finished course shows "You finished". A closed course shows "Ended".
- **Approver (other lecturer):** the request appears in Action Needed: "Dr. Bello asked to end CSC 305 for everyone", with the offering, an impact preview (students who will move, open submissions, unmarked assessments, unpublished results), the decision history, and **Approve** or **Reject**. Rejecting requires a reason.
- Portal and email notifications go to approvers (backend). Nova shows the request and lets Cubbes admin follow up or approve it with a recorded reason.
- Student notifications are sent only after the closure completes.

**Teaching a course again** is not a separate flow. It is a **new offering** (a new attempt, never the old record reused). Courses the lecturer has finished or closed appear first in the add-course list, tagged "Taught last semester · outline & resources carry over". A course is "already yours" only for the **same offering** (same code, year and semester). Choosing the 2nd semester makes the earlier ones selectable again.

**Events recorded** (what follow-up emails read): `teaching_finished` (personal), `closure_requested` and `course_closed` (shared), each with `course`, `semester`, `program`, `expectedEnd` and `recordedAt`.

**Dashboard prompts (neither ends anything):**
- **Semester ending:** shown from 3 days before a course's expected end date while it is still open. Buttons: **End semester**, **Remind me later**. Only courses with an expected end date can trigger it.
- **Semester ended:** shown after a course is finished or closed and nothing new has been added. Button: **Add courses**. Disappears when a course is added.

**Not in the lecturer portal:** student Archived Courses, CGPA and carryover handling, the Nova approval queue and the archived-record correction and reopen flows. Those are in the PRD for the student app, Nova and the backend.

---

## 5. Exam prep (prototype)

A workspace in its own sidebar item, also reachable from the course page. Sample data only.
- **Home:** the exam date (set by the lecturer, or from the university timetable; asks if missing), then two options: **Prepare your students** and **Prepare your exam paper**. Progress is saved, with **Continue your exam paper** for returning lecturers.
- **Prepare your students:** with no results, **Create a diagnostic quiz** (opens the assessment dialog with the course filled in), then "Your diagnostic quiz is live", then early results with participation stated. With results, a few prioritised recommendations, each with evidence, a Dismiss option (Already addressed / Not relevant), and connected actions (share a resource, create a revision quiz, schedule a revision class, remind selected students) that carry the course, topic and audience into the existing dialogs. After each action: a confirmation with **Back to Exam Prep**. A recommendation is never marked resolved until new results arrive.
- **Prepare your exam paper:** four saved steps: Set up, Choose sources, Build and review, Check and export. Topics come from the syllabus tracker. The paper is private to the lecturer. It should be read-only once the offering is archived.

---

## Emails (Ops, v1)

- **Semester start (manual, per school):** Ops sends "new session — here's how to archive your old courses and add new ones" to the lecturers of a school whose session has started. This is the Babcock case.
- **Teaching finished or course closed (automatic, from the lecturer's action):** "Your courses are archived — here's how to add your new ones." Sent to that lecturer once per ended semester. Skipped if they have already added or taught a course again. Students are notified only after a shared closure completes.
- **Material request:** section 2.
- No semester-end email is sent from guessed dates.

## Not in v1 (parked)
- Institution calendars keyed by program (full-time/part-time), module or trimester support, and grouping lecturers by school. Revisit once the manual emails show which dates repeat.
- Automatic archiving of any kind.

## Open questions
- **D1:** do open submissions and unmarked work block shared closure? The prototype blocks them (proposed). Unpublished results only warn.
- **D3:** after a rejection, can the requester resubmit, and can Nova admin override? The prototype allows resubmitting and does not allow an override.
- **D6:** who counts as an "active" approver, and what happens when the teaching group changes mid-request?
- Is the department admin the right fallback when no lecturer is linked (material requests)?
- Should "Hide for now" on the setup checklist return every sign-in, or after 7 days?
- Should the end date on add-course be required for schools without an institution account?
- Is 3 days the right lead time for the semester-ending prompt?
