---
title: Content Moderation
description: Use FluentCommunity content moderation tools to review and act on reported posts and comments, keeping your community safe for every member.
---

# Content Moderation

Maintaining a healthy and constructive environment is essential for any thriving community. FluentCommunity provides built-in moderation tools that allow administrators and Space moderators to review and manage user-generated content effectively.

::: tip
Content reporting and moderation require the [FluentCommunity Pro version](/installation-&-activation) installed and activated.
:::

> **Use Case:** If a member posts something that violates your community guidelines (e.g., spam or inappropriate language), other members can report it. As a moderator, you will be notified and can then use these tools to review the report and take appropriate action, such as removing the post.

## How Content Reporting Works

When this feature is enabled, members will see a "Report" option in the three-dot menu (...) on every post and comment.

1.  A member clicks the **Report Post** option on a piece of content they believe is inappropriate.

![Report](/images/community-hub/content-moderation/report-post-1.webp)

2.  A pop-up will appear, allowing them to select a reason for the report (e.g., "Spam," "Harassment") and add an optional explanation.

![Report](/images/community-hub/content-moderation/report-post-2.webp)

3.  Once submitted, the content is flagged for review by moderators.

![Review](/images/community-hub/content-moderation/review-3.webp)

## Managing Reported Content

As a moderator or administrator, you have a centralized dashboard to view and act upon all reported content.

1.  From your WordPress dashboard, navigate to **FluentCommunity → Settings**.
2.  Click **Moderation** under **Members and safety** in the settings sidebar. (Before version 2.18, this page was called **Content Moderation**.)
3.  The **Moderation** page lists all reported content. Use the status tabs at the top to filter: **Pending**, **Flagged**, **Dismissed**, and **Unpublished**.

If moderation is off, the page shows **Content Moderation is disabled** with an **Enable Content Moderation** button.

Each row displays the content **Title**, **Type** (post or comment), **Reporter**, **Date**, and **Reports** count.

![Managing Reported Content](/images/community-hub/content-moderation/content-moderation-4.webp)

## Reviewing Unlisted Posts (Pro)

[Unlisted posts](/creating-&-editing-posts) stay off every feed and listing by design, but moderators still need a way to see them all in one place.

Open any feed's sort dropdown and, under **Visibility**, choose **Unlisted** to list every unlisted post together. The same group also offers **All**, **Published**, **In Review**, and **Scheduled**. FluentCommunity marks the active sort with an "(Unlisted)" tag next to the field name (for example, "Latest (Unlisted)") so it's obvious the filter is on. 

The filter remembers your last choice, so it stays selected the next time you open a feed. Members can use the same filter on their own profile to find their own unlisted posts. See [Feed Sorting](/feed-sorting) for the full sort reference.

![Reviewing Unlisted Posts](/images/community-hub/content-moderation/unlisted-posts-4.webp)

## Moderation Settings

You can configure how moderation works before reviewing reported content. From your WordPress dashboard, go to **FluentCommunity → Settings → Moderation**, then click the **Moderation settings** button in the top-right corner to open the **Moderation Settings** modal.

In the modal, you can configure:

* **Enable Content Moderation:** Turn the moderation workflow on or off for your community.
* **Profanity Filter:** Add blocked words (comma-separated). Matching posts or comments are sent to review instead of publishing immediately.
* **Flag a post or comment after it's reported X times:** Set how many reports trigger automatic unpublishing. Use `0` to disable this feature.
* **Moderate a member after X of their posts or comments are rejected:** Once a moderator rejects this many of a member's posts or comments, all their future posts and comments need approval. Use `0` to disable.
* **Moderate a member after X of their posts or comments are reported:** Once this many different members report a member's content, all their future posts and comments need approval. Use `0` to disable.
* **Mark all new posts as Pending:** Require admin approval for every new post before it becomes visible.
* **Require approval for first post:** Hold only a member's first post for review; later posts publish normally after approval.
* **Require approval for first comment:** Hold only a member's first comment for review.
* **Mark all new posts as Pending in the given spaces:** Apply pending review only to selected Spaces.

Click **Update** to save your changes.

![Moderation Settings modal](/images/community-hub/content-moderation/moderation-settings.webp)

### Moderation Actions

For each reported item, click the **three-dot (...)** menu on the right side of the row:

![Moderation actions menu](/images/community-hub/content-moderation/moderation-actions-6.webp)

* **Review Report** — View full report details, including who reported the content and why.
* **Dismiss Reports** — Keep the content published and dismiss its reports. For content that is already hidden (pending or unpublished), this option reads **Approve Post** or **Approve Comment** and makes the content visible again.
* **Unpublish Post** / **Unpublish Comment** — Hide live content from the community. For content that is already hidden, this option reads **Remove Post** or **Remove Comment**.
* **Delete Post** / **Delete Comment** — Permanently delete the content and its images. This can't be undone.
* **Delete Report** — Remove the report from the moderation queue.

> **⚠️ Important:**
> To effectively use these tools, it is crucial to have clear and accessible community guidelines. Your members need to know what is considered acceptable behavior and what is not. This will empower them to report content appropriately and will help you moderate fairly.

