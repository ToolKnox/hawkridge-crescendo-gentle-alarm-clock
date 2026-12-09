# Crescendo Gentle Wake-Up Alarm Clock

![Crescendo alarm clock seen from the back, with the speaker grille and the knurled knob on top](images/cover.jpg)

A bedside alarm clock built to wake you gently. When the alarm goes off the melody starts quietly and gets louder step by step, so you wake up slowly instead of being jolted awake. A Seeed Studio XIAO ESP32C3 gets the time from the internet (connect it with the WPS button on your router), a 2.4 inch colour LCD shows the time, the alarm and how much sleep you have left, a light sensor dims the screen at night, and a DFPlayer Mini plays any mp3 you put on a microSD card. A single rotary knob with a push button does everything: set the alarm, snooze, and switch the alarm off with a deliberate turn-press-turn sequence so you cannot cancel it half asleep.

Remix of [crescendo-clock](https://github.com/javiser/crescendo-clock) by javiser, updated/refurbished for modern use. Print files unchanged.

## Install and build guide

Files of the original project that this guide mentions (pictures, code, drawings) are in `source/upstream/` of this repository; the print files are in `print-files/`.

This guide builds one version of the clock: the KY-040 rotary encoder with the knurled knob, and the 40x20 mm speaker on the matching rear cover. Everything else follows the original design by javiser.

### What you need

- The parts in the Bill of Material.
- The clock circuit board. Order it from the Gerber file `hardware/PCB/Gerber_PCB_Crescendo_Clock_Board_rev2.0.zip` in the GitHub repository at any PCB service (2 layers, 1.6 mm, default settings). It is a bare board: you solder every part yourself, all through-hole.
- Print files: `case.stl`, `rear_cover_new.step` (rear cover for the 40x20 mm speaker) and `knurled_button_new.step` (knob for the KY-040). Open the STEP files directly in PrusaSlicer, OrcaSlicer, Bambu Studio or Cura.
- A computer with Visual Studio Code and the PlatformIO extension.

### 1. Flash the firmware first

The firmware is written for the ESP-IDF framework (not Arduino) and builds with PlatformIO. The versions are pinned in `platformio.ini` (espressif32 6.12.0, LovyanGFX).

1. Download the repository and open the folder in VS Code with PlatformIO.
2. Set your time zone. The clock gets the time from `pool.ntp.org` and the time zone is fixed in `src/wifi_time.cpp` (line 148, currently Berlin: `CET-1CEST,M3.5.0,M10.5.0/3`). Replace it with your POSIX TZ string, for example `EST5EDT,M3.2.0,M11.1.0` (US Eastern), `CST6CDT,M3.2.0,M11.1.0` (Central), `MST7MDT,M3.2.0,M11.1.0` (Mountain) or `PST8PDT,M3.2.0,M11.1.0` (Pacific).
3. Optional settings live in the `settings` block of `src/clock_machine.hpp` (lines 42-47): `crescendo_factor` (half-seconds per volume step, default 6), `snooze_time_s` (default 300, must be a multiple of 5) and `melody_nr` (which mp3 file plays, default 1).
4. Home Assistant over MQTT is off by default. To use it, remove the `//` in front of `#define MQTT_ACTIVE` in `src/mqtt_config.hpp` and enter your broker address, user name and password there. Do not publish your own password.
5. Connect the XIAO ESP32C3 with a USB-C data cable and click Upload. With nothing else connected you should see Wi-Fi messages in the serial monitor at 115200 baud.

### 2. Print the parts

- Material: PLA. Supports are optional for the case (the original was printed without).
- Orientation: put the clock front face of the case, the outside face of the rear cover and the top face of the knob on the print bed.

### 3. Prepare the display

1. The Waveshare 2.4 inch LCD module has a large white connector on the back. You do not need it: cut its pins with flush cutters and slide the connector off.
2. Solder a 1x8 straight pin header into the module's 8 header holes, plus two single pins in the support holes at the other end. Use the bare clock board as a jig so the pins line up.

### 4. Solder the clock board

Use the silkscreen on the board. The parts and pins match the schematic `hardware/pictures/schematic.png` and the pin list in `src/clock_common.hpp`:

- XIAO ESP32C3: D0 light sensor (GPIO2), D1 encoder button (GPIO3), D2/D3 encoder A/B (GPIO4/GPIO5), D4 backlight (GPIO6), D5 display reset (GPIO7), D8 display data (GPIO8), D9 display clock (GPIO9), D10 display DC (GPIO10), D6/D7 serial to the DFPlayer (GPIO21/GPIO20).
- DFPlayer Mini: powered from 5 V, speaker on its SPK1/SPK2 pins.

Steps:

1. Solder the XIAO ESP32C3 and the DFPlayer Mini onto the board (with straight headers if they came without pins). Follow the outlines on the silkscreen and the photo `hardware/pictures/board_backside_populated.jpg`.
2. Solder a 1x5 straight header for the encoder lead and a 1x2 straight header for the speaker.
3. The two 100 nF capacitors C1/C2 on the board are not needed: the encoder module already has its own. Leave them empty.
4. Light sensor, a safer hookup: solder a 1x3 right-angle header to the ALS-PT19 breakout. The board's sensor socket is labelled 5V / Out / GND. Upstream powers the sensor from 5 V, but its output can then rise above the 3.3 V limit of the ESP32-C3 pin in very bright light. Instead, solder only the Out and GND pins into the board and connect the sensor's power pin with a short wire to the 3V3 pin of the XIAO. The firmware reads the sensor with 0 dB attenuation (`src/clock_common.hpp` line 24), so the readings in a bedroom stay the same.
5. Trim all pins on the display side flush, so the display sits flat.
6. Solder the display onto the other side of the board.

### 5. Leads for the encoder and speaker

1. Encoder: use five female-to-female jumper wires from the board's 5-pin encoder header to the KY-040: A to CLK, B to DT, SW to SW, 3.3V to +, GND to GND. Match the labels on the board and on the module.
2. Speaker: the 40x20 mm speaker usually has two solder tabs. Solder two wires to it and put female jumper ends on the other side, or cut a female-to-female jumper wire in half.

### 6. Test before closing the case

1. Prepare the microSD card: format it FAT32, make a folder named `mp3` and put your alarm sound in it as `0001.mp3`. A short file `0101.mp3` is only needed if you enable `alarm_set_confirmation_sound`.
2. Put the card into the DFPlayer, connect the encoder and speaker, plug in USB power.
3. The clock shows a red Wi-Fi symbol until it is connected. Turn the knob one click: the screen asks you to press WPS. Press the WPS button on your router; the clock connects, saves the credentials and sets the time.
4. Set an alarm one or two minutes ahead (see Using the clock) and check that it plays and gets louder.

### 7. Final assembly

1. Slide the board into the case and fix it with four M2.5 x 8 mm screws.
2. Stick the XIAO's U.FL antenna to the inside of one side wall and plug it into the XIAO.
3. Put the encoder through the hole in the top, add the washer and nut from the encoder and tighten it straight. Push the printed knob onto the shaft.
4. Fix the 40x20 mm speaker to the rear cover with two M2 x 6 mm screws and M2 nuts. The cover has an upper and a lower side: the speaker wires should leave at the lower side.
5. Connect the encoder and speaker leads, then close the rear cover with four M2 x 4 mm screws.

### Using the clock

- Turn the knob: briefly brighter screen (or the WPS prompt when not connected).
- Short press: alarm on or off. The alarm time is only shown when the alarm is on. When less than 9 hours are left, the remaining sleep time is shown too.
- Long press: set the alarm time. Turn to change hours, short press, turn to change minutes, short press to confirm. A long press cancels.
- When the alarm rings: the melody starts quietly and gets one step louder about every 3 seconds until full volume. A short press snoozes for 5 minutes, again and again.
- To switch a ringing or snoozing alarm off for the day: turn the knob one way, long press, then turn it the other way, with less than 3 seconds between the steps. Bars on the screen show your progress. Set the alarm again each evening.
- With MQTT enabled the clock sends `wecker/wake_up` when the alarm starts and `wecker/alarm_off` when it is switched off, for example to start a wake-up light.

### Troubleshooting

- Blank or white display: check that the large connector was removed and the 8-pin header is soldered on all pins; check the display orientation on the board.
- No sound: the card must be FAT32 with `mp3/0001.mp3`; check the speaker lead on SPK1/SPK2. Very short sound files play poorly on the DFPlayer.
- Wrong time: change the TZ string in `src/wifi_time.cpp` and flash again.
- Never connects: your router must support WPS push-button. Only one Wi-Fi network is stored; repeating WPS replaces it.
- Knob turns the wrong way: swap the A and B (CLK and DT) wires.
- Screen never dims: check the light sensor Out pin and the 3V3 wire.

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-crescendo-gentle-alarm-clock/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=crescendo-gentle-alarm-clock)
- [Bill of Material (PDF)](docs/Crescendo%20Gentle%20Wake-Up%20Alarm%20Clock%20%28ESP32-C3%29%20-%20remix%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/Crescendo%20Gentle%20Wake-Up%20Alarm%20Clock%20%28ESP32-C3%29%20-%20remix%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the case (STL), the rear cover for the 40x20 mm speaker (STEP) and the knurled knob for the KY-040 encoder (STEP), unchanged from the original.
- `source/upstream/` - the original crescendo-clock repository at commit `95b9399463e7f4fef2de6b1e1ba17b72ff5a76f2`: firmware under `src/` and `lib/` (PlatformIO, `platformio.ini`), fonts and symbols under `fonts/`, the case models under `hardware/3D/`, the PCB Gerbers under `hardware/PCB/`, the build pictures and schematic under `hardware/pictures/`, README files and the MIT `LICENSE`.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, the upstream file manifest with hashes, and the third-party font and icon notices.
- `images/` - cover image.

## Credits and license

Original design, files and photos: javiser, crescendo-clock - https://github.com/javiser/crescendo-clock (commit `95b9399463e7f4fef2de6b1e1ba17b72ff5a76f2`).

Licensed under the MIT License - see `LICENSE` (the upstream licence text, (c) 2022 javiser, also kept at `source/upstream/LICENSE`). The Antonio fonts in `source/upstream/fonts/` are under the SIL Open Font License 1.1 and the symbols come from Material Design Icons by Pictogrammers; both notices are in `docs/third-party-notices/`.

Changes in this repository: a new build guide and Bill of Material for one parts set (KY-040 encoder, 40x20 mm speaker), and the print files collected in `print-files/`. The firmware, PCB and model files are unchanged.
