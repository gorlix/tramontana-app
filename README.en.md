<picture><source media="(prefers-color-scheme: dark)" srcset="immagini/copertina-en-scuro.webp"><img src="immagini/copertina-en-chiaro.webp" alt="Tramontana. The true north of your days. For you, your partner and your family." width="100%"></picture>

# Tramontana

**The true north of your days.** The calendar for everyday life: for you, your partner and your family.

**[Download for Android](https://github.com/gorlix/tramontana-app/releases/latest)** · **[Debian, Ubuntu and Mint](#installing-it-on-debian-ubuntu-and-mint)** · [Get updates](#getting-updates-on-android) · [Leggi in italiano](README.md)

> **You need an invitation to sign in.** Ask whoever sent you here, and tell them the Google address you will use.
> Tramontana is a **beta**: it works, but it may still have faults.

<p align="center">
<picture><source media="(prefers-color-scheme: dark)" srcset="immagini/giorno-en-scuro.webp"><img src="immagini/giorno-en-chiaro.webp" alt="The day on a phone, with events hour by hour" width="49%"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="immagini/righe-en-scuro.webp"><img src="immagini/righe-en-chiaro.webp" alt="The week in rows, with the days of grandma’s visit grouped together" width="49%"></picture>
</p>
<p align="center">
<picture><source media="(prefers-color-scheme: dark)" srcset="immagini/famiglia-en-scuro.webp"><img src="immagini/famiglia-en-chiaro.webp" alt="The family page: who is in it and the calendars they share" width="49%"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="immagini/fare-en-scuro.webp"><img src="immagini/fare-en-chiaro.webp" alt="To-dos, split into today, this week and anytime" width="49%"></picture>
</p>

## What you get

- **The calendars you already use, all dressed up.** Google, iCloud, Outlook and others that use CalDAV. So far we have only tested Google thoroughly.
- **Your family.** Shared calendars, and everyone sees what concerns them. Children who don't use the app are there too.
- **Events and to-dos** side by side, with reminders.
- **Birthdays** from your contacts, with the age they're turning and an alert.
- **Eight widgets** for your Home screen.
- **Sleep, steps and workouts** next to your day, if you want them. They come from Health Connect (Android 14 or later) and stay on your phone.

<picture><source media="(prefers-color-scheme: dark)" srcset="immagini/computer-en-scuro.webp"><img src="immagini/computer-en-chiaro.webp" alt="A week in Tramontana on a computer screen" width="100%"></picture>

## Getting updates on Android

The easiest way is Obtainium: it checks for new versions and lets you know.

1. Install Obtainium from [obtainium.imranr.dev](https://obtainium.imranr.dev/).
2. Open it, tap **Add App** and paste this address:

   ```text
   https://github.com/gorlix/tramontana-app
   ```

3. Tap **Add**, then **Install**. The first time, Android asks whether Obtainium may install apps: allow it.

## Installing it by hand on Android

Open the [latest release](https://github.com/gorlix/tramontana-app/releases/latest) and download the file ending in `-android.apk`. To update, install the new version over the one you have: don't uninstall anything.

You need a 64-bit Android phone: almost any made since 2017. We have not tested it yet on versions of Android older than 16.

## Installing it on Debian, Ubuntu and Mint

You need a 64-bit computer. Here too, you can only sign in with an invitation.

1. Open the [latest release](https://github.com/gorlix/tramontana-app/releases/latest) and download the file ending in `-linux.deb`.
2. Double-click it and choose **Install**. If you prefer the terminal, go to the folder you downloaded it to and type:

   ```text
   sudo apt install ./file-name.deb
   ```

**On Linux the app does not update itself and does not tell you when a new version is out.** Check back here from time to time: if there is a new version, install it over the one you have.

## Checking that the file is ours

Every release has a `SHA256SUMS` file with the fingerprints of the files you download, for Android and for Linux. The certificate we sign the Android app with has this SHA-256 fingerprint, which never changes:

```text
9bb563af95a374bc4f99282b8b85dbc96252ffcf1a68be9447881a76e6ba58b9
```

## Code

This page only holds the app, release by release. The source code is not public for now.
