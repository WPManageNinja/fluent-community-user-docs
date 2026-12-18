---
title: Add-on Modules & Course Hooks
description: Build add-ons that share FluentCommunity's Vue, Element Plus and UI kit through an import map, and use the course completion and admin course hooks.
---

# Add-on Modules & Course Hooks

FluentCommunity lets your add-on reuse the plugin's own Vue, Element Plus and UI kit instead of bundling copies. It also provides hooks for course completion, the admin course menu and course settings tabs.

> **Use Case:** You are building an add-on that adds a page to Portal Settings. With the shared runtime you import `vue` and `element-plus` from FluentCommunity, so your bundle stays small and nothing breaks from two copies of Vue on one page.

::: info For developers
This page is for people who write PHP and JavaScript. If you only want to style your portal, see [Adding Custom CSS & JavaScript](/adding-custom-css).
:::

## The Shared Runtime

FluentCommunity prints a browser import map before any module script on the portal and on the admin Portal Settings pages. It lets your add-on import these three packages by name:

| Import | Provides |
|---|---|
| `@fluentcommunity/vue` | FluentCommunity's copy of Vue |
| `@fluentcommunity/element-plus` | FluentCommunity's copy of Element Plus |
| `@fluentcommunity/ui` | FluentCommunity's UI kit |

Mark these three as external in your bundler so your build leaves the import statements as they are. A second copy of Vue or Element Plus on the same page breaks components, so always import from the names above.

```js
import { ref } from '@fluentcommunity/vue';
import { ElButton } from '@fluentcommunity/element-plus';
```

### Load Your Module Script

Register your script with the `fluent_community/module_scripts` filter. FluentCommunity places it after its `start.js` and before the main app, so your add-on can register routes before the app reads them.

```php
add_filter('fluent_community/module_scripts', function ($scripts, $runtime) {
    // $runtime is 'portal' on the community pages and 'admin' on Portal Settings.
    $scripts['my-addon'] = [
        'url' => plugins_url('build/my-addon.js', __FILE__), // no query string
    ];
    return $scripts;
}, 10, 2);
```

Do not add a query string to the URL. FluentCommunity appends its own `?ver=` value to every script.

### Add Your Own Imports

Use the `fluent_community/module_import_map` filter to add more bare names to the map.

```php
add_filter('fluent_community/module_import_map', function ($imports, $runtime) {
    $imports['@my-addon/shared'] = plugins_url('build/shared.js', __FILE__);
    return $imports;
}, 10, 2);
```

## Course Completion Hooks

Run your code when a student finishes a lesson, a module or a whole course. These are PHP actions.

| Action | When it runs | Arguments |
|---|---|---|
| `fluent_community/course/lesson_completed` | A student marks a lesson complete. | `$lesson`, `$userId` |
| `fluent_community/course/lesson_marked_incomplete` | A student unmarks a completed lesson. | `$lesson`, `$userId` |
| `fluent_community/course/topic_completed` | A student finishes every published lesson in a module. | `$topic`, `$userId`, `$lesson` |
| `fluent_community/course/completed` | A student finishes the whole course. | `$course`, `$userId` |

```php
add_action('fluent_community/course/completed', function ($course, $userId) {
    // For example, tag the user in your CRM or send a custom message.
}, 10, 2);
```
In the browser, a JavaScript action also fires when a lesson completes the course:

```js
window.FluentCommunityUtil.hooks.addAction('fluent_com_course_completed', 'my-addon', (course, response) => {
    // Runs on the lesson page right after the course is completed.
});
```

## Admin Course Menu Items and Settings Tabs

Two JavaScript filters let an add-on extend the course admin screens. Register them from your module script.

| Filter | What it changes | Arguments |
|---|---|---|
| `fluent_com_admin_course_menu_items` | The **Course Management** menu in Portal Settings. | `items` (an empty array), `appVars` |
| `fluent_com_course_settings_tabs` | The tabs inside a course's settings. | `tabs`, `course` |

```js
window.FluentCommunityUtil.hooks.addFilter('fluent_com_course_settings_tabs', 'my-addon', (tabs, course) => {
    tabs.push({
        name: 'my_addon_tab',
        title: 'My Add-on',
        route: { name: 'my_addon_course_tab', params: { course_id: course.id } },
    });
    return tabs;
});
```

