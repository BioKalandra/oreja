# Oreja Privacy Policy

Effective date: 2026-12-13

This policy applies to Oreja, the Windows tray recorder published at
<https://github.com/BioKalandra/oreja>, in every version and however it was installed
(GitHub release, Windows Package Manager, or built from source). Changes to this policy are
made in this file; its history is the history of this file in the repository.

## Summary

- Oreja records audio **only while you have started a recording** and stores everything
  **on your computer**.
- Oreja has **no network functions**: no telemetry, no analytics, no crash reporting, no update
  check, no accounts, no ads. It does not send any data to the developer or to anyone else.
- Recordings stay until **you** delete them. Oreja never uploads them; if you choose a folder
  that a cloud service synchronizes, that service's client uploads them (see below).

## What Oreja captures

When you start a recording (left click on the tray icon), Oreja captures:

- the **default Windows microphone**, and
- the **system audio of all active playback devices** (everything your computer plays: calls,
  videos, music, notification sounds).

Both are mixed into a single mono FLAC file. A recording can therefore contain your voice, the
voices of other people (for example in a call or meeting), and any other sound your computer
plays. Oreja does not capture audio while no recording is running; the tray icon turns red
while it records. Oreja does not capture video, screenshots, keystrokes or the content of
other applications.

You are responsible for recording other people only where this is lawful, which in many
countries requires their consent.

## What Oreja stores, and where

Everything below is stored locally under your Windows user account.

| Data | Location | Content |
| --- | --- | --- |
| Recording in progress | `%LOCALAPPDATA%\Oreja\recording\` | The FLAC file while it is being written. |
| Finished recordings | Your recording folder, by default `Documents\Oreja` | FLAC audio. The file name is the start date and time (e.g. `2026-12-13_09-30-00.flac`). Oreja writes no other metadata into the file. |
| Log | `%LOCALAPPDATA%\Oreja\oreja.log` and `oreja.log.1` | Timestamps, Oreja version, start/stop of the app and of recordings, file paths of recordings and of the recording folder (these paths usually contain your Windows user name), technical audio device IDs, changed settings, and error messages. The log contains **no audio and no transcripts**. |
| Settings | Registry, `HKEY_CURRENT_USER\Software\Oreja` | Recording folder; depending on the version also sample rate and interface language; a first-run marker. |
| Autostart (only if you turn it on) | Registry, `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run`, value `Oreja` | The path of `Oreja.exe`. |
| Program component (newer versions) | `%LOCALAPPDATA%\Oreja\native\` | A copy of the bundled libFLAC library. No personal data. |

## Retention and deletion

- **Recordings** are kept until you delete them. Oreja never deletes a recording on its own.
  The only file it removes is an empty file it had just created when no audio device could be
  opened at all. After you stop a recording, Oreja moves the file from the working folder to
  your recording folder; a file that could not be moved stays in the working folder and is
  moved on the next attempt or start.
- **Log**: when `oreja.log` reaches about 1 MB it replaces `oreja.log.1`, so the log never
  holds more than about 2 MB and older entries are discarded automatically.
- **To delete everything Oreja stored:**
  1. Delete the recordings in your recording folder (right click on the tray icon → open the
     recording folder).
  2. Turn off autostart in the tray menu (or delete the `Oreja` value under the `Run` key
     above).
  3. Exit Oreja and delete the folder `%LOCALAPPDATA%\Oreja` (log, unfinished recordings,
     program component).
  4. Delete the registry key `HKEY_CURRENT_USER\Software\Oreja`.

  Uninstalling Oreja (for example with `winget uninstall BioKalandra.Oreja`) removes the
  program but not your recordings, the log or the settings; delete them as described above.

## Transmission and sharing

Oreja does not transmit, sell or share any data. It contains no code that opens network
connections, and the developer receives no information about you, your recordings or your use
of the app. The third-party components Oreja includes (NAudio for audio capture, libFLAC for
FLAC encoding) run locally and do not communicate over the network either.

The only other programs Oreja starts are Windows Explorer, to show your recording folder
(or, in newer versions, the log) when you ask for it, and, in newer versions, the Windows
Settings page for the taskbar.

## If you choose a synchronized folder

You can choose any folder as the recording folder, including a folder that a third-party
service synchronizes, such as Google Drive for Desktop, Microsoft OneDrive or Dropbox, or a
network share.

- Oreja only writes files into that folder, as into any other folder. It does not connect to
  the service, does not sign in, and has no access to your account.
- The service's own sync client then uploads the recordings to that provider's servers and to
  your other devices. From then on the provider's terms and privacy policy apply, not this one.
  Anyone you share the folder with can access the recordings.
- To avoid uploading half-written files, Oreja first copies a finished recording into the
  folder under a temporary name (`….flac.tmp`) and renames it once it is complete. Recordings
  in progress stay in `%LOCALAPPDATA%\Oreja\recording\`, which is not synchronized unless you
  set that up yourself.
- Deleting a recording on your computer removes it from the synchronized folder, but the
  provider may keep copies (recycle bin, version history, backups) under its own retention
  rules. Use the provider's controls to remove those.

If you do not want recordings to leave your computer, choose a folder that is not
synchronized; the default `Documents\Oreja` is not, unless your `Documents` folder itself is
synchronized (for example by OneDrive folder backup).

## Contact

Questions about this policy or about Oreja's handling of data:
<https://github.com/BioKalandra/oreja/issues>
