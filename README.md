<p align="center"><img src="docs/banner.png" alt="WhatsApp Message Scheduler: write it now, it sends itself at the right time"></p>

<p align="center">
  <a href="https://github.com/xScropy/WhatsApp-message-scheduler/releases/latest"><img src="https://img.shields.io/github/v/release/xScropy/WhatsApp-message-scheduler?style=flat-square&label=release" alt="Latest release"></a>
  <a href="https://github.com/xScropy/WhatsApp-message-scheduler/releases"><img src="https://img.shields.io/github/downloads/xScropy/WhatsApp-message-scheduler/total?style=flat-square" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/platform-Windows-444?style=flat-square" alt="Platform: Windows">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-444?style=flat-square" alt="License: MIT"></a>
  <a href="https://github.com/xScropy/WhatsApp-message-scheduler"><img src="https://img.shields.io/github/stars/xScropy/WhatsApp-message-scheduler?style=flat-square" alt="Stars"></a>
</p>

<p align="center">
  <a href="#install">Download</a> ·
  <a href="#features">Features</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#before-you-use-it">Before you use it</a> ·
  <a href="#build-from-source">Build</a>
</p>

# WhatsApp Message Scheduler

Birthday wishes at midnight, a reminder before the meeting, a follow-up on Monday morning. Write the message when you think of it, pick a time, and it is sent for you.

Reminder apps tell you to send a message. This one **sends it**.

## Features

### Schedule
- **Really automatic.** The message goes out at its time, with no "send" to press and no browser tab to keep open.
- Pick a contact or type a phone number.
- Choose a date and time, or a shortcut: **+15 minutes, +1 hour, tomorrow 9 AM, tomorrow 6 PM**.
- Emoji buttons for quick greetings.

### Stay in control
- One queue for scheduled, sent and failed messages, with the reason when one fails.
- Edit, delete, or send now.
- Open any message to see its details and delivery status.

### Set it and forget it
- Close the window and it keeps working from the **system tray**.
- Reconnects by itself after the internet drops.
- Messages, contacts and settings are saved on your computer and survive restarts.
- Link your account once with a QR code.

### Appearance
- **System, light or dark.**

## Screenshots

<table>
  <tr>
    <th width="50%">Light</th>
    <th width="50%">Dark</th>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/messages.png" alt="Schedule queue"><br><sub>Schedule queue</sub></td>
    <td width="50%"><img src="docs/screenshots/messages-dark.png" alt="Schedule queue, dark"><br><sub>Schedule queue, dark</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/schedule.png" alt="Schedule a message"><br><sub>Schedule a message</sub></td>
    <td width="50%"><img src="docs/screenshots/schedule-dark.png" alt="Schedule a message, dark"><br><sub>Schedule a message, dark</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/settings.png" alt="Settings and appearance"><br><sub>Settings and appearance</sub></td>
    <td width="50%"><img src="docs/screenshots/settings-dark.png" alt="Settings and appearance, dark"><br><sub>Settings and appearance, dark</sub></td>
  </tr>
</table>

<p align="center"><sub>Screens show sample data.</sub></p>

## Install

1. Download `WhatsApp-Scheduler-Setup-x.x.x.exe` from the [latest release](https://github.com/xScropy/WhatsApp-message-scheduler/releases/latest) and run it.
2. In the app, open **Settings**, then **Manage** under *WhatsApp Account*.
3. On your phone, open WhatsApp, go to **Linked devices**, choose **Link a device** and scan the QR code.

The file is not code-signed. If Windows SmartScreen appears, choose **More info**, then **Run anyway**.

**Schedule your first message:** press **Schedule Message**, choose the contact, write the text and pick the time.

## Before you use it

> [!WARNING]
> This is an independent project. It is not made, approved or supported by WhatsApp or Meta. It connects through [Baileys](https://github.com/WhiskeySockets/Baileys), an unofficial library, and WhatsApp may restrict accounts that use unofficial clients. Use it for personal messages to people who expect them, never for bulk or unsolicited messages.

- The computer must be on and connected at the scheduled time.
- Anyone with access to your Windows account can reach the linked session. You can end it any time from **Linked devices** on your phone.

## Build from source

```bash
npm install
npm start        # run in development
npm run build    # make the Windows installer
```

| Part | Built with |
|---|---|
| Interface | Plain JavaScript and CSS |
| Desktop app | Electron |
| Storage | SQLite through `sql.js` |
| WhatsApp connection | `@whiskeysockets/baileys` |

## Contributing

Bug reports and ideas are welcome in [Issues](https://github.com/xScropy/WhatsApp-message-scheduler/issues). For code, open a pull request that does one thing and says how you tested it.

If this is useful to you, a star helps other people find it.

## License

[MIT](LICENSE) © xScropy
