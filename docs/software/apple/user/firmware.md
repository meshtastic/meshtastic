---
title: Firmware Updates
parent: User Guide
sidebar_position: 5
---

# Firmware Updates

The app can check for and install Meshtastic firmware updates directly on your connected radio, over Bluetooth or, for ESP32 radios, Wi-Fi.

## Checking for Updates

1. Connect to your radio.
2. Go to **Settings → Firmware Updates**.
3. The card at the top shows your radio's picture and name and the firmware it's running. If a newer stable release is out, it says so and offers **Update**, which downloads it and opens the update screen. A radio on an alpha release is compared with the newest alpha instead, and offered that. Otherwise the card says the radio is up to date, or that it runs a nightly build or a version newer than the latest stable.

Opening the screen fetches the release list and the hardware catalog. Previously the list was only fetched at launch, so if that fetch failed the screen stayed empty until you pulled to refresh; now it fills in on its own. Refreshing the catalog means a board added since your build of the app shipped is recognized by its exact firmware target instead of falling back to another board that shares its hardware model.

Neither fetch is rate limited, because both are cached: opening the screen repeatedly is served from the cache or answered with an empty "not modified" reply rather than downloading the lists again.

Firmware, bootloader and factory erase downloads are tried up to three times when the connection drops, times out or the server reports a temporary error, a few seconds apart. A file the server doesn't have is not retried.

**More Info**, at the bottom of the card, opens to show the radio's PlatformIO target, processor architecture and intended LoRa region. A warning about the region shows under the card even while it's closed.

Images for supported hardware ship with the app, so the picture appears even without an internet connection. A radio reporting a specialized firmware target with its own artwork gets that artwork; otherwise the app shows the base hardware image. If no image is available for your hardware, the screen leaves the picture out instead of showing an empty space.

When you connect to a node running firmware older than the latest stable release, the app can send a firmware update notification. For hardware the app can update directly, tapping the notification opens **Firmware Updates** so you can review and start the OTA update. For hardware that needs an external updater, the notification tells you to use **Meshtastic Flasher** instead.

The app remembers each node, hardware target, and stable version it has already notified you about, so it will not keep sending the same reminder.

The Connect screen also shows **Firmware update available** while the connected radio is behind the latest stable release. For a radio the app can update, **Update** downloads the stable firmware and opens the update screen, and **Other Versions** opens **Firmware Updates**. For other hardware, tapping it opens **Meshtastic Flasher**.

Some radios report a specialized firmware target that is not a separate entry in the hardware catalog. In that case, the app uses the base hardware entry for details such as the device name and processor architecture, but it keeps the radio's exact target when choosing downloads and local files.

## Installing an Update

1. Tap **Install** next to a release, or open a firmware file you downloaded.
2. The update screen shows your radio's picture and name, the firmware version going on, and a short checklist: the radio is charged or plugged in, your phone stays close to it, and the app stays open. Tap **Update**.
3. The screen goes through each stage with a progress bar: **Getting Your Radio Ready** while the radio restarts into update mode, **Sending Firmware** during the transfer, then **Restarting Your Radio**.
4. **Update Complete** means the transfer finished and the radio is restarting into the new firmware. The app reconnects on its own once it's back.

The same screen is used whatever the radio. nRF52 radios update over Bluetooth, and ESP32 radios over Bluetooth or Wi-Fi, matching how the app is connected to the radio. The phone's screen stays on while the update screen is open.

Radios that update from a USB drive (RP2040, and nRF52 radios installing a `.uf2` file) use the same card with numbered steps: put the radio in update mode, then tap **Save Firmware** and save the file onto the radio's drive. The radio restarts as soon as the file is written, so the file picker may say the file couldn't be saved. That's expected. The bootloader update and factory erase use the same layout.

**Details**, under the card, lists every step the update reported with its time. Include it when you report a problem.

For an ESP32 update over Bluetooth, the app waits up to 5 seconds for the radio to confirm it is restarting into update mode, then looks for it in update mode. The radio can take a while to come back, so the app tries up to six times, about two to three minutes in all, before giving up. If it never finds the radio, **Try Again** reconnects to the radio first, since by then it has usually gone back to its normal firmware. Once it's connected, tap **Update** to send it into update mode again. If the app can't reconnect, the screen says so and **Try Again** tries the reconnect again.

