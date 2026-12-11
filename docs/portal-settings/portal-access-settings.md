---
title: Portal Access Settings
description: Control who can open your FluentCommunity portal, where logged-out visitors are sent, which WordPress roles get in, and which login and signup pages members use.
---

# Portal Access Settings

Portal access settings decide who can open your community, where logged-out visitors are sent, and which login and signup pages members use.

> **Use Case:** You run a paid membership community and want only logged-in members to see the content, while everyone else is sent to a signup landing page.

## Where to Find Them

Go to **FluentCommunity → Settings** and open [**General**](/general-settings) under **Community** in the settings sidebar. Access options are in the **Access** card, and login and signup options are in the **Sign-in and signup** card. Click **Save Settings** after any change.

## Who Can Open the Community

In the **Access** card, **Who can open the community** has three choices.

### Everyone

Anyone can open the portal and read the public spaces feed. Visitors must log in before they can post, comment or react.

![The Access card with Who can open the community set to Everyone](/images/portal-settings/portal-access-settings/access-everyone.webp)

### Logged-in users

Only members who are logged in can open the community. A **Send logged-out visitors to** field appears. Enter the page where logged-out visitors should go, such as your login page or a signup landing page. Do not use the community URL here.

![The Access card set to Logged-in users with the Send logged-out visitors to field](/images/portal-settings/portal-access-settings/access-logged-in-users.webp)

### Selected roles

Only users with the WordPress roles you pick can open the community. Three fields appear:

- **Roles that can open it:** Pick one or more roles from **Select Access Roles**. Administrators and users who can edit pages always get in, whatever you pick.
- **Message for other users:** The message shown to logged-in users whose role cannot open the community. Use it to explain why, or tell them how to get access.
- **Send logged-out visitors to:** Where logged-out visitors go, such as your login or signup page.

![The Access card set to Selected roles with the role picker, the message for other users and the redirect field](/images/portal-settings/portal-access-settings/access-selected-roles.webp)

## Login and Signup Pages

The **Sign-in and signup** card sets the pages members use to log in and create an account. Only a site administrator can change these options.

### Login page

Choose **Community page** to use FluentCommunity's own login page, or **Your own page** to use a login page you built. With **Your own page**, enter its address in the **Login page URL** field.

![The Sign-in and signup card with Your own page selected and the login page URL field](/images/portal-settings/portal-access-settings/sign-in-your-own-page.webp)

> **✨ Note:**
> The **Edit the form** button appears only while **Community page** is selected. It opens the designer described in [Customizing the Login/Signup Form](/customizing-the-login-signup-form).

### Login URL and Signup URL

These read-only fields show the addresses of the login and signup pages. Click **Copy** to copy one, for example to add it to your site menu.

### Use a custom signup URL

With **Community page** selected, turn on **Use a custom signup URL** to send people to your own signup page. Enter its address in **Custom signup URL**. The field is required while the switch is on.

![The Sign-in and signup card with Use a custom signup URL turned on and the Custom signup URL field](/images/portal-settings/portal-access-settings/sign-in-custom-signup-url.webp)

### Let people sign up

If user registration is turned off for your WordPress site (**Settings → General → Membership**), the card shows the note "WordPress registration is off on this site." with an **Open WordPress settings** link. Turn on **Let people sign up** to let anyone create an account with the community signup form anyway.

Always click **Save Settings** after making changes, so your portal access settings are applied.
