---
title: Content Blocks
description: Show community posts, spaces, courses, a course outline or a course card on any WordPress page with the FluentCommunity content blocks.
---

# Content Blocks

The **FluentCommunity content blocks** show your community on any WordPress page or post. Add a course card with its prices to a sales page, the latest discussions to your blog, or your spaces to the home page. The content stays live: new posts, members and lessons appear on their own.

> **Use Case:** You sell a course from a landing page. Add the **Course Card** with its prices and the **Course Outline** with its lessons, then show your most liked community posts below them so visitors see an active community.

There are five blocks:

* **Community Posts:** recent or popular posts, in six layouts.
* **Community Spaces:** a directory of your spaces with a join button.
* **Course Catalog:** your courses with cover, instructor, lessons and price.
* **Course Outline:** the sections and lessons of one course.
* **Course Card:** one course as a buy box with its prices.

> **✨ Note:** The blocks need WordPress 6.8 or newer. Using a page builder such as Elementor, Bricks or Divi? Use the [Community Shortcode](./community-shortcode.md) instead.

## How to Add a Content Block

### Step 1: Find the Blocks

Open the page in the block editor, click the **+** button and search for **community**. The FluentCommunity blocks appear in the list.

![The block inserter showing the FluentCommunity content blocks](/images/portal-settings/content-blocks/inserter-fluentcommunity-blocks.webp)

### Step 2: Add a Block and Pick a Layout

Click a block to add it. The preview shows your real community content. In the right sidebar, open **Layout** and click the layout you want.

![A Community Posts block in the editor with its layout settings](/images/portal-settings/content-blocks/editor-posts-block.webp)

### Step 3: Choose What It Shows

Each block has settings for what it shows. For example, the **Community Posts** block lets you pick the sort order, the spaces, a topic and the number of posts. Under **Show**, click an option to turn it on or off.

![The Posts settings with sort order and time range](/images/portal-settings/content-blocks/settings-posts-sort-and-range.webp)

When you sort by **Popular** or **Most liked**, a **Time range** setting appears. Pick **Last 7 days** to show this week's popular posts.

### Step 4: Publish

Click **Publish** or **Update**. The block shows on the page with your community's colors and your theme's fonts.

## The Five Blocks

### Community Posts

Show posts from all spaces, chosen spaces or one topic. Six layouts:

* **Card grid:** cards with image, title, excerpt, author and likes.
* **Feed:** the same cards as your community feed.
* **Top story + list:** one large post, then a short list.
* **Numbered list:** a ranked list, good for popular posts.
* **Thumbnail list:** titles with a small image on the right.
* **Compact:** titles and one line of details.

![The Top story + list layout of the Community Posts block](/images/portal-settings/content-blocks/posts-top-story.webp)

![The Card grid layout of the Community Posts block](/images/portal-settings/content-blocks/posts-card-grid.webp)

![The Numbered list layout of the Community Posts block](/images/portal-settings/content-blocks/posts-numbered-list.webp)

You can choose the layout and turn parts on or off from the **Layout** panel.

![The layout picker and Show options in the block settings](/images/portal-settings/content-blocks/settings-layout-picker.webp)

### Community Spaces

Show all spaces, one space group or chosen spaces as cover cards, an icon list, or grouped by space group. Each space has a **Join** button. A private space shows **Request to join** when it accepts join requests. A space that hides its member count keeps it hidden here too.

![The Community Spaces block with cover cards](/images/portal-settings/content-blocks/spaces-cover-cards.webp)

### Course Catalog

Show all courses, one category or chosen courses as a card grid, a list or a carousel. Each course shows its cover, category, instructor, number of lessons and price. With FluentCommunity Pro and course reviews turned on, courses also show their rating.

![The Course Catalog block as a card grid](/images/portal-settings/content-blocks/course-catalog.webp)

### Course Outline

Show the sections and lessons of one course as an accordion, a timeline or a numbered list. Lessons show their video length, a **Free preview** badge, or a lock when the visitor cannot open them yet. Only lessons the visitor can open are links.

![The Course Outline block as an accordion](/images/portal-settings/content-blocks/course-outline.webp)

### Course Card

Show one course as a sales card or a compact bar. A paid course lists its FluentCart prices, and each price links straight to checkout. A member who is already enrolled sees **Continue course** instead of the prices.

![The Course Card block with two price options](/images/portal-settings/content-blocks/course-card.webp)

## Who Sees What

Each block shows only what the visitor is allowed to see in your community. It never shows secret spaces or courses to non-members, unpublished posts, or lesson links a visitor cannot open.

In the **Who sees what** panel, choose how the block decides:

* **Personal for each member (default):** members see what their access allows, such as posts from their private spaces and their own courses. Logged-out visitors see the public view.
* **Same for everyone:** every visitor sees what a logged-out visitor sees, even when they are logged in.

![The Who sees what settings](/images/portal-settings/content-blocks/settings-who-sees-what.webp)

> **⚠️ Important:** Some caching plugins serve one copy of a page to all logged-in members. On such a page, use **Same for everyone**, or exclude the page from the cache. Otherwise one member's personal view can show to others.

You can also set a **Message when there is nothing to show**, for example "Join the community to see the discussions." Without a message, an empty block shows nothing.

> **💡 Tip:** If your community is only for logged-in members, the blocks show nothing to logged-out visitors. Use the message to invite them to join.

## Dark Mode

Open the **Styles** tab of a block to find the **Dark mode** setting:

* **Theme (default):** uses your community's dark colors when your theme switches to dark mode.
* **Device:** follows the visitor's device setting.
* **Light** or **Dark:** always uses that color scheme.

![The Dark mode setting in the Styles tab](/images/portal-settings/content-blocks/settings-dark-mode.webp)

![The Course Catalog block in dark mode](/images/portal-settings/content-blocks/dark-mode-catalog.webp)

The colors come from your [Color Customization](./color-customization.md) settings. The **Styles** tab also lets you set a block's background, text color, spacing and font size.

## Related Articles

* [Community Shortcode](./community-shortcode.md)
* [Theme Compatibility](./theme-compatibility.md)
* [Color Customization](./color-customization.md)