Register the route itself with the `fluent_com_portal_admin_routes` filter, which receives the admin route list and returns it.

## Make Add-on Emails Editable (Pro)

An add-on can list its own emails on the **Settings → Emails** page, give them a preview, and (with FluentCommunity Pro) let admins edit them in the block editor, the same way as the built-in emails. See [Customizing Email Templates (Pro)](/customizing-email-templates-(pro)) for what admins see.

### Build the Email on `BaseEmail`

Extend `FluentCommunity\App\Services\Emails\BaseEmail`. The class describes the email's parts, its editable texts and its smart tags, and reads every editable text through `$this->text()` so an admin's wording can replace it.

| Method | What it returns |
| :--- | :--- |
| `key()` | The registry key, for example `my_addon_message`. |
| `context()` | Data for the email, for example `[ 'user' => $user ]`. The recipient goes in `user`. |
| `subject()` | The built-in subject. |
| `buildSections()` | Ordered `[ part_key => html ]`. Build each part with `EmailParts::section()`. An empty string hides the part. |
| `textSlots()` | The texts an admin may change: `[ slot => [ 'label', 'part', 'max' ] ]`. Merge with `parent::textSlots()` to keep **Subject** and **Inbox preview text**. |
| `defaultTexts( $key )` | The starting wording for each slot, written with smart tags: `[ slot => [ '*' => 'text' ] ]`. `*` is the wording for every reader. |
| `tagDefinitions()` / `tagValues()` | The smart tags the email fills (`[ tag => label ]`) and their plain-text values. Merge with the parent to keep `reader.*` and `community.name`. |

```php
use FluentCommunity\App\Services\Emails\BaseEmail;
use FluentCommunity\App\Services\Emails\EmailParts;

class MyAddonMessageEmail extends BaseEmail
{
    const KEY = 'my_addon_message';

    private $user;
    private $sender;
    private $message;

    public function __construct($user, $sender, $message)
    {
        $this->user = $user;
        $this->sender = $sender;
        $this->message = $message;
    }

    public function key()
    {
        return self::KEY;
    }

    public function context()
    {
        return [ 'user' => $this->user ];
    }

    public static function sectionTitles()
    {
        return [ 'message' => 'The message', 'actions' => 'Button' ];
    }

    public static function textSlots()
    {
        return array_merge(parent::textSlots(), [
            'headline' => [ 'label' => 'Headline', 'part' => 'message', 'max' => 120 ],
        ]);
    }

    public static function defaultTexts($key = '')
    {
        return [
            'subject'  => [ '*' => 'New message from {{sender.name}}' ],
            'headline' => [ '*' => '{{sender.name}} sent you a message' ],
        ];
    }

    public static function tagDefinitions()
    {
        return array_merge(parent::tagDefinitions(), [ 'sender.name' => 'Sender name' ]);
    }

    public function tagValues()
    {
        return array_merge(parent::tagValues(), [ 'sender.name' => $this->sender ]);
    }

    protected function subject()
    {
        return 'New message from ' . $this->sender;
    }

    protected function buildSections()
    {
        $headline = $this->text('headline', $this->sender . ' sent you a message');

        return [
            'message' => EmailParts::section(EmailParts::heading($headline) . '<p>' . esc_html($this->message) . '</p>', 28, 0),
            'actions' => EmailParts::section(EmailParts::button('Reply', home_url('/')), 22, 0),
        ];
    }
}
```

Call `render()` on the email to get `[ 'subject', 'html', 'preview_text' ]`, already using any template the admin saved.

### Register the Email

Add the email to `fluent_community/emails/registry`. Set `'editable' => true` to show the **Edit** button with Pro. Without it, the email is listed with a preview only.

```php
add_filter('fluent_community/emails/registry', function ($emails) {
    $emails[MyAddonMessageEmail::KEY] = [
        'title'    => 'New chat message',
        'class'    => MyAddonMessageEmail::class,
        'sections' => MyAddonMessageEmail::sectionTitles(),
        'group'    => 'activity', // activity, courses, account or other
        'editable' => true,
    ];

    return $emails;
});
```

### Give It a Preview

Without a preview, the email's parts show "Nothing to show for you right now" in the editor. Add the key to `fluent_community/emails/preview_keys`, then build a sample email for the admin in `fluent_community/emails/preview`:

