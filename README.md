# TrueDeviL's Embed Maker

<p align="center">
  <img src="assets/Banner.png" width="700" alt="TrueDeviL's Embed Maker">
</p>

**Create. Preview. Publish.**

A free Windows desktop application for creating and publishing professional-looking Discord messages, embeds and announcements through webhooks.

Developed by **DeviliciouS Software**.

[![Download for Windows](https://img.shields.io/badge/Download-Windows%20x64-7955d9?style=for-the-badge)](https://github.com/RealTrueDeviL/Embed-Maker-Releases/releases/latest)

[📖 User Guide](USER_GUIDE.md)

[Latest release](https://github.com/RealTrueDeviL/Embed-Maker-Releases/releases/latest) · [Release history](https://github.com/RealTrueDeviL/Embed-Maker-Releases/releases) · [Report an issue or suggest a feature](https://github.com/RealTrueDeviL/Embed-Maker-Releases/issues)

---

## About

Embed Maker is designed for Discord community owners, moderators and content creators who want to create reusable, visually organised messages without having to write JSON by hand.

Whether you're creating a simple Discord message, a traditional embed or an advanced Components V2 announcement, Embed Maker lets you build your message, preview it and publish it to your chosen Discord channel.

## Features

- **Normal Posts** — Create traditional Discord messages using Markdown formatting, images and attachments, with the option to convert them into Components V2 messages.
- **Classic Embeds** — Create customised Discord embeds with titles, descriptions, accent colours, fields, thumbnails, images, author details and footers, with the option to convert them into Components V2 messages.
- **Components V2 Editor** — Build advanced Discord messages using containers, accent colours, formatted text, sections, accessories, separators, media galleries and interactive link buttons.
- **Flexible Layout Controls** — Add, duplicate, remove and reorder components to arrange messages the way you want.
- **Message Preview** — Review the layout and content before publishing.
- **Image Management** — Add images with drag and drop and manage them within the editor.
- **Import and Export** — Work with JSON and supported Message.style message formats.
- **Reusable Drafts and Templates** — Save named posts for later editing and reuse.
- **Post History** — Keep track of previously saved or published content.
- **Multiple Webhook Destinations** — Save webhook aliases and choose the intended Discord channel when publishing.
- **Publishing Confirmation** — Review and approve a send before the application publishes it.
- **Integrated Installer and Updater** — Install and maintain the application using the official GitHub releases.

## Three ways to create your Discord messages

### Normal Posts

Create everyday Discord messages without the complexity of building an embed. Ideal for quick announcements, updates and general community messages.

![Normal Post Editor](assets/normal-editor.png)

### Classic Embeds

Create traditional Discord embeds with custom colours, titles, descriptions, images, fields and footers.

![Classic Embed Editor](assets/embed-editor.png)

### Components V2

Take your Discord messages further with advanced layouts, multiple containers, formatted sections, media galleries, separators and link buttons.

![Components V2 Editor](assets/components-v2-editor.png)

## What can I use it for?

- Server announcements and community news
- Event notices and schedules
- Server rules and welcome messages
- Stream and video announcements
- Product releases and changelogs
- Frequently used messages and templates
- General Discord messages and updates

## Download and install

Embed Maker is available for **64-bit Windows**.

1. Open the [latest release](https://github.com/RealTrueDeviL/Embed-Maker-Releases/releases/latest).
2. Under **Assets**, download the setup executable (for version 1.0, `Embed-Maker-Setup-1.0.exe`).
3. Run the installer and follow the installation options.

The installer downloads and verifies the application automatically. You do not need to download or extract the ZIP archive, source code archives or updater metadata manually.

The default installation location is `C:\Program Files\Embed Maker` on a typical Windows installation. Choose **Custom** if you prefer another location.

Installation, updates and uninstallation may require administrator permission. Normal application use does not.

> **Windows security notice:** The setup executable is currently not Authenticode-signed, so Windows may display an unknown-publisher warning. Only obtain the installer from this official repository.

## Getting started

### Setting up a Discord webhook

1. Open Discord and navigate to your chosen server.
2. Open **Server Settings → Integrations → Webhooks**.
3. Create a new webhook and select the channel where you want your messages to appear.
4. Copy the webhook URL.
5. Open Embed Maker and add the webhook, giving it a recognisable name.

You will need the appropriate Discord server permissions to create a webhook.

### Creating your first message

1. Choose your preferred editor: **Normal**, **Embed** or **Component V2**.
2. Add your message content, formatting and any images you wish to include.
3. Review your message using the preview.
4. Save your message if you want to reuse it later.
5. Select the intended webhook destination.
6. Review your message and confirm publication.

Messages are published using the selected Discord webhook rather than your personal Discord account.

> **Important:** Keep your webhook URL private. Anyone with access to it may be able to post through that webhook.

## Updates

Use the application's update option or run the official setup executable to check for a newer release.

The updater uses the official GitHub stable release, verifies its signed release manifest and checks the downloaded application against the expected hashes. Rollback protection helps prevent installation of an older release through the update mechanism.

The current updater does not require monthly renewal or calendar-based manifest expiry.

If you installed the superseded initial public build, download and run the [corrected 1.0 installer](https://github.com/RealTrueDeviL/Embed-Maker-Releases/releases/tag/v1.0) once to replace the original updater. Your existing data is retained.

## Local data and uninstallation

A new installation starts with blank editors and no supplied personal posts, templates, webhooks or settings.

Your application data is stored separately from the installation files in:

```text
%LOCALAPPDATA%\Embed Maker\Public
```

Saved posts, templates, webhooks and settings are retained when updating or uninstalling the application.

Do not share webhook credentials, configuration files or unredacted diagnostics when requesting support.

## Support and feedback

Found a bug, have a feature suggestion, or encountered an installation problem?

Visit the [GitHub Issues page](https://github.com/RealTrueDeviL/Embed-Maker-Releases/issues).

When reporting a problem, please include:

- Your Embed Maker version
- Your Windows version
- A brief description of the issue
- Steps to reproduce it
- Relevant screenshots or error messages, with private information removed

Never include webhook URLs, tokens or other credentials in a public issue.

## Publisher and licensing

**TrueDeviL's Embed Maker** is developed and published by **DeviliciouS Software**.

This repository is the official public distribution and issue-reporting repository. The application's development source code is not provided here.

Third-party licence notices are included with the application.

Copyright © 2026 Richard Smith. All rights reserved.

Embed Maker is an independent third-party application and is not affiliated with or endorsed by Discord Inc.
