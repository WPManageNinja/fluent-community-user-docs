---
title: Incoming Webhook
description: Use the Incoming Webhook in FluentCommunity to connect external systems, automate workflows, and sync user data into your community in real time.
---

# Incoming Webhook

FluentCommunity's **Incoming Webhook** feature lets you connect external systems or applications to send real-time data into the platform. You can automate workflows, trigger actions, and sync data from third-party services like CRMs, email tools, and more.

::: tip
Incoming Webhook requires the [FluentCommunity Pro version](/installation-&-activation) installed and activated.
:::

> **Use Case:** When a customer completes a purchase in an external tool, you can send their details to FluentCommunity via an incoming webhook to automatically add them to a specific Space or Course.

This guide walks you through setting up and using Incoming Webhooks in FluentCommunity.

## Accessing the Webhook Settings

To access the webhook settings, log in to your WordPress Dashboard and navigate to the **FluentCommunity portal** from the sidebar.

Then, click the **Settings** button on the bottom left. Next, under **Portal Settings**, select **Incoming Webhook**.

Once you're there, you'll be ready to create and manage your webhooks.

![Incoming Webhook settings under Portal Settings](/images/integrations/incoming-webhook/incoming-webhook-01-scaled.webp)

## Creating a New Webhook

To create a new webhook, click the **Add New Webhook** button. A pop-up will appear where you need to enter the details.

- **Title:** Give your webhook a unique title.
- **Add to Spaces:** Choose one or multiple [Spaces](/creating-a-new-space) from the dropdown menu that the user will be added to.
- **Remove from Spaces:** Select the Spaces you want to remove the user from when the webhook is received.
- **Add to Courses:** Select [Courses](/course-layouts-&-enrollment) that will be added to the user's list upon receiving the webhook.
- **Remove from Courses:** From the dropdown menu, select the Courses you want to remove from the user's list when the webhook is received.

  The two Course fields appear only when the Course module is turned on.
- **Send default WordPress welcome email for new users:** Check this box to send the default WordPress welcome email to newly created users. It is checked by default.

Once you have added the essential details, click the **Add Webhook** button to activate it.

![Add New Webhook pop-up with configuration fields](/images/integrations/incoming-webhook/add-webhook-02-scaled.webp)

## Using the Webhook URL

Once your webhook is created, a **Webhook URL** will be generated. Your external application sends a **POST** request with form data to this URL whenever it needs to act, for example when a customer buys on another platform or signs up in another tool.

The request can include these keys:

| Key | Required | Used for |
|---|---|---|
| `email` | Yes | Finds the user. If no WordPress user has this email, a new user is created. |
| `first_name` | No | First name of a new user. |
| `last_name` | No | Last name of a new user. |
| `user_login` | No | Username of a new user. If it's taken or empty, one is generated. |
| `user_password` | No | Password of a new user. If empty, a random password is generated. |

New users get your site's default WordPress role. Each call then adds and removes the user from the Spaces and Courses set in the webhook. Incoming webhooks accept up to 20 requests from the same IP address every 5 minutes, counted across all your webhooks.

![The generated Webhook URL](/images/integrations/incoming-webhook/URL-03-scaled.webp)

::: tip Developer Reference
For details on sending payload data via **POST requests** or as **form data**, see the [Incoming Webhook API documentation](https://github.com/WPManageNinja/fluent-community-docs/blob/master/incoming-webhook-config.md).
:::

## Managing Your Webhook

Once your webhook is created, you can modify, update, and delete it.

- **Edit Webhook:** Modify webhook settings by clicking the **Edit** button.
- **Remove Webhook:** Delete the webhook using the **Remove** button.

![Editing and managing an existing webhook](/images/integrations/incoming-webhook/edit-webhook-04-scaled.webp)
