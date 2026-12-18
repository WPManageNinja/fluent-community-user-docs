---
title: Frequently Asked Questions
description: Answers to the most common questions about installing, configuring, and using FluentCommunity and FluentCommunity Pro.
---

# Frequently Asked Questions

Can't find what you're looking for? Check the [Troubleshooting Common Issues](/troubleshooting-common-issues) guide or [contact support](/how-to-contact-support).


<VideoEmbed id="kQZg53PUaCc" title="FluentCommunity Free vs Pro: Which One is Best for You?" />

## General

**What is FluentCommunity?**

FluentCommunity is a WordPress plugin that lets you build a fully featured online community with Spaces, posts, comments, direct messaging, courses, gamification, and more, directly on your own WordPress site, without relying on third-party platforms.

**What is the difference between the free and Pro versions?**

The free version includes core community features: Spaces, posts, comments, reactions, mentions, courses, polls, hashtags, bookmarks, and push notifications. FluentCommunity Pro adds advanced features including Direct Messaging and group chat (through the FluentCommunity Chat add-on), quizzes, leaderboards, badges, level-up automation, cloud storage integrations, custom CSS and JavaScript, the Pro Insights reports, SEO/sitemap tools, and more. Basic Insights reports are included in the free plugin.

**Does FluentCommunity work with any WordPress theme?**

Yes. FluentCommunity renders inside its own portal page and is largely independent of your active WordPress theme. You can use it alongside any theme without conflicts.

**What are the minimum server requirements?**

- WordPress 6.8 or higher (tested up to WordPress 7.2)
- PHP 7.4 or higher (PHP 8.0+ recommended)
- MySQL 5.7+ or MariaDB 10.3+
- Pretty permalinks turned on (**Settings → Permalinks** in WordPress)

**Is FluentCommunity compatible with page builders like Elementor or Divi?**

Yes. Use the [Community Shortcode](/community-shortcode) to show community posts, spaces or courses on a page built with Elementor, Bricks, Divi or any other page builder. In the WordPress block editor, use the [Content Blocks](/content-blocks) instead.

The community portal itself is not built with a page builder. To show a regular WordPress page inside the community layout, use the **FluentCommunity Page Template** (or the FluentCommunity frame block). See [Theme Compatibility](/theme-compatibility). The plugin does not conflict with page builders used elsewhere on your site.


## Installation & Activation

**How do I install FluentCommunity?**

Go to **WordPress Admin → Plugins → Add New**, search for "FluentCommunity", install, and activate. For Pro, upload the Pro plugin zip via **Plugins → Add New → Upload Plugin** and activate it alongside the free version. See the full [Installation & Activation](/installation-&-activation) guide.

**Do I need both the free and Pro plugins installed?**

Yes. FluentCommunity Pro is an add-on that requires the free FluentCommunity plugin to be installed and activated first. Both must be active at the same time.

**Where do I enter my Pro license key?**

After activating FluentCommunity Pro, go to **WordPress Admin → FluentCommunity** and click **License Management**. Enter your license key and click **Verify License**.

**Can I run FluentCommunity on a local/staging environment?**

Yes. License activations support staging environments. Check your license terms for the number of activations included with your plan.

**How do I run the Setup Wizard after initial setup?**

You can't. The Setup Wizard appears only until you complete it once, and there is no option to start it again. Change the same settings in the portal settings instead (**FluentCommunity → Settings**), and change your portal URL with the **Change Community URL** link on the FluentCommunity [Admin Dashboard](/admin-dashboard).


## Spaces

**What is a Space?**

A Space is a dedicated area within your community for a specific topic, group, or course. Each Space has its own feed, members list, and settings. Think of it as a sub-community or channel within your main community. See [Creating a New Space](/creating-a-new-space).

**What privacy options are available for Spaces?**

Spaces can be set to:
- **Public**: Visible and joinable by anyone.
- **Private**: Visible in the directory but requires joining or approval to access content.
- **Secret**: Hidden from the directory; accessible only by direct invite.

**Can I restrict access to a Space behind a payment?**

