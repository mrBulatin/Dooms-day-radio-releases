# The app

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

The radio and the T-Beam work **in parallel**. The app remembers them and **reconnects by itself**: after a dropout, on start and (on the computer) when the USB cable is plugged back in. "Disconnect" turns auto-connect off. Replaced a board — "Settings" → "Forget radio" / "Forget T-Beam".

## First-time T-Beam setup
- On a computer, open flasher.meshtastic.org in Chrome, connect the T-Beam with a USB-C cable and install the Meshtastic firmware.
- After flashing, set the region to **EU_868** (in the official Meshtastic app or the web client at client.meshtastic.org). Without a region the T-Beam won't transmit.
- On first connection from our app the phone asks for a PIN — it is shown on the T-Beam's screen.

## First-time radio setup
- Radio firmware is the firmware.bin file from the project build. Flash it over USB-C (PlatformIO or an ESP32 web flasher).
- Once powered on, the radio is found automatically from the Radio tab.

## Radio: how to use it
- **Bands:** FM (64–108 MHz), MW/AM (520–1710 kHz), SW (2.3–26.1 MHz), LW (153–279 kHz).
- **Tuning:** "−" and "+" step; "Seek" jumps to the next station; or type a frequency (FM in MHz, e.g. 101.7; others in kHz).
- **Scan band** finds all stations; tap a frequency to play it, the star saves it.
- **Favourites:** name, description and colour tag; one tap to play.
- **Signal:** higher signal and SNR mean cleaner audio. SW is best in the evening and at night, outdoors, with the antenna fully extended.
- The station name (RDS) shows if the station sends it.
- In an emergency, look for local stations: authorities broadcast instructions. More in "Radio school" → "When and what to listen to".

## Mesh: chat and channels
- **What it is:** text messages over LoRa radio between Meshtastic devices. No cellular network or internet needed. Messages hop from device to device (up to a few hops).
- **Who receives them:** only people with Meshtastic devices — your family with T-Beams or mesh nodes around you. Rescue services don't monitor Meshtastic.
- **Chats:** each channel has its own chat. "Delivered" means at least one node acknowledged the message.
- **Direct:** People tab → pick a person → Message.
- **Primary channel (LongFast)** is the shared public one; every Meshtastic node around hears you there.
- **Your own family channel:** Channels → "Channel by name" → pick a name; leave the key empty for the default or paste your own (base64). To get your family on the same channel, tap "Link" and send it to them — on their side Channels → "From link".
- **Up to 8 channels** (one primary plus 7 secondary).
- **People:** devices around you with distance, battery and last-heard time. People with coordinates appear on the map.
- **Auto-beacon:** the T-Beam broadcasts its position every 5/15/30/60 minutes by itself — even if the phone is dead. More often means more precise but drains the battery faster.
- **Range:** from a few hundred metres in a city to tens of kilometres from high ground. Keep the T-Beam high with the antenna vertical.

## SOS
- The SOS tab shows your coordinates in large type, in two formats, ready to read out to the 112 operator.
- **Call 112** opens the dialer. 112 works without a SIM card and from a locked phone.
- **SOS over LoRa to all channels** sends a message with your coordinates to everyone who can hear you on the mesh.
- **SMS with coordinates** is a normal SMS; it needs cellular coverage.
- **SOS signal** — Morse by sound, flash and screen (see "Radio school" → "Morse code").
- Talk to 112 calmly: what happened, where you are, how many are hurt, your number. You can ask for English.

## Dead man's switch
- Off until you turn it on yourself.
- Turn it on, pick an interval (2–48 hours), add the SMS numbers and the text.
- Tap "I'm OK" before the deadline. If you don't, an SOS with your coordinates goes out: over LoRa to all channels (if the T-Beam is connected) and by SMS to the chosen people; the phone also raises an alarm. It repeats every hour until you check in or turn it off.

## Map and track
- "Record track" logs your path (works in the background). "Way back" draws an orange line.
- The map works offline only for areas you have already viewed online. Browse the area you need at several zoom levels beforehand.

