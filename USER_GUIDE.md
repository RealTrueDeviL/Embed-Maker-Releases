# TrueDeviL's Embed Maker — User Guide

<p align="center">
  <img src="assets/banner.png" width="700" alt="TrueDeviL's Embed Maker">
</p>

**Create. Preview. Publish.**

Developed by **DeviliciouS Software**.

[Home](README.md) · [Download](https://github.com/RealTrueDeviL/Embed-Maker-Releases/releases/latest) · [Support](https://github.com/RealTrueDeviL/Embed-Maker-Releases/issues)

---

## Contents

- [Installation](#installation)
- [Creating a Discord webhook](#creating-a-discord-webhook)
- [Adding a webhook to Embed Maker](#adding-a-webhook-to-embed-maker)
- [Application settings](#application-settings)
- [Creating a Normal Post](#creating-a-normal-post)
- [Creating a Classic Embed](#creating-a-classic-embed)
- [Creating a Components V2 message](#creating-a-components-v2-message)
- [Formatting your messages](#formatting-your-messages)
- [Adding images](#adding-images)
- [Saving and loading drafts](#saving-and-loading-drafts)
- [Importing and exporting messages](#importing-and-exporting-messages)
- [Publishing your message](#publishing-your-message)
- [Publication history](#publication-history)
- [Updating Embed Maker](#updating-embed-maker)
- [Troubleshooting](#troubleshooting)

---

## Installation

Embed Maker is a free desktop application for 64-bit Windows.

1. Visit the [latest release page](https://github.com/RealTrueDeviL/Embed-Maker-Releases/releases/latest).
2. Download the Embed Maker setup executable.
3. Run the installer.
4. Select **Install**, or select **Custom** to choose a different installation location.
5. Wait for the installation to complete.

Embed Maker will open automatically following a successful installation.

You can also launch it using the Windows Start menu shortcut.

The installer automatically downloads and verifies the required application files. You do not need to download the other release assets manually.

**Note:** Windows may display an unknown-publisher warning because the installer is not currently Authenticode-signed. Always download Embed Maker from its official GitHub repository.

---

## Creating a Discord webhook

Embed Maker uses Discord webhooks to publish messages directly to your chosen channels.

A webhook allows an application to send messages to Discord without requiring you to sign in to your personal Discord account through that application.

### Creating your webhook

1. Open Discord.
2. Select the server where you want to publish messages.
3. Open **Server Settings**.
4. Select **Integrations**.
5. Select **Webhooks**.
6. Create a new webhook.
7. Give your webhook a name.
8. Select the channel where messages should appear.
9. Select **Copy Webhook URL**.
10. Save any changes.

You must have the appropriate server permissions to create and manage webhooks.

> **Important:** Your webhook URL is a private credential. Anyone with access to it may be able to publish messages through your webhook. Never share it publicly.

---

## Adding a webhook to Embed Maker

Open Embed Maker and locate the **Destination** dropdown at the top of the application.

Click the **+** button beside the dropdown.

![Adding a webhook](assets/webhook-add.png)

Complete the following fields:

| Setting | Description |
|---|---|
| Alias | A recognisable name for your destination, such as Community Announcements. |
| Webhook | The full webhook URL copied from Discord. |

Click **Save**.

Your webhook will now be available in the Destination dropdown.

You can add multiple webhooks for different Discord servers and channels.

The buttons beside the Destination dropdown allow you to:

- **+** — Add a new webhook.
- **Bin icon** — Remove a saved webhook destination.
- **Pencil icon** — Edit a saved webhook destination.

Webhook credentials are stored encrypted for your Windows user.

Adding a webhook does not publish a message.

---

## Application settings

Click **Options** in the main application to configure your publishing preferences.

![Embed Maker options](assets/options.png)

### Global settings

Global settings apply to all configured webhooks.

**Require SSH approval before posting**

An optional additional security feature for users who want to require SSH approval before publishing messages.

Most users can leave this option disabled.

Even with SSH approval disabled, Embed Maker still requires authorisation and explicit publishing confirmation before sending a message.

The SSH public key and ssh-keygen path settings are intended for users configuring SSH approval.

### Selected webhook settings

Select a webhook destination in the main window before opening Options to configure its individual settings.

| Setting | Description |
|---|---|
| Poster name | The name displayed when your webhook publishes a message. |
| Avatar URL | The URL of an image to use as the webhook avatar. Leave blank to use the webhook default. |
| Browse image | Select an avatar image from your computer. |
| Upload avatar | Upload the selected image as the webhook's default avatar on Discord. |
| Notification role ID | The Discord role ID to notify when publishing. |
| Notify this role by default | Automatically select the role notification option for this webhook. |

You can also drag an avatar image into the image area.

> **Important:** Clicking Upload avatar changes the webhook's default avatar on Discord immediately, even if you subsequently cancel the Options window. Uploading an avatar does not send a message.

Click **Save** to retain your settings.

---

## Creating a Normal Post

Select the **Normal** tab to create a traditional Discord message.

This editor is ideal for everyday messages, quick announcements, reminders and community updates.

![Normal Post example](assets/normal-post.png)

### Creating your message

1. Click **New post** to start a new message.
2. Enter your content in the **Message** area.
3. Add Markdown formatting or emojis if required.
4. Add images by dragging them into the image attachments area or clicking **Add images**.
5. Review your message in the preview panel.

Normal Posts support up to 2,000 characters. The character counter below the message area helps you stay within this limit.

The preview updates as you create your message.

You can also save your message as a draft for future use.

---

## Creating a Classic Embed

Select the **Embed** tab to create a traditional Discord embed.

Embeds allow you to present information in a more structured and visually organised format.

![Classic Embed example](assets/embed-post.png)

### Creating your embed

1. Click **New message**.
2. Enter a title and description.
3. Choose an accent colour if required.
4. Add any additional information, images or fields.
5. Review the preview.

### Embed settings

| Setting | Description |
|---|---|
| Webhook name | The name used when publishing through the webhook. |
| Message content | Optional text displayed outside the embed. |
| Title | The main heading of the embed. |
| Title URL | Makes the title link to a website. |
| Description | The main body of the embed. |
| Colour | The accent colour displayed alongside the embed. |
| Author name | Optional author information. |
| Author URL | A link associated with the author name. |
| Author icon URL | An optional image displayed alongside the author. |
| Thumbnail URL | A small image displayed within the embed. |
| Image URL | A larger image displayed within the embed. |
| Footer text | Additional text displayed at the bottom. |
| Footer icon URL | An optional image displayed alongside the footer. |
| Timestamp | An optional date and time. |

Most settings are optional. Only complete the fields required for your message.

### Adding fields

Fields allow you to divide information into separate sections.

1. Click **Add field**.
2. Enter a field name.
3. Enter the field value.
4. Enable **Inline** if you want the field to appear alongside other inline fields.

Use the arrow buttons to reorder fields, or **Remove** to delete a field.

### Adding multiple embeds

A message can contain multiple embeds.

Use **Add embed** to create another embed, **Duplicate** to copy an existing embed or **Remove** to delete the selected embed.

Use the embed dropdown to switch between them.

---

## Creating a Components V2 message

Select the **Component V2** tab to create more advanced Discord messages.

Components V2 provides greater flexibility over the layout and organisation of your content.

![Components V2 example](assets/component-post.png)

### Creating your message

1. Click **New template** to start a new message.
2. Select a component type from the dropdown.
3. Click **Add**.
4. Select the component in the component tree.
5. Configure its settings.
6. Repeat to build your desired layout.

The preview panel allows you to review the message as you build it.

### Component types

| Component | Purpose |
|---|---|
| Container | Groups components together and supports an accent colour. |
| Text Display | Displays text using Discord Markdown formatting. |
| Section | Organises text alongside a supported accessory. |
| Accessory | Adds a supported thumbnail or button to a section. |
| Separator | Adds spacing or a dividing line between content. |
| Media Gallery | Displays one or more images. |
| Action Row | Organises supported interactive components such as link buttons. |
| Link Button | Provides a clickable button linking to a website. |

Some components must be placed inside compatible parent components.

### Managing components

Select a component in the component tree to edit its properties.

Use the available controls to:

- **Duplicate** — Copy the selected component.
- **Remove** — Delete the selected component.
- **Up arrow** — Move the component upwards.
- **Down arrow** — Move the component downwards.

### Container settings

Containers can be customised with an accent colour.

Enter a hexadecimal colour value or click **Choose** to select a colour.

The spoiler container option can be used when you want the container's content to be hidden behind Discord's spoiler functionality.

### Media galleries

Media galleries allow you to display images within your message.

Select a Media Gallery component and drag images into the image area.

You can also use supported HTTPS image URLs.

Use the gallery controls to add, remove and reorder images. Optional descriptions and spoiler settings are available for individual gallery items.

---

## Formatting your messages

Embed Maker supports Discord Markdown formatting in supported text fields.

The following examples can be used when writing your messages:

| Formatting | What to type |
|---|---|
| Bold | `**Bold text**` |
| Italic | `*Italic text*` |
| Underline | `__Underlined text__` |
| Strikethrough | `~~Strikethrough text~~` |
| Large heading | `# Heading` |
| Medium heading | `## Heading` |
| Small heading | `### Heading` |
| Bullet point | `- List item` |
| Numbered list | `1. List item` |
| Quote | `> Quoted text` |
| Spoiler | `||Hidden text||` |
| Named link | `[Link text](https://example.com)` |

Formatting support can vary depending on the type of message and the field being used.

### Emojis

You can paste emojis directly into supported text fields.

To open the Windows emoji picker, press **Windows key + .** (full stop).

### Message preview

The preview is designed to help you review your message before publishing.

Discord performs the final rendering, so some formatting, spacing and images may appear slightly different in the published message.

---

## Adding images

Embed Maker supports adding images directly from your computer.

Depending on the editor, you can:

- Drag images into the image attachment area.
- Click **Add images** to browse for files.
- Use supported HTTPS image URLs.
- Add images to a Components V2 media gallery.

In the Classic Embed editor, selected attachments can be assigned using **Use as image** or **Use as thumbnail**.

To remove an unwanted attachment, select it and click **Remove selected**.

Where available, click **Load remote preview images** to load images referenced by remote URLs into the preview.

Discord's own attachment and message limits still apply.

---

## Saving and loading drafts

Drafts allow you to save unfinished messages or create reusable templates.

### Saving a draft

1. Create your message.
2. Click **Save Draft**.
3. Give the draft a recognisable name.
4. Save it.

### Loading a draft

1. Click **Load Draft**.
2. Select the required saved draft.
3. Load it into the editor.
4. Make any changes before publishing.

This is particularly useful for recurring announcements, server rules, event notices and regularly updated messages.

Saving a draft does not publish a message.

---

## Importing and exporting messages

Embed Maker supports importing and exporting message configurations using JSON.

Use **Import JSON** to load a compatible message configuration.

Use **Export JSON** to save your current message configuration to a file.

This allows you to retain reusable message layouts or transfer compatible configurations between applications.

Supported Message.style message formats can also be imported.

Imported configurations should always be reviewed in the preview before publishing.

Do not include webhook credentials in files intended for sharing.

---

## Publishing your message

Once your message is ready, follow these steps:

1. Select the correct webhook from the **Destination** dropdown.
2. Review your message in the preview panel.
3. Check that all text, images and links are correct.
4. Enable **Notify role** if you intend to notify the configured Discord role.
5. Click **Authorise**.
6. Complete any required approval.
7. Click **Publish** and complete the publishing confirmation.

Your message will be sent through the selected webhook.

### Authorisation

Embed Maker requires authorisation before publishing to help prevent accidental or unintended messages.

If you have enabled SSH approval, additional approval will be required.

Use **Cancel** if you decide not to proceed.

### Role notifications

The Notify role option is intended for notifying the Discord role configured in the selected webhook's Options.

Always check this setting before publishing, especially when sending test messages.

### Uncertain publishing attempts

If a connection problem occurs during publishing, Embed Maker may be unable to determine whether Discord received the message.

Check the destination channel before attempting to publish again.

Use **Resolve an uncertain attempt** when appropriate to review and resolve the recorded attempt.

This helps avoid accidentally publishing duplicate messages.

---

## Publication history

Each editor includes a publication history area.

This allows you to review recorded publishing activity.

Use the dropdown above the history area to change the number of entries displayed.

The available export history button allows you to export the corresponding publication history.

---

## Updating Embed Maker

Click **Check for updates** at the top of the application.

You can also run the official setup executable to check for an available update.

The updater automatically downloads and verifies the required files.

Your existing saved posts, templates, webhooks and settings are retained when updating.

Always obtain Embed Maker updates through its official GitHub repository.

---

## Troubleshooting

### I cannot create a webhook in Discord

Check that you have the appropriate permissions to manage webhooks on the server.

Contact a server administrator if necessary.

### My webhook is not working

Check that:

- The webhook URL was copied correctly.
- The webhook still exists in Discord.
- The correct destination is selected.
- You have an active internet connection.

If the webhook has been deleted or replaced, update the saved destination with the correct URL.

### I cannot publish my message

Check that:

- A webhook destination is selected.
- Your message contains valid content.
- Required fields have been completed.
- Any validation warnings have been resolved.
- You have completed the Authorise step.

Review any status messages displayed beneath the preview.

### My images are not appearing

Check that the image file or URL is valid.

Remote images must use a supported HTTPS URL and be accessible.

Where available, use **Load remote preview images**.

For local images, ensure that the correct attachment has been selected.

### My message looks different in Discord

Embed Maker provides an approximate preview.

Discord performs the final rendering and may display certain formatting, images or spacing differently.

### I am unsure whether a message was published

Check the destination channel in Discord before attempting to publish again.

Use **Resolve an uncertain attempt** if the application has recorded an uncertain publishing result.

### Where is my application data stored?

The public version stores its application data separately from the installation files:

`%LOCALAPPDATA%\Embed Maker\Public`

Saved posts, templates, webhooks and settings are retained when uninstalling the application.

### I need further assistance

Visit the [GitHub Issues page](https://github.com/RealTrueDeviL/Embed-Maker-Releases/issues).

When reporting a problem, include your Embed Maker version, Windows version, a description of the problem and any relevant screenshots.

Never include webhook URLs, tokens or other private credentials.

---

## About Embed Maker

**TrueDeviL's Embed Maker**

Developed and published by **DeviliciouS Software**.

Copyright © 2026 Richard Smith. All rights reserved.

Embed Maker is an independent third-party application and is not affiliated with or endorsed by Discord Inc.

[Return to the main page](README.md)