Yes. Set the Space to Private or Secret, then use the **Paywalls** tab in Space Settings to link a FluentCart product. Paywalls need FluentCart. You can also add members to a Space after a Paymattic payment through the Paymattic integration (requires FluentCommunity Pro), which you set up on the Paymattic form. See [Connecting with FluentCart](/connecting-with-fluentcart) and [Connecting with Paymattic](/connecting-with-paymattic).

**Can I add navigation links inside a Space?**

Yes. In the **Menu** tab of Space Settings, you can add custom links that appear in the Space's navigation bar. See [Space Links](/space-links).

**How many Spaces can I create?**

There is no hard limit on the number of Spaces you can create.


## Posts & Discussions

**Who can create posts in a Space?**

By default, any member of a Space can create posts. Admins can restrict posting to specific roles via the Space settings.

**Can members schedule posts?**

Scheduling posts requires FluentCommunity Pro and is available to community admins and moderators, and to admins and moderators of the Space. They can schedule a new post with the **Schedule post** (calendar) icon in the post editor. The scheduled time must be at least 30 minutes from now.

**Does post privacy follow the Space privacy setting?**

Yes. Posts inherit the visibility of the Space they are published in. There are no per-post privacy settings: the Space's privacy level controls what non-members can see.

**Can I pin a post to the top of a Space?**