```php
add_filter('fluent_community/emails/preview_keys', function ($keys) {
    $keys[] = MyAddonMessageEmail::KEY;
    return $keys;
});

add_filter('fluent_community/emails/preview', function ($email, $key, $role, $admin) {
    if ($key !== MyAddonMessageEmail::KEY) {
        return $email;
    }

    return new MyAddonMessageEmail($admin, 'Maya', 'See you at 5?');
}, 10, 4);
```

### Other Email Filters

| Filter | Use it to |
| :--- | :--- |
| `fluent_community/emails/admin_list` | Change the list of emails sent to the **Emails** tab. |
| `fluent_community/emails/text` | Replace one text of an email. Receives `null`, the slot, the email key, the reader's role and the context. Return a string with smart tags, or `null` to keep the built-in text. |
| `fluent_community/emails/body` | Replace the body of an email built from its parts. Return `null` to keep the built-in body. |
| `fluent_community/emails/render` | Replace a whole email. Return `[ 'subject', 'html', 'preview_text' ]`, or `null` to keep the built-in email. An empty `html` sends nothing. |

## Filters for Hosts and Developers

These PHP filters let you change how FluentCommunity handles link previews, announcement emails, reaction notifications, and email settings. Add them in a small plugin or in your theme's `functions.php`.

### Skip Remote Link Preview Lookups

`fluent_community/remote_preview_pre_parse` runs before FluentCommunity fetches a link preview, such as an oEmbed or page details. Return `null` to continue as normal. Return an array to use it as the preview. Return `false` for no preview, and no request is made.

```php
add_filter('fluent_community/remote_preview_pre_parse', function ($pre, $url) {
    // Never contact other sites for previews.
    return false;
}, 10, 2);
```

### Hold or Narrow an Announcement Email

`fluent_community/announcement_email/hold` lets you pause an announcement email, for example while a post is reviewed. Return `true` to hold the send. It is checked before every batch, so a hold also pauses a send that is already running.

```php
add_filter('fluent_community/announcement_email/hold', function ($hold, $feed, $lastSendUserId) {
    return false; // Return true to hold this announcement.
}, 10, 3);
```

`fluent_community/announcement_email/recipients_query` lets you narrow who receives the email, for example only recently active members. It receives the query for the recipients and the post. Add conditions to the query and return it. Emails still go out in batches of 100.

### Turn Off Reaction Notifications

`fluent_community/reaction_notification/enabled` decides whether a member gets a notification when someone reacts to their post or comment. It receives `true`, the recipient's user ID, the reaction, the post, and the comment. The comment is `null` for a reaction on a post. Return `false` to skip that notification.

```php
add_filter('fluent_community/reaction_notification/enabled', function ($enabled, $recipientId, $react, $feed, $comment) {
    return $enabled; // Return false to skip the notification.
}, 10, 5);
```

### Change the Email Settings Screen

`fluent_community/email_settings_api_response` changes the data the **Settings → Emails** page loads. A hosting platform can use it to supply the mailing settings for every site it runs.

### Change or Turn Off the Content Blocks

`fluent_community/content_blocks/dark_mode_selectors` lists the CSS selectors that tell the [Content Blocks](/content-blocks) your theme is in dark mode. The defaults include `.dark`, `.dark-mode` and `[data-theme="dark"]`. If your theme uses another class, add it:

```php
add_filter('fluent_community/content_blocks/dark_mode_selectors', function ($selectors) {
    $selectors[] = '.my-theme-dark';
    return $selectors;
});
```

`fluent_community/use_content_blocks` decides whether the content blocks and the [Community Shortcode](/community-shortcode) are loaded. Return `false` to turn both off. This filter runs early, so add it in a plugin. It does not work from a theme's `functions.php`.

```php
add_filter('fluent_community/use_content_blocks', '__return_false');
```

### Change the Photo Limit

`fluent_community/max_media_per_post` changes the number of photos and videos allowed in one post. `fluent_community/media_limit_exempt` decides who has no limit. By default, site admins and community moderators are exempt. Members see the limit set in **Settings → Branding → Photos per post**. See [Posting Photos & the Photo Viewer](/posting-photos-and-photo-viewer).
