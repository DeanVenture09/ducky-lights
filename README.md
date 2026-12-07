# Ducky Lights

Custom firmware for the Ducky One 3 Mini RGB keyboard, built on QMK, and Ducky Lights, the Windows app that goes
with it: lights, per-key colors, key remapping, macros, an arrow mode, a game layer and status lights.

Ducky doesn't make lighting software for the One 3 Mini, and its stock firmware has no way for a PC to set the key
colors. So this project replaces the firmware with a QMK port, adapted from the community port of the full-size
Ducky One 3, and adds a Windows app for it.

The keys, the layers and the macros live on the keyboard, so they work on any computer. The app adds the things
that need a PC: per-key profiles that switch with the game you're playing, a volume bar, a mic-mute light and a
CPU meter.

Only the One 3 Mini RGB (ANSI, 256 KB chip) has been tested. For other Ducky keyboards, see
[Use it with your keyboard](#use-it-with-your-keyboard).

It is an unofficial project, not affiliated with Ducky.

![Ducky Lights, the Per-key lights tab: a picture of the keyboard with W, A, S and D painted light blue, a color palette, and a list of games with their profiles](per-key.png)

## Pictures

All pictures are the Windows app in its Light window theme, with firmware v6 on the keyboard. The program names
and profiles in the game list are examples.

| Lights | Keys | Status lights |
|---|---|---|
| ![The Lights tab: lights on, brightness, effect, speed and color buttons, and the Christmas options](lights.png) | ![The Keys tab: what each key does, the layer buttons, Arrow mode and Game layer buttons, and the macro editor](keys.png) | ![The Status lights tab: volume bar, mic mute key and CPU load options](status.png) |

## Getting it

There is no download: the source code is private. This repo holds the
[project page](https://deanventure09.github.io/ducky-lights/) and the pictures.

## The keyboard

| Part | Details |
|---|---|
| Keyboard | Ducky One 3 Mini RGB (DKON2161ST), 60% ANSI, 61 keys |
| Chip | Nuvoton NUC1261, 256 KB flash on the tested board |
| Lights | 67 RGB LEDs: one per key, with 5 under the spacebar and 2 each under Enter and Left Shift |
| USB ID | `3233:6311` on Ducky's firmware, `3233:2161` on this one |
| Firmware | v6. See [Firmware versions](#firmware-versions) |

## On the keyboard (no app needed)

These work on any computer, with or without the app. The keys on every layer and the macros are stored on the
keyboard itself.

| Keys | What it does |
|---|---|
| Fn + Right Shift (tap) | **Arrow mode** on or off: `/` = Up, Right Alt = Left, Right Win = Down, Right Ctrl = Right. Those four keys light white |
| Fn + Left Shift (tap) | **Game layer** on or off: the left Windows key does nothing. Changed keys light green, keys turned off light red |
| Fn + Left Win | **Win lock**: both Windows keys off, and both light red. It is saved on the keyboard, so it stays on after a replug |
| Fn + Esc | Backtick (`` ` ``), or `~` with Shift |
| Fn + `1` to Fn + `=` | F1 to F12 |
| Fn + Backspace | Delete |
| Fn + Q / W / E | Previous track / Play-Pause / Next track |
| Fn + A / S / D | Mute / Volume down / Volume up |
| Fn + R | Lights on or off |
| Fn + T / G | Next effect / Previous effect |
| Fn + Y / H | Brighter / Dimmer |
| Fn + U / J | Effect faster / Effect slower |
| Fn + F | Change the color (hue) |
| Fn + I / O / P | Insert / Pause / Page Up |
| Fn + `[` / `]` | Home / Print Screen |
| Fn + `;` / `'` | Page Down / End |
| Fn + K | Scroll Lock |
| Fn + L / `,` / `.` / `/` | Up / Left / Down / Right |
| Fn + N | Calculator |
| Caps Lock | Lights the Caps key white |

**Tap** means: hold Fn, then press and let go of Shift with no other key in between. If another key is pressed
while that Shift is down, it is a normal Shift. So Shift + Fn + the arrow keys still selects text.

Good to know about the layers:

- The Game layer only turns off the left Windows key. The right one still works. Win lock turns off both.
- Arrow mode and the Game layer turn off when the keyboard is unplugged. Win lock stays on.
- The layer lights only show while the keyboard lights are on. With the lights off (Fn + R), only Caps Lock and
  Win lock light up.
- With Win lock on, Right Win stays red, even in Arrow mode where it is Down.
- Every key on all four layers can be changed in the app, and the change is saved on the keyboard.

## The app

| Tab | What it does |
|---|---|
| **Lights** | Lights on or off, brightness, 20 effects, speed and color. It can also follow a Home Assistant switch for a Christmas pattern. See [Lights](#lights) |
| **Per-key lights** | Paint keys on a picture of the keyboard and keep them as profiles. A game's profile can switch on by itself while the game runs. See [Per-key lights](#per-key-lights) |
| **Keys** | Change what any key does on each layer, turn Arrow mode and the Game layer on or off, and write up to 16 text macros. See [Keys](#keys) |
| **Status lights** | A volume bar on the number row, a key that lights red while the microphone is muted, and a CPU load bar. See [Status lights](#status-lights) |

The line at the top says whether the keyboard is connected and which firmware it runs. **Save setup...** and
**Load setup...** beside it put everything in one file. See [Save setup and Load setup](#save-setup-and-load-setup).

Per-key profiles, game switching and status lights need the app running. It sits in the tray. Everything on the
Keys tab lives on the keyboard.

### Lights

- Lights on or off, brightness, effect, speed, six color buttons (Red, Dark orange, Green, Purple, Warm white,
  White) and **Custom...**.
- The 20 effects, with **<** and **>** to step through them: Solid color, Alphas and mods, Gradient up/down,
  Gradient left/right, Breathing, Band saturation, Band brightness, Cycle all, Cycle left/right, Cycle up/down,
  Rainbow chevron, Cycle out/in, Dual beacon, Rainbow beacon, Rainbow pinwheels, Raindrops, Hue breathing, Typing
  heatmap, Reactive (key press) and Splash.
- Changes show right away and are saved to the keyboard 3 seconds after the last one, to spare its flash memory.
- Picking a color while a rainbow effect is on switches to Solid color, since those effects ignore the color.
- While this tab is open, the app checks the keyboard every 2 seconds and follows changes made with the Fn keys,
  so it never writes old values back.
- **Start with Windows (in the tray)** adds the app to the Windows sign-in.
- **Window theme:** Light is the plain Windows look and the default. Dark is dark gray with a dark title bar. The
  whole app switches at once and remembers the choice.

**Christmas pattern** (optional, needs Home Assistant). **Follow the Home Assistant Christmas lights** watches one
Home Assistant switch. While it is on, the keys show diagonal bands of red, dark orange and dark green. They move
one band every 2 minutes and fade through dark in between. **Show the Christmas pattern now** shows it without
Home Assistant.

**Home Assistant...** takes the address, the switch's entity ID and a long-lived access token. The token is stored
encrypted for your Windows account (Windows DPAPI), never in plain text. The app checks the switch every 15
seconds. If Home Assistant turns the token down, the app stops asking until a new one is saved, so a bad token
doesn't keep piling up failed logins.

### Per-key lights

- Pick a color, **Effect** or **Off**, then click or drag over keys. **Fill all** paints every key. It saves by
  itself.
- A key set to **Effect** keeps the keyboard's own lighting.
- Profiles: **New**, **Copy**, **Rename** and **Delete**.
- The profile being edited shows on the keyboard while this tab is on screen.
- **When no game is running, show:** a profile, or just the keyboard's own effect.
- **Switch to a game's profile while the game is running:** each rule is a program name and a profile, such as
  ShooterGame and Shooter. The app checks the running programs every 3 seconds. **Add game...** lists the programs
  that have a window open, so start the game first.

### Keys

- Pick a layer (**Base**, **Fn**, **Arrow mode** or **Game**), click a key and choose what it should do: letters,
  numbers, F1 to F24, symbols, navigation, modifiers, media keys, numpad, lighting keys, layer keys, Win lock, the
  16 macros, and a few shortcuts (Copy, Paste, Task Manager, Snip and others). On the upper layers, "(same as the
  layer below)" leaves the key as it is underneath.
- Each change is saved on the keyboard right away, so it works on any PC without the app.
- The two buttons under the keyboard turn Arrow mode and the Game layer on or off.
- **Restore default keys...** puts every key on every layer back to the firmware's defaults. Macros are kept.
- **Macros:** 16 of them, plain text, typed exactly as written. A new line presses Enter. Only plain keyboard
  characters work (letters, numbers, symbols, Tab and new line), and all 16 share about 1,400 characters. To use
  one, click a key and pick Macros > Macro N.

### Status lights

- **Volume bar** on keys 1 to 0 for 2 seconds after the volume changes. All ten keys go dark red when muted.
- **Mic mute:** a key you pick (M to start) lights red while the Windows default communications microphone is
  muted. It follows Windows' own mute: Sound settings, or a headset that reports it to Windows. A chat app's own
  mute button and mics that mute inside the mic itself don't tell Windows, so they don't show.
- **CPU load bar** on the number row, green to red. The volume bar shows over it while the volume changes.
- They draw over the effect, a profile or the Christmas pattern.

### Save setup and Load setup

- **Save setup...** writes one JSON file: the keyboard's lights, every key on every layer, the 16 macros, and the
  app's profiles, game rules and status-light options. The default folder is `Documents\Ducky\Saves`.
- **Load setup...** has a checkbox for each part. It replaces what is on the keyboard and in the app. A file saved
  with firmware v5 has its keys moved to v6's layer order by itself.
- **Auto backup:** each time a key or a macro changes, or is loaded from a file, the app saves the keys, macros
  and lights to `Auto backup.json` in that folder. Before the first change of a day, the previous one is kept
  under its date, and copies older than 14 days are deleted. It never backs up just because the keyboard
  connected, so a freshly flashed keyboard can't overwrite it with defaults.

### Tray menu

Open Ducky Lights, Brighter, Dimmer, Next effect, Lights on/off, Follow Christmas lights on/off, Arrow mode
on/off, Game layer on/off, Firmware update mode... and Exit. A double-click on the icon opens the window.

Closing the window keeps the app running in the tray. Exit is in this menu. Only one copy runs at a time: starting
it again brings up the window of the one that is running.

**Firmware update mode...** asks first, saves a lighting change that is still waiting, then restarts the keyboard
into Ducky's bootloader. The keyboard stops typing until it is flashed, or unplugged and plugged back in.

### What shows on the keys

The Christmas pattern comes first, then the profile being edited, then the running game's profile, then the "no
game" profile, then the keyboard's own effect. Status lights go on top of all of them.

## Good to know

- Colors sent by the PC only show while the keyboard lights are on (Fn + R). They follow the keyboard's
  brightness and go away while the PC sleeps. The keyboard drops them 3 minutes after the last message, so the app
  sends them again every 30 seconds.
- Macros type plain text only: letters, numbers, symbols, Tab and Enter.
- Ducky's own firmware can go back on at any time from the bootloader, and that has been tested.
- **Careful:** holding Esc while plugging the keyboard in sends it to the bootloader and wipes its keys, macros
  and lighting. Flashing new firmware wipes them too. Load `Auto backup` afterwards, before changing any key.
- The window isn't DPI-aware on purpose. At 125 to 150% scaling Windows scales the whole window, so it looks a
  little soft, but nothing gets cut off.

## Use it with your keyboard

Only the One 3 Mini RGB (ANSI, 256 KB chip) has been tested. The rest of this comes from other people's projects
and Ducky's own pages.

- **Other One 3 boards** (full-size, TKL, SF and the non-backlit ones, not the Pro) share the chip family, the
  D + L bootloader and the LED drivers, so a port is realistic. Each one still needs its own key matrix, LED map
  and layout, and the app is built around the Mini's 61 keys.
- **QMK itself can't build any One 3 port yet.** It is waiting on the chip support
  ([QMK issue #26498](https://github.com/qmk/qmk_firmware/issues/26498)).
- **Community ports** exist for the full-size One 3
  ([QMK PR #26499](https://github.com/qmk/qmk_firmware/pull/26499), which this port started from), the SF
  ([duckylight](https://github.com/Liohtml/duckylight), ISO only) and the TKL (experimental).
- **The One 3 Pro** uses a different bootloader. **The One 2 boards** use other chips, and the One 2 RGB full-size
  and TKL already work with OpenRGB on Ducky's firmware. Ducky's newer boards have no published source.
- **Before flashing any of them:** read the chip with
  [ducky-one3-isp](https://github.com/mdmower/ducky-one3-isp) (that writes nothing), flash Ducky's own firmware
  over itself first to prove the way back, and never write the bootloader or CONFIG0.

## How it works

The app talks to the firmware over raw HID (usage page 0xFF60, usage 0x61, 32-byte reports). The keys and the
macros use VIA's own commands (0x01 to 0x15). The lights and the layers use the commands below. Byte 0 is the
command and the reply echoes it. Byte 1 of the reply is the status: 0 ok, 1 unknown command, 2 bad argument,
3 stored but host mode is off.

| Command | Name | What it does |
|---|---|---|
| 0xD1 | PING | Version, LED count, host mode, lights on |
| 0xD2 | HOST MODE | Colors from the PC over the effect, on or off. It turns itself off 3 minutes after the last PING, HOST MODE, SET, FILL or CLEAR |
| 0xD3 | SET | Colors for up to 9 LEDs per report |
| 0xD4 | FILL | One color on every LED |
| 0xD5 | DIAG | Read-only flash diagnostics |
| 0xD6 / 0xD7 | GET / SET | The keyboard's own lighting. SET can also save it to flash |
| 0xD8 | BOOTLOADER | Restart into Ducky's bootloader (needs the bytes "BOOT") |
| 0xD9 / 0xDA | LAYERS / LAYER | Read the layer state / turn a layer on, off or toggle it |
| 0xDB | CLEAR | Every LED back to the effect until SET paints it again |

The layers in v6: 0 base, 1 Arrow mode, 2 Game, 3 Fn.

### Firmware versions

- **v3:** PING, HOST MODE, SET, FILL, DIAG, lighting GET and SET, BOOTLOADER (0xD1 to 0xD8).
- **v4:** VIA (keys and macros), LAYERS and LAYER (0xD9, 0xDA), Arrow mode and the Game layer.
- **v5:** CLEAR (0xDB), so profile keys and status lights can sit over the effect. Before v5 the PC paints every
  key.
- **v6:** the Fn layer on top, so every Fn key also works in Arrow mode and on the Game layer, and Fn + Shift
  switches a layer only on a lone tap. A lighting change sent while the lights are off now sticks.

The app reads the firmware version when it connects and uses the right layer numbers for v4, v5 and v6.

## Settings and files

| What | Where |
|---|---|
| Keys on every layer, macros and the keyboard's own lighting | On the keyboard |
| Window theme and the Home Assistant settings | `%APPDATA%\DuckyLights\settings.json` |
| Per-key profiles, game rules and status-light options | `%APPDATA%\DuckyLights\profiles.json` |
| Saved setups and the auto backup | `Documents\Ducky\Saves` |
| Start with Windows | `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` in the registry, value `DuckyLights` |

A damaged `profiles.json` is kept as a `.damaged` copy instead of being overwritten.

## Notes

- Unofficial. Not affiliated with Ducky.
- The keyboard port builds on doombadroid's QMK port of the Ducky One 3 (GPL-2.0-or-later), and flashing uses
  mdmower's ducky-one3-isp.
- Built with help from Claude Code.
