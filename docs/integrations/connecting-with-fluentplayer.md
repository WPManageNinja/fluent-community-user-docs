---
title: Connecting with FluentPlayer
description: Connect FluentPlayer with FluentCommunity for branded video and audio playback, custom player styling, and member video uploads straight into your Spaces.
---

# Connecting with FluentPlayer

**FluentPlayer** turns your community into a fully branded, video-first experience. Instead of the default look of YouTube or Vimeo embeds, it makes every video match your community's style, with player controls, brand colors, and even member uploads under your control.

> **Use Case:** You run a course-driven community and want a clean, distraction-free video player that carries your brand colors, remembers where each student left off, and lets only your team upload new videos.

Members can upload MP4, WebM, and MOV video files (up to 300 MB each by default), and you can play embedded videos from YouTube, Vimeo, and HLS or DASH streams. If a format isn't supported, the native player takes over automatically so playback stays smooth.

> [!Note]
> If you don't have FluentPlayer installed yet, install it directly from the community settings. Go to **Settings → Features and add-ons**, find **FluentPlayer** under **Fluent plugins**, and click **Install FluentPlayer**. This one-click install needs FluentCommunity Pro; without it, install FluentPlayer from **Plugins → Add New**.

![The FluentPlayer module in the FluentCommunity Features and add-ons settings](/images/integrations/connecting-with-fluentplayer/fluent-player-integration-1-scaled.webp)

<VideoEmbed list="PLSrsnN1BlMH8" title="FluentPlayer: Complete Video Player Solution for WordPress" />

## How to Enable FluentPlayer

### Step 1: Enable the Integration

Once FluentPlayer is installed on your site, activate the connection.

1.  From your WordPress dashboard, go to **FluentCommunity > Settings**.
2.  In the left sidebar, under **Add-ons**, click **Features and add-ons**.
3.  Locate **FluentPlayer** in the **Fluent plugins** card.
4.  Click the **Player Settings** button to open the configuration panel.
5.  At the top of the slide-in panel, toggle **Enable FluentPlayer** to **ON**.

Once enabled, your community posts start using FluentPlayer, and you unlock the appearance, control, and upload settings.

![The FluentPlayer settings panel with the Enable FluentPlayer toggle](/images/integrations/connecting-with-fluentplayer/fluent-player-integration-2-scaled.webp)

### Step 2: Customize the Player Appearance

Match your videos to your community's look and feel. A live preview at the top of the panel updates as you adjust these settings.

* **Skin:** Choose from multiple layouts — **Modern**, **Classic**, **Simple**, **Floating**, or **Minimal**. Use **Modern** for a feature-rich look, or **Minimal** for a distraction-free learning environment.
* **Brand Color:** Define your community's primary hex color. It applies to key highlights like the progress bar and play button.
* **Control Bar Color:** Customize the background color of the control bar independently of your brand color.
* **Play Button Color** and **Play Button Background Color:** Style the large play button separately.

#### Audio

Turn on **Enable FluentPlayer Audio** (near the top of the panel) to add an **Audio** tab to the post composer, so members can upload audio files (MP3, WAV, M4A, AAC, OGG, and FLAC) based on their upload permission. The audio player takes its colors from your community's color scheme, in both light and dark mode, so there are no separate audio color or logo settings.

![FluentPlayer Settings panel with Enable FluentPlayer Audio turned on, the live preview, and the Skin, Brand Color, Control Bar Color, and Play Button color settings](/images/integrations/connecting-with-fluentplayer/player-appearance-audio-settings.webp)

### Step 3: Configure the Player Controls

This section gives you full control over how members interact with your videos. Toggle each setting on or off to suit your needs.

#### **Controls**

* **Progress Bar**, **Forward**, **Backward**, **Current Time**, **Playback Speed**, and **Settings Menu:** Show or hide each of these parts of the control bar. Some controls aren't available on every skin.
* **Play/Pause:** The standard button to start or stop the video.
* **Volume:** Let members adjust or mute the sound.
* **Fullscreen:** Let members expand the video to fill their screen for immersive viewing.
* **Picture in Picture:** Let the video pop out into a small floating window so members can keep watching while browsing other areas of your community.
* **Captions Toggle:** Let members turn subtitles on or off, if your video includes caption files.

#### **Behaviors**

* **Muted Autoplay:** Start the video automatically as soon as it loads, with the sound muted — great for social feed environments.
* **Save Play Position:** Remember exactly where a member left off, so the video resumes from that spot when they return. This option requires **FluentPlayer Pro**.
* **Hide Top Controls:** Remove the top bar of the player for a cleaner look.
* **Hide Center Controls:** Hide the large play/pause buttons in the middle of the screen.
* **Hide Bottom Controls:** Remove the timeline and bottom bar completely — useful for background videos or restrictive course environments.
* **Load Strategy:** Choose when the player loads: **Visible** (when scrolled into view), **Play** (only on click), **Idle** (during browser idle time), or **Eager** (immediately on page load).

With the **Minimal** skin, the **Controls** section, **Muted Autoplay**, and the three Hide options are not shown.

#### **Sharing, Off-Screen Videos and Audio**

These switches sit near the top of the panel, below **Enable FluentPlayer Audio**. They are off until you turn them on, except **Pause off screen**, which is on by default.

* **Share button:** Adds a share button to feed, upload and lesson players. It shares the link to the post or lesson.
* **Pause off screen:** Pauses a feed video when it scrolls out of view. It plays again if the member scrolls back within a minute. Lesson videos are not affected.
* **Float instead of pausing:** Keeps the video playing in a small floating player in the corner, and puts it back when the member scrolls to it. This switch works only when **Pause off screen** is on.
* **Audio mini-player:** Keeps audio playing in a small floating bar when the player scrolls out of view.
* **Show as bottom bar:** Shows the mini-player as a full-width bar at the bottom of the page.

![Screenshot of FluentPlayer Settings with the Share button, Pause off screen, Float instead of pausing, Audio mini-player and Show as bottom bar switches](/images/integrations/connecting-with-fluentplayer/fluent-player-off-screen-videos.webp)

> [!Note]
> These switches need FluentPlayer 1.5.1 or newer. If they are greyed out, update FluentPlayer to its latest version.

### Step 4: Manage Video Uploads and Embeds

The most powerful part of this integration is controlling how videos are added to your community.

* **Enable Video Upload:** Turn this on to allow video files to be uploaded directly into community posts. Use the **Who Can Upload Videos** option to restrict uploads to **Admins**, **Admins and Moderators**, or **Everyone**.

> [!Note]
> If you have a large community, we recommend restricting uploads to Admins or Moderators to save your server's storage space.

* **Play Embedded Videos With FluentPlayer:** Turn this **ON** to force external links, like YouTube or Vimeo, to render using your custom FluentPlayer design. This hides external branding and keeps your community interface clean and uniform.

![FluentPlayer video upload and embed settings](/images/integrations/connecting-with-fluentplayer/fluent-player-integration-4-scaled.webp)

Once you've configured your preferences, click the **Save Settings** button at the bottom of the panel.

### FluentPlayer Media Links Play in the Feed

You can also share a video or audio file you've already published in FluentPlayer. Paste the link to its FluentPlayer media page into a post, and it plays right in the feed instead of showing as a plain link card.

This works when:

* **Enable FluentPlayer** is on in the community's FluentPlayer settings.
* The media is published and isn't password-protected.
* The link points to your own site (the same domain as your community).

Links to media on another site, or to drafts and password-protected media, show as a normal link.
