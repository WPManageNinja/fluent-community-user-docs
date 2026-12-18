---
title: Community Shortcode
description: Use the [fluent_community] shortcode to show community posts, spaces, courses, a course outline or a course card in Elementor, Bricks, Divi or any page builder.
---

# Community Shortcode

The **[fluent_community]** shortcode shows the same content as the [Content Blocks](./content-blocks.md) in places where you can't use blocks: page builders such as **Elementor**, **Bricks** or **Divi**, widgets, and theme templates. One shortcode covers all five blocks.

> **Use Case:** Your sales page is built with Elementor. Add a **Shortcode** widget with `[fluent_community show="course_card" course="launch-your-first-paid-course"]` to show the course with its prices.

## How to Get a Shortcode

The easiest way is to set up a block, then copy its shortcode.

### Step 1: Set Up the Block

Add a content block to any page in the block editor and choose its layout and settings, as described in [Content Blocks](./content-blocks.md). You don't need to publish the page.

### Step 2: Copy the Shortcode

In the block settings, open the **Shortcode** panel and click **Copy shortcode**.

![Screenshot of a Course Card block in the page editor with the Shortcode panel and the Copy shortcode button](/images/portal-settings/community-shortcode/editor-shortcode-panel.webp)

### Step 3: Paste It in Your Page Builder

Add your page builder's **Shortcode** element where you want the content, and paste the shortcode. The result looks the same as the block.

![A course card shown by the shortcode](/images/portal-settings/community-shortcode/shortcode-course-card-result.webp)

> **✨ Note:** Colors and spacing from the block's **Styles** tab are not part of the shortcode. Set those in your page builder.

## Write a Shortcode by Hand

Start with `show`, which picks the block, then add the settings you want to change. Settings you leave out use their defaults. For example:

```text
[fluent_community show="posts" layout="numbered" sort="popular" range="week" count="5"]
```

| `show` value | Shows |
|---|---|
| `posts` | Community Posts |
| `spaces` | Community Spaces |
| `courses` | Course Catalog |
| `course_outline` | Course Outline |
| `course_card` | Course Card |

### Settings for All Blocks

| Setting | Values | Default |
|---|---|---|
| `audience` | `personal`, `everyone` | `personal` |
| `color_mode` | `theme`, `device`, `light`, `dark` | `theme` |
| `empty` | Text to show when there is nothing to show | Nothing |
| `class` | Extra CSS class for styling | |

`audience` matches the **Who sees what** setting, and `color_mode` matches **Dark mode**. See [Who Sees What](./content-blocks.md#who-sees-what) and [Dark Mode](./content-blocks.md#dark-mode).

### Community Posts

| Setting | Values | Default |
|---|---|---|
| `layout` | `grid`, `feed`, `top_story`, `numbered`, `thumbnails`, `compact` | `grid` |
| `sort` | `newest`, `popular`, `most_liked`, `activity`, `unanswered` | `newest` |
| `range` | `all`, `week`, `month` (for `popular` and `most_liked`) | `all` |
| `spaces` | Space slugs or IDs, separated by commas | All spaces |
| `topic` | A topic slug | Any topic |
| `count` | 1 to 24 | `6` |
| `columns` | 1 to 4 (card grid) | `3` |

For example, the five most liked posts of the last month from one space:

```text
[fluent_community show="posts" spaces="product-feedback" sort="most_liked" range="month" count="5"]
```

### Community Spaces

| Setting | Values | Default |
|---|---|---|
| `layout` | `cards`, `list`, `grouped` | `cards` |
| `spaces` | Space slugs or IDs | All spaces |
| `group` | A space group slug or ID | |
| `sort` | `default`, `alphabetical`, `newest`, `oldest` | `default` |
| `count` | 1 to 48 | `12` |

### Course Catalog

| Setting | Values | Default |
|---|---|---|
| `layout` | `grid`, `list`, `carousel` | `grid` |
| `courses` | Course slugs or IDs | All courses |
| `category` | A course category slug | |
| `sort` | `default`, `alphabetical`, `newest`, `oldest` | `default` |
| `count` | 1 to 48 | `6` |

### Course Outline and Course Card

Both need `course`, set to the course's slug or ID:

```text
[fluent_community show="course_outline" course="launch-your-first-paid-course" layout="timeline"]
[fluent_community show="course_card" course="launch-your-first-paid-course" button="Join the course"]
```

The outline's `layout` is `accordion`, `timeline` or `list`. The card's `layout` is `card` or `compact`, and `button` changes the button text.

### Turning Parts On or Off

Every **Show** option of a block works as a yes/no setting. For example, `show_image="no"` hides post images and `show_students="yes"` shows student counts on courses:

```text
[fluent_community show="courses" show_students="yes" show_price="no"]
```

> **💡 Tip:** The **Copy shortcode** button writes every setting you changed, so you rarely need to look these up.

## Troubleshooting

**The shortcode shows nothing.** The block only shows content the visitor may see. Check that your community is public (or that the visitor is logged in), and that the spaces or courses you named are not private, secret or unpublished.

**A renamed space or course disappeared.** The shortcode finds spaces and courses by slug. If you rename a slug, update the shortcode. A slug that no longer exists shows nothing, never other content.

**You see a message about an unknown `show` value.** Only people who can edit the page see this message. Check the spelling of `show`. The course blocks also need the course feature turned on.

## Related Articles

* [Content Blocks](./content-blocks.md)
* [Theme Compatibility](./theme-compatibility.md)
