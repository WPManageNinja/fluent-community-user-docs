---
title: LearnDash Migration
description: Copy your LearnDash courses, lessons, students and progress into FluentCommunity without changing your LearnDash data or emailing your students.
---

# LearnDash Migration

You don't have to rebuild your courses by hand to leave LearnDash. FluentCommunity copies your courses, lessons, students and their progress for you. Your LearnDash data stays as it is, and your students get no emails.

> [!Note]
> Courses, lessons, students and progress move over with the free plugin. Quizzes, certificates, course reviews and lesson-level drip need FluentCommunity Pro.

## Prerequisites

Check these three things before you move your first course:

- **LearnDash is active.** FluentCommunity reads your courses from it, so don't deactivate it yet.
- **You're signed in as a WordPress administrator.** Other roles, including FluentCommunity managers, can't run a migration. The **Manage Migrations** menu item appears only while LearnDash is active.
- **Your site is backed up.** A backup gives you a safe copy to return to if you need it.

## Open the Migration Screen

1. Open **Portal Settings** and click **Manage Migrations**.
2. Click the **LearnDash** card.

![Screenshot of the Manage Migrations screen with an arrow pointing at the LearnDash card](/images/migration/learndash-migration/learndash-open.webp)

## Choose and Migrate Your Courses

The list shows each LearnDash course with its **Lessons**, **Quizzes**, **Students** and **Status**.

1. Tick the courses you want to move.
2. Choose a **Certificate template** if the screen asks for one **(Pro)**. It appears when the certificates feature is on and at least one course awards a LearnDash certificate. Leave it on **Do not issue certificates** to skip certificates.
3. Click the **Migrate N courses** button below the list (N is the number of courses you ticked).

![Screenshot of the LearnDash course list with one course selected and an arrow pointing at the Migrate button](/images/migration/learndash-migration/learndash-course-list.webp)

Large courses move in batches. Click **Stop after this batch** if you need to pause a long run.

## Check the Report

When the run ends, each course shows **Migrated** with an **Open** link. The **Report** lists what was added, such as sections, lessons, students and completions. It also tells you what was skipped and why.

![Screenshot of a migrated course with the report listing sections, lessons, students and completions](/images/migration/learndash-migration/learndash-report.webp)

## How Your Course Is Arranged

LearnDash and FluentCommunity build courses differently. The migration picks the closest match.

| Your LearnDash course | What you get in FluentCommunity |
| :--- | :--- |
| Lessons with topics | Each lesson becomes a section. Its content, topics and quizzes become lessons inside it. |
| Lessons with section headings | Each heading becomes a section that holds the lessons below it. |
| Course-level quizzes | A final section of their own. |
| Drip by days after enrollment | A **Structured** course. |
| Drip by calendar date | A **Scheduled** course. |

If one course uses both days and dates, FluentCommunity keeps the days. Learn more about these types in [Course Layouts & Enrollment](/course-layouts-&-enrollment#enrollment-types).

## What Moves Over

- Courses, sections, lessons, topics and lesson videos.
- Students, enrollment dates, lesson completions and course completions.
- Quizzes with questions, points, feedback, hints, time limits and attempt limits, and each student's best attempt **(Pro)**. Question types FluentCommunity doesn't have are skipped and listed in the report.
- Certificates for students who already finished, dated on their completion day **(Pro)**.
- Course reviews and their ratings **(Pro)**, when course reviews are turned on.

## What Does Not Move Over

- Prices and payments. Paid and closed courses become private courses, and students keep their access.
- Prerequisites, assignments, and course or lesson materials.
- Course points and question categories.
- Replies to course reviews.
- Reviews waiting for approval, unless content moderation is on.

## Run the Migration Again

You can run the same course again later, for example to bring over new students. FluentCommunity adds only what is new. It does not overwrite lessons you edited, and lessons you deleted do not come back.
