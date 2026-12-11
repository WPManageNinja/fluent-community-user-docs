---
title: The Media Module
description: Choose a media storage option in FluentCommunity — Server Storage, Cloudflare R2, Amazon S3, or BunnyCDN — for smoother media delivery on your site.
---

# The Media Module

The Media Module controls where FluentCommunity stores the images, videos, and files your members upload. Choosing the right storage option keeps media loading quickly and stops uploads from filling up your server.

## Access Media Settings

Go to the FluentCommunity **Settings** and select **Features and add-ons** under **Add-ons** in the settings sidebar. In the **Content** card, find **Media storage**. It shows the storage you use now (for example, **This server**). Click the **Change** button next to it, and the **Configure Media Storage** window opens.

![The Media storage row on the Features and add-ons page with an arrow pointing at the Change button](/images/files-media-storage/the-media-module/Media-Module-1-scaled.webp)

Under **Storage Location**, you can choose from four storage options:

1. Server Storage
2. Cloudflare R2 (Recommended)
3. Amazon S3
4. BunnyCDN

::: tip
Changing the media storage requires the [FluentCommunity Pro version](/installation-&-activation). Without Pro, your files are stored on your server, and clicking **Configure** shows an upgrade prompt.
:::

**Server Storage:** This option saves your content to the `fluent-community` folder inside the WordPress uploads directory on your site.

![The Server Storage option in Community Media Storage](/images/files-media-storage/the-media-module/Media-Module-2.webp)

**Cloudflare R2:** Cloudflare R2 is a cloud storage service you can use for your community media. To set it up, see the [Configuring Cloudflare R2](/connecting-cloudflare-r2-(pro)) guide.

![The Cloudflare R2 storage option](/images/files-media-storage/the-media-module/Media-Module-3.webp)

**Amazon S3:** Amazon S3 is another cloud storage service where you can store your community media files. You need to configure the S3 bucket before you can use it — see the [Configuring Amazon S3](/connecting-amazon-s3-(pro)) guide.

![The Amazon S3 storage option](/images/files-media-storage/the-media-module/Media-Module-4.webp)

**BunnyCDN:** BunnyCDN is a cloud storage and delivery service you can use to store your community media. To connect it, see the [Configuring BunnyCDN](/cdn-&-image-proxy-setup-(pro)) guide.

![The BunnyCDN storage option](/images/files-media-storage/the-media-module/Features-Settings-bunny-.webp)
