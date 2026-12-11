---
title: Insights Reporting
description: Read every FluentCommunity Insights page — Overview, Engagement, Members, Spaces, Content, Courses, and Moderation — to track growth, participation, reply times, retention, and what needs your attention.
---

# Insights Reporting

Most community owners can tell you how many members they have. Far fewer can tell you how many of them ever posted, which spaces are carrying the place, or who is waiting on a reply. **Insights** is the reporting section that answers those questions.

Insights replaces the old Reports screen. It is organized into seven pages, **Overview**, **Engagement**, **Members**, **Spaces**, **Content**, **Courses**, and **Moderation**, and every page uses the same date range, comparison, and space filters. The **Courses** page appears only when the Course module is on, and the **Moderation** page only when Content Moderation is on.

> **Use Case:** You ran a welcome campaign last month and want to know if it worked. Set the range to **Last 30 Days**, check **New Members** and **Active Members** on the Overview page, then open **Engagement** to see whether newcomers moved from reading to posting.

## How to Open Insights

1. Open your community portal and click **Settings** at the bottom of the left sidebar.
2. In the settings sidebar, find the **Analytics** section at the bottom.
3. Click **Insights**.

You can also open it from your WordPress admin: **FluentCommunity → Insights**.

The page opens on the **Overview** tab. The tabs along the top switch between pages.


> [!Note]
> **Overview** and **Courses** are available in the free plugin, except a few cards on them: **Top Contributors** and **Top Posts** on Overview, and **Lesson Funnel** and **Students** on Courses, need Pro. **Engagement**, **Members**, **Spaces**, **Content**, and **Moderation** need FluentCommunity Pro. Without Pro, those pages still appear and show what each card would tell you, so you can see what you are missing before you upgrade.

![Insights Overview page with the Overview tab and the Needs Attention card underlined](/images/portal-settings/insights-reporting/insights-reporting-15.webp)

## How Each Page Is Laid Out

Each page opens with one sentence that tells you what changed. Below it are the filters, then a summary card with a few headline numbers shown as tiles. Each tile has a short line of help text that explains what it counts. Click a tile to see its chart. Plain cards with more detail follow.

## Filters That Work on Every Page

The same controls sit near the top of every Insights page. Set them once and every card below recalculates.

| Control | What it does |
| :--- | :--- |
| **Date range** | One button that holds the presets (**Last 7 Days**, **Last 30 Days**, **Last 90 Days**, **Last 12 Months**) and **Custom range**. |
| **Compare with** | Also in the date button. Choose **Previous Period**, **Same Period Last Year**, or **No Comparison**. |
| **All spaces** | Narrows the whole page to a single space. On the **Courses** page this becomes **All courses**. |
| **Times in UTC** | Shows the timezone used to group the data. It follows your site's timezone setting. |

Weeks follow your WordPress **Week Starts On** setting, so a week means what it means to you.

> **Tip:** Each number carries a change badge next to it, such as `+27.2%` or `−2.8 pp`. A green arrow marks a change in the right direction, and a red arrow marks one in the wrong direction. `pp` means percentage points, which is used for rates.

### Exporting a Card

Every card has a three-dot menu in its top-right corner. Use **Export CSV** to download the card's table as a CSV file. The same menu can **Refresh** the card, switch between **View as Chart** and **View as Table** where a card has both, and shows when the card was last updated.

> [!Note]
> Past posts, comments, and reactions are backfilled when Insights is installed. Member visits were never stored before, so visit-based numbers start from the day tracking began and become more useful the longer Insights runs.

## Overview

The Overview page is your community's health at a glance. It is free for every FluentCommunity site.

### Community Health

The summary card shows four numbers for the selected period. Click one to see its chart.

| Number | What it counts |
| :--- | :--- |
| **Active Members** | Distinct members who were active. It reads **Contributing Members** when visit data isn't available, such as when you filter by one space or for dates before visit tracking started. |
| **New Members** | Members who joined during the period. |
| **Posts and Comments** | Posts and comments written during the period. |
| **Posts Answered** | The share of posts that received a reply from someone other than the author. |

![Insights Overview with the summary sentence, four numbers and one chart](/images/portal-settings/insights-reporting/insights-reporting-12.webp)

### Needs Attention

**Needs Attention** is a live list of work waiting on you.

| Row | What it means |
| :--- | :--- |
| **Unanswered Posts** | Posts from the last 30 days that still have no reply after 24 hours. |
| **Posts and Comments Waiting for Review** | Content held for approval. |
| **Open moderation reports** (Pro) | Reports that are flagged or pending. |
| **Members Waiting for Approval** | Pending member profiles. When you filter by one space, this row becomes **Join Requests Waiting for Approval** for that space. |

Click a row to jump to the items that need action.

![Activity chart and Needs attention](/images/portal-settings/insights-reporting/activity-and-attention-2.webp)

### New Member Journey

This card follows the members who joined during the range.

