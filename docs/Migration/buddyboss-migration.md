---
title: BuddyBoss Migration
description: Step-by-step guide to migrate your BuddyBoss community — groups, members, posts, comments, and reactions — into FluentCommunity.
---

# BuddyBoss Migration

This guide walks you through migrating your BuddyBoss community data into FluentCommunity. Both the **UI method** (recommended for most sites) and the **WP-CLI method** (recommended for large communities) are covered.

::: warning Back Up Before You Start
Create a **complete backup** of your WordPress files and database before running any migration. The CLI migration deletes all existing FluentCommunity data before it imports.
:::


<VideoEmbed id="KQvapIAkI64" title="The Fast and Lightweight BuddyBoss Alternative" />

## What Gets Migrated

| BuddyBoss Data | FluentCommunity Equivalent |
|---|---|
| Groups | Spaces |
| Group Members | Space Members |
| Group Activity / Posts | Space Feed Posts |
| Comments & Reactions | Comments & Reactions |
| General "What's New" Activity | Main Community Feed |
| Group privacy (Public, Private, Hidden) | Space privacy (Public, Private, Secret) |
| Group avatars and cover images | Space logos and cover photos |
| Uploaded profile pictures and cover photos | Profile pictures and cover photos |

## What Does NOT Get Migrated

- Private messages between members
- Member connections (friends list)
- bbPress forum data
- Custom profile types and field data
- BuddyBoss theme settings and configurations
- Data from third-party BuddyBoss add-ons


## Method 1: Migrate Through the UI

### Step 1: Open the Migration Tool

Go to your FluentCommunity portal on the front end. Click **Settings** at the bottom of the left sidebar. In the settings sidebar, click **Advanced** to expand it, then select **Migrations**. (Before version 2.18, this item was called **Manage Migrations**.) This menu item appears only while BuddyBoss is active, and only for WordPress administrators. You will see the **Migrate Data from other plugins** section with the **BuddyBoss** card. Click on it to begin.

![FluentCommunity BuddyBoss Migration - Open migration tool](/images/migration/buddyboss/buddyboss-migration-1.webp)

### Step 2: Map Groups and Start Migration

Once inside the BuddyBoss migration, choose a **FluentCommunity Menu Group** (space group) for each BuddyBoss group. Each group becomes a new Space with the same name, created under the menu group you pick. Choose **No Menu Group** to leave it ungrouped.

If you ran the migration before, you can check **Restart Migration** to start again instead of continuing from the last stage. With it checked, you can also check **Delete Current Data** and type `DELETE` to remove all current FluentCommunity data first.

When ready, click **Start Migrating Data** to begin. FluentCommunity will copy all your BuddyBoss data across.

![FluentCommunity BuddyBoss Migration - Start migration](/images/migration/buddyboss/buddyboss-migration-2.webp)

### Step 3: Confirm Completion

When the migration finishes, a congratulatory notification confirms that the process is complete.

![FluentCommunity BuddyBoss Migration - Completion notification](/images/migration/buddyboss/buddyboss-migration-3.webp)


## Method 2: Migrate Using WP-CLI (Recommended for Large Communities)

If you have a very large community, WP-CLI is faster and more reliable than the UI method. Run the following command in your server terminal:

```bash
wp fluent_community migrate_from_bb
```

::: warning
The CLI migration deletes **all** existing FluentCommunity data before importing BuddyBoss data. It asks you to confirm first; add `--yes` to skip the prompt. Always take a full site backup before running this command.
:::

This command migrates:
- Groups → Spaces
- Members
- Posts and interactions
- Comments and reactions

## Verifying Your Migrated Data

After migration completes, review the following to confirm everything transferred correctly.

### Feed Preview

All posts, reactions, and comments from BuddyBoss are now visible in the corresponding Space feeds and the main community feed.

![FluentCommunity BuddyBoss Migration - Feed preview](/images/migration/buddyboss/buddyboss-migration-4.webp)

### Spaces Preview

All BuddyBoss Groups now appear as Spaces in FluentCommunity, under the menu groups you chose during setup.

![FluentCommunity BuddyBoss Migration - Spaces preview](/images/migration/buddyboss/buddyboss-migration-5.webp)


## After Migration: Next Steps

- **Review Space Settings**: Go through each imported Space and configure privacy, member permissions, and content settings. See [Space Settings & Privacy](/space-settings-&-privacy).
- **Rebuild Permalinks**: Go to **WordPress Admin → Settings → Permalinks** and click **Save Changes** to ensure all community URLs resolve correctly.
- **Customize Your Portal**: Apply your branding, colors, and layout in **FluentCommunity → Settings → Branding**. See [Menu Settings](/menu-settings).
- **Announce the Change**: Let your members know the community has moved to a new platform and highlight what's improved.


