# Dooms day radio

An emergency communication kit for when mobile networks and the internet go down:
an **AM / FM / SW / LW radio receiver** plus **chat and SOS with GPS location over LoRa (Meshtastic)**.
Everything is controlled from an Android phone over Bluetooth.

This repository hosts the ready-to-install Android builds (see **Releases**) and the **desktop version for Mac and Raspberry Pi 400**: **https://mrbulatin.github.io/Dooms-day-radio-releases/app/** — open it in Chrome (Mac) or Chromium (Pi) and click "Install app" in the address bar.

📖 Full user guide: [English](docs/guide/en.md) · [Русский](docs/guide/ru.md)

---

## Hardware

| Device | Purpose | Approx. price |
|---|---|---|
| **ATS Mini receiver** (e.g. AMNVOLT V4, ESP32-S3 + SI4732) | FM 64–108 MHz, LW/MW/SW 150 kHz–30 MHz, AM/LSB/USB. Built-in battery, screen, speaker, telescopic antenna, SMA socket, headphone output. Stock open-source ATS Mini firmware 2.34+ | ~€45–70 |
| *or* **LILYGO T-Embed SI4732** with our firmware | FM, AM, SW, LW, RDS | ~€40–55 |
| **2× LILYGO T-Echo, 868 MHz** (Meshtastic version) | Meshtastic LoRa radio + GPS, e-ink screen, built-in battery and case. Chat, SOS, location and tracks over kilometres, no cellular network needed. One for you, one for home or family | ~€60 each |

868 MHz is the LoRa band for Europe (licence-free). In other regions, get the T-Echo for your local band.

Any other Meshtastic device (T-Beam, Heltec, RAK…) also works — the protocol is the same, and the app shows the connected model.

No soldering, no screws, no 3D-printed case: both devices are ready-made with their own batteries.

---

## How to connect

1. **Radio (ATS Mini)**
   - Check Menu → Settings → About: firmware **2.34 or newer** is needed (Bluetooth control). To update, use the release from github.com/esp32-si4732/ats-mini (OSPI variant for N16R8 modules) and the browser flasher at espressif.github.io/esptool-js.
   - Menu → Settings → Bluetooth → **Ad hoc** (keep the radio's Wi-Fi off). For a cable to the computer: Settings → USB Port → **Ad hoc**.
   - In the app it shows up as **ATS-Mini**; the app detects the radio type itself. (A T-Embed SI4732 with our `firmware.bin` shows up as `RadioBP` and works too.)
2. **Mesh device (T-Echo)**
   - Charge it over USB-C and attach the LoRa antenna. **Never power it without the antenna** — it can damage the radio module.
   - The Meshtastic version usually ships with the firmware installed; to install or update it use the official web flasher at flasher.meshtastic.org (Chrome + USB cable).
   - After connecting from the app, set the region to **EU_868** in **Mesh → Device**.
3. **Phone**
   - Install the APK from Releases (Android 8+). Android will ask you to allow installs from this source.
   - Allow Bluetooth, location and notifications.
   - **Radio → Connect** finds the radio. **Mesh → Connect** finds the mesh device. On first pairing it asks for a PIN — it is shown on its screen.

Both devices can be connected to the phone at the same time.

---

## App features

**Radio**
- FM, AM, SW and LW bands; manual frequency entry, ± step, seek to next station.
- Full band scan with a list of stations found.
- Volume, mute, station name (RDS), signal strength.
- Favourite stations with a name, description and **colour label**; tune in with one tap.
- **Record the broadcast** through the phone or computer microphone (keeps recording with the phone screen off), listen back, share the audio.
- **Offline speech-to-text** with Whisper: English, Spanish, Ukrainian, Russian and more, optional translation to English, timestamps. The model (fast ~60–80 MB or accurate ~190–250 MB) downloads once, then works without internet.

**Mesh (Meshtastic over LoRa)**
- Connects to the mesh device (T-Echo, T-Beam or any Meshtastic node) directly — no need for the official Meshtastic app.
- Channel chats and direct messages, "delivered" status, history stored on the phone.
- Add a channel by name and key or from a Meshtastic link; share a link to your own channel.
- People nearby: distance, battery, last seen; people with a location appear on the map.
- Notifications for new messages; SOS messages arrive separately and loudly.
- **Position beacon**: the device broadcasts your location every 5 / 15 / 30 / 60 minutes on its own.
- **📍 My location** and **🧭 Track** buttons in every channel and direct chat — both use the mesh device's own GPS. A track is thinned and sent in short parts; recipients get a track card and see it on the map.
- **Device settings**: name, role (client, router, client base, tracker…), region, LoRa preset, hop limit, GPS and beacon, power saving, screen, Bluetooth PIN, reboot and factory reset.
- **Remote management** over the air: allow your home device to manage, say, a rooftop router; admin keys are protected and changed only over a direct connection.

**SOS**
- Your coordinates in large type, in two formats, ready to read out to rescuers.
- Call 112, send an SMS with coordinates, or **send SOS over LoRa to all channels** with one tap.
- **Dead man's switch** — off until you turn it on yourself. If you don't tap "I'm OK" before the deadline (2–48 h), an SOS goes out over LoRa and by SMS to chosen contacts, and the phone raises an alarm.

**Map**
- Track recording and route back; the mesh device's track and tracks received in chats; "On the map" from a chat message; the map works offline in areas you have already viewed while online.

**Header**
- Two status pills at the top, like a phone's network and battery icons: link (Bluetooth / USB), signal bars and battery for the radio and the mesh device.
- Both devices connect in parallel; the app remembers them and reconnects by itself after a dropout, on start and when a USB cable is plugged back in.

**SOS signal**
- Morse SOS by sound, phone flash and screen, repeated until you stop it.

**Settings**
- Battery levels, interface language, in-app updates, "forget device".

**Help** — offline, in English and Russian, with a table of contents:
- **The app:** setup and how to use every feature.
- **Emergency numbers:** Spanish emergency services (112, police, Guardia Civil, fire brigade, ambulance, Protección Civil, Salvamento Marítimo, Red Cross, poison control); tap to call, add your own with a colour and description.
- **Radio school** for beginners: bands and propagation, how to talk on the radio, the phonetic alphabet, Q-codes, RST, UTC, MAYDAY / PAN-PAN, emergency and calling frequencies, what to listen to and when, mesh etiquette, what Spanish law allows without a licence, how to get an amateur licence in Spain.
- **Morse code** table and an ear trainer (Koch method).
- **Printable one-page cheat sheet** (PDF): [English](docs/cheatsheet/en.pdf) · [Russian](docs/cheatsheet/ru.pdf).

**Interface language:** English or Russian — switch any time in **Settings → Language** (no restart needed). By default the app follows the phone language.

---

## Important

- This is a hobbyist kit, not a certified emergency beacon. For trips to remote areas, also carry a certified PLB (406 MHz).
- LoRa messages are received only by Meshtastic devices (your own or the network around you). Emergency services do not monitor Meshtastic — call 112 whenever you have a signal.
