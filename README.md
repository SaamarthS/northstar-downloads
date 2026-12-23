# Northstar 2027

A diary that doubles as your daily plan. Write down what's on your mind, turn a line into a task, and keep your goals and vision board in view.

**Free public beta · 0.3.2 · No invitation or account needed to start**

[Download for Android 14+](https://github.com/SaamarthS/northstar-downloads/releases/download/v0.3.2-beta/Northstar-Beta-0.3.2.apk) &nbsp; · &nbsp; [Download for Windows](https://github.com/SaamarthS/northstar-downloads/releases/download/v0.3.2-beta/Northstar-Windows-0.3.2.zip) &nbsp; · &nbsp; [Release and checksums](https://github.com/SaamarthS/northstar-downloads/releases/tag/v0.3.2-beta)

**New in 0.3.2** — Check for updates in Settings, send a private feedback report when signed in, and review conflicting diary entries before choosing which version to keep.

**First time here?** Open **Today → Try the 1-minute tour**. Try turning a diary line into a task without saving anything. Replay it from **Settings → Quick tour**, or **More → Quick tour** on Android.

**Already on 0.3.0 or 0.3.1?** This upgrade is manual. Save an encrypted backup first. If you sync, wait for **Synced** on each device. If there’s a conflict, back up both devices before choosing a copy. On Android, install the new APK over Beta without uninstalling. On Windows, close Beta, extract the new ZIP and run the new launcher in your usual Windows and Edge profile. If the old launcher is still running, wait five minutes and try again.

![Northstar Today with a sample diary, goals, a vision board, tasks and habits](desktop.png)

## Your first minute

1. Write a few words on **Today**. Close the app and come back to them.
2. Highlight a line and tap **Make a plan**. With no selection it uses the last nonempty line.
3. Open **Past entries** to search or jump to a date. Try the weekly planner, goals, habits and vision board when you're ready.

The planner covers 2027 with a practice period starting December 21, 2026. You can write diary pages for other dates too. The screenshots use fictional examples.

<details>
<summary>See Today and the new tour on a phone</summary>

<img src="phone.png" width="340" alt="Phone layout with a diary and two tasks"> <img src="quick-tour.png" width="340" alt="Quick tour showing how to turn a diary line into a plan">

</details>

## Install

**Android 14 or later** — Download the signed APK above directly on your phone. Open it and review Android's installation prompt. This is a direct download outside Google Play. If you choose to grant the installer permission, turn that permission back off afterward. Leave Play Protect on. Future updates install over Northstar Beta. Back up before updating.

**Windows 10 or 11** — Extract the ZIP, then run **Northstar Beta.exe**. The app opens in its own Edge window. It needs Microsoft Edge and the Windows .NET Framework. Windows may show a warning because the launcher has no Windows publisher certificate. Verify the file against the release checksum and only proceed if you trust the publisher. Keep device protections enabled. If an older Beta is already open, close it and wait five minutes before trying again.

The launcher serves its bundled files only on this computer at localhost port 42860. It closes after five minutes without a heartbeat. Use the same Windows and Edge profile each time. Clearing site data can remove your planner.

There is no iPhone build in this release.

## Future updates

Open **Settings → App updates → Check for updates**. Once you're on 0.3.2, the app can check the public GitHub release list daily when open and online. Daily checks are enabled by default for signed-in planners. Local users can opt in. You can change it in App updates. GitHub receives normal network request details. The check sends no planner contents or account details.

Choose **Update now** when ready. Save a backup first. If syncing, wait for **Synced**. Android checks the package and asks before installing. Windows checks the download and the developer's separate update signature before restarting. Keep your current installation and profile.

## Keep your data

Your first diary saves locally. **Anyone with access to the unlocked app or profile can read it.** Protect your device and make backups. Losing the device, clearing storage or uninstalling can erase local entries.

- **Settings → Your data → Encrypted backup** saves planner data, including pictures and any imported health summaries. Use a unique passphrase of at least 12 characters and store it separately. We can't reset it.
- **Restore from backup** replaces the current planner. In a synced account this also affects linked devices. You can undo the last restore on the restoring device. Keep a separate backup first.
- **Export diary as text** creates a readable, unencrypted file. Keep it private.

## Optional phone and laptop sync

1. On your first device, choose **On device → Optional private sync → Continue with Google**. On a new account, save your recovery key privately. To start with your local entries, select the option to copy them before creating the synced planner.
2. Wait for **Synced**. On your other device, choose the same Google account. Review the device request on your first device and approve only if the codes match.
3. Keep using the signed-in planner on both devices. Your original device diary remains a separate copy. Signing out returns you to that local diary. Signing into an existing account doesn't merge local entries.

If you edit the same diary entry on both devices, open **Private sync → Review changes** and expand the date. **Keep both diary versions** puts this device's text first and the cloud text below it. A passage may appear twice. **Previous conflict copies** lets you back up either original on the device where you resolved the conflict, until the next resolution or sign-out.

**Privacy** — Optional sync uses Google sign-in and Firebase. Google handles the account identity. The app encrypts planner content, photos and linked health summaries before uploading them. The service also handles identifiers, timing and device requests. Sign-out removes the signed-in copy from that device. It does not delete the cloud account. This beta has no self-service cloud deletion yet. Choose local mode if you prefer to avoid cloud storage. Keep the recovery key safe. If you lose it and access to all approved devices, your synced data may be unrecoverable.

**Android extras** — Under More → Phone setup you can add the Today widget, enable reminders, or connect Health Connect. Each is optional. Health Connect needs compatible fitness apps that write the selected categories. Background access is separate. Pausing stops future imports and keeps past summaries. Widgets and notifications can reveal details to people looking at your device. Availability and timing depend on Android and device settings.

This is an early beta. Try it with low-stakes entries first. Sync uses shared free capacity and can be delayed. Keep a backup before relying on it. Schedule import works on-device without a hosted AI service.

## Tell me what happened

[Report a bug or suggest a change](https://github.com/SaamarthS/northstar-downloads/issues/new). GitHub issues are **public**. Tell me your platform, what you tried, what you expected and what happened. Leave out personal details, diary entries, health data, screenshots with private content, backups, passwords and keys.

Open **Settings → Give feedback** or **More → Give feedback** on Android. If you're signed in, tap **Send feedback** to deliver your rating, answers, platform, version and time to a private Firebase inbox. The developer can read the report. Your account ID is used to limit submissions to one per minute. No planner content is attached. Leave private details out of your answers.

Everyone can save feedback as a text file, including offline. Saving a file sends nothing. Review it before sharing it privately with the person who shared Northstar with you.
