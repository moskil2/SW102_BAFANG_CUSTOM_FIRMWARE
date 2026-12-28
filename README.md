# SW102 Modded Firmware for Bafang Controllers

Custom firmware for the Bafang SW102 display, built for genuine Bafang mid-drive motors. A complete rewrite of the display's firmware - live telemetry, full assist control, lights, and a redesigned cockpit and menu, all running natively on your existing hardware. The display firmware already includes the Bluetooth connection to the **EggSPEED** Android app ([GitHub](https://github.com/moskil2/EggSPEED), [Google Play](https://play.google.com/store/apps/details?id=app.spotrobotics.eggspeed)): live data, assist level, light, Normal/Sport and controller programming from the phone.

<a href="https://www.youtube.com/watch?v=YrcN-K4wGN4"><img src="screenshots/video_demo.jpg" alt="Watch the demo video"><br>▶️ Watch demo video</a>

| <img src="screenshots/boot.jpg" height="300" alt="Boot screen"> | <img src="screenshots/cockpit_a.jpg" height="300" alt="Main cockpit screen"> | <img src="screenshots/cockpit_big.jpg" height="300" alt="Cockpit, large speed"> | <img src="screenshots/data_screen.jpg" height="300" alt="Data screen"> |
|:---:|:---:|:---:|:---:|
| Boot screen | Cockpit (layout 1) | Cockpit (layout 2) | Data screen (layout 3) |

| <img src="screenshots/cockpit_pas_b.jpg" height="300" alt="Cockpit, PAS Type B"> | <img src="screenshots/rotated.jpg" height="300" alt="Screen rotated 180 degrees"> | <img src="screenshots/menu_top.jpg" height="300" alt="Menu, top level"> | <img src="screenshots/pas_programming.jpg" height="300" alt="Assist Level Programming"> |
|:---:|:---:|:---:|:---:|
| PAS Type B | Rotated 180 degrees | Menu (top level) | Assist Level Programming |

<img src="screenshots/buttons.png" width="100%" alt="SW102 buttons: what each button does">

## Cockpit at a glance

<img src="screenshots/cockpit_overview.png" width="100%" alt="SW102 cockpit with every indicator explained">

**User manual (PDF):** [SW102_Manual.pdf](SW102_Manual.pdf) - every screen of the display with what each value means and how each setting works, plus calibration guides and the error code list. It describes firmware 0.2.4; later changes are listed in the Changelog below.

**SW102 + EggSPEED: how to connect** (short video):

<a href="https://www.youtube.com/watch?v=5AYkMf7aeTs"><img src="screenshots/video_eggspeed_connect.jpg" alt="Watch the SW102 + EggSPEED connection video"><br>▶️ Watch video: connecting SW102 to EggSPEED</a>

## Connecting to EggSPEED

