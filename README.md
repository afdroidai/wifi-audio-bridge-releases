# WiFi Audio Bridge

**Play any device's sound on any other device, over your own Wi-Fi.**

Your PC has no Bluetooth, but your phone does? Send the PC's sound to the phone, and hear it on the speaker connected
there. It works between Windows, Linux and Android, in any direction. Free, with no account.

**[Website](https://wifiaudiobridge.anavan.co.ke)** ·
**[Download](https://wifiaudiobridge.anavan.co.ke/download)** ·
**[Changelog](CHANGELOG.md)** ·
**[Report a bug](https://github.com/afdroidai/wifi-audio-bridge-releases/issues/new?template=bug.yml)** ·
**[Sponsor](#support-the-project)**

![WiFi Audio Bridge on Windows, sending to a laptop and two phones](images/windows-send.png)

## Highlights

- **Any speaker**: Bluetooth, wired or headphones, on whichever device they are connected to
- **Several rooms at once**: start and stop each PC or phone on its own
- **Encrypted**: only devices with your pairing code can play the sound
- **Quick to connect**: scan a QR code or type four digits, once
- **Silent sender**: mute the device that sends while the others keep playing
- **Always current**: each app offers new versions itself

## What people use it for

| You have | You do |
|---|---|
| A PC with no Bluetooth, or no speakers | Send its sound to a phone or another PC, and use the speaker connected there |
| Music on your phone, speakers on a PC | Send the phone's sound to the PC |
| Two phones | Hear one phone's music on the other, without copying or downloading the song |
| Several rooms | Send from one device to many |
| A PC with no Wi-Fi | Connect it to a phone with USB tethering |
| No Wi-Fi around | Let an Android phone create the network |

![The Android app: receive, choose devices, send, hotspot](images/android.png)

## Install

| System | Download | Then |
|---|---|---|
| **Windows** 10 or 11 | [Installer](https://wifiaudiobridge.anavan.co.ke/download/windows) | Open it. If Windows shows a warning, choose **More info → Run anyway** |
| **Android** 8 or newer | [App](https://wifiaudiobridge.anavan.co.ke/download/android) | Open it on the phone, and allow installs from your browser when Android asks |
| **Ubuntu** 22.04 or newer, **Kali** | [Package](https://wifiaudiobridge.anavan.co.ke/download/linux) | Follow the [steps below](#linux-step-by-step) |

On every system, accept the terms once to start.

### Linux, step by step

1. [Download the package](https://wifiaudiobridge.anavan.co.ke/download/linux) with your browser. It is saved in
   **Downloads**.
2. Open **Terminal** and run these lines. Your password stays invisible while you type it.

   ```sh
   cd ~/Downloads
   sudo apt update
   sudo apt install ./wifi-audio-bridge_*_amd64.deb
   ```

3. Open **WiFi Audio Bridge** from the applications menu, or run `wifi-audio-bridge`.
4. Only if you use the `ufw` firewall, allow the app:

   ```sh
   sudo ufw allow "WiFi Audio Bridge"
   ```

To remove it: `sudo apt remove wifi-audio-bridge`

Every device needs a 64-bit system. Older versions are on the
[releases page](https://github.com/afdroidai/wifi-audio-bridge-releases/releases).

## Use

Put the devices on the same Wi-Fi, then:

| | On the device with the speaker | On the device with the music |
|---|---|---|
| **PC to phone** | **Receive**, and scan the QR code on the PC | **Send** |
| **PC to PC** | **Receive**, then **Start** | **Send**, pick the other PC, type its code, **Start** |
| **Phone to PC** | **Receive**, then **Start** | **Send**, then **Stream** next to the PC, and type its code |
| **Phone to phone** | **Receive** | **Send**, then **Stream** next to the phone, and type its code |

![The app on Linux, in dark mode](images/linux-send.png)

## Privacy and security

Sound is always encrypted, goes straight from device to device, and is never recorded. Others on your network may see
your device's name, but not what you play. Whoever has your pairing code can connect, so keep it to yourself.
More in the [privacy policy](https://wifiaudiobridge.anavan.co.ke/privacy).

Found a security problem? Open an issue that says only that, without the details, and we will agree on a private way to
share them.

## Help

| Problem | Try |
|---|---|
| Can't connect after an update | Update every device. Versions before 1.7.0 can't connect to newer ones |
| The Android update won't install | Uninstall the old version once if it is older than 1.7.0 |
| The other device isn't listed | Turn off VPNs. In Windows, set the network to **Private**. On Linux, [allow it in the firewall](#linux-step-by-step) |
| It says connected, but you hear nothing | On the PC that receives, choose your speaker under **Audio device** |
| A PC can't receive: another program is already using it | Update the app on that PC |
| The phone stops sending after a few seconds | Update the app on the phone and on the computer |
| The sound drops out | Set the delay to **Stable**, or move closer to the router |
| *"No active sound output"* on Windows | **Settings → Virtual speaker** |

Something else, or an idea? [Open an issue](https://github.com/afdroidai/wifi-audio-bridge-releases/issues). Issues are
public, so leave out pairing codes and personal details.

## Support the project

WiFi Audio Bridge is free, and contributions keep it going: regular updates, more devices and new features.
**[Contribute any amount](https://paystack.shop/pay/wifi-audio-bridge)** with M-PESA, Airtel Money or a card.

To become a sponsor, [say hello in an issue](https://github.com/afdroidai/wifi-audio-bridge-releases/issues/new?title=Sponsorship), without
private contact or payment details, and we will take it from there. A star helps too.

## Who makes it

WiFi Audio Bridge is a service by [Anavan](https://anavan.co.ke). The app is free to use, and its source code is not
public. [Terms](https://wifiaudiobridge.anavan.co.ke/terms) · [Privacy](https://wifiaudiobridge.anavan.co.ke/privacy)

The optional virtual speaker for Windows, VB-CABLE, is donationware by [VB-Audio](https://vb-audio.com/Cable/).
