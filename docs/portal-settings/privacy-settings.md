---
title: Privacy Settings
description: Control who can view members, profiles, and the leaderboard in FluentCommunity, which account details members manage, and Gravatar and sync options.
---

# Privacy Settings

Privacy settings in FluentCommunity let admins control who can see members and their pages, what members can change about themselves, and how sign-in and photo data are handled.

## Accessing Privacy Settings

Go to **Settings** and click **Privacy** under **Members and safety** in the settings sidebar. The page has up to four cards: **Who can see what**, **What members can change**, **Sign-in and data**, and **Email delivery**.

![The Settings sidebar with an arrow pointing at Privacy under Members and safety](/images/portal-settings/privacy-settings/privacy-settings-page.webp)

## Who Can See What

These options control who can view parts of your community. For each one, choose **Everybody**, **Logged-in members**, or **Admins and moderators**:

- **Members page:** Who can open the main [member directory](/the-member-directory).
- **Profile pages:** Who can view individual [member profile pages](/managing-user-profiles).
- **Spaces and courses on profiles:** Who can see the **Spaces** and **Courses** tabs on a member's profile.
- **Leaderboard:** Who can see the [leaderboard](/setting-up-leaderboards) of top members.

The card also has a **Last active time** switch. When it is on, a member's last active time shows on their profile card. When it is off, only admins and moderators see it.

> [!Note]
> Members can always see their own profile, whatever you pick for **Profile pages**. Every notification and outgoing email also shows a member's public community profile name, not their WordPress account name from registration, so no one's legal name is exposed to other members.

![The Who can see what card with the Members page, Profile pages, Spaces and courses on profiles and Leaderboard options](/images/portal-settings/privacy-settings/accessing-privacy-settings-1-scaled.webp)

## What Members Can Change

Decide which account details members can change from their own profile settings:

- **Username (Pro):** When on, members can change their community username. When off, only admins and moderators can change it.
- **Email address (Pro):** Lets members change the email of their WordPress account.
- **Password:** Lets members change their own password from their profile. Turn it off if another plugin, such as an SSO plugin, manages passwords.
- **Close their account:** Lets members deactivate their own account from their profile settings.

![The What members can change card with the Username, Email address, Password and Close their account switches](/images/portal-settings/privacy-settings/Member-Account-Permissions-2-scaled.webp)

## Sign-in and Data

- **Sign in from email links (Pro):** Members are signed in automatically when they open a link in a notification email. The link is signed for security. Admins and moderators sign in as usual.
- **Gravatar photos:** Members without a profile photo get their Gravatar, fetched from their email address.
- **Remove photo location data:** Removes GPS location, camera details and other hidden metadata (EXIF, XMP, IPTC) from images that members upload. This is off by default. Turn it on if your members share photos taken on their phones, so nobody gives away where a photo was taken by accident.
- **Sync with WordPress user:** Keeps the name, bio and website the same in the community profile and the WordPress user. Keeping it on is recommended.

![The Sign-in and data card with an arrow pointing at the Remove photo location data switch](/images/portal-settings/privacy-settings/privacy-remove-image-metadata.webp)

## Email Delivery

This card appears when [FluentCRM](/connecting-with-fluentcrm) is active.

- **Don't email bounced contacts:** Community notification emails skip any member whose FluentCRM contact bounced, complained or is marked as spam. This protects your sender reputation.

![The Email delivery card with the Don't email bounced contacts switch](/images/portal-settings/privacy-settings/privacy-email-delivery.webp)

After you've set your privacy preferences, click **Save Settings** at the top of the page.
