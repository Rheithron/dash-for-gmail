# Dash for GMail

**Missing Gmail notifications on your Googlebook?** When the installed Gmail web app (PWA) stays silent, Dash checks your connected inboxes and sends its own Android notifications for new unread mail. You can close the Gmail web app and keep working.

Put a resizable widget on your desktop to read, star and archive messages in place. Add a widget for each account or open Dash as a lightweight mail app. Alerts work even without a widget.

**[Download the latest APK](https://github.com/Rheithron/dash-for-gmail/releases/latest)** · [Report an issue](https://github.com/Rheithron/dash-for-gmail/issues) · [RHEITHRON](https://www.rheithron.eu/#projects/dash-for-gmail)

## How alerts work

Connect your account and allow notifications. The first sync is silent. After that, Dash requests an inbox check about every five minutes. These are periodic checks, so Android can delay alerts when your device is idle or offline. Use refresh to check now.

## Why I built Dash

On my Googlebook, I kept opening the full Gmail web app just to see if anything had arrived. I wasn't getting notifications from the installed web app, and I wanted to keep writing without switching windows to check my inbox.

I built Dash so I could glance at the desktop, read a message and archive it in place. I can put a different inbox in each widget. When I want more room, I open Dash as an app and search the messages already loaded. Gmail handles composing and replying.

## Getting started

1. On Android 8 or later, install the signed APK from [Releases](https://github.com/Rheithron/dash-for-gmail/releases/latest). Choose the file ending in `.apk`. A SHA-256 checksum is provided alongside it. Google Play services are needed to connect a Gmail account.
2. Open Dash to explore sample messages. To use your own inbox, select the avatar, connect a Google account and allow notifications. During testing, live access is limited to authorized accounts.
3. Open the home screen’s Widgets menu, add **Dash for GMail**, pick an account and choose **Save widget**. Resize the widget or add another one for a different account.
4. Select a message to read it. You can star, archive, mark unread or move mail to Trash. Opening unread mail can mark it read.

**Switching from a debug build?** Uninstall it first because the signing certificates differ. This clears your local settings, cached mail and widgets. Reconnect your accounts and add your widgets again after installation.

## Mail access and privacy

Dash uses the Gmail API directly. It requests `gmail.modify` to read messages and carry out mailbox actions. Recent mail is cached on your device. Disconnect an account in Dash to clear its local mail. You can also revoke access in your Google Account. Anyone who can see your desktop may see messages in your widget.

## Feedback

When reporting a problem, include your device model, Android version, Dash version and the steps to reproduce it. Issues are public. Use sample messages in screenshots and leave out email addresses, private messages and credentials.

---

The application source is private. Dash is an independent [RHEITHRON](https://www.rheithron.eu/#projects) project and is not affiliated with Google.
