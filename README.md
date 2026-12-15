<p align="center">
  <img src="images/icon.png" width="100" alt="Calendar PRO app icon">
</p>
<h1 align="center">Calendar PRO</h1>
<p align="center">Click today’s date in your Mac’s menu bar to see the month or explore the whole year.</p>
<h3 align="center"><a href="https://github.com/6766626/CalendarPro/releases/latest/download/CalendarPro.dmg">Download for macOS (.dmg)</a></h3>
<p align="center">
  macOS 14 or later · Apple silicon and Intel · English and Russian<br>
  <a href="https://github.com/6766626/CalendarPro/releases/latest">Release notes</a> ·
  <a href="https://github.com/6766626/CalendarPro/releases/latest/download/CalendarPro.dmg.sha256">SHA-256 checksum</a>
</p>

<p align="center">
  <img src="images/month.png" width="46%" alt="December 2026 in light mode with Monday as the first day of the week">
  <img src="images/month-dark.png" width="46%" alt="December 2026 in dark mode with Sunday as the first day of the week">
</p>

## Get started

1. Open [CalendarPro.dmg](https://github.com/6766626/CalendarPro/releases/latest/download/CalendarPro.dmg) and drag **Calendar PRO** to **Applications**.
2. Launch **Calendar PRO** from **Applications**. Click today’s date in the menu bar to open the calendar.

**First launch.** Calendar PRO starts in Russian if Russian is the primary language of macOS. For every other language, it starts in English. You can change the language in **Settings → Language**. The app remembers your choice.

**Upgrading from 1.3.x?** Quit the previous version first. The app now uses the name **Calendar PRO** in Finder. If your old copy has a Russian name, rename it to **Calendar PRO** before dragging in the new version, then choose **Replace**. Your saved preferences carry over. If you use **Open at login**, check that it’s enabled after the update.

The app works offline. It doesn’t ask for access to your events, contacts, or accounts.

## Browse the calendar

Each time you open Calendar PRO, it shows the current month. Today is green and weekends are red. Swipe with two fingers or use the arrow buttons to move between months. The grid stays the same height as you browse.

Choose **Year** to see all 12 months. Click any date to open its month, or click **Today** to return to the current date.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/year-dark.png">
    <img src="images/year.png" width="772" alt="Year view with all twelve months of 2026 and December 15 highlighted">
  </picture>
</p>

## Settings

Click the gear or press **⌘,** to open Settings.

- **Week starts on** lets you choose any day. The change applies to both views. Monday is the default.
- **Appearance** follows macOS or stays in light or dark mode.
- **Calendar size** offers five widths, from 192 to 640 points.
- **Global shortcut** lets you change the keys that show or hide the calendar.
- **Hide when clicking outside** closes the calendar when you click elsewhere. By default, it stays open.
- **Open at login** puts the date in your menu bar each time you sign in.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/settings-dark.png">
    <img src="images/settings.png" width="448" alt="Calendar PRO settings with English selected and controls for appearance, first weekday, size, shortcut, and startup">
  </picture>
</p>

## Keyboard shortcuts

| Action | Shortcut |
| --- | --- |
| Show or hide the calendar from any app | ⌃⌥C (Control + Option + C) |
| Switch to Month or Year | ⌘1 or ⌘2 |
| Previous or next month or year | ← or → |
| Previous or next day | ⌥← or ⌥→ |
| Move one week up or down | ↑ or ↓ |
| Go to today | ⌘T |
| Open or close Settings | ⌘, |
| Hide the calendar | Esc |
| Quit | ⌘Q |

## Signing and verification

Starting with version 1.3.1, the app inside the DMG is signed with the Developer ID Application certificate of **STRONG THEORY UNIPESSOAL LDA** and notarized by Apple. On first launch, macOS may [ask you to confirm that you want to open a downloaded app](https://support.apple.com/en-us/102445).

To verify the download, save the [checksum file](https://github.com/6766626/CalendarPro/releases/latest/download/CalendarPro.dmg.sha256) in the same folder as the DMG and run this command from that folder.

```sh
shasum -a 256 -c CalendarPro.dmg.sha256
```
