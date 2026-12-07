---
title: Space Links
description: Add, manage, and organize custom links inside a FluentCommunity Space so members have quick access to related resources.
---

# Space Links

Space Links allows you to add custom navigation links inside any Space. Each link appears in the Space's navigation bar, giving members quick access to related resources, external websites, internal pages, tools, or any URL relevant to that Space.

> **Use Case:** Use Space Links to point members to a resource library, an onboarding checklist, a Zoom room link, or a related course without leaving the community.

> [!Note]
> For sidebar menu links created from the dashboard using the **Links** space type, see [Add Custom Links (Pro)](./add-custom-links-(pro).md).

> [!Note]
> As of FluentCommunity 2.11.0, custom links are managed from **Space Settings → Menu** rather than a standalone Space Links tab. See [Space Menu Manager](./space-menu-manager.md) for the current workflow — it covers everything below, plus per-link visibility and choosing between the tab bar and the sub bar.

## How to Add a Link

1. Navigate to the [Space](/creating-a-new-space) you want to add a link to.

![Space](/images/community-hub/space-links/space-1.webp)

2. Click the **⋮** **(three-dot)** menu in the top-right corner and select **Space Settings**.

![Space Settings](/images/community-hub/space-links/space-2.webp)

3. Click the **Menu** tab at the top of the settings panel.
4. Click the **Add New** button above **Primary Menu** (the tab bar) or **Secondary Links** (the sub bar).

![The Add New button on the Space Settings Menu tab](/images/community-hub/space-links/add-new-links-3.webp)

A popup form appears. Fill in the following fields:

### Custom Link Fields

**Name of the Link**: The label that appears in the Space navigation. Keep it short and descriptive (e.g., `Resources`, `Join Call`, `Worksheet`).

You can optionally add an icon beside the link name:
- Click the **empty box** to the left of the Name field.
- An icon picker popup appears — search or browse to select an icon.
- Click the icon to apply it.

**URL**: The destination address for the link. Use a full URL including `https://` for external links, or a relative path for internal pages.

**Open this link in a new tab**: Checked by default. Recommended for external URLs so members don't lose their place in the community.

The form also has **Placement**, **Enable this link**, and **Visibility** options. See [Space Menu Manager](./space-menu-manager.md) for details.

5. Click **Save** to add the link.

The link now appears in the Space's navigation for the members allowed to see it.

> [!Note]
> Only Space Admins and Site Admins can add, edit, or delete Space Links. Regular members see the links but cannot manage them.

![Custom Links](/images/community-hub/space-links/add-custom-links-4.webp)

## Managing Existing Links

To edit or remove a link, return to **Space Settings → Menu**. Each saved link in the list has action controls:

- **Edit**: Click the edit (pencil) icon to reopen the form and update any field, then click **Save**.
- **Delete**: Open the link's edit panel and click **Delete** to permanently remove the link from the Space.

Changes on the Menu tab save right away; there is no separate Save Changes button.

![The edit (pencil) icon next to a custom link on the Menu tab](/images/community-hub/space-links/edit-or-delete-5.webp)

## How Links Appear to Members

Space Links sit in the Space's navigation bar alongside **Posts**, **Members**, and any [Space Pages (Pro)](./space-pages-(pro).md) you've added to the menu. A link that points at the page a member is currently viewing is highlighted as the active tab, the same way **Posts** is highlighted on the feed.

On phones and narrow screens, the tab bar folds into a single menu button labelled with the current section — your links are listed inside it, right after Posts, About, and Members.
