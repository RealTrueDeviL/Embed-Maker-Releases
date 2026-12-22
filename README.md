# TrueDeviL's Embed Maker

**Create. Preview. Publish.**

A free Windows desktop application for creating and publishing professional-looking Discord messages, embeds and announcements through webhooks.

Developed by **DeviliciouS Software**.

[![Download for Windows](https://img.shields.io/badge/Download-Windows%20x64-7955d9?style=for-the-badge)](https://github.com/RealTrueDeviL/Embed-Maker-Releases/releases/latest)

[Latest release](https://github.com/RealTrueDeviL/Embed-Maker-Releases/releases/latest) · [Release history](https://github.com/RealTrueDeviL/Embed-Maker-Releases/releases) · [Report an issue or suggest a feature](https://github.com/RealTrueDeviL/Embed-Maker-Releases/issues)

---

## About

Embed Maker is designed for Discord community owners, moderators and content creators who want to create reusable, visually organised messages without having to write JSON by hand.

From a simple announcement to a more elaborate message containing formatted text, images, multiple sections and links, Embed Maker lets you build your message, preview it and send it to your chosen Discord channel.

## Features

- **Normal Posts** — Create traditional Discord messages using Markdown formatting, images and attachments, with the option to convert them into Components V2 messages.
- **Classic embeds** — Create customised Discord embeds with titles, descriptions, accent colours, fields, thumbnails, images, author details and footers, with the option to convert them into Components V2 messages.
- **Components V2 editor** — Build advanced Discord messages using containers, accent colours, formatted text, sections, accessories, separators, media galleries and interactive link buttons.
- **Flexible layout controls** — Add, duplicate, remove and reorder components to arrange messages the way you want.
- **Message preview** — Review the layout and content before publishing.
- **Image management** — Add images with drag and drop and manage them within the editor.
- **Import and export** — Work with JSON and supported Message.style message formats.
- **Reusable drafts and templates** — Save named posts for later editing and reuse.
- **Post history** — Keep track of previously saved or published content.
- **Multiple webhook destinations** — Save webhook aliases and choose the intended Discord channel when publishing.
- **Publishing confirmation** — Review and approve a send before the application publishes it.
- **Integrated installer and updater** — Install and maintain the application using the official GitHub releases.

## What can I use it for?

- Server announcements and community news
- Event notices and schedules
- Server rules and welcome messages
- Stream and video announcements
- Product releases and changelogs
- Frequently used messages and templates

<!-- Add a Screenshots section here after uploading current, approved screenshots.
     Recommended: main editor with preview, a Components V2 example, and the
     installer. Use relative image links and ensure no private webhook URLs,
     tokens, server details or personal information are visible. -->

## Download and install

Embed Maker is available for **64-bit Windows**.

1. Open the [latest release](https://github.com/RealTrueDeviL/Embed-Maker-Releases/releases/latest).
2. Under **Assets**, download the setup executable (for version 1.0, `Embed-Maker-Setup-1.0.exe`).
3. Run the installer and follow the installation options.

The installer downloads and verifies the application automatically. You do not need to download or extract the ZIP archive or updater metadata manually.

The default installation location is `C:\Program Files\Embed Maker` on a typical Windows installation. Choose **Custom** if you prefer another location.

Installation, updates and uninstallation may require administrator permission. Normal application use does not.

> **Windows security notice:** The setup executable is currently not Authenticode-signed, so Windows may display an unknown-publisher warning. Only obtain the installer from this official repository.

## Getting started

1. Create a webhook for your intended Discord channel using Discord's webhook settings. You will need the appropriate permissions on that server.
2. Add the webhook to Embed Maker and give it a recognisable name.
3. Create a classic embed or a Components V2 message.
4. Add your content and review the preview.
5. Save your message if you want to reuse it later.
6. Select the intended webhook destination, review the message and confirm publication.

Keep your webhook URL private. Anyone with access to it may be able to post through that webhook.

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
