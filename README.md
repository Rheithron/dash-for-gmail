# Dash for GMail

Read, star and archive Gmail messages from a resizable home screen widget on Googlebook and Android. Add a widget for each inbox, or open Dash as a lightweight mail app. You can receive new mail alerts either way.

**[APK releases](https://github.com/Rheithron/dash-for-gmail/releases)** · **[Report an issue](https://github.com/Rheithron/dash-for-gmail/issues)** · **[RHEITHRON](https://www.rheithron.eu/)**

## Downloads

Signed APKs and their SHA-256 checksums will appear on the Releases page. If the page is empty, the first public build is still in preparation. GitHub’s automatic source archives contain the presentation files only.

## Why I built Dash

On my Googlebook, I kept opening the full Gmail web app just to see if anything had arrived. I wasn't getting notifications from the installed web app, and I wanted to keep writing without switching windows to check my inbox.

I built Dash so I could glance at the desktop, read a message and archive it in place. I can put a different inbox in each widget. When I want more room, I open Dash as an app and search the messages already loaded. Gmail handles composing and replying.

## Getting started

1. Install the APK from Releases on a device running Android 8 or later. Google Play services are needed to connect a Gmail account.
2. Open Dash to explore sample messages. To use your own inbox, select the avatar, connect a Google account and allow notifications. During testing, live access is limited to authorized accounts.
3. Open the home screen’s Widgets menu, add **Dash for GMail**, pick an account and choose **Save widget**. Resize the widget or add another one for a different account.
4. Select a message to read it. You can star, archive, mark unread or move mail to Trash. Opening unread mail can mark it read.

The first sync is silent. Dash requests inbox checks about every five minutes, even without a widget. Android may delay them when the device is idle or offline. Use refresh to check now.

## Mail access and privacy

Dash uses the Gmail API directly. It requests `gmail.modify` to read messages and carry out mailbox actions. Recent mail is cached on your device. Disconnect an account in Dash to clear its local mail. You can also revoke access in your Google Account. Anyone who can see your desktop may see messages in your widget.

## Feedback

When reporting a problem, include your device model, Android version, Dash version and the steps to reproduce it. Issues are public. Use sample messages in screenshots and leave out email addresses, private messages and credentials.

---

The application source is private. Dash is an independent [RHEITHRON](https://www.rheithron.eu/#projects) project and is not affiliated with Google.
