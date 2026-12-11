---
title: Email Settings
description: Set the sender, default email preferences, weekly digest schedule and email design for FluentCommunity, and preview every email your community sends from one Emails page.
---

# Email Settings

Every email FluentCommunity sends (comment alerts, announcements, the weekly digest, course unlocks and more) is managed from one page: **Settings → Emails**. It has three tabs:

* **General:** who emails come from, which emails new members get, and when the weekly digest goes out.
* **Emails:** every email your community sends, with a live preview of each one.
* **Design:** the logo, colors, footer and the look of every email, with a live preview.

::: tip
Email Settings is part of the free plugin. A few options are marked **(Pro)** and need FluentCommunity Pro: the button color, corners and background on the **Design** tab, hiding the "Powered by FluentCommunity" line, and the **Edit** button that opens an email in the block editor. See [Customizing Email Templates (Pro)](./customizing-email-templates-(pro).md).
:::

> **Use Case:** Your emails arrive from "WordPress" with no logo, and replies go nowhere. You set the **From name** to your community name, point **Reply-to email** at your support inbox, upload your logo on the **Design** tab, and send yourself a test, all from the same page.

## How to Open Email Settings

1. Open your community portal and click **Settings** at the bottom of the left sidebar.
2. In the **Settings** sidebar, under **Notifications**, click **Emails**.

![The Emails page in FluentCommunity Settings, open on the General tab with the Sender and Default email preferences cards](/images/portal-settings/email-settings/emails-general-tab.webp)

The page opens on the **General** tab. Click **Save Settings** at the top right after you change anything on the **General** or **Design** tab.

## General Tab

### Sender

These fields apply to every email FluentCommunity sends.

| Field | What it does |
| :--- | :--- |
| **From name** | The name members see in their inbox. Leave it empty to use your community name. |
| **From email** | The address emails are sent from. Use an address on your own domain so emails don't land in spam. When [FluentSMTP](/connecting-with-fluentsmtp) is active, this is a dropdown of the addresses your FluentSMTP connections can send from. |
| **Reply-to name** *(optional)* | The name used for the reply-to address. |
| **Reply-to email** *(optional)* | Where replies go when a member answers an email. |

> **⚠️ Important:** The **From email** must match your domain or SMTP setup. An address your mail server isn't allowed to send for gets your emails filtered into spam or rejected.

### Default Email Preferences

This card sets what **new members** get by email. Each member can change these for themselves in their profile (see [In-App Notification Settings](/in-app-notification-settings)), so treat them as a starting point.

| Switch | What it does |
| :--- | :--- |
| **Comments on their posts** | Emails the author when someone comments on their post. |
| **Replies to their comments** | Emails a member when someone replies to their comment. |
| **Mentions** | Emails a member when someone mentions them in a post or comment. |
| **Announcements** | Lets admins and moderators email a post to the whole space. |
| **Weekly digest** | Sends a summary of top posts, the member's course and replies to their posts. It is only sent when there is something new. |

**Mentions** and **Announcements** are now separate switches. Turning off announcements no longer stops mention emails.

Below the **Weekly digest** switch, **Send on** *(day)* **at** *(time)* sets when the digest goes out, in your site's time. The default is **Tuesday** at **09:00**. Sending starts around that time and works through your member list. The schedule is always shown, even when the digest is off by default, because members who turned the digest on for themselves still get it on this schedule.

> **✨ Note:** The digest is the gentlest way to bring quiet members back. Members who never log in still get one email a week showing what they missed.

## Emails Tab

The **Emails** tab lists every email your community sends, grouped under **Community activity**, **Courses**, **Membership and account**, and **Other**.

![The Emails tab, listing each community email in groups with a Preview button and, with Pro, an Edit button](/images/portal-settings/email-settings/emails-list-tab.webp)

Click **Preview** on any row to see the email as a member would get it. The preview is built from the newest real posts, comments and courses on your site, and each member gets their own version.

![The preview of the New comment or reply email, with a reader dropdown, Desktop and Phone switch, subject and inbox preview text](/images/portal-settings/email-settings/email-preview-dialog.webp)

In the preview you can:

* Pick who is reading from the dropdown at the top. Some emails change wording for different readers. For example, **New comment or reply** has versions for a comment **On their post**, a reply to them, a mention, and a comment in a thread they joined.
* Switch between **Desktop** and **Phone**.
* Check the **Subject** and the **Inbox preview text** (the short line most inboxes show next to the subject).

With **FluentCommunity Pro**, most rows also have an **Edit** button that opens the email in the block editor, where you can change its wording and add your own text, images and buttons. A row can also show an **Edited** tag once you've changed it. See [Customizing Email Templates (Pro)](./customizing-email-templates-(pro).md).

## Design Tab

The **Design** tab changes every email at once. The preview on the right updates as you change a setting, before you save.

![The Design tab with logo, button colour, corners, background and footer text on the left and a live email preview on the right](/images/portal-settings/email-settings/emails-design-tab.webp)

| Setting | What it does |
| :--- | :--- |
| **Logo** | Click **Upload logo** (or **Change logo**) to add the image at the top of your emails. Without a logo, emails show your community name. |
| **Button colour** (Pro) | **Same as portal** (the default), one of four preset colors, or your own color. The button text turns white or black on its own so it stays readable. |
| **Corners** (Pro) | **Square**, **Rounded** (the default) or **Round** buttons and cards. |
| **Background** (Pro) | **Light grey** (the default), **White**, **Warm**, or **Custom** with a color picker. On a dark color, the header and footer text turn light. A note warns you if a color makes the footer hard to read or may hide your logo. |
| **Footer text** | Your own text, shown under every email. Add your business address if the law where you are needs it. |
| **Show "Powered by FluentCommunity"** (Pro) | Turn off to remove the credit line from the bottom of every email. This switch only appears with Pro. |

Free sites see the Pro options with a **Change colours and shapes with Pro** link.

### Footer Smart Codes

The footer supports double-brace **smart codes** that are filled in when the email is sent:

::: v-pre
* `{{site_name_with_url}}`: your site name, linked to your site.
* `{{manage_email_notification_url|Manage your email preferences}}`: a link to the member's own email preferences. The text after the `|` is the link label, so you can change the wording without breaking the link.
:::

> **💡 Tip:** Add your business name and postal address to the footer. Most anti-spam rules expect a real address and a working way to manage emails in every bulk email.

### Preview and Send a Test

* Use the **Preview** dropdown above the email to pick which email to look at. It starts on **New comment or reply**.
* Switch between **Desktop** and **Phone** to check the layout on both.
* Click **Send test to me** at the top right to send the email shown in the preview, with your unsaved design, to your own address.

When you're happy with the design, click **Save Settings**.

## Related Pages

* [Customizing Email Templates (Pro)](./customizing-email-templates-(pro).md): change the wording of each email in the block editor.
* [In-App Notification Settings](/in-app-notification-settings): the preferences each member controls for themselves.
* [Connecting with FluentSMTP](/connecting-with-fluentsmtp): reliable delivery for every community email.
