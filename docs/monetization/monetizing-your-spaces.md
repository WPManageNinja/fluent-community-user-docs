---
title: Monetizing Your Spaces
description: Monetize a Space in FluentCommunity by setting it to Private, adding a custom Lock Screen, and connecting a Fluent Forms payment form.
---

# Monetizing Your Spaces

FluentCommunity lets you turn any Space into a paid, members-only area. The idea is simple: you set a Space to **Private**, put a custom **Lock Screen** in front of it with a **Call to Action** button, and point that button at a payment form. Once someone pays, you grant them access. This guide walks you through the whole flow using **Fluent Forms**.

::: tip
The Lock Screen editor used in this guide requires the [FluentCommunity Pro version](/installation-&-activation) installed and activated.
:::

> **Use Case:** You run a coaching business and want to charge a one-time fee for access to your private "Inner Circle" Space. Non-members see a branded Lock Screen with a "Join Now" button that sends them to a Fluent Forms payment form, and paying customers are enrolled automatically.

<VideoEmbed id="U0bSifllDW0" title="Profitable Community Spaces: A Guide to Monetizing FluentCommunity" />

## Step 1: Set Up Your Space

### Create or Edit a Space

Start with a new Space or an existing one. If you need a hand creating one, see [Creating a New Space](/creating-a-new-space).

### Set the Space to Private

Open the Space you want to monetize, click the **three-dot** button in the top-right corner, and choose **Space Settings**.

![Space Settings option in the three-dot menu of a Space](/images/monetization/monetizing-your-spaces/Space-1-scaled.webp)

Set **Privacy** to **Private** and, under **Lock Screen Type**, select **Custom Lock Screen**, then save. The **Lock Screen Type** options only appear once privacy is set to **Private**. With that in place, click the **Lock Screen** option in the top menu.

![Space privacy set to Private with Custom Lock Screen selected](/images/monetization/monetizing-your-spaces/Space-2-scaled.webp)

> **⚠️ Important:** Keep a paid space **Private**. Anyone can join a public space for free, even if it has a paywall. If you add a FluentCart paywall to a public space, the **Paywalls** tab warns you: *"Anyone can join a public space for free, even with a paywall. To sell access, set it to Private."*

### Enable the Lock Screen

On the Lock Screen editor, design what non-members will see and add a **Call to Action (CTA)** button. For layout and design tips, see [Space Settings & Privacy](/space-settings-&-privacy).

![Lock Screen editor with a Call to Action button](/images/monetization/monetizing-your-spaces/Space-3-scaled.webp)

## Step 2: Add a Payment Option with Fluent Forms

> **✨ Note:**
> You'll need **Fluent Forms Pro** to complete these steps.

### Create a Payment Form

In Fluent Forms, create a new payment form with the fields you need plus a [**Payment Field**](https://wpmanageninja.com/docs/fluent-form/field-types/payment-field-in-wp-fluent-forms/) set to your Space price. Save the form when you're done.

### Configure the FluentCommunity Integration Feed

> **✨ Note:**
> To use the FluentCommunity Integration Feed, first [activate the FluentCommunity module](/connecting-with-fluent-forms) in Fluent Forms.

Open the form's **Settings & Integration** tab, choose **Configure Integration** from the left sidebar, click **Add New Integration**, and select **FluentCommunity Integration**.

![Adding a new FluentCommunity Integration Feed in Fluent Forms](/images/monetization/monetizing-your-spaces/FFIntegration-1-scaled.webp)

Now map the fields for your feed:

* **Name:** A label for the feed so you can identify it later.
* **Select Spaces or Courses to Enroll:** Pick the Space members should be added to. You can pick more than one, and Secret Spaces and Courses appear in this list as well.

**Map Fields**

* **Email Address:** Select the email field to map users' email addresses.

**For New Users Outside WordPress**

* **Full Name (Only for new users):** Map the name field for new users. Shortcodes are supported here.
* **Password (Only for new users):** Map a password field so users can set a login password for your community. Shortcodes work here too. Leave it empty to auto-generate a password.

**Additional Options**

* **Allow the user login automatically after Form submission:** Logs new users in immediately after they submit the form.
* **Send default WordPress welcome email to user after registration:** Sends WordPress's default welcome email to new users after registration.
* **Conditional Logics:** Apply conditions to control when this feed runs, for more targeted enrollment.

Click **Save Feed** to store your configuration.

![Configured FluentCommunity Integration Feed with mapped fields](/images/monetization/monetizing-your-spaces/Add-New-Fluent-Community-Integration-Feed-Fluent-Forms-12-03-2024_06_31_PM-scaled.webp)

## Step 3: Publish Your Payment Form

You can share the form using either its shortcode or a dedicated landing page URL. This guide uses the landing page option.

In the form's **Settings & Integration** section, select **Landing Page** from the left sidebar and check **Enable Form Landing Page Mode**. Click **Save**, then **Share** to reveal the landing page URL, and copy it. For deeper customization, see the [Fluent Forms landing page documentation](https://wpmanageninja.com/docs/fluent-form/advanced-features-functionalities-in-wp-fluent-form/dedicated-landing-page-fluent-forms/).

![Fluent Forms landing page settings with the URL to share](/images/monetization/monetizing-your-spaces/Form-5-scaled.webp)

> **✨ Note:**
> You can also monetize a Space with a WooCommerce product and use a FluentCRM automation funnel to add members automatically after payment.

## Step 4: Link the Form to the Lock Screen

Return to your Lock Screen's CTA button and paste the landing page URL into the **Button Link** field.

![Pasting the payment form URL into the Lock Screen CTA button link field](/images/monetization/monetizing-your-spaces/Space-4-scaled.webp)

## Start Selling Your Space

That's it — your Space is ready to sell. When visitors land on it, they'll see the Lock Screen with your CTA button pointing to the payment form. Once they complete payment, you can grant them access, and your Fluent Forms feed handles enrollment for you.
