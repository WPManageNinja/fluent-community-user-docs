---
title: BuddyPress Migration
description: Step-by-step guide to migrate your BuddyPress groups, members, posts, comments, and reactions into FluentCommunity.
---

# BuddyPress Migration

If you have a large number of members and their data stored in BuddyPress and want to migrate them to FluentCommunity, the process is quick and straightforward. This guide walks you through every step.

::: warning Back Up Before You Start
Create a **complete backup** of your WordPress files and database before running the migration. This is non-negotiable — a full backup is your safety net if anything goes wrong.
:::

---

## What Gets Migrated

| BuddyPress Data | FluentCommunity Equivalent |
|---|---|
| Groups | Spaces |
| Group Members | Space Members |
| Group Activity / Posts | Space Feed Posts |
| Comments & Reactions | Comments & Reactions |
| General activity (outside groups) | Main Community Feed |
| Favorites | Likes |
| Group privacy (Public, Private, Hidden) | Space privacy (Public, Private, Secret) |
| Group avatars and cover images | Space logos and cover photos |
| Uploaded profile pictures and cover photos | Profile pictures and cover photos |

## What Does NOT Get Migrated

- Private messages between members
- Member connections (friends list)
- bbPress forum data
- Custom profile types and field data
- BuddyPress theme settings and configurations
- Data from third-party BuddyPress add-ons


## Manage Migration Settings

To migrate your BuddyPress data into FluentCommunity, start by navigating to your FluentCommunity portal on the front end. Click **Settings** at the bottom of the left sidebar.

In the settings sidebar, click **Advanced** to expand it, then select **Migrations**. (Before version 2.18, this item was called **Manage Migrations**.) This menu item appears only while BuddyPress is active, and only for WordPress administrators. You will find the **Migrate Data from other plugins** section with the **BuddyPress** card. Click on it to initiate the migration process.

![Manage Migration settings and BuddyPress Module](/images/migration/buddypress/buddypress-migration-1.webp)

Once you access the BuddyPress Module, you will see the migration options and the following key notes.

### Key Notes for Migration

1. **Groups to Spaces**: BuddyPress Groups will be added to FluentCommunity as Spaces.
2. **Members Migration**: All Group Members in BuddyPress will automatically become members of the corresponding Spaces in FluentCommunity. All BuddyPress Members will be imported into FluentCommunity.
3. **Posts and Interactions**: All Posts from BuddyPress will be migrated to FluentCommunity. Comments and reactions associated with these posts will also be migrated.
4. **Profile Pictures and Cover Photos**: Uploaded profile pictures, member cover photos, group avatars and group cover images stored on your server are copied over. Gravatar images are not copied.

## Start the Migration

On the migration screen, choose a **FluentCommunity Menu Group** (space group) for each BuddyPress group. Each group becomes a new Space with the same name, created under the menu group you pick. Choose **No Menu Group** to leave it ungrouped.

If you ran the migration before, you can check **Restart Migration** to start again instead of continuing from the last stage. With it checked, you can also check **Delete Current Data** and type `DELETE` to remove all current FluentCommunity data first.

When ready, click **Start Migrating Data** to begin. FluentCommunity will copy all your BuddyPress data across with just a few clicks.

![Map groups and start migrating data](/images/migration/buddypress/buddypress-migration-2.webp)

Upon migration completion, you will receive a congratulatory notification confirming the process is complete.

![Migration completion notification](/images/migration/buddypress/buddypress-migration-3.webp)


## Verifying Your Migrated Data

### Feed Preview

All posts, reactions, and comments have been successfully migrated from BuddyPress to FluentCommunity. You can view them seamlessly within your FluentCommunity setup.

![Feed preview after migration](/images/migration/buddypress/buddypress-migration-4.webp)

### Space Preview

All BuddyPress Groups have been migrated to the Spaces section of FluentCommunity, under the menu groups you chose during setup.

![Space preview after migration](/images/migration/buddypress/buddypress-migration-5.webp)

### Members Preview

All BuddyPress members have been successfully migrated into FluentCommunity and are assigned to their corresponding Spaces, mirroring their previous associations in BuddyPress.

![Members preview after migration](/images/migration/buddypress/buddypress-migration-6.webp)


## After Migration: Next Steps

- **Review Space Settings**: Go through each imported Space and configure privacy, member permissions, and content settings. See [Space Settings & Privacy](/space-settings-&-privacy).
- **Rebuild Permalinks**: Go to **WordPress Admin → Settings → Permalinks** and click **Save Changes** to ensure all community URLs resolve correctly.
- **Customize Your Portal**: Apply your branding, colors, and layout in **FluentCommunity → Settings → Branding**. See [Menu Settings](/menu-settings).
- **Announce the Change**: Let your members know the community has moved to a new platform and highlight what's improved.