Yes. Space admins and moderators can click the three-dot menu on a post and select **Pin to top**. Pinned posts stay at the top of the Space feed. After a member has seen a long pinned post once, it is shortened with a **Show More** link. See [Pinned Posts](/posts-&-discussions#pinned-posts).

**What media types can members embed in posts?**

Members can embed images, videos (via URL or upload), links with previews, GIFs (Pro adds Giphy integration), and file attachments (Pro with storage module enabled).


## Members & Roles

**What roles are available in FluentCommunity?**

Each Space has three roles:

- **Admin**: Manages the Space, its settings and its members.
- **Moderator**: Can edit and delete posts and comments within the Space.
- **Member**: Standard community member.

With FluentCommunity Pro you can also add **Managers** in **Settings → Team and roles**, with community-wide roles: **Community Admin (All Access)**, **Space Moderator**, **Course Admin** and **Course Creator**. WordPress administrators always have full access.

**How do I change a member's role?**

Open the Space's **Members** list, click the three-dot menu next to the member, select **Change Membership**, and pick a new **Membership Role**. See [Assigning User Roles](/assigning-user-roles).

**Can I ban or remove a member from a Space?**

Yes. To remove someone from one Space, open the Space's **Members** list, click the three-dot menu next to the member and select **Remove Member**. To block a member across the whole community, an admin can use **Ban Member** on the member's profile, optionally deleting their content. See [Content Moderation](/content-moderation).

**Can members message each other privately?**

Yes, with FluentCommunity Pro. An admin installs the **FluentCommunity Chat** add-on from the **Fluent plugins** card in **Settings → Features and add-ons**. See [Direct Messaging (Pro)](/direct-messaging-(pro)).


## Gamification

**Is the points system free or Pro?**

Points are part of gamification, which requires FluentCommunity Pro.

**Is the leaderboard free or Pro?**

The leaderboard requires FluentCommunity Pro.

**How do badges work?**

Admins create badges and assign them manually to members. To award badges automatically, use a FluentCRM automation with the **Add Badge To User** action, for example after the **User Level (Leaderboard) Upgraded** trigger. There are no built-in automatic badge rules. See [Creating & Assigning Badges](/creating-&-assigning-badges).

**What triggers a level-up?**

Level-ups are triggered when a member reaches a configured point threshold. Admins define the point ranges and labels for each level in the Leaderboards module. See [Setting Up Leaderboards](/setting-up-leaderboards).


## Courses & Learning

**Is the course feature free or Pro?**

Courses are included in the free plugin. You can create courses, sections and lessons, and enroll students. FluentCommunity Pro adds quizzes, certificates, course reviews, lesson previews, welcome banners, the Modern layout and lesson-level drip.

**Is the quiz module free or Pro?**

Quizzes need FluentCommunity Pro.

**Can I sell access to a course?**

Yes. Set the course to Private, then link a FluentCart product in the **Paywalls** tab of the course settings. You can also enroll students after a Paymattic payment through the Paymattic integration (requires FluentCommunity Pro). See [Connecting with FluentCart](/connecting-with-fluentcart).

**Can I preview lessons before enrolling?**

Yes, with FluentCommunity Pro. Admins can turn on **Free Preview Lesson** for specific lessons so visitors can sample course content before purchasing. See [Enabling Lesson Previews](/enabling-lesson-previews).


## Files & Media Storage

**Where are uploaded files stored by default?**

Files are stored on your local WordPress server by default. With FluentCommunity Pro you can switch to Amazon S3, Cloudflare R2, or BunnyCDN for cloud storage. See [Using the Local Server](/using-the-local-server).

**Is the file library free or Pro?**

The file & document library is a Pro feature. Basic media uploads in posts are available to all users.

**Can I protect uploaded files from direct URL access?**

Partly. With FluentCommunity Pro and Amazon S3 or Cloudflare R2, document downloads use a signed link that expires after 15 minutes. FluentCommunity checks access before it creates the link. Other uploads, such as images in posts, use a permanent public link with a random name. See [Secure File URLs (Pro)](/secure-file-urls-(pro)).


## Notifications

**What notification types does FluentCommunity support?**

FluentCommunity supports in-app notifications, email notifications, and push notifications (browser-based). In-app, email and push notifications are all available in the free plugin. Push notifications also need the free FluentNotify plugin.

**How do I customize email notification templates?**

Go to **Settings → Emails**. The **General** tab holds the sender details and the default email preferences, and the **Design** tab holds the logo and footer. Removing the **powered by FluentCommunity** line needs FluentCommunity Pro. See [Customizing Email Templates (Pro)](/customizing-email-templates-(pro)).


## Integrations

**Does FluentCommunity work with FluentCRM?**

Yes. You can sync community membership, trigger automation, and segment contacts based on Space membership and activity. See [Connecting with FluentCRM](/connecting-with-fluentcrm).

**Does FluentCommunity work with WooCommerce?**

FluentCommunity's native payment integrations are FluentCart and Paymattic. For WooCommerce, use an automation tool such as Uncanny Automator or Flowmattic to bridge the two.

**Can I use webhooks to connect FluentCommunity to external tools?**

Yes. FluentCommunity provides incoming webhooks under **Settings → Webhooks**: you generate a webhook URL and external systems (CRMs, email tools, automation platforms, etc.) send data to it to add users to Spaces or Courses in real time. See [Incoming Webhook](/incoming-webhook).


## Migration

**Can I migrate from BuddyPress or BuddyBoss?**

Yes. FluentCommunity includes a built-in migration tool for both platforms. See the [BuddyPress Migration](/buddypress-migration) and [BuddyBoss Migration](/buddyboss-migration) guides.

**Can I migrate my courses from LearnDash?**

Yes. The migration tool copies your courses, lessons, students and progress. Your LearnDash data stays as it is. Quizzes, certificates and course reviews need FluentCommunity Pro. See the [LearnDash Migration](/learndash-migration) guide.

**Will my existing members and content be preserved after migration?**

For BuddyPress and BuddyBoss, the migration tool imports members, groups (as Spaces), and activity data. The WP-CLI command deletes all existing FluentCommunity data before it imports. Review the migration guide for your platform to understand what is and isn't included before running the migration on a live site.


## Billing & Licensing

**How many sites can I use my Pro license on?**

License limits depend on your plan. Check your account at [fluentcommunity.co](https://fluentcommunity.co/) for plan details and activation counts.

**What happens if my license expires?**

Your community continues to work, but you will no longer receive plugin updates or access to support. It is strongly recommended to keep your license active to receive security updates.

**Can I get a refund?**

Refund policies are managed by WPManageNinja. Contact support at [fluentcommunity.co](https://fluentcommunity.co/) for billing inquiries.


::: info Still have questions?
[Contact the FluentCommunity support team](/how-to-contact-support). The team typically responds within 1 business day.
:::
