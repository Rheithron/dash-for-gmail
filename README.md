# Dash for GMail

**Get Gmail notifications on your Googlebook without adding a widget or keeping Dash open.** Connect your Gmail account in Dash, allow notifications and close the app. Dash checks for new unread mail in the background, even when the Gmail web app (PWA) is closed.

If you prefer the Gmail PWA, keep using it to read and reply. Dash can handle just the alerts. The first sync is silent. After that, Dash checks about every five minutes, subject to Android scheduling delays.

**Want your inbox on the desktop?** Add a resizable widget to read, star and archive messages in place. You can add a separate widget for each account or open Dash as a lightweight Android app.

**[Download v1.13.6 for Android](https://github.com/Rheithron/dash-for-gmail/releases/download/v1.13.6/Dash-for-GMail-v1.13.6-b25.apk)** · [Release notes and checksum](https://github.com/Rheithron/dash-for-gmail/releases/tag/v1.13.6) · [Download the demo video (MP4, 1:43)](https://github.com/Rheithron/dash-for-gmail/releases/download/v1.13.6/Dash-for-GMail-Demo.mp4)

> **Gmail access is under review by Google.** Anyone can install the APK and explore the sample inbox. You may see a warning or be unable to connect your Google account while verification is pending.

[![Dash widget showing a sample inbox, two starred messages and the next refresh countdown. Select to download the demo video.](https://github.com/Rheithron/dash-for-gmail/releases/download/v1.13.6/Dash-widget.png)](https://github.com/Rheithron/dash-for-gmail/releases/download/v1.13.6/Dash-for-GMail-Demo.mp4)

The demo shows widget setup, reading and organizing messages, and a new mail alert. The wait for the background check is shortened.

## Why I built Dash

On my Googlebook, I kept opening the full Gmail web app just to see if anything had arrived. I wasn't getting notifications from the installed web app, and I wanted to keep writing without switching windows to check my inbox.

I built Dash so I could glance at the desktop, read a message and archive it in place. When I want more room, I open the app to search messages already loaded. Gmail handles composing and replying.

## Getting started

1. Install the signed APK on Android 8 or later. Live Gmail access requires Google Play services.
2. Open Dash to try sample mail. To connect an inbox, select the profile icon, choose your Google account, review the permissions and allow notifications.
3. **For notifications only, you’re done.** You can close Dash now.
4. **Optional widget setup.** Open the home screen’s **Widgets** menu, add **Dash for GMail**, pick an account and choose **Save widget**. Drag the edges to resize it.
5. Open a message to read it. You can star, archive, mark unread or move mail to Trash. Opening unread mail can mark it read.

**Updating from the public v1.12.0 release?** Install the new APK over it. If you have a debug build, uninstall it first because the signing certificates differ. Uninstalling clears local settings, cached mail and widgets.

## Notifications and the countdown

Each connected account has its own schedule. Removing a widget leaves background checks active. A negative countdown on the widget shows how long a check is overdue. Dash retries delayed checks. Tap Refresh to check immediately without resetting the automatic schedule.

- **Mail arrives late?** Open Dash, select your profile and look under **Background sync** for the last automatic check, last manual refresh and next target.
- **Popup but no sound?** On gbOS, check **Audio → Enable notification sounds**. In Dash, select your profile and account, then use **Test sound** under **Notifications**. Check **Account sound**, notification volume and Do Not Disturb if the alert stays silent.

## Mail access and privacy

Dash calls the Gmail API directly from your device. It requests `gmail.modify` so it can read mail and apply changes such as starring and archiving. Recent mail is cached on your device. Anyone who can see your desktop may see messages in your widget.

Disconnect an account in Dash to clear its local mail. You can also [revoke access in your Google Account](https://myaccount.google.com/connections).

[Project website](https://www.rheithron.eu/dash-for-gmail) · [Privacy policy](https://www.rheithron.eu/dash-for-gmail/privacy) · [Terms](https://www.rheithron.eu/dash-for-gmail/terms)

## Feedback

[Report an issue](https://github.com/Rheithron/dash-for-gmail/issues) with your device model, Android version, Dash version and steps to reproduce the problem. Issues are public. Use sample messages in screenshots and leave out email addresses, private messages and credentials.

---

The application source is private. Dash is an independent [RHEITHRON](https://www.rheithron.eu/) project and is not affiliated with Google.