- Needed: SW102_BAF firmware 0.2.8 or newer on the display and EggSPEED 0.7.8 or newer on the phone ([Google Play](https://play.google.com/store/apps/details?id=app.spotrobotics.eggspeed)).
- In EggSPEED open Settings > Connection type, choose **SW102_BT**, tap **"Search for SW102"** and pick the display from the list (it shows up as "SW102"). No pairing or PIN needed. The display can be found for 3 minutes after it is switched on.
- Then tap Connect. The phone shows live data and can change the assist level, light and Normal/Sport (STREET/RACE with OEM).
- Controller settings are read and written from the phone through the display; the display shows "PHONE PROGRAMMING" (and "SAVING DATA" while saving).
- With SW102_BAF 0.3.2 or newer and EggSPEED 0.8.4 or newer the app shows ODO, TRIP, Wh/km, range and average speed as calculated by the display, and can import the trips saved in Trip History (up to 50 with SW102_BAF 0.3.8 and EggSPEED 0.8.8 or newer, otherwise the 10 newest).
- The controller type (OEM / BBS-FW) is taken from the display's "Controller" menu setting. STREET/RACE tables are set in the display's menu; the app shows them read-only.

## Compatibility

Uses the standard Bafang UART display protocol - the same protocol the stock display uses across this whole controller family:

- BBS01 / BBS01B
- BBS02 / BBS02B
- BBSHD
- M400
- M420
- M620 / G510 Ultra

Tested on real hardware with a BBSHD controller.

Controllers running the open source BBS-FW firmware are supported too: select "Controller: BBS-FW" in the menu.

**With BBS-FW, holding UP + DOWN together for 3 seconds works like pressing the "SPORT" button: it switches between Standard and Sport. This works only if "Operation Mode Toggle" is set to "Sport Button" in the BBS-FW configuration tool.**

## Programming the controller from the display

This firmware lets you program the motor controller directly from the display. No laptop, cable or app is needed. Open the menu (hold M) and choose **"Bafang Assist Level Programming"**. First select your controller type in the menu: **"Controller: OEM"** or **"Controller: BBS-FW"**.

<img src="screenshots/pas_programming.jpg" height="300" alt="Assist Level Programming on the display">

### OEM (original Bafang firmware)

- For each assist level PAS 0-9: **CURRENT** (current limit, in %) and **SPEED** (speed limit, in %)
- **STREET/RACE**: a second, independent table (RACE) kept on the display. Turn it on with the "STREET/RACE" row (USE RACE). On the cockpit, hold UP + DOWN for 3 seconds to load STREET or RACE onto the controller
- **Classic NORMAL/SPORT**: switches between two ranges of the controller's own assist levels, so nothing is written to the controller - also for controllers that cannot be programmed from the display. Turn it on in the SERVICE menu and hold UP + DOWN for 3 seconds on the cockpit to switch. It cannot be used together with STREET/RACE (USE RACE) or PAS Number

| Level on the display | 0 | 1 | 2 | 3 | 4 | 5 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| 3 PAS, NORMAL | 0 | 1 | 2 | 3 | | |
| 3 PAS, SPORT | 0 | 4 | 5 | 6 | | |
| 5 PAS, NORMAL | - | 0 | 1 | 2 | 3 | 4 |
| 5 PAS, SPORT | - | 5 | 6 | 7 | 8 | 9 |

The table shows the controller level used for each level on the display. With 5 PAS there is no PAS 0 on the display.

### BBS-FW (open source firmware)

- Two tables, **STANDARD** and **SPORT**, each with PAS 0-9: **CURRENT**, **CADENCE** and **SPEED** (in %)
- Only these values are changed. All other BBS-FW settings stay as they are. To change them, use the **EggSPEED** Android app ([Google Play](https://play.google.com/store/apps/details?id=app.spotrobotics.eggspeed)), which supports BBS-FW
- New values work at once, no restart needed
- **Holding UP + DOWN for 3 seconds works like the "SPORT" button** (set "Operation Mode Toggle" to "Sport Button" in BBS-FW)

### How to use it

1. The display reads the controller when you open the screen. READ reads it again.
2. UP/DOWN moves between rows. Press M on a value to edit it: UP/DOWN changes it (hold for faster change), M or PWR ends editing.
3. Go to SAVE and press M. The display writes the values to the controller and shows "Saved!" when the controller confirms.
4. PWR goes back without saving.

## Cockpit (main screen)

- Top bar: battery voltage (left) and battery percentage (right); with STREET/RACE turned on, the active profile ("S" or "R") in between; with Classic NORMAL/SPORT the active mode ("N" or "S")
- Speed: large digits with one decimal, unit label (km/h or mph)
- Power: motor power in watts, or battery current in amps with one decimal (menu Cockpit -> "Power unit")
- Assist level: two selectable layouts (Type A/B, see Menu below) - a centered number with a 10-segment bar-graph indicator, or the number to one side with the level shown as a row of arrows; status icons (headlight, Bluetooth connection, brake) either way, replaced by an animated walk-assist icon while walk assist is held
- Trip distance (with one decimal), Odometer, and estimated Range rows
- Average / current energy consumption row (Wh/km or Wh/mile)
- Optional separator lines between rows (toggle in menu)
- Three cockpit layouts, cycled with a short press of M: the standard layout above, a second one that merges the speed and power rows into one large whole-number speed readout, and a third "data screen" listing trip distance, average and top speed, total and moving time, maximum current and power, average consumption (Wh/km) and energy used (Wh). All of these values are remembered across power-off, like TRIP, and cleared only by "Trip reset" (consumption is the average over the trip: energy used divided by trip distance)
- Controls: UP/DOWN short press = assist level up/down; UP long press = toggle headlight; DOWN long press (hold) = walk assist; M short press = cycle cockpit layout; M long press = open menu; UP + DOWN held together for 3 seconds = switch STREET/RACE (when turned on) or NORMAL/SPORT (when Classic NORMAL/SPORT is on); with Controller = BBS-FW it switches Standard/Sport instead (the BBS-FW "Sport Button")

## Menu

- Unit switch (km/h / mph)
- Wheel size selection (29" by default)
- Speed limit (stored on the display, not sent to the controller yet)
- Auto power off timer
- Current calibration (adjustable display multiplier)
- Voltage calibration (adjustable display multiplier)
- ODO (manually set or correct the odometer)
- Battery submenu: pack capacity (Wh, 700 by default) and battery percentage mode: Standard (shows the controller's own reported percentage as-is) or Precise (computes percentage locally from the display's accurately-measured voltage and user-entered max/min battery voltage, smoothed to avoid jumps under load) - for controllers whose own percentage reporting runs low
- Brightness submenu: manual or automatic mode; in manual mode an adjustable level with live preview (the level entry is only listed in manual mode)
- Cockpit submenu: toggle separators, toggle the assist-level indicator ("PAS Bars"), choose the assist-level layout ("PAS Type": Type A/B, Type B by default), choose the number of assist levels ("PAS Number": 3, 5 or 9), show the new assist level full screen after a change on layouts 1 and 2 ("PAS Popup" submenu: YES / NO, YES by default, and PAS Popup Time 0.25-2 seconds, 1.5 by default; the data screen always shows it), toggle a negative/cut-out style for the assist-level digit ("PAS Negativ"), turn the whole display upside down ("Rotate Screen 180deg" - UP/DOWN are swapped to match; remembered after power-off), choose what the power row shows ("Power unit": W for watts or A for amps), smooth the power or current value shown on the cockpit ("Smooth Power At Display": YES / NO, NO by default)
- Screen test (fills the display white for a dead-pixel check)
- Controller: OEM (default) or BBS-FW - picks how Assist Level Programming talks to the controller and what UP + DOWN does on the cockpit
- Bafang Assist Level Programming: program the controller's assist levels, see "Programming the controller from the display" above
- Info submenu: firmware version, hardware, developer credit, website, selected controller (with the BBS-FW version)
- Trip reset (asks "Save TRIP and start new one", YES / NO) and Factory reset
- Statistics (read-only): ODO, average speed, average efficiency, energy used, run time, maximum power and maximum current over the display's lifetime
- Trip History: the last 50 trips saved by "Trip reset", newest first, with their riding time. Opens a trip with the same values as the data screen, plus trip number, battery % at start and end, min and max voltage, used Ah, average current and range at the end, and a single trip can be deleted from there. EggSPEED 0.8.4 or newer can import the saved trips (all 50 from EggSPEED 0.8.8)
- Active Errors: the controller's current error code with a short description, or "No Errors"
- Logbook: why the display switched itself off (AUTO OFF with the set time, or a firmware fault), with the ODO and the time since switch-on; "Clear" deletes the entries, "Events" shows them
- SERVICE: one 4-digit password for SERVICE Open Password (password needed to open SERVICE), Power ON Password (password asked at switch-on), Assist Prog. Password (password needed for Bafang Assist Level Programming), Hide Assist Prog. (hides the programming item) and Set Password. Also Classic NORMAL/SPORT (OFF, 3 PAS or 5 PAS, see "Programming the controller from the display" above) and Power ON in STREET/NORMAL (the display always starts in STREET or NORMAL). All OFF by default

## Installing (ST-Link)

The simple, end-user version of the flashing procedure - tested on real hardware. No build tools needed if you're using a pre-built `.hex` release file.

### What you need

- An **ST-Link V2 programmer** (a cheap clone is fine, ~$5) - e.g. [search on Amazon](https://www.amazon.com/s?k=ST-Link+V2+programmer)
- A Windows PC
- **OpenOCD** - download [`xpack-openocd-0.12.0-7-win32-x64.zip`](https://github.com/xpack-dev-tools/openocd-xpack/releases/download/v0.12.0-7/xpack-openocd-0.12.0-7-win32-x64.zip) and unzip it to `C:\OpenOCD`. The zip contains its own folder, so OpenOCD ends up in `C:\OpenOCD\xpack-openocd-0.12.0-7\bin`
- The **ST-Link driver** (see step 1 below)
- The firmware `.hex` file: `SW102_BAF_0.3.8.hex` from the [latest release](https://github.com/moskil2/SW102_BAFANG_CUSTOM_FIRMWARE/releases/latest) - download it, create the folder `C:\SW102` and move the downloaded `.hex` there

This single `.hex` file is a complete, ready-to-flash image - it already contains the bootloader, the Nordic SoftDevice (BLE stack), and the application, merged together at build time. You don't need to download anything else from any other repository.

### 1. Install the ST-Link driver

Plugging the ST-Link into USB alone is not enough - Windows needs the driver, or OpenOCD will fail with `Error: open failed`.

1. Download **[STSW-LINK009](https://www.st.com/en/development-tools/stsw-link009.html)** from ST's website (ST asks you to log in or enter an e-mail address before downloading) and unzip the downloaded file (e.g. into your Downloads folder).
2. Open the unzipped folder, find `stlink_winusb_install.bat`, right-click it, and choose **"Run as administrator"** from the menu.
3. Unplug and replug the ST-Link.

<img src="screenshots/stlink.jpg" width="300" alt="ST-Link V2 dongle with pinout labels and connected wires">

### 2. Open the case and connect the SWD pins

Open the SW102 display to expose the 4 programming pads: **GND, CLK (SWCLK), DIO (SWDIO), 3V3**.

<table>
<tr>
<td>

| SW102 pad | ST-Link V2 |
|---|---|
| GND | GND |
| 3V3 | 3.3V |
| CLK | SWCLK |
| DIO | SWDIO |

</td>
<td>

<img src="screenshots/PCB.jpeg" width="256" alt="SW102 main board with SWD pads labeled (3V3, DIO, CLK, GND)">

</td>
</tr>
</table>

#### HOW TO CONNECT

<img src="screenshots/stlink_connect.png" width="100%" alt="ST-Link V2 wiring to the SW102 pads: SWDIO to DIO, GND to GND, SWCLK to CLK, 3.3V to 3V">

You can power the display straight from the ST-Link's 3.3V pin for flashing - no battery or controller cable needed.

#### HOW TO OPEN SW102

The most reliable way to reach the four pads is to gently drill four small holes, side by side, with a 3mm bit, then solder onto the pads as shown below.

I don't recommend opening the button panel by force instead - it's glued firmly, and forcing it open usually damages the case enough that it can no longer be glued back together to keep it waterproof. Sealing the drilled holes afterward with a dab of silicone, on the other hand, is easy.

The blue tape in the photos is just there so the drill doesn't accidentally scratch the display.

<table>
<tr>
<td align="center"><img src="screenshots/open_1a.jpg" height="140"></td>
<td align="center"><img src="screenshots/open_1b.jpg" height="140"></td>
<td align="center"><img src="screenshots/open_2.jpg" height="140"></td>
<td align="center"><img src="screenshots/open_3.jpg" height="140"></td>
</tr>
<tr>
<td align="center"><img src="screenshots/open_4.jpg" height="140"></td>
<td align="center"><img src="screenshots/open_5.jpg" height="140"></td>
<td align="center"><img src="screenshots/open_6.jpg" height="140"></td>
</tr>
</table>

### 3. Flash the firmware

1. Open a Command Prompt: press **Win+R**, type `cmd`, press Enter.
2. Go into OpenOCD's `bin` folder (if you unzipped it somewhere else than `C:\OpenOCD`, adjust the path):
   ```
   cd C:\OpenOCD\xpack-openocd-0.12.0-7\bin
   ```
3. Run the erase command (paste it exactly, then press Enter):
   ```
   openocd.exe -f interface/stlink.cfg -f target/nordic/nrf51.cfg -c "init; reset init; nrf51 mass_erase; shutdown"
   ```
4. Run the write-and-verify command (paste it exactly, then press Enter). If you saved the `.hex` somewhere other than `C:\SW102`, change the path, and write it with `/`, not `\` (OpenOCD drops `\`, so `C:\SW102\...` would not be found):
   ```
   openocd.exe -f interface/stlink.cfg -f target/nordic/nrf51.cfg -c "init; reset init; flash write_image C:/SW102/SW102_BAF_0.3.8.hex; verify_image C:/SW102/SW102_BAF_0.3.8.hex; reset halt; resume; shutdown"
   ```

These must be two separate commands, run one after the other - see Troubleshooting below for why. If `verify_image` reports no errors, the flash succeeded.

### 4. Check it worked

Disconnect the ST-Link, connect normal power (battery or the controller cable), and press and hold the power button. You should see the boot screen with the firmware name and version.

### Troubleshooting

- **`Error: open failed`** - the ST-Link driver isn't installed, or the cable/USB connection is loose. Recheck step 1, unplug/replug.
- **`Error: init mode failed` / no target detected** - almost always a bad physical connection on the CLK/DIO pads. Double-check the wires are making solid contact.
- **Why two separate commands?** - Running erase and write in the same OpenOCD session fails with `error writing to flash`. The chip needs a reset in between, which is why the erase and the write-and-verify are two separate commands rather than one long one.

## Updating (Bluetooth)

Once the bootloader is installed (first flash via ST-Link), later firmware updates can be done wirelessly - no need to open the case again.

<a href="https://www.youtube.com/watch?v=GyanRPCOuG8"><img src="screenshots/video_bt_update.jpg" alt="Watch the Bluetooth update video"><br>▶️ Watch video: Bluetooth update</a>

### What you need

- The **nRF Connect** app by Nordic Semiconductor: [Android (Google Play)](https://play.google.com/store/apps/details?id=no.nordicsemi.android.mcp), [iOS (App Store)](https://apps.apple.com/app/nrf-connect-for-mobile/id1054362403)
- The firmware update package: `SW102_BAF_FW_0.3.8.zip` from the [latest release](https://github.com/moskil2/SW102_BAFANG_CUSTOM_FIRMWARE/releases/latest) - open the link on your phone and download it there

### Before updating

If you use STREET/RACE, switch to STREET first. A Bluetooth update is meant to keep the saved settings, but a full ST-Link flash erases them. If RACE were active at that point, the controller would keep the RACE table and the STREET table, stored only on the display, would be lost. With STREET active nothing important can be lost: at worst the RACE table, which starts again as a copy of STREET when you turn USE RACE back on.

### Steps

1. With the display powered on, hold **M + PWR together for at least 8 seconds**, until the screen goes dark - this confirms it's now in bootloader DFU mode.
2. Open **nRF Connect** on your phone, scan for Bluetooth devices, and connect to **"SW102_DFU"**.
3. Start a DFU update in the app and select the `.zip` file (don't unzip it first).
4. Wait for the upload to finish.
5. Power-cycle the display and turn it back on normally.

### Troubleshooting

- **Boots back into DFU mode instead of the app** - hold the power button longer (up to 10 seconds) on the first boot after an update; this is a known quirk of the bootloader.
- **The display does not respond and M + PWR does nothing** - the bootloader can still be reached: cut the display's power for about 10 seconds (switch the battery off or unplug the display), restore power, then press and hold **M**, press **PWR** and keep holding both until **"SW102_DFU"** shows up in nRF Connect. Then install the update as described above.

## Preview (simulation)

<table>
<tr>
<td>

<img src="font_speed_work/cockpit_simulation_natural.png" alt="SW102 cockpit simulation - speed, power, assist level, trip/odo/range" height="400">

</td>
<td>

<img src="screenshots/emulator.png" alt="SW102 emu-rs terminal emulator running the real firmware" height="400">

</td>
</tr>
</table>

Pixel-accurate cockpit layout simulation using the
hand-drawn fonts, used to iterate on the UI before touching C code.

## Status

Firmware tested on real hardware (flashed via SWD/OpenOCD and an ST-Link V2). Current version `SW102_BAF_0.3.8`. Working on hardware: Bafang UART protocol (telemetry, lights, assist), current and voltage calibration, trip/odo with reset, km/h<->mph unit switch, cockpit layouts and data screen, power unit W/A, Assist Level Programming, STREET/RACE profiles, Classic NORMAL/SPORT, menu with a marker icon instead of highlight, boot screen with version number. Versioning convention: `SW102_BAF_X.Y.Z`, each version flashed to hardware is saved as its own `.hex` file (never overwritten). Builds cleanly on both toolchains (ARM and emulator). Details and history in `CHANGELOG.md`.

## License and provenance

© 2026 Tomasz Pieczara. All rights reserved. See `LICENSE`. The source code is not published.

The full `.hex` file also contains third-party components (bootloader, Nordic SoftDevice), see `THIRD-PARTY.md`.

**Fonts.** All fonts in this firmware were hand-drawn by Tomasz Pieczara. © Tomasz Pieczara, all rights reserved.

## Resources

Current build (v0.3.8) flash/RAM usage on the nRF51822:

| Resource | Budget | Used | Free |
|---|---|---|---|
| Flash (application region) | 121,856 B (119.0 KB) | 82,572 B (80.6 KB) | 39,284 B (38.4 KB, 32.2%) |
| RAM (after SoftDevice reservation) | 21,504 B (21.0 KB) | 7,080 B (6.9 KB) | 14,424 B (14.1 KB, 67.1%) |

RAM figure is static `.data`+`.bss` only - runtime stack/heap live in the same free space, not counted separately.

Source code size (firmware application C files and headers, without the Nordic SDK, its configuration and font bitmaps):

| Version | Lines | Files |
|---|---|---|
| v0.3.8 | about 12,700 | 78 |
| v0.3.6 | about 12,300 | 78 |
| v0.3.5 | about 11,900 | 78 |
| v0.3.3 | about 11,200 | 75 |
| v0.3.1 | about 10,700 | 73 |
| v0.2.4 | about 9,300 | 67 |
| v0.2.0 (last version built on the fork code) | about 14,000 | 71 |

## Road Map

| # | Feature | Progress |
|:-:|---|---|
| 1 | Sync of TRIP and Trip History from SW102 to EggSPEED | `██████████` 100% |
| 2 | PIN code: lock access to the programming section on the display;<br>PIN to switch on the display (protects the bike from unauthorized use) - done as the SERVICE menu with a password (0.3.4) | `██████████` 100% |
| 3 | Choice of the number of PAS levels in SW102 | `██████████` 100% |

![SW102 settings menu tree (0.3.8)](screenshots/menu_tree.png)

## Changelog

Version history for the `SW102_BAF_X.Y.Z` firmware.

### 0.3.8 (2026-12-28)

- Trip History now keeps the last 50 trips (previously 10). Trips already saved on the display are kept.
- EggSPEED 0.8.8 or newer can import all 50 trips; older app versions import the 10 newest.
- Updating to 0.3.8 clears the password and the password settings in SERVICE (all OFF), like every firmware update.
- After updating to 0.3.8, going back to an older version over Bluetooth is not possible (ST-Link only).

### 0.3.7 (2026-12-28)

- New "Smooth Power At Display" setting in the Cockpit menu (below Power unit, NO by default): the power or current value on the cockpit changes in smaller steps. Only the number on the display is smoothed; trip data, statistics and the values sent to EggSPEED are not changed.
- With Classic NORMAL/SPORT, EggSPEED 0.8.7 or newer shows only the PAS levels of the active mode (0-3 or 1-5).

### 0.3.6 (2026-12-19)

- New "Classic NORMAL/SPORT" setting in the SERVICE menu (OFF by default, OEM controllers only): switches between two ranges of the controller's assist levels, without reprogramming the controller. Hold UP + DOWN for 3 seconds to switch; N or S on the cockpit shows the active mode.
  - 3 PAS: NORMAL uses levels 0, 1, 2, 3 and SPORT uses 0, 4, 5, 6.
  - 5 PAS: the display shows 1-5. NORMAL uses levels 0, 1, 2, 3, 4 and SPORT uses 5, 6, 7, 8, 9. There is no PAS 0 in this mode.
  - NORMAL/SPORT cannot be used together with USE RACE or PAS Number.
- New "Power ON in STREET/NORMAL" setting in the SERVICE menu (OFF by default): the display always starts in STREET or NORMAL.
- PAS Popup is now a submenu: PAS Popup YES / NO and PAS Popup Time 0.25, 0.5, 1, 1.5 or 2 seconds. The default is now YES, 1.5 s; the update switches it on once.
- Trip reset now asks "Save TRIP and start new one" with YES / NO.
- Factory reset now clears all values of the current trip.
- The light setting is kept after a break in communication with the controller.
- Speed readings above 100 km/h and current readings above 100 A are ignored.
- New default settings: Wheel 29", PAS Type B, Capacity 700 Wh. Settings already saved on the display are kept. If you never changed anything in the menu, check the Wheel setting after the update.
- Updating to 0.3.6 clears the password and the password settings in SERVICE (all OFF), like every firmware update.
- After updating to 0.3.6, going back to an older version over Bluetooth is not possible (ST-Link only).

### 0.3.5 (2026-12-16)

- PAS Type A (bar-graph) with 3 or 5 levels: the segments of one level are joined into one block. 3 levels: segments 1-2, 3-5, 6-9; 5 levels: 1, 2-3, 4-5, 6-7, 8-9. A lit level is a solid block, a level not lit is one outline. 9 levels unchanged.
- Set Password: M on SAVE now asks "SAVE PASSWORD?" with the entered number and YES / NO, NO selected first. YES saves the password. NO goes back to the first digit and keeps the digits, so they can be corrected. PWR leaves without saving.
- SERVICE menu items renamed: "Service Password" to "SERVICE Open Password", "Assist LVL Password" to "Assist Prog. Password", "Hide Assist LVL" to "Hide Assist Prog.". What they do is unchanged.
- Updating to 0.3.5 clears the password and the SERVICE settings (all OFF), like every firmware update.
- After updating to 0.3.5, going back to an older version over Bluetooth is not possible (ST-Link only).

### 0.3.4 (2026-12-15)

- New "PAS Number" setting in the Cockpit menu (below PAS Type): 3, 5 or 9 assist levels, 9 by default. You switch through 0-3, 0-5 or 0-9 and the display sends the matching controller level: with 5 levels 0, 1, 3, 5, 7, 9, with 3 levels 0, 1, 5, 9. Changing the setting sets the assist level to 0.
- PAS Type B (arrows) with 3 or 5 levels: the arrow row is split into 3 or 5 equal sections.
- EggSPEED shows the level number of the display (for example 0-3 with 3 levels); a higher level chosen in the app is set to the highest one available.
- New "SERVICE" menu (above Factory reset) with one 4-digit password for all its functions, all OFF by default:
  - Service Password: the password is needed to open the SERVICE menu.
  - Power ON Password: the password is asked when the display is switched on. Until it is entered, assist stays at 0 and walk assist is off.
  - Assist LVL Password: the password is needed to open Bafang Assist Level Programming.
  - Hide Assist LVL: Bafang Assist Level Programming is not shown in the menu.
  - Set Password: sets a new password (the old one is not needed).
- Password entry: UP / DOWN change the digit, M moves to the next one, M on UNLOCK (SAVE in Set Password) confirms. A password that does not match shows "Wrong PASSWORD": at switch-on the entry starts again, in the menu the display returns to the list.
- Factory reset keeps the password and the SERVICE settings. A firmware update clears them (all OFF).
- Fixed: after Factory reset the assist level could be raised above 9 until the display was switched off and on (the controller still got 9).
- After updating to 0.3.4, going back to an older version over Bluetooth is not possible (ST-Link only).

### 0.3.3 (2026-12-08)

- PAS Popup: the full-screen assist level now shows for 1.5 seconds instead of 3 (cockpit layouts 1 and 2 with PAS Popup ON, and layout 3).
- Fixed: walk assist stayed on when the menu was opened with DOWN still held. Walk assist now stops when you leave the cockpit screen.
- After updating to 0.3.3, going back to an older version over Bluetooth is not possible (ST-Link only).

### 0.3.2 (2026-12-03)

- EggSPEED connection (EggSPEED 0.8.4 or newer): the app shows ODO, TRIP, AVG and ACT Wh/km, range and average speed exactly as calculated by the display, and can show the current trip.
- EggSPEED can import trips saved in Trip History ("Import from SW102" in the app's Trip tab). A trip is saved after Trip reset on the display.
- Trip History: each trip now has a number (TRIP NO.) and also records battery % at start and end, min and max voltage, used Ah, average current and range at the end. In the trip details DOWN / UP scroll one row at a time; "Delete this trip" is the last row.
- Trips saved by earlier versions are not shown after this update. ODO, TRIP and Statistics are kept.
- After updating to 0.3.2, going back to an older version over Bluetooth is not possible (ST-Link only).

### 0.3.1 (2026-11-27)

- Logbook is now a submenu: "Clear" (No / YES) deletes all entries, "Events" shows them as before. The Logbook starts empty after this update.
- Fixed: clearing the Logbook (also by Factory reset) cleared only half of its memory.
- New "PAS Popup" setting in the Cockpit menu (OFF by default): when ON, cockpit layouts 1 and 2 also show the new assist level full screen for 3 seconds after a change. Layout 3 (data screen) always shows it.
- "PAS Icons" in the Cockpit menu renamed to "PAS Bars".

### 0.3.0 (2026-11-26)

- New menu item "Logbook" (above Factory reset): records why the display switched itself off - AUTO OFF (automatic power off, with the set time) or a firmware fault (ERROR / HARDFAULT with code and program address) - with the ODO and the time since switch-on. Up to 32 entries, newest first; when full it starts again. Factory reset clears it. A firmware update over Bluetooth may clear it.
- Automatic power off: every button press now restarts the countdown (before, some presses were not counted). Phone commands do not restart it.

### 0.2.9 (2026-11-26)

- Faster Bluetooth link to the phone: saving controller settings from EggSPEED no longer shows "No response" although the values were saved.

### 0.2.8 (2026-11-26)

- EggSPEED connection: the EggSPEED app (connection type "SW102_BT", version 0.7.8 or newer) connects to the display over Bluetooth. The display keeps controlling the bike; the app shows live data and can change the assist level, light and Normal/Sport (STREET/RACE with OEM).
- Controller programming from the phone: EggSPEED reads and writes the controller settings through the display. The display shows "PHONE PROGRAMMING", plus "SAVING DATA" while saving, and returns to the cockpit afterwards.
- Bluetooth name changed from "OS-EBike" to "SW102".

### 0.2.4 (2026-11-25)

- Error codes: when the controller reports an error, an error icon appears on the cockpit. New menu item "Active Errors" (above Factory reset) shows the error code with a short description, or "No Errors"
- Error 30 is shown when the controller sends no data for more than 2 seconds
- Fixed: errors 06, 07, 22, 23 and 26 showed the brake icon
- The display now waits 1 second for a controller reply (was 10 seconds), so error 30 clears about 1 second after the connection returns
- "Power unit" menu values renamed to "Watt" / "Ampere"

### 0.2.3 (2026-11-24)

- The firmware application was rewritten from scratch to optimize performance and reduce memory use: flash usage down by 2,292 B (3.2%, from 70,692 B to 68,400 B), RAM usage down by 812 B (10.9%, from 7,432 B to 6,620 B) compared to 0.2.0
- New "Power unit" setting in the Cockpit menu: the power row shows motor power in watts (W, default) or battery current in amps with one decimal (A), e.g. "16.5 A". The controller reports current in 0.5 A steps, adjusted by "Current cal."
- New, bolder "W" unit letter

### 0.2.0 (2026-11-15)

- New "Controller" menu setting: OEM (default) or BBS-FW. Select BBS-FW only if your controller runs the open source BBS-FW firmware. With OEM everything works as before
- With BBS-FW, Assist Level Programming reads and writes the BBS-FW configuration and shows both of its tables, STANDARD and SPORT, with CURRENT, CADENCE and SPEED for PAS 0-9. Saving changes only these values, all other BBS-FW settings stay as they are. New values apply at once, no restart needed
- With BBS-FW, holding UP + DOWN for 3 seconds switches Standard/Sport. This is the display's "Sport Button": set "Operation Mode Toggle" to "Sport Button" in the BBS-FW configuration tool. With "Off" the display shows "SPORT IS OFF IN BBS-FW". With "Lights Button" or "PAS x + Lights Button" the mode is switched with the light (UP long press), as set in BBS-FW. STREET/RACE is not used with BBS-FW
- Info: new last line with the selected controller and the BBS-FW version read from the controller
- Assist Level Programming: the double line above RACE no longer touches the row above it
- The boot screen shows the correct version number (0.1.9 showed V0.1.8)

### 0.1.9 (2026-11-03)

- Trip History list: each row now shows the trip riding time instead of its distance, for example "1. 1h 45min"
- Single trips can be deleted: open a trip, press DOWN to show "Delete this trip" (UP goes back), then press M. The trip is deleted at once and the following trips move up one number
- Long menu items now scroll about a third faster

### 0.1.8 (2026-11-02)

- New "Trip History" menu item under "Trip reset": the last 10 trips, newest first. "Trip reset" (now "Confirm Trip Reset and Save") saves the trip before clearing TRIP; a reset at zero distance saves nothing, and with 10 trips saved the oldest is replaced. M opens a trip with the same values as the data screen, PWR goes back. Cleared by "Factory reset"
- Statistics: 2 px separator lines

### 0.1.7 (2026-11-02)

- New "Statistics" menu item under "Trip reset": ODO, average speed, average efficiency, energy used, run time, maximum power and maximum current over the display's lifetime. UP/DOWN scrolls, PWR goes back. Cleared only by "Factory reset"; "Trip reset" and editing ODO by hand leave them unchanged. They start from zero after this update
- Run time counts while the display is on and pauses after 30 minutes without moving
- ODO, TRIP, energy counters and statistics are now also saved every minute while riding and 30 seconds after stopping. Switching the battery off without powering off the display no longer loses everything since the last save

### 0.1.6 (2026-11-01)

- Assist Level Programming: holding UP or DOWN while editing a CURRENT or SPEED value now repeats the step, starting after 1 second and faster after 3 seconds
- Switching STREET/RACE now shows "LOADING" with the target profile on the whole screen while the switch runs

### 0.1.5 (2026-10-29)

- New STREET/RACE assist profiles, with the same naming and behaviour as in the EggSPEED app (prepared for a later Bluetooth link between the two): a second, independent per-level table (current % and speed % for PAS 0-9) kept on the display and loaded onto the controller on demand
- Assist Level Programming screen: a new "STREET/RACE" row under PAS 9 opens "USE RACE" YES/NO. The first time it is turned on, RACE starts as a copy of the controller's current (STREET) table. With USE RACE on, a RACE section follows (double line, "RACE" title, "SAVE RACE", PAS 0-9). SAVE RACE stores the RACE table on the display only - it reaches the controller only when you switch to RACE
- Switching on the cockpit: hold UP and DOWN together for 3 seconds. The assist level goes to 0 (and stays there), the display reads the controller's current settings, swaps in only the per-level table, writes it and checks the controller's confirmation, with one retry. Afterwards "RACE MOD ACTIVE" / "STREET MOD ACTIVE" shows for 3 seconds, or "Write error" if it failed. While both buttons are held they do nothing else (no light toggle, no walk assist, no assist level change)
- While RACE is active, both tables are view-only ("BEFORE EDIT SWITCH TO STREET"), and USE RACE cannot be turned off ("SWITCH TO STREET FIRST")
- With USE RACE on, the top bar of cockpit layouts 1 and 2 shows the active profile, "S" or "R", between the voltage and the battery percentage
- The STREET/RACE state is saved to flash at once on every change, in its own record, so it survives pulling the battery; no other saved setting is touched by this update
- Before a firmware update with STREET/RACE in use, switch to STREET (see "Updating (Bluetooth)")

### 0.1.4 (2026-09-25)

- Fixed the TRIP distance: it was rounded to a whole meter on every 100 ms step, so anything below 18 km/h added nothing at all and 18-54 km/h always added exactly 1 m per step (a 7 km ride, mostly unassisted at low speed, showed as 2 km). It is now exact at any speed. The data screen's AVG and CONS, which are derived from it, are corrected too. ODO, the AV/AC rows and range were not affected. A TRIP counted with the old firmware stays wrong until the next "Trip reset"
- TRIP on cockpit layouts 1 and 2 now shows one decimal digit (e.g. 12,3 km)
- On the data screen (layout 3), changing the assist level now blanks the screen and shows the new level big in the middle with "PAS" underneath for 3 seconds (a further change swaps the digit at once and restarts the 3 seconds) - the data screen shows no assist level itself, so a change was invisible
- Brightness menu: "Level" is no longer listed in AUTO mode (it only applies in MANUAL); in MANUAL the level now previews live while you scroll through it (cancelling restores the previous one); switching back to AUTO applies the light-dependent brightness at once
- More accurate battery voltage measurement (0.1 V steps instead of about 0.26 V, and no more systematic under-reading of up to 0.26 V) - this also makes the Precise battery percentage follow the real voltage more closely

### 0.1.3 (2026-09-19)

- Data screen values are now remembered across power-off, like TRIP, and cleared only by "Trip reset": total time, maximum current, maximum power and energy used. Total time can no longer be smaller than moving time (on the first start after the update it begins from the already-saved moving time)
- The data screen's CONS is now the average consumption over the TRIP shown on the same screen (energy used divided by trip distance), so the two always agree. The AV/AC row on the other two cockpit layouts is unchanged
- "Rotate Screen 180deg" is now remembered after power-off
- PAS Type A: the negative frame is 1px wider on the right and the four bars right of the number moved 1px right; the walk-assist figure moved 1px right in both types; "AC" and its value in the AV/AC row moved 1px right

### 0.1.2 (2026-09-19)

- Third cockpit layout: a plain data list (label on the left, value and unit on the right) with trip distance, average speed, top speed, total time, moving time, maximum current, maximum power, average consumption (Wh/km) and energy used (Wh). A short press of M now cycles through all three layouts
- New "Rotate Screen 180deg" option (Cockpit menu): turns the whole display upside down, with UP and DOWN swapped to match. Deliberately not remembered - after a power cycle the display always starts in the normal orientation
- The walking-person animation now also shows in PAS Type B while walk assist is held (previously only Type A did)


### 0.1.1 (2026-09-18)

- Fixed "Save failed" being shown for every save in the Assist Level Programming screen even though the data had been written: the controller confirms a write with its own short acknowledgement message, which the firmware did not expect. The save result is now based on that acknowledgement


### 0.1.0 (2026-09-18)

- New "Bafang Assist Level Programming" screen (main menu, between "Screen test" and "Info"): reads the controller's own per-assist-level (PAS 0-9) current and speed limits in percent, lets you edit them and writes them back to the controller with SAVE. It reads automatically on entry; editing and SAVE stay locked until a read has succeeded, so nothing empty is ever sent. A blinking underline shows a read or save in progress, and the result is shown as a notice
- "Trip reset" now asks for confirmation (opens a "Confirm trip reset" step, like "Factory reset") so it cannot be triggered by accident
- Fixed the menu selection marker sitting 1px too low in every menu
- Boot screen: back to the smaller skull icon
- Fixes from real-hardware testing: the PAS negative frame is 1px wider on the left, the PAS digit in Type A moved 1px, and the AV/AC row uses fixed positions so "AC" no longer drifts with the number of digits in AV


### 0.0.9 (2026-09-17)

- New complete "ODO" font (`font_odo`) replacing `font_label`/`font_il` in the TRIP/ODO/RANGE/AV/AC rows - full digit/punctuation/uppercase-letter set plus a new ">" arrow glyph, used for the new PAS arrow indicator below. Fixed a real unit-label bug found during the swap: the AV/AC row's unit was showing "Wkm"/"Wml" (missing the "h") instead of the correct "Whkm"/"Whml"
- New, larger skull-and-crossbones boot screen icon
- New large digit font (`font_bigspeed`, 30x56px) for the new cockpit layout below
- New "PAS Type" setting (Cockpit menu): **Type A** is the existing PAS row (centered digit, side bar-graph, status icons above); **Type B** moves the PAS digit to the left with status icons beside it, and shows the assist level as a row of ">" arrows instead of the bar-graph. The bar-graph itself also changed: no more segment for PAS level 0, left side now shows 5 segments (levels 1-5) and right side 4 (levels 6-9)
- "PAS bar" setting renamed to "PAS Icons" - now also controls the Type B arrow row (previously only the Type A bar-graph)
- New "PAS Negativ" setting (Cockpit menu): draws the PAS digit as a cut-out inside a filled rectangle instead of normal ink, in both Type A and Type B
- New second cockpit layout, toggled by a short press of the M button: merges the speed and power rows into one, showing only the whole-number speed as two large digits (no fraction, no unit, no power value) - the choice persists across power cycles
- Settings menu visual overhaul: entries are now left-justified (previously centered for context rows), the selection marker moved to the screen edge, and a too-long selected entry now scrolls further left before disappearing
- Safety fix: assist level now always resets to 0 on power-on, instead of restoring the last-used level from flash
- Fixed RANGE showing near-zero while the battery percentage display showed a healthy value: the range estimator was using the controller's own raw (often inaccurate) reported percentage instead of whichever percentage is actually shown on screen (Standard or Precise)

### 0.0.8 (2026-09-16)

- Fixed a DFU (BLE OTA) update failure that could leave the device stuck in the bootloader when updating to a build smaller than the one already installed (a full SWD reflash of the identical image booted fine, isolating the fault to the DFU path specifically). The application image is now padded with 0xFF up to a fixed 80KB footprint before packaging for OTA, so every update occupies the same flash region regardless of its actual size - only the OTA package is affected, the SWD image is unchanged

### 0.0.7 (2026-09-16)

- Added smoothing (exponential moving average, ~8s time constant) to the Precise battery-percentage mode only - throttle-induced voltage sag no longer makes the indicator jump around. Standard mode and the displayed voltage remain fully raw/unfiltered

### 0.0.6 (2026-09-16)

- Fixed ODO (and Trip A) resetting to 0 on every power-off or settings-menu exit: the save path was reading from a legacy field this target never populates, instead of the real value our own code maintains
- New "Battery percentage" menu option (Battery submenu) with two modes: **Standard** shows the controller's own reported percentage exactly as before; **Precise** computes the percentage locally from the display's own accurately-measured voltage and user-entered Max/Min battery voltage - for controllers whose own reported percentage runs inaccurate
- Removed/neutralized inherited leftover code found to actively corrupt live telemetry (a fake motor simulator writing garbage into trip calculations, a legacy UART frame parser with a real buffer-overflow risk) plus further confirmed-dead code from the old screen layout. Code size dropped from 66,656 to 53,244 bytes flash (~13 KB recovered) as a direct result of this cleanup

### 0.0.5 (2026-09-14)

- "Trip reset" moved to the top level of the menu, directly under "Unit"
- "Reset" submenu renamed to "Factory reset" (confirm button renamed to "Confirm factory reset")

### 0.0.4 (2026-09-14)

- Fixed a second light bug: `INIT_DISPLAY` (same bytes as "lights off") was being sent at the start of every poll cycle, not just once at startup - this raced against the real light command sent later in the same cycle and made the light blink continuously. Now sent only once at cold start or after a real communication timeout, matching EggSPEED's `DisplayStateMachine.kt` exactly

### 0.0.3 (2026-09-14)

- Fixed light bug: the light command is now sent unconditionally on every poll cycle (matching the verified behavior in EggSPEED), instead of only on state change - the previous version caused the light to blink once and turn off
- New "Trip reset" menu action (resets trip distance/time/speed and trip average energy use, while preserving long-term learned averages)
- Nudged AV/AC value positions (+1px right) and the km/h label (2px up)

### 0.0.2 (2026-09-14)

- Full km/h<->mph unit conversion: speed, distance (ODO/trip), and energy use (Wh/km<->Wh/mile) are converted at the display-formatting boundary, internal data stays in km/h and Wh/km
- New standalone `font_il` font (only "i"/"l" glyphs) for the "ml"/"Wml" labels
- New menu marker icon (`icon_menu_marker.xbm`) replacing the rectangle-highlight + inverted-text selection indicator - fixes a text-overlap glitch
- Fixed `numeric2string()`: missing leading zero in decimal values (e.g. "1.1" -> "1.01")
- Speed limit and the ODO menu editor remain deliberately km-only (a limitation of the numeric editor framework, no runtime-switchable unit)

### 0.0.1 (2026-09-14)

- First version with a version number and boot screen showing the full firmware name
- Fixed voltage calibration: real P+ voltage divider determined to be ~402 kOhm (vs. the fork's assumed 300 kOhm), verified with a multimeter on hardware (58.8V actual vs. 44.4V displayed before the fix); added a "Voltage cal." menu field
- Fixed a `uint8_t` overflow in the LCD contrast/brightness formula (`lcd_refresh()`) - backlight was rendering as binary instead of a smooth range
- New "Screen test" menu item (fills the screen white)
- Added "Dev Tomasz Pieczara" and "spotrobotics.app" to the Info menu
- Finished the "Cockpit" menu tab (ON/OFF toggles for separators and the PAS bar)
- PAS assist level bar changed to a bar-graph style (fills 0..active level)
