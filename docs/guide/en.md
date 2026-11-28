# Dooms day radio — user guide

## Quick start
- Charge the radio (T-Embed) and the T-Beam over USB-C.
- Screw on the antennas. Never power the T-Beam without its 868 MHz antenna — it can damage the radio module.
- Turn both devices on.
- In the app: Radio tab → Connect, Mesh tab → Connect.
- Allow Bluetooth, location and notifications when the phone asks.

## Devices
- **Radio — LILYGO T-Embed SI4732.** FM, AM (MW), SW and LW receiver with its own battery and telescopic antenna. Shows up over Bluetooth as "RadioBP".
- **Comms — LILYGO T-Beam 868 MHz.** Meshtastic LoRa radio plus GPS. Chat and SOS over kilometres without a cellular network.
- **T-Beam power, option A:** an unprotected, flat-top, 65 mm 18650 cell (e.g. Samsung INR18650-35E) straight in the board's holder.
- **T-Beam power, option B:** protected 18650 cells in a separate power-bank box with a USB-C output, cabled to the T-Beam's USB-C port. Protected cells are longer and don't fit the board's holder.

## Header: link, signal, battery
At the top of the app (on the phone and on the computer) there are two pills — **Radio** and **Mesh**, like the network and battery icons on a phone:
- **Bluetooth icon:** green — connected; yellow — searching or connecting; red crossed out — no link. When connected by cable it shows **USB** instead.
- **Bars:** for the radio — strength of the station being received; for the mesh — signal quality of the last message from the network (by SNR). Grey bars — no data (mesh silent for more than 30 minutes).
- **Battery and percent:** the device's own charge. **USB** on the T-Beam — powered by the cable.
- Tapping a pill: on the phone — connect if not connected; on the computer — open that device's tab.

The radio and the T-Beam work **in parallel**. The app remembers them and **reconnects by itself**: after a dropout, on start and (on the computer) when the USB cable is plugged back in. "Disconnect" turns auto-connect off. Replaced a board — "More" → "Forget radio" / "Forget T-Beam".

## First-time T-Beam setup
- On a computer, open flasher.meshtastic.org in Chrome, connect the T-Beam with a USB-C cable and install the Meshtastic firmware.
- After flashing, set the region to **EU_868** (in the official Meshtastic app or the web client at client.meshtastic.org). Without a region the T-Beam won't transmit.
- On first connection from our app the phone asks for a PIN — it is shown on the T-Beam's screen.

## First-time radio setup
- The radio firmware is the firmware.bin file from the project build. Flash it over USB-C (PlatformIO or an ESP32 web flasher).
- Once powered on, the radio is found automatically on the Radio tab.

## Radio
- **Bands:** FM (64–108 MHz), MW/AM (520–1710 kHz), SW (2.3–26.1 MHz), LW (153–279 kHz).
- **Tuning:** "−" and "+" step; "Seek" jumps to the next station; or type a frequency (FM in MHz, e.g. 101.7; others in kHz).
- **Scan the band** finds every station; tap a frequency to tune, the star saves it.
- **Favourites:** name, description and colour label; tune in with one tap.
- **Signal:** higher signal and SNR mean cleaner sound. SW works best in the evening and at night, outdoors, with the antenna fully extended.
- The station name (RDS) appears if the station broadcasts it.
- In an emergency look for local stations: authorities broadcast instructions on the radio.

## Mesh (Meshtastic)
- **What it is:** text messages over LoRa radio between Meshtastic devices. Works without cellular or internet. Messages hop from device to device.
- **Who receives them:** only people with Meshtastic devices — your family with their own T-Beams or nodes of the network around you. Emergency services do not monitor Meshtastic.
- **Chats:** every channel has its own chat. "Delivered" means at least one node acknowledged the message.
- **Direct messages:** People tab → pick a person → Message.
- **Primary channel (LongFast)** is the shared public one; every Meshtastic node nearby hears you there.
- **A private family channel:** Channels → Channel by name → choose a name; leave the key empty for the default or paste your own (base64). To bring family into the same channel, tap Link and send them the link — on their side: Channels → From link.
- **Up to 8 channels** (one primary, seven secondary).
- **People:** devices nearby with distance, battery and last seen. People with a location appear on the map.
- **Position beacon:** the T-Beam broadcasts your location every 5/15/30/60 minutes on its own — even if the phone is dead. More often = more accurate but drains the battery faster.
- **Range:** from a few hundred metres in a city to tens of kilometres from high ground. Raise the T-Beam and keep the antenna vertical.

## SOS
- The SOS tab shows your coordinates in large type in two formats — ready to read out to 112.
- **Call 112** opens the dialler. 112 works without a SIM card and from a locked phone.
- **SOS over LoRa to all channels** sends your location to everyone who hears you on the mesh.
- **SMS with location** is a normal SMS and needs cellular coverage.
- Talk to 112 calmly: what happened, where you are, how many injured, your number. You can ask for English.

## Dead man's switch
- Off until you turn it on yourself.
- Turn it on, pick an interval (2–48 hours), add SMS numbers and the message text.
- Tap "I'm OK" before the deadline. If you don't, an SOS with your location goes out: over LoRa to all channels (if the T-Beam is connected) and by SMS to the chosen people; the phone raises an alarm. It repeats every hour until you check in or turn it off.

## Map and track
- "Record track" records your path (works in the background). Follow the orange line back.
- The map works offline in areas you have already opened online. Browse the area you need at several zoom levels in advance.

## Numbers
- Spanish emergency services: 112, police (091, 092), Guardia Civil (062), fire brigade (080, 085), ambulance (061), Protección Civil, Salvamento Marítimo, Red Cross, poison control.
- Add your own numbers with a name, description and colour.

## Updates
- The app checks for a new version on launch. Tap Update and confirm Install.
- Before the first update Android asks you to allow installs from this app.

## Language
- More → Language: Russian or English, no restart needed.

## Computer: Mac and Raspberry Pi 400
- Open https://mrbulatin.github.io/Dooms-day-radio-releases/app/ in Chrome (Mac) or Chromium (Pi) and click "Install app" in the address bar — it becomes a normal app and works offline.
- **USB cable connection** (most reliable, especially on the Pi): "Connect via USB" and pick the device's port.
- **Bluetooth connection:** works out of the box on the Mac. On the Pi 400 first open chrome://flags, enable "Experimental Web Platform features" and restart Chromium.
- On a computer the dead man's switch and notifications work while the app window is open.

## Troubleshooting
- **Radio not found:** is it on, nearby, is the phone's Bluetooth on? Turn the radio off and on.
- **T-Beam not found:** same checks; make sure Meshtastic is flashed and the region is EU_868.
- **Messages don't arrive:** make sure you and the other person share a channel (same name and key). Get higher.
- **No location:** go out under open sky; the first satellite fix can take a few minutes.
- **Update won't install:** allow installs from this app in Android settings.
