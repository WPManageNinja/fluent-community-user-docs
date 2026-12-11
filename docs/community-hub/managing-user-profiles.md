---
title: Managing User Profiles
description: How members edit their own FluentCommunity profiles, and how admins manage user details, verify accounts, and assign badges from the back end.
---

# Managing User Profiles

A member profile is each user's personal identity page inside your community. It helps members introduce themselves, share social links, and build trust through visible activity. This guide explains how members can update their own profile and how admins can manage profiles from the back end.

> **Use Case:** A member wants to update their bio and social links before joining active discussions, while an admin needs to verify that account and keep its access status set to **Active**.

<VideoEmbed id="kgBgv-M-euc" title="How to Make Your Profile Standout in FluentCommunity" />

## How Members Edit Their Profile

Any logged-in member can quickly edit their own profile details from the community portal.

1.  In the community portal, click your avatar at the top right.
2.  Click your name at the top of the menu to open your profile page.

![Edit Member Profile](/images/community-hub/managing-user-profile/edit-profile-1.webp)

3.  Click the **Edit Profile** button.

![Edit Member Profile](/images/community-hub/managing-user-profile/edit-profile-2.webp)

This will open the profile editor, where a member can change their:

* **First Name & Last Name:** Together they can be up to 100 characters, and they can't contain a link. If they do, you'll see **Name can not be longer than 100 characters.** or **Name can not contain a link.**
* **Email:** Editable only if your site allows members to change their email in [Privacy](/privacy-settings) settings.
* **Website URL**
* **Headline:** A short tagline (up to 60 characters) shown on the members list.
* **Short Bio**
* **Social Links:** Connect social media accounts.
* **Community Account Username:** Shown only if your site lets members customize their username in [Privacy](/privacy-settings) settings.

Click **Save Changes** when you're done. The **Profile Picture** and **Cover Photo** are changed directly on the profile header, with the **Add Photo** / **Change** and **Upload Cover** / **Change Cover** buttons.

![Edit Profile](/images/community-hub/managing-user-profile/edit-profile-3.webp)

## Quick Actions on a Member Profile

You can moderate a member without leaving their profile. Open the member's profile and find the **Quick Actions** card in the sidebar. Only community admins can see it.

![Quick Actions card in a member profile sidebar](/images/community-hub/managing-user-profile/managing-user-profile-5.webp)

From this card you can:

* **Verified member:** Show a verified mark next to the member's name.
* **Require approval (Pro):** Hold the member's new posts and comments until an admin approves them. Shows only when [Moderation](/content-moderation) is enabled, and isn't available for admins and moderators.
* **Badges (Pro):** Add or remove [badges](/creating-&-assigning-badges).
* **Admin note:** Keep a private note about the member. Only admins can read it. Click **Add** or **Edit**, then **Save Note**.
* **Ban Member:** Stop the member from using the community.

### Ban a Member

1. Click **Ban Member**. The **Ban this member?** window opens.

    ![Ban this member window with options to delete the member's posts, comments, chat messages, and course progress records](/images/community-hub/managing-user-profile/managing-user-profile-7.webp)

2. Choose whether to also delete their **Posts**, **Comments**, **Chat messages**, or **Course progress records**.
3. Confirm. The button reads **Ban & Delete Selected Content** if you picked anything to delete.

A banned member can't use the community, and their posts and comments are hidden. You can approve the account again later.

::: warning
Deleted content can't be restored. For members with a lot of content, the rest of the deletion finishes in the background.
:::

## CRM Profile Widget (Pro)

If you use FluentCRM, member profiles show a **CRM Profile** box that only community admins can see.

* See the contact status and email stats: **Emails**, **Opens**, and **Clicks**.
* See the contact's **Lists** and **Tags**. If you're allowed to manage contacts, you can add or remove them here.
* See **Lifetime Value**, if your store tracks it.
* Click **Open in FluentCRM** to see the full contact.

![CRM Profile box with email stats, lists and tags](/images/community-hub/managing-user-profile/managing-user-profile-6.webp)

::: warning
Some tags are linked to a Space or course. Adding such a tag adds the member to it, so check the label before you change tags. See [Managing Access with FluentCRM Tags](/managing-access-with-fluentcrm-tags).
:::

> [!Note]
> The **CRM Profile** widget is available in FluentCommunity Pro and needs FluentCRM.

## View a Profile on a Phone

On a phone, tap a member's name, avatar, or @mention. A preview opens from the bottom of the screen. It shows their badge, headline, short bio, join date, and last seen time, with **Follow** and **Message** buttons.

Swipe down to close it, or swipe up to open the full profile.

## How Admins Manage Profiles

As an administrator, you have additional controls for every user profile from the WordPress dashboard.

1.  Navigate to **FluentCommunity → Members** and click the member's name to open their profile.
2.  Click **Edit Profile** at the top right.

This opens the profile editor. Site admins also see an **Admin Actions** section at the bottom.

::: tip
To change only a member's status, click the **three-dot (...)** menu on their row in the Members directory, choose **Active**, **Pending**, or **Blocked**, and click **Update Status**.
:::

### Administrative Actions

From the back-end, you can perform several exclusive actions:

* **Account Verification:** Check **Mark this account as verified** for trusted members or team accounts.
* **Moderate Posts and Comments (Pro):** Check **Require approval for new posts and comments** to hold this member's content for review. Shows only when Moderation is enabled.
* **Profile Badges (Pro):** Manually assign badges to recognize contribution and role. Learn more about [creating and assigning badges](/creating-&-assigning-badges).
* **Access Status:** Set member status to **Active**, **Pending**, or **Blocked**. A member who isn't Active can't access the portal.
* **Community Account Username:** Change the member's username when needed.

![Administration Action](/images/community-hub/managing-user-profile/admin-actions-4.webp)

> **⚠️ Important:**
> Modifying a user's profile information or access status should be done with care. Always ensure you are acting in accordance with your community's terms of service and privacy policy.