For an ESP32 update over Wi-Fi, the app waits for the radio to come back at the address it had, and at the same time listens for the radio announcing itself on the network, in case the router gives it a new address when it restarts. An announcement from a new address only counts if it names this radio, so another radio updating on the same network can't receive its firmware. Once the radio answers, the app tries the update connection up to ten times before giving up.

For ESP32 updates, the app waits for the radio's final verification response before showing success. If the radio reports an error or doesn't send the final success response, the update shows **The Update Didn't Finish** instead of treating the upload as complete.

On an nRF52 radio still on its factory bootloader, or one older than 2.6.0, a Bluetooth update can fail to start: the radio restarts back into its old firmware without going into update mode. The firmware update is still tried first, since it's the less risky step, and firmware 2.8.3 and later tells the app which bootloader the radio has. If an update fails before any firmware has gone across and the bootloader isn't known to be current, the screen says the radio didn't go into update mode and offers **Update Bootloader**, which installs the Meshtastic bootloader over USB. When the radio reports a bootloader older than 2.6.0, the screen says so before the update starts and offers **Update Bootloader** next to **Update**.

If a Bluetooth update of a release from the list fails before any firmware has gone across, and that release has a `.uf2` build for the radio, the screen also offers **Update over USB Instead**. It downloads the `.uf2` if it isn't already downloaded and opens the USB steps: put the radio in update mode, then save the file onto its drive. A firmware file you picked yourself has no `.uf2` to fall back to, so the button doesn't appear for it.

If an nRF52 Bluetooth update loses the radio partway, the app starts it over, up to three times. Bootloader 2.6.0 and later accept the fresh start. The same happens when the app can't find the radio after it restarts into its bootloader, for up to five minutes: the app looks again for the bootloader, which may have come up late, and if it doesn't answer, goes back to the radio's firmware, which restarts it into the bootloader again. If it still fails, **Try Again** goes back to the radio's bootloader if the app found it, and otherwise to the radio's firmware.

On Apple Vision Pro, nRF52 radios can't be updated over Bluetooth, and **Update Bootloader - Bluetooth** isn't shown. Vision Pro only connects to radios without a PIN, and an nRF52 radio connected that way restarts into update mode but the update never starts. The update screen says to update from an iPhone, iPad or Mac instead. ESP32 updates work as usual.

The screen offers the **Web Flasher** instead of an update when the phone can't do it: an ESP32 radio running firmware older than 2.7.18, or a radio the app isn't connected to over Bluetooth or Wi-Fi.

**Do not close the app or move out of range during a firmware update.** Closing the update screen while it's running asks you to confirm, and the radio stays in update mode until an update finishes or you power it off and on again.

## Upgrading the Bootloader (nRF52)

