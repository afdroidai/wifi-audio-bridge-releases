# Changelog

What changed in each version of WiFi Audio Bridge, newest first. Get the newest one from the
[download page](https://wifiaudiobridge.anavan.co.ke/download).

## 1.7.5 (28 December 2026)

Fixes some Windows PCs that could not receive sound. Update your computers and phones. A device you have not updated yet still connects as before.

**Fixed**

- **Windows**: receiving no longer fails on some PCs with a message that another program is already using it
- **Android and Linux**: they reach these PCs too

This release holds Windows 1.7.5, Linux 1.7.5 and Android 1.7.6.

## 1.7.4 (27 December 2026)

Phones that send their sound now stay connected. Update your phone and your computer: the fix needs both.

**Fixed**

- **Phone to PC**: the music no longer stops after a few seconds when the Wi-Fi drops for a moment. It comes back by itself, without asking to share the screen again
- **Android**: connecting is quicker, and sending continues with the screen off or the app closed
- **Android**: volume up no longer lets a muted phone play for a moment
- **Windows**: received sound goes to your real speaker instead of the virtual one

**New**

- **Android**: a notification shows which devices are playing, with a Stop button. If notifications are off, the Send page helps you turn them on
- **Android**: on newer phones, the whole screen is already selected when Android asks what to share
- **Windows and Linux**: change the speaker while the sound is playing

This release holds Windows 1.7.4, Linux 1.7.4 and Android 1.7.5.

## 1.7.2 (27 December 2026)

A security update. We recommend it for every device.

**Fixed**

- **Pairing code**: better protected against others on your network trying to guess it (Windows, Linux, Android)
- **Names from other devices** are always shown as plain text (Windows, Linux)
- **Windows**: after sending through the virtual speaker, your earlier sound output comes back
- **Windows**: the virtual speaker also installs when your user name contains an apostrophe

**New**

- **Windows**: the virtual speaker for PCs without speakers installs by itself, without a second setup window
- **Windows and Linux**: you can support the project from Settings, as on Android

This release holds Windows 1.7.2, Linux 1.7.2 and Android 1.7.3.

## 1.7.1 (27 December 2026)

The terms of service are now shown before you start.

- **Windows**: accept the terms in the installer to continue
- **Linux and Android**: accept them the first time you open the app
- **Updating**: the app asks once after the update

**Android 1.7.2**: you can now support the project from Settings.

## 1.7.0 (27 December 2026)

Encrypted sound, a Linux app, and all apps in one place. Update every device: older versions can't connect to this one.

- **Encrypted**: only devices connected with your pairing code can play the sound
- **Linux**: the same app for Ubuntu 22.04 and newer, and Kali
- **Android**: update from Settings, like on Windows. If you have an older version, uninstall it once before installing this one
- **Names**: give your devices names you recognise
- **Mute while sending** stays on when the volume keys are pressed

## 1.6.0 (26 December 2026)

Mute the PC that sends, and updates that survive interruptions.

- Settings: **Mute this PC while sending**. This PC goes silent, your other devices keep playing
- An update download that is interrupted continues where it stopped, even after closing the app (applies to updates after this one)

## 1.5.1 (26 December 2026)

Better with phones.

- A phone that sends to this PC recognises it even when the PC uses cable and Wi-Fi at the same time

## 1.5.0 (26 December 2026)

All your devices in one list.

- Stream to several PCs and phones at the same time
- Devices: one button each, Stream or Stop. Drag them into the order you like
- Settings is now a page inside the window

## 1.4.0 (26 December 2026)

Devices page.

- See every connected PC and phone, and stop just one or all of them
- Stop now ends phones too, not only the other PC

## 1.3.0 (26 December 2026)

Play your phone's sound on this PC.

- Receive mode: the WiFi Audio Bridge Android app can now send its sound or microphone to this PC. It finds the PC by itself; type the PC's pairing code once
- Works alongside PC to PC and PC to phone, unchanged

## 1.2.0 (26 December 2026)

Send to phone.

- Play this PC's sound on phones: Send mode shows a QR code that the WiFi Audio Bridge Android app scans to start listening
- Several phones can listen at the same time (High quality or Data saver)
- Firewall rule for phones on private networks

## 1.1.5 (26 December 2026)

First release with automatic updates.

- Clear sound (fixes the robotic sound)
- Automatic delay buffer for better lip sync
- New wide window
- The app now checks for updates and installs them after asking (settings menu > Check for updates)
- Installing over an older version replaces it; VB-CABLE is never downloaded twice
