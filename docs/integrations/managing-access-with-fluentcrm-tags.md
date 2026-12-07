---
title: Managing Access with FluentCRM Tags
description: Gate access to FluentCommunity Spaces and Courses with FluentCRM tags, enrolling and removing members automatically as tags are applied or removed.
---

# Managing Access with FluentCRM Tags

FluentCommunity can automatically enroll members and students into your **Spaces** and **Courses** based on **FluentCRM tags**. Map a tag to a Space or Course, and anyone who receives that tag joins automatically — remove the tag, and they're removed too. It works the other way as well: when someone joins a mapped Space or Course, the tag is added to their FluentCRM contact.

> **Use Case:** You sell a membership through FluentCRM and want buyers tagged "Premium" to instantly gain access to your private "Premium Members" Space, without you adding them by hand.

> **✨ Note:**
> Before you start, make sure you've installed and activated the FluentCommunity Pro plugin and the [FluentCRM plugin](/connecting-with-fluentcrm) on your WordPress site to use this feature.

<VideoEmbed id="ULJqNHWMTO0" title="Turn Engagement into Growth: FluentCRM and FluentCommunity Together" />

## How to Enable Access Management

Go to the **Settings** of FluentCommunity from the bottom-left corner and open the **Access Management** tab in the left-side menu.

Check the **Enable Access Management with FluentCRM** box to turn on the feature.

![The Enable Access Management with FluentCRM option](/images/integrations/managing-access-with-fluentcrm-tags/1.-Enable-Access-Management-with-FluentCRM-option-scaled.webp)

### Configure Tags with Spaces and Courses

Once you enable **Access Management**, more checkboxes appear:

* **Create contact in FluentCRM (if not exist) when join in the configured spaces / courses:** Creates a new contact in FluentCRM when a member who isn't yet in your CRM contacts joins a configured Space or Course. If it's off, such members aren't tagged.
* **Create User in WP when you apply a configured tag on a contact to add to the course / space:** Creates a new WordPress user when a configured tag is applied to a CRM contact who isn't a site user yet.
* **Send default WP welcome email when creating the user by tagging:** Sends the default WordPress welcome and password-set email to users created through tagging. This option appears only when the user-creation option above is checked.
* **Give mapped spaces and courses to tagged contacts when they register:** When a new WordPress user registers, they get the Spaces and Courses mapped to the tags their FluentCRM contact (same email) already has. Enable this only if your registration forms verify the email address.

Next, map your **FluentCRM tags** to their corresponding **Spaces** or **Courses**: each Space and Course is listed with a **Mapped FluentCRM Tag** dropdown. Pick a tag, then check the **Sync this tag with the Space access** (or **Course access**) box so CRM contacts are added to the Spaces or Courses based on the selected tags. Without this box, the mapping only works one way: members who join still get the tag, but applying or removing the tag doesn't change their access, and leaving doesn't remove the tag.

> **✨ Note:**
> For example, set "New" as the CRM tag for the "Announcement" Space. Now any CRM contact with the "New" tag automatically becomes a member of the Announcement Space.

When you're done, click the **Save Settings** button to save all your changes.

![The Save Settings button in Access Management](/images/integrations/managing-access-with-fluentcrm-tags/2.-Save-Settings.webp)

## Workaround for Existing Contacts

Access Management only takes effect when a tag is applied after you map it. If a contact already had the tag *before* you configured it in Access Management, they won't be added automatically. Use FluentCRM's bulk actions, as shown below, to give them access.

Here's how to add those existing contacts using the same tag. This workaround also lets you perform various other FluentCommunity actions.

Go to **FluentCRM** and select **Contacts** from the navigation bar. Filter your contacts by **Tags** and find the tag you set in FluentCommunity Access Management, then select it. In this example, we've selected the **"New"** tag.

![Filtering FluentCRM contacts by the New tag](/images/integrations/managing-access-with-fluentcrm-tags/Existing-Contact-Tag-1-1-scaled.webp)

Alternatively, use FluentCRM's **Advanced Filter** option to find contacts more precisely, add them to another tag, or perform other actions as needed.

![The FluentCRM Advanced Filter option for adding existing contacts](/images/integrations/managing-access-with-fluentcrm-tags/Adding-Existing-Contact-1-1-scaled.webp)

You'll now see the contacts filtered by the **"New"** tag. Select all of them, or choose specific existing contacts based on your preference.

Next, open the **Select Action** option, which provides bulk actions for your contacts.

![The Select Action bulk-action dropdown for filtered contacts](/images/integrations/managing-access-with-fluentcrm-tags/Existing-Contact-Tag-2-scaled.webp)

In the dropdown, you'll find several **FluentCommunity** actions, each starting with **[FluentCommunity]**:

* Add to Space
* Remove from a Space
* Add to Course
* Remove from Course
* Add Badge to Profile
* Remove Badge from Profile

The Course actions appear only when the Course module is on, and the Badge actions only when user badges are on. These actions apply only to contacts who are registered users on your site.

Select the action you want to apply. In this example, we're choosing **Add to Course**. After selecting it, another dropdown appears where you can choose the specific course to add your contacts to.

![Choosing the Add to Course action and selecting a course](/images/integrations/managing-access-with-fluentcrm-tags/Existing-Contact-Tag-3-scaled.webp)

Finally, click the **Add to selected Course** button, and all selected contacts are added to the course you chose.

![Confirming contacts added to the selected course](/images/integrations/managing-access-with-fluentcrm-tags/Existing-Contact-Tag-4-scaled.webp)

### Preview of Added Contacts

Here you can see the **"New"** tag applied to a CRM contact named **"Tulip Daisy."**

![The New tag applied to a CRM contact](/images/integrations/managing-access-with-fluentcrm-tags/3.-Preview-of-tagged-crm-contacts.webp)

And you can see that the **"Tulip Daisy"** contact has been added directly to the **"Announcement"** Space.

![Tulip Daisy shown as a member of the Announcement Space](/images/integrations/managing-access-with-fluentcrm-tags/4.-preview-of-added-space-members-scaled.webp)

### Removing Tags from Contacts

If you remove the configured tag from a CRM contact, as shown below:

![The New tag removed from a CRM contact](/images/integrations/managing-access-with-fluentcrm-tags/5.-removed-New-tag-from-CRM-Contacts.webp)

The contact is automatically removed from the configured Space.

![The member automatically removed from the Space](/images/integrations/managing-access-with-fluentcrm-tags/6.-Member-is-removed-automatically.webp)

### Viewing Added Contacts from a User Profile

You can also review added contacts from the **Members** section in the top navbar. Open a specific user profile to see their applied **tags** and **CRM profile** activities in the right-hand box.

![The global Members section in the top navbar](/images/integrations/managing-access-with-fluentcrm-tags/7.-Global-Members-section-from-to-navbar.webp)

From this user profile, you can also view every Space or Course the member joined through FluentCRM tags.

![Spaces joined through FluentCRM tags on a user profile](/images/integrations/managing-access-with-fluentcrm-tags/8.-Spaces-in-a-specific-User-Profile-.webp)