Radios with an nRF52 processor can install the [Meshtastic nRF52 Bootloader](https://github.com/meshtastic/nRF52_Bootloader) , which makes Bluetooth firmware updates faster and more reliable. When your connected radio supports it, a **Bootloader** section appears on the Firmware Updates screen.

When the radio's firmware reports its bootloader version, the section shows it next to the latest release. A bootloader older than 2.6.0 shows as **Older than 2.6.0**, because releases before 2.6.0 all report the same number. When the radio already has the latest release, neither upgrade button is shown. Radios on firmware that doesn't report the version show the section as before.

There are two ways to upgrade. **Update Bootloader - Bluetooth** comes first and needs only your phone. **Update Bootloader - USB** needs a cable, and a phone or tablet that can open the radio's drive.

### Over Bluetooth

When the app is connected to the radio over Bluetooth, there is a Bluetooth package for its board, and the radio's bootloader isn't already the latest release, the section shows **Update Bootloader - Bluetooth**. Firmware before 2.8.3 doesn't report the bootloader version, so those radios get the button too, and the app checks the version once the radio is in its bootloader. It needs no cable: the app installs the bootloader, then reinstalls the firmware version the radio was running, in about ten minutes. If that version is no longer listed, it installs the newest stable release that isn't older, or failing that the nearest newer alpha. It never moves the radio back to an older version, and the screen names the version before you start. Unplug the radio's USB cable first; with a cable to a computer attached, the new bootloader waits on USB as a drive instead of Bluetooth. If the new bootloader hasn't shown up after a few minutes, the screen says so: unplug the cable and restart the radio, and the app keeps looking for up to about ten minutes, or copy the firmware `.uf2` onto the drive.

1. The app downloads the bootloader package and the firmware, and checks the package against its published checksum, before it touches the radio.
2. It restarts the radio into its bootloader and reads which board and SoftDevice the bootloader reports. If either isn't exactly what the package was built for, or the bootloader already has this release or a newer one, nothing is written and the radio goes back to its firmware. A bootloader for the wrong board can only be fixed with a debug probe. Two boards are exceptions because they ship with another board's bootloader: a WisMesh Tag comes with the RAK4631's, and a SenseCAP Solar Node P1 comes with the XIAO nRF52840's. Their packages accept that bootloader and install the board's own build in its place, even when the stock one is already on the latest release. A bootloader that was already waiting before the app restarted your radio is never taken as yours.
3. It sends the new bootloader (step 1 of 2), waits a few minutes while the radio installs it, checks that the new bootloader reports exactly the package's board and SoftDevice, then sends the firmware (step 2 of 2). If one of those boards comes back with its stock bootloader, the new one didn't install: the firmware isn't sent, and **Try Again** sends the bootloader again.

Once step 1 has started, the radio has no firmware until step 2 finishes. If something fails after that point, **Try Again** picks up where it stopped, without sending the bootloader again once it's installed. The radio can also be finished over USB from its bootloader drive.

Boards without a Bluetooth package use the USB steps below.

### Over USB

1. Tap **Update Bootloader - USB** and follow the numbered steps. Connect the radio to this device with a USB cable and put it in update mode: tap **Restart Into Update Mode** if the app is connected to it, or double-press its reset button. The radio appears as a USB drive. On the T1000-E and MeshTracker X1, hold the button for about 3 seconds while the radio powers on.
2. Tap **Choose Drive** and pick the radio's drive in the file picker. The app reads the drive's `INFO_UF2.TXT` file to identify the board, and the board on the drive decides which image is installed. A few boards ship a bootloader that reports another board's name, such as a Wio Tracker L1 Pro 1W reporting the plain L1. For those the app also uses the connected radio's model, so pick the drive of the radio you are connected to. The image's file name, shown before you install, names the board it was built for.
3. Tap **Install Bootloader**. The app downloads the image for your board, checks it against the checksum published for that board, and writes it to the drive. The radio installs the bootloader and reboots itself. The radio restarts as soon as it has the whole file, sometimes before this device finishes saving it, so when the drive goes away at the very end the app counts the file as written. A drive that goes away earlier, or is gone before the write starts, shows as a failure.

If the drive is not a bootloader drive, the board is not one the bootloader supports, or the download does not match its checksum, nothing is written.

The list of supported boards and the checksums it is verified against are refreshed from meshtastic.org in the background, so a newly supported board works without waiting for an app update. The app ships with a copy, so this screen still works offline.

## Factory Erase (nRF52)

Factory erase wipes an nRF52 radio from its bootloader drive — the owner, channels, identity keys, settings, Bluetooth bonds, and node database are permanently removed. Because it runs from the bootloader, it works on a radio whose firmware cannot boot, and it is the right way to wipe a radio before selling or handing it off.

1. Tap **Factory Erase** in the Maintenance section, connect the radio by USB, and put it in update mode: tap **Restart Into Update Mode**, or double-press its reset button if the app can't reach it.
2. Tap **Choose Drive** and pick the radio's drive in the file picker. The app reads the drive's `INFO_UF2.TXT` to choose the erase file, so the wrong file can never be written.
3. Tap **Erase This Radio** and confirm. The app downloads the file, checks it against its published checksum and against what the drive reported, and writes it to the drive. The radio erases itself, and a drive that goes away at the very end of the write counts as written in the same way.

What happens next depends on the bootloader. A recent bootloader erases its own settings and keeps the installed firmware: the radio comes back as a bootloader drive for a few seconds, and unplugging it starts the firmware as a brand-new device. On older bootloaders only the SoftDevice and bootloader remain, so install firmware next from the Firmware Updates screen. Nothing is restored automatically either way.

## Bootloader Behavior (nRF52)

With the Meshtastic nRF52 Bootloader 2.6.0 and later, the radio's drive works like this.

- **Backup.** `CURRENT.UF2` is a copy of the installed firmware. Copy it off to keep a backup, or back onto the drive to reinstall it.
- **Screen.** The title reads BOOTLOADER, ERASE, WRONG FILE or NO FIRMWARE, and a progress bar shows the copy.
- **Wrong file.** A firmware file that would overwrite the Bluetooth stack is refused as WRONG FILE.
- **Interrupted copy.** If the cable is pulled mid-copy, the radio has no firmware. Plug it in again and copy the firmware once more.
- **Idle.** A radio with firmware boots it after 6 minutes in DFU mode with no activity. A radio with no firmware keeps waiting.
- **Single-button boards.** On the T1000-E and MeshTracker X1, eject the drive to leave DFU mode without copying a file.
- **Last fault.** After a Bluetooth stack fault, the next time the radio shows as a drive its `INFO_UF2.TXT` has a `Last-Fault` line, once. **Update Bootloader - USB** and **Factory Erase** show it when you choose the drive, and the app log keeps it. Include it when you report a problem with the radio.

## During the Transfer

While a transfer is under way, you can tap **Play Chirpy Hop** under the card to play without leaving the updater. Firmware progress remains visible above the game, and the back button returns to the normal update screen at any time. Keep the Meshtastic app in the foreground until the update finishes.

## Update Channels

| Channel | Description |
|---------|-------------|
| Stable | Recommended for most users. Tested releases. |
| Alpha | Early access — may contain bugs. Use on secondary/test devices only. |

Select the update channel in **Settings → App Settings → Firmware Channel**.

## Event Firmware

Some radios ship with special **event firmware** for gatherings like DEF CON, FAB, Open Sauce, Hamvention, or Burning Man. When you connect to a device running event firmware, the Meshtastic logo in the navigation bar changes to the event artwork. The Connect screen also shows the event's human-readable name in the firmware section.

Tap the event artwork to open the **event info sheet**, which shows the event's location, dates, useful links, and event firmware version. **Use Event Theme** applies event highlight colors to interactive controls and event fonts inside this dedicated surface. Standard navigation backgrounds remain unchanged.

If new-node notifications are enabled, the app temporarily mutes them while you're connected to event firmware (events are busy — many nodes appear at once). It restores them when you return to standard firmware. A notification preference you had already turned off stays off.

Event details are fetched from Meshtastic's servers with a persistent offline fallback, so a newly announced event can appear without an app update. Hosted artwork and links are restricted to HTTPS, and invalid content falls back to bundled artwork or the standard Meshtastic logo.

The metadata feed is informational. The app does not download or install firmware packages from event metadata; updates continue to use the app's verified firmware workflow.

## Troubleshooting

**Update fails mid-way**
- Keep the radio within 1–2 meters of your phone during the update.
- If the radio appears bricked after a failed update, it can usually be recovered using the [Meshtastic Flasher](https://flasher.meshtastic.org/) on a computer.
- With bootloader 2.6.0 and later, a dropped Bluetooth update can start over without resetting the radio. A radio with no firmware waits for a Bluetooth update on battery. Plugged into a computer, it shows as the bootloader drive and does not advertise over Bluetooth; copy the firmware `.uf2` for your board onto the drive, or use the Meshtastic Flasher.

**Firmware below the supported minimum**
The radio stays connected and the app shows the firmware update screen, with everything else blocked until the radio is updated. Update from that screen, or disconnect to use a different radio.

**Security update recommended**
Firmware before 2.6 works but has known security fixes available, so the app recommends updating without blocking anything.

![Security update recommended](/img/apple/securityVersionNag.webp)

**Radio not appearing in firmware list**
- The firmware update feature requires a connected radio (BLE or TCP).
- Some older radios do not support OTA updates. Check the [hardware compatibility list](https://meshtastic.org/docs/hardware/).

**Version shown as unknown**
- Ensure the radio has fully connected and synced (usually takes 5–10 seconds after BLE connection is established).