## Settings, updates, language
- **Updates:** the app checks for a new version on launch. Tap Update and confirm Install. Before the first update Android asks you to allow installs from this app.
- **Language:** Settings → "Язык / Language": Russian or English, no restart needed.
- **Devices:** "Forget radio" / "Forget T-Beam" if you replaced a board.

## Computer: Mac and Raspberry Pi 400
- Open https://mrbulatin.github.io/Dooms-day-radio-releases/app/ in Chrome (Mac) or Chromium (Pi) and click "Install app" in the address bar — it then runs like a normal program and works offline.
- **USB cable connection** (most reliable, especially on the Pi): "Connect via USB" and pick the device's port.
- **Bluetooth connection:** works out of the box on a Mac. On the Pi 400, first open chrome://flags, enable "Experimental Web Platform features" and restart Chromium.
- The dead man's switch and notifications on a computer work while the app window is open.

## Troubleshooting
- **Radio not found:** is it on, nearby, is the phone's Bluetooth on? Power-cycle the radio.
- **T-Beam not found:** same checks; make sure it runs Meshtastic firmware with region EU_868.
- **Messages don't get through:** make sure you and the other person share a channel (name and key). Get higher.
- **No position:** go outside under open sky; the first satellite fix can take several minutes.
- **Update won't install:** allow installs from this app in Android settings.

# Emergency numbers

## Numbers in Spain
Tap a number to call it. You can add your own numbers with a name, description and colour.
[[numbers]]

# Radio school

## 1. Frequencies and bands
- **A radio wave** is an oscillation; **frequency** is how many per second. 1 kHz = 1,000 per second, 1 MHz = 1,000 kHz.
- **Wavelength** = 300 / frequency in MHz (in metres). That's why SW bands are called "49 metres", "31 metres" and so on.
- **LW** (long wave, about 150–280 kHz) and **MW** (medium wave, about 530–1600 kHz) carry AM broadcasts and travel far along the ground.
- **SW** (short wave, 2.3–30 MHz) reaches thousands of kilometres by bouncing off the ionosphere.
- **VHF/FM** (64–108 MHz) is local broadcasting, line of sight, 50–100 km.
- **Higher up:** aviation (118–137 MHz), marine (156–162 MHz), radio amateurs (144–146 and 430–440 MHz), PMR446 walkie-talkies (446 MHz), our mesh (868 MHz).
- **Modulation** is how the voice rides on the wave. **AM** — LW/MW/SW broadcasting and CB. **FM** — VHF broadcasting, walkie-talkies. **SSB** (LSB/USB) — voice used by amateurs and ships on SW. **CW** — telegraphy (Morse).

## 2. How waves travel: day and night
- **By day** the lower ionosphere absorbs low frequencies: MW is heard only nearby, and on SW the higher bands work (19, 16, 13 metres).
- **In the evening and at night** the absorption disappears: MW brings in stations hundreds or thousands of kilometres away, and the lower SW bands come alive (49, 41, 31 metres).
- **Sunrise and sunset** are the best times for long-distance reception on the in-between bands.
- **Solar activity** (the 11-year cycle) strongly affects SW: in peak years the higher bands are open more often.
- **Interference** comes from chargers, LED bulbs and computers. Step out onto the balcony or outside, away from electronics — reception often improves many times over.
- **Antenna:** longer and higher is better. For SW, a 5–10 m wire out of the window.

| SW band | MHz | Best time |
|---|---|---|
| 49 m | 5.9–6.2 | evening, night |
| 41 m | 7.2–7.45 | evening, night |
| 31 m | 9.4–9.9 | evening, night, morning |
| 25 m | 11.6–12.1 | day and evening |
| 19 m | 15.1–15.8 | day |
| 16 m | 17.48–17.9 | day |
| 13 m | 21.45–21.85 | day, high solar years |

## 3. What our radio receives, and what else you need
- **The T-Embed receives:** FM broadcasting, LW, MW and SW in AM mode (2.3–26.1 MHz). That means news, foreign broadcasts, bulletins.
- **It does not receive** (you need a separate radio): CB 27 MHz, PMR446, aviation, marine, amateur 2 m and 70 cm.
- **Radio amateurs on SW** (SSB) and telegraphy (CW) can't be understood in AM mode — they sound like "quacking". The SI4732 chip can do SSB; it can be added to the firmware later.
- **A walkie-talkie for home and backpack:** PMR446 — licence-free and simple, but 1–3 km range (more from a hilltop). CB 27 MHz — licence-free in Spain, longer range, channel 9 is the emergency channel.

