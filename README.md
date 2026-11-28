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
| **LILYGO T-Embed SI4732** | Radio receiver: FM 64–108 MHz, AM 520–1710 kHz, SW 2.3–26.1 MHz, LW 153–279 kHz, RDS. Built-in 900 mAh battery, SMA connector, telescopic antenna | ~€40–55 |
| **LILYGO T-Beam, 868 MHz** (version with soldered OLED) | Meshtastic LoRa radio + GPS. Chat, SOS and location over kilometres, no cellular network needed | ~€35–55 |
| **18650 cell for the T-Beam** — Samsung INR18650-35E | Powers the T-Beam. Must be **unprotected, flat top, 65 mm long**: "protected" and "button top" cells are longer and don't fit the holder. The board handles charging and protection itself | ~€4–9 |

868 MHz is the LoRa band for Europe (licence-free). In other regions, get the T-Beam for your local band.

No soldering required: both boards are ready-made.

### Battery options for the T-Beam

**Option A — cell inside the T-Beam (default).** One Samsung INR18650-35E (or another genuine **unprotected, flat top, 65 mm** 18650) goes straight into the T-Beam holder. Most compact build. The T-Beam's own power chip handles charging and protection.

**Option B — protected cells in an external USB power box.** If you prefer protected 18650 cells (button top, ~67–70 mm), they won't fit the T-Beam holder. Instead:

| Item | Notes |
|---|---|
| 18650 power-bank case with **USB-C output** (1, 2 or 4 cells) | Choose one that explicitly fits **protected / button-top** cells (≥70 mm slots) |
| Protected 18650 cells from a known brand | Buy from a battery specialist shop; avoid "9900 mAh" no-name cells |
| Short USB-C ↔ USB-C (or USB-A ↔ USB-C) cable | Powers the T-Beam through its USB-C port |

Leave the T-Beam holder empty (or keep an unprotected cell there as a backup — the box will then charge it). Bigger and heavier than option A, but uses cells you can swap and charge separately, and a 2–4 cell box lasts several times longer. The radio (T-Embed) keeps its own built-in battery in both options and can also be powered from the same box.

---

## How to connect

1. **Radio (T-Embed SI4732)**
   - Connect it to a computer via USB-C and flash the radio firmware (`firmware.bin`).
   - Screw the antenna onto the SMA connector.
   - Once powered on, the radio shows up over Bluetooth as **`RadioBP`**.
2. **T-Beam**
   - Insert the 18650 cell (match the + marking on the holder) and screw on the 868 MHz antenna. **Never power the T-Beam without an antenna** — it can damage the radio module.
   - Flash the standard Meshtastic firmware with the official web flasher at flasher.meshtastic.org (Chrome + USB cable).
   - Set the region to **EU_868**.
3. **Phone**
   - Install the APK from Releases (Android 8+). Android will ask you to allow installs from this source.
   - Allow Bluetooth, location and notifications.
   - **Radio → Connect** finds the radio. **Mesh → Connect** finds the T-Beam. On first pairing the T-Beam may ask for a PIN — it is shown on its screen.

Both devices can be connected to the phone at the same time.

---

## App features

**Radio**
- FM, AM, SW and LW bands; manual frequency entry, ± step, seek to next station.
- Full band scan with a list of stations found.
- Volume, mute, station name (RDS), signal strength.
- Favourite stations with a name, description and **colour label**; tune in with one tap.

**Mesh (Meshtastic over LoRa)**
- Connects to the T-Beam directly — no need for the official Meshtastic app.
- Channel chats and direct messages, "delivered" status, history stored on the phone.
- Add a channel by name and key or from a Meshtastic link; share a link to your own channel.
- People nearby: distance, battery, last seen; people with a location appear on the map.
- Notifications for new messages; SOS messages arrive separately and loudly.
- **Position beacon**: the T-Beam broadcasts your location every 5 / 15 / 30 / 60 minutes on its own.

**SOS**
- Your coordinates in large type, in two formats, ready to read out to rescuers.
- Call 112, send an SMS with coordinates, or **send SOS over LoRa to all channels** with one tap.
- **Dead man's switch** — off until you turn it on yourself. If you don't tap "I'm OK" before the deadline (2–48 h), an SOS goes out over LoRa and by SMS to chosen contacts, and the phone raises an alarm.

**Map**
- Track recording and route back; the map works offline in areas you have already viewed while online.

**Header**
- Two status pills at the top, like a phone's network and battery icons: link (Bluetooth / USB), signal bars and battery for the radio and the T-Beam.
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
