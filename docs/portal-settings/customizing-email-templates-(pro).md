---
title: Customizing Email Templates (Pro)
description: Edit FluentCommunity emails in the block editor with FluentCommunity Pro. Change the wording, add your own text, images and buttons, use smart tags, pick the weekly digest layout, and send a test.
---

# Customizing Email Templates (Pro)

FluentCommunity's emails were written once, for every community. With **FluentCommunity Pro**, you can open each email in the WordPress block editor and make it sound like you: change the headline and button wording, add your own paragraphs, images and buttons, and drop in the reader's name with smart tags.

::: tip
Editing emails needs **FluentCommunity Pro**. The sender, default email preferences, digest schedule, logo and footer live on the free **Settings → Emails** page. See [Email Settings](./email-settings.md).
:::

> **Use Case:** Your invitation email is the first thing a new member sees from you. You open **Invitation**, change the headline to "Come join the Riverside Runners", add a short welcome paragraph and a photo of last week's group run above the **Accept** button, send yourself a test, and save.

## How It Works

Each email keeps its **built-in parts**, such as the comment, the top posts, the sign-in code and the buttons. They appear in the editor as **locked blocks** that fill in live data for each reader when the email is sent. You can't delete them, but you can:

* **Change their words.** Headlines, labels and button texts can be edited.
* **Add your own blocks around them.** Paragraphs, headings, lists, images, buttons, separators and spacers.
* **Use smart tags** such as <span v-pre>`{{reader.first_name}}`</span> to personalize the text.

Every email starts from the default wording, so you're editing a real email, not a blank page. Every save and every send is checked. If a template ever stops passing those checks (for example after a plugin update), members get the built-in email instead, so a broken edit never reaches them.

## Open an Email in the Editor

1. Go to **Settings → Emails** and open the **Emails** tab.
2. Find the email you want to change and click **Edit**.

![The Emails tab with an arrow pointing to the Edit button next to the Weekly digest email](/images/portal-settings/customizing-email-templates-(pro)/emails-tab-edit-button.webp)

The email opens full screen in the block editor. Only community admins can edit emails.

![The New comment or reply email open in the block editor, with locked Headline, comment and Buttons parts, and the subject and inbox preview text at the top](/images/portal-settings/customizing-email-templates-(pro)/email-block-editor.webp)

The editor has:

* **Subject** and **Inbox preview text** at the top. Click the pencil next to either one to change it (up to 150 characters each).
* A **reader** dropdown on the right of that bar, for emails that change wording for different readers (for example **On their post** for the comment email). Pick a reader to write wording just for them; anything you leave empty falls back to the default wording.
* The **email canvas**, with each built-in part labelled and locked.
* **Preview**, **Send test to me** and **Save** at the top right.

## Change the Wording

There are two ways to change the text of a built-in part:

* **Right on the canvas:** click a dotted text, such as a headline or button label, type your new wording, and press **Enter** to save it. Press **Escape** to cancel.
* **In the sidebar:** click a part of the email, then change its words in the **Block** panel. Leave a field empty to use the default wording.

Type <span v-pre>`{{`</span> in any text to pick a smart tag.

## Add Your Own Content

Click **+** in the toolbar (or type `/` in an empty line) to add a block. You can add:

* Paragraph, heading and list
* Image
* Buttons
* Separator and spacer

An email can hold up to 40 blocks. Colors, fonts and spacing come from the [Design tab](./email-settings.md#design-tab), so every email keeps the same look.

How much you can move depends on the email:

* **Sign-up verification code** and **Confirm new email address:** text only. You can change the wording but not add blocks.
* **Most emails:** you can add your own blocks between the built-in parts, but the parts stay in their order.
* **Weekly digest:** you can also move the built-in parts and hide the optional ones (**Greeting**, **Top in your spaces**, **Continue your course** and **For you**). They are labelled **Move or hide** in the editor.

![The Weekly digest open in the block editor, with the Greeting, Top in your spaces, Continue your course and For you parts each labelled Move or hide](/images/portal-settings/customizing-email-templates-(pro)/weekly-digest-editor-parts.webp)

> **✨ Note:** When you're the only reader with nothing new, a part shows "Nothing to show for you right now". Each member sees that part when it has content for them.

## Pick How the Digest Shows Top Posts

The weekly digest's **Top in your spaces** part has its own options. Click the part in the editor and choose:

| Option | Choices |
| :--- | :--- |
| **Layout** | **Numbered list** (the default), **With thumbnails** (shows a picture on posts that have one), **Compact** (titles only), or **Top story + list** (one top story with a picture, followed by a short list). |
| **Number of posts** | **3**, **5** or **7** (the default). |
| **Show excerpts** | On by default. Not available with the **Compact** layout, which shows titles only. |

## Smart Tags

::: v-pre
Smart tags are written as `{{tag}}`. Add a fallback after a `|` for readers with no value, for example `{{reader.first_name|there}}`.

Every editable email supports `{{reader.first_name}}`, `{{reader.name}}` and `{{community.name}}`. Each email also has its own tags:

| Email | Text you can change | Extra smart tags |
| :--- | :--- | :--- |
| **Weekly digest** | Greeting, feed button, course button | `{{digest.week}}`, `{{digest.top_title}}` |
| **New comment or reply** | Headline, reply button | `{{author.name}}`, `{{author.first_name}}`, `{{post.title}}`, `{{space.name}}`, `{{comment.excerpt}}` |
| **New post in a space** | Button | `{{author.name}}`, `{{author.first_name}}`, `{{post.title}}`, `{{space.name}}`, `{{post.excerpt}}` |
| **Announcement** | Button | Same as **New post in a space** |
| **Invitation** | Headline, button | `{{inviter.name}}`, `{{invitee.name}}`, `{{space.name}}` |
| **Confirm new email address** | Headline, message, button | `{{account.new_email}}` |
| **Course section unlocked** | Label above the title, button | `{{course.title}}`, `{{section.title}}` |
| **Course lesson unlocked** | Label above the title, button | `{{course.title}}`, `{{lesson.title}}` |
| **Sign-up verification code** | Subject and inbox preview text only | `{{signup.code}}` |
| **Quiz graded** | Headline, result button, course button | `{{quiz.title}}`, `{{quiz.score}}`, `{{quiz.status}}`, `{{course.title}}` |
| **Certificate issued** | Greeting, message, view button | `{{course.title}}`, `{{certificate.title}}` |
:::

> **✨ Note:** For the course unlock emails, a subject a course author set on a section or lesson (see [Lesson Drip & Unlock Emails](/lesson-drip-and-unlock-emails)) still wins over the template's subject.

**Space join request**, **New post by someone you follow** and other emails listed without an **Edit** button can be previewed but not edited yet.

## Preview, Test and Save

* Click **Preview** to see the email as a member gets it, on **Desktop** or **Phone**.
* Click **Send test to me** to send the email to your own address. Test sends go only to you, up to 10 per hour.
* Click **Save** to publish your changes. If you leave with unsaved changes, the editor asks first.

To undo all your changes to an email, open it and click **Reset to default**. This removes your edits and uses the built-in email again.

Back on the **Emails** tab, an email you've changed shows an **Edited** tag. An email tagged **Not in use** has a saved template that no longer fits the email after an update, so members get the default email until you edit it again.

## For Developers

Add-ons can make their own emails editable in this editor. See [Add-on Modules & Course Hooks](/add-on-modules-and-course-hooks#make-add-on-emails-editable-pro).

## Related Pages

* [Email Settings](./email-settings.md): sender, default email preferences, digest schedule and design.
* [In-App Notification Settings](/in-app-notification-settings): the email and push preferences each member controls.