## 4. How to talk on the radio
- **Listen first.** Don't interrupt others. Make sure the channel is free.
- **Think, then press.** Press the transmit button (PTT), wait a second, speak, release. Mic 5–10 cm from your mouth, speak a little slower than usual.
- **Calling:** "[who I call], [who I call], this is [me], over." Example: "Sveta, Sveta, this is Vitaly, over."
- **Answering:** "[caller], this is [me], reading you well, over."
- **End each transmission** with **OVER**: I'm done, go ahead. **OUT** means the conversation is finished. Never say "over and out" together.
- **Short and to the point.** One idea per transmission. Split long messages into parts.
- **Numbers** digit by digit: "forty-three" → "four, three". Spell important words with the phonetic alphabet.
- **Can't hear?** Move, get higher, hold the radio antenna up, ask "say again".
- **RADIO CHECK:** "How do you read me?" Answer: "Loud and clear / readable with noise / weak".
- **Don't say on air** anything strangers shouldn't hear: everyone can listen.

| Word | Meaning |
|---|---|
| OVER | finished, waiting for reply |
| OUT | conversation over |
| ROGER | message received |
| WILCO | understood, will comply |
| SAY AGAIN | repeat, I didn't get it |
| I SPELL | spelling the next word |
| WAIT | pause, I'll be back |
| AFFIRMATIVE | yes |
| NEGATIVE | no |
| CORRECTION | I made a mistake, correcting |
| BREAK | urgent break-in / separates parts |

## 5. Phonetic alphabet
The international (ICAO/NATO) alphabet is used worldwide to spell letters, including by rescuers, aviation and ships.

| Letter | Word | Letter | Word |
|---|---|---|---|
| A | Alfa | N | November |
| B | Bravo | O | Oscar |
| C | Charlie | P | Papa |
| D | Delta | Q | Quebec |
| E | Echo | R | Romeo |
| F | Foxtrot | S | Sierra |
| G | Golf | T | Tango |
| H | Hotel | U | Uniform |
| I | India | V | Victor |
| J | Juliett | W | Whiskey |
| K | Kilo | X | X-ray |
| L | Lima | Y | Yankee |
| M | Mike | Z | Zulu |

