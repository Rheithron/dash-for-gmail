# Dash for GMail

**A lightweight Android Gmail client with a desktop widget and notifications for Googlebook.**

I built Dash while running gbOS on a Surface Book 3. Gmail’s installed web app (PWA) wasn’t sending me notifications, so I kept opening my inbox to see if anything had arrived. I wanted to check mail at a glance and open Gmail when I needed it.

> **Google is still reviewing Gmail access.** You can install Dash and explore the sample inbox. You may see a warning or be unable to connect a Google account while verification is pending.

**[Download the free Android APK · v1.13.10](https://github.com/Rheithron/dash-for-gmail/releases/download/v1.13.10/Dash-for-GMail-v1.13.10-b29.apk)** · [Release notes and checksum](https://github.com/Rheithron/dash-for-gmail/releases/tag/v1.13.10) · [Widget demo (MP4, 1:43)](https://github.com/Rheithron/dash-for-gmail/releases/download/v1.13.6/Dash-for-GMail-Demo.mp4)

## Four ways to use Dash

- **Check mail in a lightweight Android app.** Open Dash instead of the full Gmail PWA to read messages, search mail already loaded, star a message or archive it. Gmail handles composing and replying.
- **Put your inbox on the desktop.** Resize the widget or place two side by side for different accounts. Switch labels, read messages and open web links directly from the widget. You can also star, archive, mark unread or move messages to Trash. A countdown shows when the next check is due.
- **Get notifications without a widget.** Connect an account, allow notifications and close Dash. Neither Dash nor the Gmail PWA needs to stay open. Each account can have its own notification sound and refresh interval.
- **Open the conversation in Gmail.** Tap a notification to read the message in Dash, or choose **Open in Gmail** to open the conversation in the matching account. For a grouped alert, this opens the newest message shown. You can also use the red envelope in the widget reader or **More options → Open in Gmail** in the app.

[![Dash widget showing a sample inbox, two starred messages and the next refresh countdown. Select to download the demo video.](https://github.com/Rheithron/dash-for-gmail/releases/download/v1.13.6/Dash-widget.png)](https://github.com/Rheithron/dash-for-gmail/releases/download/v1.13.6/Dash-for-GMail-Demo.mp4)

The v1.13.6 demo shows widget setup, reading and organizing messages, and a new mail alert. The wait for the background check is shortened.

## Getting started

1. Install the signed APK on Android 8 or later. Live Gmail access requires Google Play services.
2. Open Dash to try sample mail. To connect an inbox, select the profile icon, choose your Google account, review the permissions and allow notifications.
3. **For notifications only, you’re done.** You can close Dash now.
4. **Optional widget setup.** Open the home screen’s **Widgets** menu, add **Dash for GMail**, pick an account and choose **Save widget**. Drag the edges to resize it.
5. Open a message to read it. You can star, archive, mark unread or move mail to Trash. Opening unread mail can mark it read.

**Updating from a previous public release?** Install the new APK over your existing version. If you have a debug build, uninstall it first because the signing certificates differ. Uninstalling clears local settings, cached mail and widgets.

## Open web links in the widget

Tap an underlined link in the widget reader to open it. Dash recognizes `https://`, `http://` and `www.` addresses. For linked text such as “View order”, Dash shows the destination domain beside the label. Check the domain before opening a link.

If a link is missing from an older message after updating, refresh the widget to load the message again.

## Notifications and the countdown

The first sync is silent. Dash then checks for new unread mail in the background. Select an account in **Settings → Background sync → Refresh interval** to choose 1, 5 (default), 10 or 15 minutes. Android can delay checks. More frequent checks may use more battery and data.

Each connected account has its own schedule. Removing a widget leaves background checks active. A negative countdown on the widget shows how long a check is overdue. Dash retries delayed checks. Tap Refresh to check immediately without resetting the automatic schedule.

- **Mail arrives late?** Open Dash, select your profile and look under **Background sync** for the last automatic check, last manual refresh and next target.
- **Popup but no sound?** On gbOS, check **Audio → Enable notification sounds**. In Dash, select your profile and account, then use **Test sound** under **Notifications**. Check **Account sound**, notification volume and Do Not Disturb if the alert stays silent.

## Request a new Gmail tab

By default, Dash tries the Gmail Android app first, then your usual handler for Gmail links. To request a fresh tab, select an account in Settings and turn on **Open in Gmail → Request new tab**. Dash then sends the link to your configured handler first. Your browser or installed web app may still reuse its window. Gmail decides which reply to expand in a conversation.

## Mail access and privacy

Dash calls the Gmail API directly from your device. It requests `gmail.modify` so it can read mail and apply changes such as starring and archiving. Recent mail is cached on your device. Messages may be visible in widgets and notifications. When you choose **Open in Gmail**, the link includes your account address and conversation ID. These may appear in browser history.

Disconnect an account in Dash to clear its local mail. You can also [revoke access in your Google Account](https://myaccount.google.com/connections).

[Project website](https://www.rheithron.eu/dash-for-gmail) · [Privacy policy](https://www.rheithron.eu/dash-for-gmail/privacy) · [Terms](https://www.rheithron.eu/dash-for-gmail/terms)

## Feedback

[Report an issue](https://github.com/Rheithron/dash-for-gmail/issues) with your device model, Android version, Dash version and steps to reproduce the problem. Issues are public. Use sample messages in screenshots and leave out email addresses, private messages and credentials.

---

The application source is private. Dash is an independent [RHEITHRON](https://www.rheithron.eu/) project and is not affiliated with Google.