| Number | What it counts |
| :--- | :--- |
| **Joined** | New members in the range. |
| **Came Back** | Those who were active again on a later day: a visit, post, comment, reaction, lesson, or message. |
| **Activated Within 7 Days** | Those who posted, commented, reacted, completed a lesson, or sent a message within 7 days of joining. |
| **Still Active** | Members who joined in the period before and were active in this one. |

![New Member Journey card](/images/portal-settings/insights-reporting/insights-reporting-13.webp)

### Top Spaces

**Top spaces.** The five spaces with the most posts in the range, with the number of members who took part in each. **Contributors** counts members who posted, commented, or reacted.

> **Tip:** A space with many posts but only one or two contributors depends on a single person. Encourage others to join in, or ask that person to invite more members.

### Top Contributors and Top Posts (Pro)

**Top Contributors.** The five members with the highest score in the range. The score is 3 for each post, 2 for each comment, and 1 for each reaction they gave.

**Top Posts.** The five posts created in the range that got the most comments and reactions in the range.

![Active members, New members and Top spaces](/images/portal-settings/insights-reporting/new-member-3.webp)

## Engagement (Pro)

Engagement shows how your members behave, not just how many there are.

### Active Members and Replies

The summary card shows **Daily Active**, **Weekly Active**, **Monthly Active**, and **Stickiness**. **Weekly Active** counts the 7 days ending on each date, and **Monthly Active** counts the 30 days ending on each date. These are rolling windows, not calendar weeks.

The **Replies** card shows how quickly members get answers.

| Number | What it tells you |
| :--- | :--- |
| **Stickiness** | Average daily active members divided by monthly active members. Between 10% and 25% is typical, and higher means members come back more often. |
| **Posts answered** | The share of posts that got a reply from someone other than the author. Posts younger than 24 hours are not judged yet. |
| **Median time to first reply** | The middle value of how long it takes for a post to get its first reply. |
| **Answered within 24 hours** | The share of posts that got a first reply inside a day. |

![Engagement page](/images/portal-settings/insights-reporting/engagment-4.webp)

### Time to First Reply and When Members Are Active

**Time to first reply.** Splits posts by how long they waited for a reply from someone else: **Under 1 hour**, **1 to 4 hours**, **4 to 24 hours**, **1 to 3 days**, **Over 3 days**, and **No reply yet**. Each row shows the number of posts and the share of all posts.

**When members are active.** A heatmap of posts, comments, reactions, and chat messages by weekday and hour, in your site's timezone. Darker cells mean more activity, and the scale below the grid shows the range. Sign-ups and space creation are not counted.

> **Tip:** Schedule announcements and live events for the darkest cells. That is when the most members are online.

![Time to first reply, the When Members Are Active heatmap and the Replies card on the Engagement tab](/images/portal-settings/insights-reporting/participation-5.webp)

## Members (Pro)

The Members page is about how new people settle in and who keeps the community going.

### Growth and Activation

| Number | What it tells you |
| :--- | :--- |
| **New Members** | Members who joined in the range. |
| **Total Members** | The member count at the end of the range. |
| **Activated Within 7 Days** | The share of new members who posted, commented, reacted, completed a lesson, or sent a message within 7 days of joining. Members younger than 7 days are not judged yet. |
| **Time to First Post** | The median time from joining to a first post. |

![Members page](/images/portal-settings/insights-reporting/member-6.webp)

### Who Takes Part

**Who Takes Part.** Groups members by how many posts and comments they wrote in the period: **No posts or comments**, **1 to 2**, **3 to 10**, **11 to 50**, and **More than 50**.

> [!Note]
> Most communities follow a 90-9-1 shape, where most members read without posting. A large **No posts or comments** tier is normal. Watch whether the tiers above it grow over time.

### Retention by Join Month

**Retention by Join Month.** Members are grouped by the month they joined, and each row shows what share of that group was still active in the months after. **M0** is the joining month, so it is always 100%. **M1** is the next month, and so on. A dash means that month has not happened yet. A member counts as active if they contributed, or visited once visits are tracked.

> **Tip:** Read cohorts from left to right. A sharp drop between **M0** and **M1** means newcomers leave soon after joining, so improve your welcome post, onboarding emails, and first space.

![Top contributors and Retention cohorts](/images/portal-settings/insights-reporting/top-contribution-7.webp)

### Regulars Going Quiet

The page also lists **Regulars Going Quiet**: people who were active before but have gone quiet. A member is at risk if they made 5 or more posts and comments in the 60 days before the last 30 days of the range, and nothing at all in those last 30 days. Reach out to them with a message or an invitation to a new discussion.

## Spaces (Pro)

**Size and Participation** plots every space as a dot. Further right means more members. Higher means a larger share of them took part. A bigger dot means more posts.

**Needs a Look** names spaces that stand out: a large space where few members took part, a space with few answered posts, and the number of spaces with no activity.

