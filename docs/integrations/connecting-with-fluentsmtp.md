---
title: Connecting with FluentSMTP
description: FluentSMTP improves deliverability for every email FluentCommunity sends. Set your sending identity and choose which community notifications go out.
---

# Connecting with FluentSMTP

FluentCommunity sends a lot of email on your behalf — new comment alerts, comment replies, post announcements, weekly digests, and more. For your community to stay active, those emails need to reliably reach the inbox instead of the spam folder or getting dropped entirely.

That's where **FluentSMTP** comes in. FluentSMTP is a free WordPress mailer plugin that routes your site's outgoing email through a trusted email service — Amazon SES, SendGrid, Mailgun, Google Workspace, Microsoft 365, and many more. The result is much better deliverability and full visibility into what's being sent.

::: tip
FluentCommunity does **not** have a separate FluentSMTP setting or connection to configure. FluentSMTP works at the WordPress level for your entire site. Once it's installed and connected, every email FluentCommunity sends automatically goes through it — no extra wiring needed. The one place they meet: FluentCommunity's **From Email** field lists the sender addresses of your FluentSMTP connections (see below).
:::

## How the Two Work Together

Think of it as a simple hand-off:

* **FluentCommunity** decides what to send and who to send it to — the notification, the digest, the announcement — and sets the sending identity: your From Name, From Email, reply-to details, and footer.
* **FluentSMTP** takes that email and actually delivers it through your chosen email service, so it arrives reliably and is logged for your review.

In short: FluentCommunity handles the message, FluentSMTP handles the delivery. Together they make community email smooth and dependable.

![The Fluent plugins section of Settings → Features and add-ons, with an arrow pointing to View Settings on the Fluent SMTP card](/images/integrations/connecting-with-fluentsmtp/fluentcommunity-settings.webp)

## Connect FluentSMTP

This is a quick, one-time setup that benefits your whole site — not just FluentCommunity.

1. From your WordPress dashboard, go to **Settings → FluentSMTP**.
2. Click and choose your email service provider — for example, Amazon SES, SendGrid, Mailgun, Google Workspace, or plain SMTP.
3. Enter the **From Email** and **From Name** you want your site to send from, then add the provider's API keys or SMTP credentials.
4. Save the connection, then use the **Email Test** tab to send a test email and confirm delivery works.

Once this connection is active, all WordPress email — including everything FluentCommunity sends — is routed through FluentSMTP automatically. There is nothing to switch on inside FluentCommunity itself.

![The FluentSMTP connection screen listing the configured mailer](/images/integrations/connecting-with-fluentsmtp/fluentsmtp-connection.webp)

## Set Your Sending Identity in FluentCommunity

While FluentSMTP handles delivery, FluentCommunity controls how your emails look and who they appear to come from. You configure this on the FluentCommunity email settings page.

Go to your **FluentCommunity** portal, click **Settings**, and open **Emails** under **Notifications** in the left sidebar. The **General** tab opens first, with the **Sender** card:

* **From name:** The name your emails are sent from, for example your community or brand name.
* **From email:** The address your emails are sent from. When FluentSMTP is active and has at least one connection, this field becomes a dropdown of the sender emails of your FluentSMTP connections, so you can only pick an address FluentSMTP can send from. Otherwise, type a valid address that matches your domain. This keeps deliverability high and avoids spam filters.
* **Reply-to name (optional):** The name used for the reply-to address.
* **Reply-to email (optional):** Where replies should go if a member responds to a notification email.

The logo, footer text and the **Show "Powered by FluentCommunity"** option (Pro) are on the **Design** tab of the same page. The footer supports double-brace **smart codes**:

::: v-pre
* `{{site_name_with_url}}`: your site name, linked to your site.
* `{{manage_email_notification_url|Manage your email preferences}}`: a link to the member's own email preferences.
:::

::: tip Deliverability tip
Make sure the From email here uses the same domain you authenticated in FluentSMTP, with SPF, DKIM, and DMARC set up at your provider. Matching them is the single biggest thing you can do to keep community emails out of the spam folder.
:::

When you're done, click **Save Settings**.

![The General tab of Settings → Emails, with the Sender card and the Default email preferences card](/images/portal-settings/email-settings/emails-general-tab.webp)

## Choose Which Emails Get Sent

Below the **Sender** card, **Default email preferences** sets which emails new members get. Individual members can change these for themselves; see [In-App Notification Settings](/in-app-notification-settings).

* **Comments on their posts:** Email the author when someone comments on their post.
* **Replies to their comments:** Email the member when someone replies to their comment.
* **Mentions:** Email the member when someone mentions them in a post or comment.
* **Announcements:** Let admins and moderators email a post to the whole space.
* **Weekly digest:** Send members a weekly summary of community activity. Members can turn their own digest on or off.
* **Send on … at …:** The day (for example Tuesday) and the approximate time (for example 09:00) the digest starts sending.

Every one of these emails is delivered through FluentSMTP behind the scenes. Click **Save Settings** once you've made your choices. On the **Design** tab, **Send test to me** sends a sample email to your own address, which is a quick way to check FluentSMTP is delivering.

## Test and Verify

After setup, confirm everything is flowing correctly:

1. In **FluentSMTP → Email Test**, send a test email to yourself and confirm it arrives.
2. Trigger a real FluentCommunity email — for example, add a comment on a post — and check that the author receives the notification.
3. Open **FluentSMTP → Email Logs** to see a record of every email sent, including its status. This is your go-to place if you ever need to confirm an email went out.

::: warning Troubleshooting
If an email doesn't arrive, check the FluentSMTP Email Logs first. A failed entry there points to a delivery or provider issue — fix it in FluentSMTP. A successful entry means the email was sent and the problem is likely on the receiving side: a spam folder, a filter, or a typo in the recipient address.
:::

With FluentSMTP handling delivery and FluentCommunity handling the message, your community emails become fast, reliable, and fully trackable — all without a single extra connection to configure inside FluentCommunity. Set your sending identity once, choose your notifications, and let FluentSMTP do the heavy lifting.

For the full email options, see [Email Settings](/email-settings). To change the wording of each email, see [Customizing Email Templates (Pro)](/customizing-email-templates-(pro)).
