---
title: Lesson Drip & Unlock Emails (Pro)
description: Release each course lesson on its own date in FluentCommunity, move a whole section's schedule at once, and email students when a lesson opens.
---

# Lesson Drip & Unlock Emails 

Give your students one lesson at a time instead of everything at once. Each lesson can open on its own date, and FluentCommunity can email students when it does.

> [!Note]
> **Lesson drip** and **unlock emails** are available in FluentCommunity Pro.

## Before You Start

Your course needs one of these [enrollment types](/course-layouts-&-enrollment#enrollment-types):

- **Structured:** lessons open a number of days after each student enrolls.
- **Scheduled:** lessons open on a calendar date and time.

**Self Paced** courses have no release schedule.

## Set When a Lesson Opens

1. Open **Settings** and click **Manage Courses** under **Courses** in the settings sidebar.
2. Open your course and click the **Lessons** tab.
3. In the **Schedule** column, click **Same as section** next to a lesson.

![Screenshot of the lesson list with an arrow pointing at Same as section in the Schedule column](/images/course-and-learning/lesson-drip-and-unlock-emails/lesson-schedule-column.webp)

4. In a **Scheduled** course, pick a date and time, then click **Update Date**. In a **Structured** course, set the number of days instead.

![Screenshot of the date and time picker with an arrow pointing at the Update Date button](/images/course-and-learning/lesson-drip-and-unlock-emails/lesson-unlock-date-picker.webp)

A lesson left on **Same as section** opens together with its section.

Keep these rules in mind:

- A lesson can't open before its section does.
- A free preview lesson is always open.
- A lesson a student already completed stays open, even if you move its date later.

## Send an Email When a Lesson Opens

Unlock emails are off until you turn them on. The switch appears only for lessons with their own date.

1. In the **E-mail** column, turn on the switch next to the lesson.
2. Click **Edit** to change the message.

![Screenshot of a lesson with its email switch on and an arrow pointing at the Edit button](/images/course-and-learning/lesson-drip-and-unlock-emails/lesson-unlock-email-toggle.webp)

3. In the **Edit Email Notification** section, write your **Subject** and **Message**. Use **Add shortcode** to insert details such as the student's name or the lesson title.

   A shortcode is a placeholder that is replaced with real details when the email is sent:

   ::: v-pre
   | Shortcode | What it adds |
   | :--- | :--- |
   | `{{lesson.title}}` | The lesson title |
   | `{{lesson.url}}` | The link to the lesson |
   | `{{section.title}}` | The section title |
   | `{{course.title}}` | The course title |
   | `{{user.display_name}}` | The student's name |
   | `{{community.name}}` | Your site name |
   | `{{community.name_with_url}}` | Your site name with its link |
   :::

4. After that, click the **Save** save button.

![Screenshot of the Edit Email Notification window with the subject, message and Add shortcode buttons](/images/course-and-learning/lesson-drip-and-unlock-emails/lesson-unlock-email-editor.webp)

Each student gets the email once, when the lesson opens for them. Students who already completed the lesson are skipped. Turning the email on never sends messages for dates that have passed.

Large courses are emailed in batches, so your mail server isn't flooded.

## Move a Section and Its Lessons

When you change a section's date and some lessons have their own dates, FluentCommunity asks **Move lessons too?**

- Click **Move them too** to shift those lessons by the same amount.
- Click **Only the section** to leave their dates as they are.

![Screenshot of the Move lessons too prompt with the Only the section and Move them too buttons](/images/course-and-learning/lesson-drip-and-unlock-emails/lesson-move-with-section.webp)

If the new section date reaches or passes a lesson's own date, that lesson goes back to **Same as section**. Unlock emails follow the new dates.

## What Students See

A student who opens a locked lesson early sees that it is not available yet, with the date it opens.