![Size and Participation chart beside the Needs a Look card](/images/portal-settings/insights-reporting/insights-reporting-14.webp)

The **All Spaces** table puts every space side by side.

| Column | What it shows |
| :--- | :--- |
| **Space Name** | The space. |
| **Members** | Members in the space right now. |
| **Joins** | Members who joined during the range. |
| **Leaves** | Members who left during the range. Leaves are known from the day tracking started. |
| **Posts** | Posts created in the range. |
| **Comments** | Comments written in the range. |
| **Contributors** | Members who posted, commented, or reacted. |
| **Took part** | The share of members who took part. |
| **Posts answered** | The share of posts that received a reply. |
| **Trend** | A small line showing the post trend over the range. |

Click a column heading to sort by it.

> **Tip:** A space with plenty of members but a low **Took part** share is not working yet. It usually needs a prompt, a pinned discussion, or a merge into a busier space. See [Space Settings & Privacy](/space-settings-&-privacy) for your options.

![Space comparison table](/images/portal-settings/insights-reporting/spaces-8.webp)

## Content (Pro)

The Content page shows what your members write about and respond to.

| Card | What it shows |
| :--- | :--- |
| **Popular Posts** | Posts created in the range, ranked by the comments and reactions they received in the range. Shows the post title, space, author, comments, and reactions. |
| **Unanswered posts** | Posts from the last 30 days that nobody but the author has replied to after 24 hours, newest first. This card is not limited by the date range. |
| **Topics** | Posts per topic. A post with two topics counts once for each. |
| **Content Volume** | Posts, comments, reactions, and comments per post, compared with the previous period. |
| **Most bookmarked** | The posts members bookmarked most often in the range. |

> **Tip:** Use **Unanswered posts** as a daily to-do list for your moderators and space managers. A quick reply to a first post makes a big difference to whether a new member returns.

![Content page](/images/portal-settings/insights-reporting/content-9.webp)

## Courses

The Courses page is free and appears when the Courses module is enabled. Use the **All courses** dropdown to focus on one course.

**Course Summary.** Four tiles: **Students** (now), **New Enrollments**, **Completions**, and **Average Progress**, compared with the previous period. Click a tile to see its chart.

**Courses.** A table with one row per course and these columns: **Students**, **Enrollments**, **Completions**, **Completion Rate**, and **Average Progress**. Completion Rate counts students who have been enrolled for 30 days or more.

**Lesson funnel (Pro).** For the selected course (or the one with the most students), the share of active students who completed each published lesson, in curriculum order and grouped by section. A bar that drops sharply from one lesson to the next shows where students get stuck.

**Students (Pro).** The 100 most recent enrollments for the selected course, with each student's **Progress**, **Enrolled** date, and **Completed** date.

> **Tip:** If one lesson loses most of your students, look at its length, video quality, or difficulty. See [Structuring Lessons & Modules](/structuring-lessons-&-modules) for ways to split it up.

![Courses page](/images/portal-settings/insights-reporting/course-10.webp)

## Moderation (Pro)

The Moderation page tells you whether reported content is being handled quickly. It appears only when Content Moderation is turned on.

### Is Moderation Keeping Up?

| Card | What it shows |
| :--- | :--- |
| **Reports Received** | Reports made in the range. |
| **Open Reports** | Reports still open right now. |
| **Time to Resolve** | The median time to the last action on reports made in the range. |
| **Removed After Review** | The share of reports that led to a removal. |

![Moderation page](/images/portal-settings/insights-reporting/moderation-11.webp)

### Outcome and Most Reported Members

**Outcome.** A breakdown of reports in the range by status: **Flagged**, **Pending**, **Ignored**, **Restored**, and **Removed**, with a count and share for each.

**Most reported members.** The authors whose posts were reported most in the range. A report on a comment counts against the person who wrote the comment.

> [!Note]
> A very high **Removed after review** share can mean members are reporting content they simply disagree with. A very low one can mean real problems are being ignored. See [Content Moderation](/content-moderation) for how to review reports.

## Turning the Numbers Into Action

| What you see | What to try |
| :--- | :--- |
| New members rising, **Activated within 7 days** falling | Improve your welcome post and ask newcomers to introduce themselves. |
| Low **Stickiness** | Post on a regular schedule and add recurring events or threads. |
| Long **Time to first reply** or many **Unanswered posts** | Assign more [space managers](/assigning-managers) or moderators. |
| **Retention by Join Month** dropping fast after **M1** | Review your onboarding and your first space's content. |
| A space with a low **Took part** share | Pin a discussion, ask a question, or merge it into a busier space. |
| Lesson funnel with a sharp drop | Shorten or split the lesson before the drop. |
| Rising **Open reports** | Add moderators or review the queue more often. |

> **Tip:** Check Insights weekly or monthly rather than daily. Community trends are slow, and a longer date range tells you far more than yesterday's numbers.