- **Digits:** 3 — "tree", 5 — "fife", 9 — "niner" (so they can't be confused).
- **Example:** Dental street → "Delta, Echo, November, Tango, Alfa, Lima".

## 6. Q-codes and abbreviations
Q-codes are international three-letter codes. With a question mark they ask, without one they answer.

| Code | Meaning |
|---|---|
| QTH | my location (QTH? — where are you?) |
| QRZ? | who is calling me? |
| QSL | I acknowledge receipt |
| QSO | a radio contact, conversation |
| QRM | interference from other stations |
| QRN | atmospheric noise, static |
| QSB | signal is fading |
| QRP | I'm on low power |
| QRO | increase power |
| QRS | send more slowly |
| QRT | I'm stopping transmissions |
| QRX | wait |
| QSY | changing to another frequency |
| QRV | I'm ready |

| Abbreviation | Meaning |
|---|---|
| CQ | anyone who hears (general call) |
| DE | from (CQ DE EA5XXX — all stations from EA5XXX) |
| K | over (go ahead) |
| 73 | best regards (sign-off) |
| TNX / TU | thanks |
| UR | your |
| RST | signal report |

## 7. Signal reports: RST
- **R** — readability, 1–5 (5 is perfectly readable). **S** — strength, 1–9. **T** — tone, 1–9 (Morse only).
- **"Five-nine"** (59) — loud and clear. "Five-three" — readable but weak. "Three-three" — readable with difficulty.

## 8. Time on air: UTC
- On air, time is given in **UTC** (universal time) to avoid time-zone confusion. 24-hour format: "14:30 UTC".
- **Spain:** in winter UTC = local time − 1 hour, in summer − 2 hours. 20:00 Spanish winter time is 19:00 UTC.
- SW broadcast schedules are always in UTC.

## 9. Distress: MAYDAY, PAN-PAN, SÉCURITÉ
- **MAYDAY** (×3) — threat to life, immediate help needed. **PAN-PAN** (×3) — urgent but not immediately life-threatening (injury, breakdown). **SÉCURITÉ** (×3) — safety warning (storm, line down).
- **MAYDAY format:**
- 1) "MAYDAY, MAYDAY, MAYDAY" 2) "This is [who] ×3" 3) "MAYDAY [who]" 4) **Where** — coordinates or landmarks 5) **What happened** 6) **What help is needed** 7) **How many people** 8) Other info (injuries, water, how long you can stay on the radio) 9) "Over".
- **If you hear a MAYDAY:** stay silent and write everything down (time, frequency, who, where, what). If nobody answers within a few minutes, answer and pass it to 112. If they can't hear you, repeat the call yourself as a **MAYDAY RELAY** on their behalf.
- **In distress anything goes:** anyone whose life is in danger may call for help on any frequency with any transmitter.
- **In Spanish:** "¡Socorro! ¡Emergencia!", "necesito ayuda" (I need help), "estoy en…" (I'm at…), "hay un herido" (someone is injured).
- **Without a radio — distress signals:** three of anything in a row (3 whistles, 3 flashes, 3 fires). **Alpine distress signal:** 6 signals a minute (every 10 seconds), a minute's pause, repeat; the reply is 3 signals a minute.
- **For a helicopter:** both arms up in a **Y** — "we need help"; one arm up, one down — "no help needed".

## 10. Morse code
- **Dot** — a short signal, **dash** — 3 times longer. Gap inside a letter = 1 dot, between letters = 3, between words = 7.
- **SOS** is "···−−−···" as one sign, with no gaps between the letters. Send it by sound, light (torch, flash, mirror) or knocking.
- **Learn by ear, not from the table:** remember each letter's rhythm ("di-dah" is A), not dots and dashes. The Koch method: start with 2 letters at full speed and add one each time you recognise 90%.
- **10 minutes a day** beats an hour once a week.
- A Spanish amateur licence does **not** require Morse, but it is the most reliable way to get a signal through when voice can't.

| Sign | Code | Sign | Code | Sign | Code |
|---|---|---|---|---|---|
| A | ·− | M | −− | Y | −·−− |
| B | −··· | N | −· | Z | −−·· |
| C | −·−· | O | −−− | 1 | ·−−−− |
| D | −·· | P | ·−−· | 2 | ··−−− |
| E | · | Q | −−·− | 3 | ···−− |
| F | ··−· | R | ·−· | 4 | ····− |
| G | −−· | S | ··· | 5 | ····· |
| H | ···· | T | − | 6 | −···· |
| I | ·· | U | ··− | 7 | −−··· |
| J | ·−−− | V | ···− | 8 | −−−·· |
| K | −·− | W | ·−− | 9 | −−−−· |
| L | ·−·· | X | −··− | 0 | −−−−− |

**Trainer and SOS signal:**
[[morse]]

## 11. Emergency and calling frequencies
| Where | Frequency | What it is |
|---|---|---|
| Phone | 112 | single emergency number, works without a SIM |
| CB channel 9 | 27.065 MHz AM | emergency channel in Spain, licence-free |
| CB channel 19 | 27.185 MHz | road channel (drivers) |
| PMR446 channel 8 | 446.09375 MHz | walkie-talkie calling channel |
| PMR446 channel 7, tone 7 | 446.08125 MHz, 85.4 Hz | hikers' "Canal 7-7" (not an official emergency channel) |
| Marine VHF channel 16 | 156.800 MHz | distress and calling at sea |
| Aviation | 121.5 MHz | international emergency |
| Amateur SW | 3760, 7110, 14300, 18160, 21360 kHz | IARU emergency centres of activity (±20 kHz), SSB voice |
| Amateur 2 m | 145.500 MHz FM | calling frequency |
| Meshtastic mesh | 869.525 MHz | LongFast channel, EU_868 region |

- **Agree with your family in advance** which channel and what time you listen for each other if contact is lost. A popular rule is **3-3-3**: every 3 hours, for 3 minutes, on channel 3. Make your own if you like — what matters is that everyone uses the same one.

## 12. When and what to listen to
- **In an emergency, start with FM.** Local and national stations relay instructions from the authorities. News is usually at the top of every hour.
- **RNE no longer broadcasts on MW** — Radio Nacional switched off its medium-wave network on 30 December 2025. Find RNE and regional stations on FM. Some private MW stations remain.
- **At night — MW and SW:** distant stations, including from other countries, if local ones are silent.
- **SW broadcasts in Spanish and other languages:** schedules change twice a year (end of March and end of October). Current ones are on short-wave.info and in the EiBi database (eibispace.de). Times are in UTC.
- **Right after an outage** scan FM and MW and save everything you hear to favourites, noting the time.
- **Keep a log:** date, UTC time, frequency, station, quality (RST). It's practice and a map of what can be heard at your home.

## 13. Mesh etiquette
- **LongFast is everyone's shared channel.** Keep messages short and don't chat at length — airtime is limited (in Europe a device may transmit no more than 10% of the time).
- **For your own people use your own channel** or direct messages.
- **Don't beacon** more often than needed: every 15–30 minutes is usually enough.
- **Tests** ("radio check") go on your own channel, not the shared one.
- **SOS on the mesh:** "SOS + what happened + where (coordinates) + how many people". The app fills in the coordinates for you.
- **Keep relaying on** if your T-Beam sits high up (in a window): you're helping the network around you.

## 14. Spanish law: what you can do without a licence
- **Listening to broadcasts** (FM, MW, SW) — all fine.
- **Other people's conversations** not meant for the public — hearing them isn't forbidden, but you may not pass them on or use them (secrecy of communications).
- **Licence-free transmitting:** **PMR446** walkie-talkies (up to 0.5 W, fixed antenna), **CB 27 MHz** (licence-free since 2014, certified radio), **Meshtastic 868 MHz** (within the power limit and 10% airtime).
- **Licence required:** amateur bands (SW, 2 m, 70 cm), marine and aviation.
- **Exception — distress:** when life is at risk you may call for help on any frequency.

## 15. Getting an amateur licence in Spain
A licence lets you transmit on SW and talk to other countries, and join **REMER**, the network of volunteer radio amateurs supporting Protección Civil.
- **Who can apply:** from age 14 (under 18 with parental consent), with a DNI or NIE. No Morse or experience needed.
- **The exam** is a two-part test: **technical** (electricity, antennas, propagation) and **regulations** (rules, bands, call signs). According to the EA5URA club it has 30 questions, 15 per part, and you need 50% in each; check the pass mark in the exam announcement.
- **Exam fee:** about €24, paid with **form 790**. Apply on the Ministry for Digital Transformation's online portal (sede electrónica, "Exámenes de radioaficionado"). Exams are held in various provinces; associations such as URE also run delegated sessions.
- **After passing** you get a HAREC certificate (valid across Europe). Then apply for the **authorisation and call sign**, like EA5XXX: a one-off fee of about €120 (reduced over 65); the call sign arrives in 1–4 weeks.
- **Preparation:** 2–4 weeks. Free practice tests at radioclubquijotes.org. Local help: **Unión de Radioaficionados de Alicante (EA5URA)**, ea5ura.org; national **URE**, ure.es.

## 16. Training plan
- **Week 1:** phonetic alphabet (spell number plates on the street), calling procedure, Q-codes.
- **Week 2:** 15 minutes of SW every evening: find 3 stations and log them with UTC time.
- **Every day:** 10 minutes of Morse in the trainer.
- **Once a week:** a "radio check" with the family — same time each week, on PMR and on the mesh.
- **Once a month:** a drill — switch off internet and mobile data for an hour and live by radio only.

# Cheat sheet

## Printable cheat sheet
One page: phonetic alphabet, Q-codes, Morse, emergency frequencies, MAYDAY format. Print it and keep it in the backpack and with the radio.
[[cheatsheet]]
