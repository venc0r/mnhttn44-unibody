# Agent notes: mnhTTn44 unibody

Design decisions, history and the hands-on procedures for the assembled board (flashing, debugging,
measuring). The user speaks German; repo files are English.

## Goal

Unibody version of the mnhTTn48 split keyboard that lies on top of a notebook keyboard.
Target notebooks: Dell XPS 13 9300 (2020) and MacBook Pro 14 (2026, M6).
Parent project: `venc0r/mnhttn` (local `~/Documents/git/github/venc0r/mnhttn`), branch `main`.
The board has 44 keys: repo renamed from mnhttn48-unibody on 2026-12-10, KiCad project, ZMK shield
(`mnhttn44_unibody`) and tools followed on 2026-12-23. mnhTTn48 in this repo means the parent board
(key positions, footprints, keycaps, `tools/keys-mnhttn48.json`).

## Ground rules (user)

- No inline Python (`python3 -c`, heredocs). Put scripts in files (scratchpad), run Python with `-I`.
- `yq` for JSON/YAML. `cp`, `mv`, `rm` are interactive aliases in this shell: use `command cp -f` etc.
  (plain `cp` hangs). GNU sed from nix: `sed -i` without `''`.
- Do not install software. Read board data with `kicad-cli` (user, 2026-12-22: "kein python, kicad cli").
  pcbnew Python
  (`/Applications/KiCad/KiCad.app/Contents/Frameworks/Python.framework/Versions/Current/bin/python3 -I`)
  only runs the repo's own generators (`tools/gen_pcb.py`).
- Revert `board/*.kicad_prl` after every `kicad-cli` run.
- Commit only when asked, feature branch + PR, never disable signing (1Password signs, the user approves).
  zmk-config is the exception: the user's branch `colemak` gets direct commits.
- `git push` / `fetch` go through the Bitwarden SSH agent (`core.sshCommand` is set per repo). If it says
  `agent refused operation` or "make sure you have the correct access rights", ask the user to unlock
  Bitwarden and retry.
- Questions are read-only: answer, then offer changes.

## Decisions (2026-11-21)

| Topic | Decision | Why |
|---|---|---|
| Layout | mnhTTn48 key positions per half, minus the extra inner key (SW 26 / 45) and the innermost thumb key (SW 31 / 46): 5x4+2 per side, 44 keys. Re-gret finger splay (ergogen column splay 11,-7,-4 = pinky 11 deg, ring 4 deg, rest straight). Halves splayed 20 degrees each (inward rotation like the earlier `mbpulp` try). Gap between halves is a parameter. | Keep keycaps, keymap and muscle memory. User likes the re-gret finger splay, 2 thumb keys per side are enough. With 48 keys the field was 6 mm too deep for the MBP well; with 44 it fits at 20 deg. |
| Fit target | MacBook Pro 14: usable envelope = well width x down to the trackpad top edge (280.3 x 118.6 mm), keep Touch ID, speakers and trackpad free. XPS 13: anything up to 296 x 190 mm does not overhang. | Pencil rubbing fit test 2026-11-21. User: no clearance needed above the trackpad. |
| Placement | Halves as far apart as Touch ID allows (`--gap auto` = 41.5 mm, key 1 hits Touch ID at 42). Thumbs 8 mm inward, 1 mm down in the half's frame (`--thumb-shift 8,1`), thumb 30 / 47 end exactly on the trackpad top edge. | User wants the halves outward up to Touch ID, thumbs a bit inward and down. Every extra mm of thumb travel costs 0.34 mm depth from the 20 deg rotation, the envelope has 3.8 mm total. |
| Controller | One Seeed XIAO nRF52840 BLE + one 74HC595 shift register on SPI. Electrical matrix 8 register outputs x 6 XIAO inputs = 48 keys. | 48 keys need 15 matrix pins, XIAO has 11. Same trick as `rschenk/zmk-keyboard-re-gret`. Inputs stay on MCU pins so interrupt wake works. Rejected: XIAO nRF52840 Plus (bottom pads need reflow), charlieplex (polling only). |
| PCB thickness | 1.6 mm FR-4 | User, 2026-11-22: 2.0 mm raised the JLCPCB order from 29 to 64 EUR (non-standard thickness is a special process). 1.6 mm is half as stiff (t^3); mid-span flex is taken by rubber strips laid between the notebook's key rows (user found a variant that works). |
| Underside | Flat. No bottom components, switch pins must not protrude. | Nothing may touch the notebook keys. |
| Support | Board extends past the keyboard and rests on the deck: strip above the well (hinge side) and the palm rest left and right of the trackpad, trackpad cut out. Thin pads (~1 mm) only in those rest zones, so the board hovers above the keycaps. MBP: 2 mm side overhang allowed (covers 1 mm of speaker grille). XPS: board must stay inside the chassis (296 x 190), covering its trackpad is fine. | Decided 2026-11-22 after discussing that "flat on keycaps + mat" cannot guarantee that typing force does not actuate notebook keys (ULP bottom-out 200 cN spread over a few 60 cN notebook keys). Mid-span flex: rubber strips in the gaps between the notebook key rows (user, with the 1.6 mm board). Measured from the Apple spec image and a laptopmedia XPS 9300 image: MBP row gap 2.5 mm, pitch 18.6; XPS gap 2.7, pitch 18.25; the gaps of the two notebooks lie ~11 mm apart in board coordinates, so strips are per notebook. Both are ISO layouts (MBP International English, XPS German): the tall Enter interrupts the QWERT/ASDF gap at the right end. |
| Repo workflow | Feature branches + PRs to `main`. | User choice (parent repo commits on main directly). |
| Keycaps | Reuse mnhTTn48 keycaps, not copied here. | Identical switches and pitch. |

## Matrix plan (8 x 6)

Register outputs are the driven side. Net names follow the mnhTTn48 switch sheet, which has
the diode cathode on ROW and the switch on COL, so the register drives COL_0..7 and the XIAO
reads ROW_0..5: ZMK `col2row` with `col-gpios` on the shifter and `row-gpios` on the XIAO,
exactly the ZMK shift register example. Electrical COL_c = physical key row (c 0..3 left,
4..7 right, top to bottom), ROW_i = finger column (0 pinky .. 4 inner), ROW_5 = thumbs with
the outer thumb on COL_0 / COL_4 and the inner one on COL_1 / COL_5. Per half 4 x 6 = 24
positions for 22 keys. Full table: `tools/matrix.json`.

| XIAO pin | Use |
|---|---|
| D0-D5 | 6 matrix inputs, `GPIO_ACTIVE_HIGH \| GPIO_PULL_DOWN`, wakeup-source |
| D8 | SPI SCK |
| D10 | SPI MOSI |
| D9 | SPI CS for the 595 (MISO unused) |
| D6, D7 | spare |

ZMK: `zmk,gpio-595` on `&xiao_spi`, `ngpios = <8>`, `spi-max-frequency = <200000>`, `CONFIG_SPI=y`.
Docs: https://zmk.dev/docs/development/hardware-integration/shift-registers

## Hardware in one screen

- XIAO nRF52840 (SMD, castellated) top left, USB-C out of the left edge. 74HC595 (U2) in the centre,
  C1 100 nF next to it. Reset switch SW1 below the XIAO, power switch SW2 + battery pads above the 595.
- Matrix `col2row`: 595 QA..QH = COL_0..7 (outputs), XIAO D0..D5 = ROW_0..5 (inputs, pull-down).
  SPI: D8 SCK, D10 MOSI, D9 = 595 latch (CS). Diodes: cathode (stripe) to the row, all 44 point the same
  way (stripe down, towards the palm rest), in two blocks between the halves.
- Diode `D_L_4_n` belongs to switch `SW_L_4_n`.
- XIAO pads, top view (USB-C left): top row left to right `5V GND 3V3 D10 D9 D8 D7`,
  bottom row `D0 D1 D2 D3 D4 D5 D6`.
- XIAO underside through-holes (board flipped, USB-C now right): a 2x2 group, RST bottom left,
  GND above it, SWCLK/SWDIO on the right; BAT+ and GND as a pair further in.
- 595 (SOIC-16, pin 1 at the dot/notch, counter-clockwise from the top): pin 15 = QA = COL_0,
  pins 1..7 = COL_1..7, 8 GND, 16 and 10 3V3, 13 OE (GND), 11 SCK, 12 RCLK/CS, 14 MOSI.
- Battery path: BAT+ pad → SW2 middle pin (BAT_SW) → switch → SW2 right pin (+BATT) → XIAO BAT+ hole
  (underside, next to a GND hole). BAT− pad is GND. SW2's left pin is unconnected. Charging only works
  with SW2 on; the XIAO's charge LED next to USB-C lights while charging.

### Key positions

Keymap position, label (user's Colemak base layer), switch, matrix row/col:

| pos | key | SW | r,c | | pos | key | SW | r,c | | pos | key | SW | r,c |
| --: | --- | -- | --- |-| --: | --- | -- | --- |-| --: | --- | -- | --- |
| 0 | 1 | 2 | 0,0 | | 15 | J | 34 | 4,5 | | 30 | Y | 15 | 0,3 |
| 1 | 2 | 19 | 1,0 | | 16 | L | 32 | 3,5 | | 31 | X | 16 | 1,3 |
| 2 | 3 | 21 | 2,0 | | 17 | U | 33 | 2,5 | | 32 | C | 17 | 2,3 |
| 3 | 4 | 3 | 3,0 | | 18 | Z | 23 | 1,5 | | 33 | D | 25 | 3,3 |
| 4 | 5 | 4 | 4,0 | | 19 | ; | 27 | 0,5 | | 34 | V | 18 | 4,3 |
| 5 | 6 | 36 | 4,4 | | 20 | A | 11 | 0,2 | | 35 | K | 40 | 4,7 |
| 6 | 7 | 29 | 3,4 | | 21 | R | 13 | 1,2 | | 36 | H | 41 | 3,7 |
| 7 | 8 | 24 | 2,4 | | 22 | S | 12 | 2,2 | | 37 | , | 42 | 2,7 |
| 8 | 9 | 35 | 1,4 | | 23 | T | 14 | 3,2 | | 38 | . | 43 | 1,7 |
| 9 | 0 | 1 | 0,4 | | 24 | G | 10 | 4,2 | | 39 | / | 44 | 0,7 |
| 10 | Q | 9 | 0,1 | | 25 | M | 22 | 4,6 | | 40 | Tab | 20 | 5,0 |
| 11 | W | 5 | 1,1 | | 26 | N | 28 | 3,6 | | 41 | Spc | 30 | 5,1 |
| 12 | F | 8 | 2,1 | | 27 | E | 37 | 2,6 | | 42 | Bsp | 47 | 5,5 |
| 13 | P | 6 | 3,1 | | 28 | I | 38 | 1,6 | | 43 | Ret | 48 | 5,4 |
| 14 | B | 7 | 4,1 | | 29 | O | 39 | 0,6 | | | | | |

Rows are finger columns (0 pinky .. 4 inner, 5 thumbs), cols are key rows (0..3 left half top to
bottom, 4..7 right half). `tools/check_matrix.py` prints the grid from the netlist.

## Phases

0. **Measure** (user, calipers): keyboard well width/depth and keycap height above deck on both
   notebooks, touchpad top edge distance, hinge clearance.
   1:1 paper print of the layout on both notebooks.
1. **Repo scaffold** (done): tooling, footprints, this file.
2. **Layout generator** `tools/` (done 2026-11-21): `extract_keys.py` pulls the 48 switch positions
   out of the parent board into `keys-mnhttn48.json`, `layout.py --splay --gap --column-splay`
   drops the keys in `--drop`, fans the finger columns, rotates each half around its inner top
   corner (corner = innermost column top key + half a pitch), centres the field in the notebook
   envelope from `tools/notebooks.json` and writes `docs/images/layout.svg` (1:1, mm units, with
   the well, envelope and keep-outs) and `board/layout.json`. 44 keys at 20 deg / gap auto 41.5 /
   11,-7,-4 / thumbs 8,1: key cell extent 261.8 x 118.5 mm, 9.2 mm to the well sides, top at the
   well edge, bottom 3.4 mm below the well on the trackpad top edge. (Earlier: gap 12, thumbs 0,0:
   232.3 x 114.8 mm.)
   Conventions: output coordinates are board coordinates (y down) with the origin at the well's
   top left corner, `rot` is the KiCad footprint rotation (CCW positive), so SVG draws with
   `rotate(-rot)`. Verified by rendering splay 0 next to `kicad-cli pcb export svg` of the parent
   board. Earlier 48-key numbers: 257.8 x 121.1 mm at 20 deg, 248.0 x 113.7 mm at 10 deg.
   Column splay reproduces ergogen (`src/points.js`): columns are laid out flat, then column i gets
   the rotations of columns 1..i applied in order, each around the flat pivot of its own column
   (first column: bottom key centre, others: `origin` = bottom outer corner of the bottom key).
   Each half has 6 columns (5 finger + the extra inner key) and 3 thumbs; thumbs and the extra
   key translate with the inner column (net column angle 0 after 11-7-4).
3. **Schematic** (done 2026-11-22): `tools/gen_schematic.py` writes `board/mnhttn44-unibody.kicad_sch`
   (root, A3), `board/switch.kicad_sch` (mnhTTn48 switch sub-sheet, instances regenerated) and
   `board/mnhttn44-unibody.kicad_pro` (mnhTTn48 project settings, sheets list dropped). Symbols
   come from `tools/sch_symbols/` (copied out of the parent schematic and the KiCad 10 libs),
   everything is wired with local labels on 2.54 mm stubs, UUIDs are uuid5 of element names.
   The matrix assignment is derived from the parent key coordinates and `layout.json`'s dropped
   list, written to `tools/matrix.json`. ERC via `kicad-cli sch erc --severity-all`: 0 errors,
   6 warnings (XIAO GND pins 13/18/20 are all power_out on one net, project ERC pin map relaxed
   to warning; embedded copies of SW_SPDT / D_Small / Cherry symbol differ from the current libs;
   library "mcu" is not in sym-lib-table, the symbol is embedded). Netlist checked with
   `kicad-cli sch export netlist --format kicadxml`.
   Extras vs the parent: 74HC595 U2 (SER<-MOSI D10, SRCLK<-SCK D8, RCLK<-CS D9, ~SRCLR and ~OE
   tied to 3V3 / GND, QA..QH = COL_0..7, QH' open), C1 100n 0603 on 3V3, battery minus on GND
   (parent had a separate -BATT net on XIAO pin 20).
4. **Board** (done 2026-11-22): `tools/gen_pcb.py` runs under KiCad's bundled Python
   (pcbnew 10.0.8) and writes `board/mnhttn44-unibody.kicad_pcb` from `layout.json`, `matrix.json`
   and the schematic netlist (`kicad-cli sch export netlist --format kicadxml`, gitignored).
   `tools/drc.sh [details]` regenerates and runs `kicad-cli pcb drc --severity-all
   --all-track-errors`: 0 violations, 0 unconnected, `--schematic-parity` clean apart from the
   XIAO symbol's NFC pins 21/22. Routing scheme (documented in the script header): diodes in two
   central blocks between the halves (user: not beside the switches, like the mnhTTn48). Since
   branch `feat/via-reduction` (user, 2026-11-22: one via per key instead of three) the finger
   anodes run on F.Cu all the way from the switch through the row gap, staircases at the splay
   steps and a stacked turn past the inner key straight into their diode; each cathode drops
   through one via onto a B.Cu bus down to the B.Cu bottom band, which runs into the left leg
   and up the left margin into D0..D5. COL buses on B.Cu above the pins, lanes on B.Cu to the
   register, F.Cu bridges for rows 1-3. Thumb anodes stay on B.Cu into an outer block column.
   93 vias (was 163): 44 cathodes, 12 band hops, 4 thumb anodes, 24 COL, 9 electronics.
   XIAO top left, register in the centre, power switch and battery in the centre above the register. 1.6 mm,
   2 layers, no zones yet, outline with 3 mm corner radius from `layout.json`, origin offset
   (8.35, 20) mm so the board sits centred on the A4 landscape sheet (6.35 mm side, 10 mm top/bottom
   margin) and prints 1:1 from KiCad. Not yet: GND zones, silkscreen labels.
5. **Firmware** (shield written 2026-11-22, built and tested on the board 2026-12-10): ZMK v0.3 module in this repo
   (`zephyr/module.yml`, `board_root: zmk-config`), shield `mnhttn44_unibody` for `seeeduino_xiao_ble` in
   `zmk-config/boards/shields/mnhttn44_unibody/` with an example keymap (user: the real layout lives
   in `~/Documents/git/github/venc0r/zmk-config`, here an example is enough). Overlay: 595 on
   `&xiao_spi` with cs-gpios D9, MISO removed from `spi2_default` / `spi2_sleep` (D9 is the
   board's MISO pin), `xiao_serial` off, kscan `col2row` with col-gpios `&shifter 0..7` (the driver
   sends MSB first, so pin 0 = QA) and row-gpios D0..D5 pulled down, `wakeup-source`.
   `tools/gen_zmk.py` generates `mnhttn44_unibody-layouts.dtsi` (matrix transform 8 x 6, physical
   layout, 1u = 18 mm, ZMK rotation = -KiCad rotation). zmk-config: `config/mnhttn44_unibody.keymap` /
   `.conf` are the mnhttn ones with the thumb row cut to TAB, SPACE | BSPC, RET (the four LSHFT in the
   middle and the adjust layer's F11/F12 on them are gone).
   Pins from the netlist (`tools/check_matrix.py` prints the matrix grid): ROW_0..5 on XIAO D0..D5
   (P0.02, P0.03, P0.28, P0.29, P0.04, P0.05), COL_0..7 on 595 QA..QH, SCK D8 (P1.13), MOSI D10
   (P1.15), CS on D9 (P1.14), which is the XIAO SPI's default MISO: the shield's SPI pinctrl must
   leave P1.14 out and use it as the cs-gpio.
   Build, flash and the bring-up gotchas: see [Firmware](#firmware) below.
6. **Docs**: README, build guide delta (solder pins from the top only, 595 placement), mat spec.

## Firmware

### Build

- zmk-config: `~/Documents/git/github/venc0r/zmk-config`, branch **colemak** (the user's). `config/west.yml`
  pulls `venc0r/mnhttn44-unibody@main`, `build.yaml` builds `seeeduino_xiao_ble` + `mnhttn44_unibody`,
  keymap/conf in `config/mnhttn44_unibody.*`. No local build (no docker here, `bin/build.sh` there only
  builds the nice!nano splits): GitHub Actions (ZMK v0.3 workflow) on push.
- Board must be **`seeeduino_xiao_ble`**. In ZMK v0.3 (Zephyr 3.5) ZMK's
  `app/boards/seeeduino_xiao_ble.conf` turns on `ZMK_USB` / `ZMK_BLE` and the console off. `xiao_ble` is
  the plain Zephyr board and builds without error, but without ZMK USB/BLE (macOS sees only a CDC ACM
  port); even with both forced on, `USB_DEVICE_INITIALIZE_AT_BOOT` makes ZMK's `usb_enable` fail and
  output stays on BLE ("no active address for current profile").
- Keyboard name max 15 characters with BLE on: Zephyr asserts `DEVICE_NAME_LEN < CONFIG_BT_DEVICE_NAME_MAX`.
  Currently "mnhTTn44 uni" (user, 2026-12-10).
- Battery: leave `zmk,battery` to the board. ZMK v0.3 `app/boards/seeeduino_xiao_ble.overlay` sets a
  `zmk,battery-voltage-divider` on ADC 7 (1 M / 510 k, enabled by P0.14). `zmk,battery-nrf-vddh` (from the
  nice!nano keymaps) reads VDDH, which is not the battery on the XIAO.
- Shield changes land in this repo via PR; CI in zmk-config only sees them after the merge to main.
- Find the run and fetch the firmware:
  `gh run list -R venc0r/zmk-config -b colemak -L 3 --json databaseId,headSha,status`,
  `gh run watch <id> -R venc0r/zmk-config --exit-status`,
  `gh run download <id> -R venc0r/zmk-config -n firmware -D <scratchpad>/fw` (file
  `mnhttn44_unibody-seeeduino_xiao_ble-zmk.uf2`; also `settings_reset-*.uf2`).
  Build logs: `gh api --allow-escape-sequences repos/venc0r/zmk-config/actions/jobs/<job>/logs`; the log
  prints the final Kconfig, grep it for `CONFIG_ZMK_USB=`, `CONFIG_ZMK_BLE=` etc.

### Logging build (for debugging)

Branch `debug/unibody-usb-logging` in zmk-config (run 48414771839, shows up as "mnhTTn48 uni", polling on):
- `build.yaml` with only `seeeduino_xiao_ble` / `mnhttn44_unibody` / `snippet: zmk-usb-logging`,
- remove `CONFIG_ZMK_USB_LOGGING=n` from `config/mnhttn44_unibody.conf` (the user conf would win over
  the snippet).
Push the branch, the workflow runs on every push. Flash the result like any other firmware. Delete the
branch once it is no longer needed.

### Flash

1. Start a background waiter **before** asking the user to press reset:
   `until [ -d /Volumes/XIAO-SENSE ]; do sleep 1; done; sleep 2; command cp -f <uf2> /Volumes/XIAO-SENSE/`
   (`run_in_background`). `cp: ... Input/output error` at the end is normal: the bootloader reboots
   before macOS finishes the write.
2. User double-taps reset within about 0.5 s. **The XIAO's own button does not survive the hotplate; use
   SW1 on the board** (or bridge the RST and GND holes on the underside twice).
3. Verify: `system_profiler SPUSBHostDataType | grep -iE 'mnhttn|xiao'` shows the keyboard name
   (bootloader: "XIAO nRF52840 Sense", volume `XIAO-SENSE`).
   `ioreg -p IOService -r -n "<name>" -l -w0 | grep -E '\+-o '` lists the USB interfaces: normal firmware =
   HID only, logging build = HID + CDC ACM.
4. Did a single reset happen? Compare `ioreg -p IOUSB -r -n "<name>" | grep -oE 'id 0x[0-9a-f]+'` before
   and after (a re-plug changes it too, so ask the user not to re-plug in between).

## Debugging

- Serial log of a logging build: the port vanishes on every reset/re-plug, so use a loop that
  re-attaches (script file, `run_in_background`):
  `while true; do P=$(ls /dev/cu.usbmodem* 2>/dev/null | head -1); [ -n "$P" ] && cat "$P" >> log; sleep 1; done`.
  The output arrives in bursts, an empty log for a minute does not mean it hangs.
- Strip colours: `sed 's/\x1b\[[0-9;]*m//g'`. Key events look like
  `zmk_physical_layouts_kscan_process_msgq: Row: 4, col: 0, position: 4, pressed: true`.
  Which positions came: `grep 'pressed: true' | sed 's/.*position: \([0-9]*\).*/\1/' | sort -n | uniq -c`.
  Two positions within ~1 ms for one press = short between rows (same col) or cols (same row).
  Repeats 80-150 ms apart are the user tapping, bounce would be < 10 ms.
- A whole missing row (all 8 positions of one ROW) points at the XIAO side of that row; a fault per key
  points at switch or diode.
- 3V3 wired onto a row pin presses the whole row (all 8 cols), do not mistake that for a short. Tweezers
  3V3 → Dn is the live test for a row (top row 3rd pad from the left → bottom row Dn); the 2nd top pad
  is GND, hitting it resets the controller.
- Harmless: `Failed to set output 0 to 0: -11` (595 driver refuses SPI from the kscan interrupt,
  `-EWOULDBLOCK`, so only the first scan after a wake sees every column high, debouncing drops it; the
  re-gret has the same, no polling needed). `Not sending, not connected to active profile` /
  `no active address for current profile` is BLE with no host, fine while USB is the output.
- Idle (nothing pressed) the matrix keeps all columns high: every COL pin reads ~3.3 V. While a key is
  held the DMM shows only the scan average (~0.15 V) on rows and cols.

### Measurements the user can do (USB off unless noted)

- Short test, continuity, nothing may beep: 3V3-GND (C1 pads), D0..D5 each to GND, D0-D1 ... D4-D5,
  595 pins 15 and 1..7 each to GND.
- Reset: RST hole (underside) ↔ SW1 RST pin always beeps; SW1 RST ↔ GND only while SW1 is pressed.
- Chain of one key, continuity: switch hole of pin 2 -> 595 COL pin; switch hole of pin 1 -> diode anode
  (pad without stripe); diode cathode (stripe) -> XIAO Dn. Diode test anode->cathode ~0.5-0.7 V
  (1N4148W measured 0.544 V). The switch footprint has two plated holes per pin plus SMD contact pads.
- Battery path: BAT− ↔ GND always; BAT+ ↔ SW2 middle always; SW2 middle ↔ right only with SW2 on;
  SW2 right ↔ XIAO BAT+ hole always (plain trace); BAT+ ↔ BAT− never. Measure the battery voltage only
  with USB unplugged.
- A low but non-zero resistance between two rows (e.g. 160 ohm) already breaks the matrix: the pull-down
  is ~13 kOhm, a few kOhm pulls the neighbour above the input threshold. Use the 20k range, not only the
  beeper.
- The DMM cannot resolve trace resistance (~0.3 ohm per 150 mm), so locating a short by ohms fails;
  inspect the closest spots instead (XIAO D0/D1 pads 0.74 mm apart, diode cathodes 0.8 mm apart).

### Hotplate lessons (both boards)

Everything reflowed on a hotplate, XIAO included, left joints that only close under probe pressure.
After the hotplate, always touch up with the iron: the XIAO castellated pads (board 2: D1 open, board 1:
D0/D1 bridged), the RST and BAT+ holes under the XIAO (board 1: RST hole had no contact to the module),
and the switch contacts. The XIAO's own reset button does not survive the hotplate; use SW1.

A continuity beep proves little for those joints: the probe presses module and pad together. The
decisive test is live: tweezers 3V3 → Dn on the XIAO presses the whole row in the log; if that works but
the keys of that row do not, re-solder the Dn castellation.

### Pictures for the user

- Coordinates and net of any pad: `kicad-cli pcb export ipcd356 -o board.d356 <pcb>`, then grep the
  ref (`U1`, `U2`, `C1`, `SW1`, `SW2`, `BAT+1`, `BAT-1`, `D_L_4_n`) or net (`/ROW_1`). `UNITS CUST 0`:
  X/Y are 0.0001 inch with Y negated, so mm = X * 0.00254, -Y * 0.00254 (page coordinates, same as
  the SVG below).
- `kicad-cli pcb export svg --mode-single --layers F.Cu,B.Cu,F.SilkS,Edge.Cuts --page-size-mode 1
  --exclude-drawing-sheet` (viewBox = A4 page in mm = board coordinates). Crop by rewriting
  `width`/`height`/`viewBox`, add a dark background rect, append `<rect>`/`<circle>`/`<text>` (text with
  `paint-order:stroke` halo so it reads over tracks), render with
  `magick -density 600 x.svg -flatten +repage x.png`, join panels with `+append`, `open` it.
  Underside: `--mirror` with `B.SilkS`, x' = 297.0022 - x.

## Reference numbers

mnhTTn48 board (`mnhttn.kicad_pcb`): panel 258 x 106 mm, one half main block ~112 x 88 mm,
thumb cluster adds 18 mm below. Switch footprint `Cherry_MX_ULP_Human`: 4 SMD contact pads
+ 4 plated holes (drill 1.016 mm) and two milled pockets. The ULP is surface mount (user,
2026-11-22), soldered from the top, nothing reaches below the board.

Cherry MX ULP (datasheet MX6C-T3NB): 3.9 mm total height, 13.08 x 13.6 mm, 1.8 mm travel.
Design guideline VR-00103: silicone dampening mat shore A40-60, 0.5 mm, cutout 13.4 x 13.9 mm
per switch. Keycap bump 0.38 mm recommended.

Notebooks (`tools/notebooks.json`, origin = top left corner of the keyboard well, y down):
- MacBook Pro 14 M6 (312.6 x 221.2 x 15.5 mm chassis). Measured 2026-11-21 from a pencil rubbing
  of the deck on the 1:1 print, scanned at 600 dpi (23.62 px/mm, print scale confirmed 100 %):
  well 280.3 x 115.2 mm, chassis x -16.1..296.4; Touch ID x 260.6-277.1 y 3.2-17.2; speakers
  beside the well from y 0 (key top edge) to y 109.7 (user's mark); trackpad top edge y 118.6,
  x 74.7-205.7 from the rubbing; measured on the MacBook it is 130 mm wide (user, 2026-11-22),
  now x 75.15-205.15, centred on the well. Scan mapping used: svg_x = 5 + (scan_y - 283) / 23.62, svg_y = 5 + (4560 - scan_x)
  / 23.62 (print was landscape on A4 portrait, dashed key extent box as registration).
- XPS 13 9300: 295.65 mm wide, keyboard edge to edge, key pitch 19.05 x 18.05 mm. User limit for
  a board that does not overhang: 296 x 190 mm. Not binding for a ~236 x 120 mm board.
- The `mbpulp` try's MBP estimates (keycap 16.2 x 16, pitch 19.0 x 18.5) are unverified.

## KiCad on this Mac (carried over from mnhTTn48)

- KiCad 10 from the Homebrew cask, `kicad-cli` on PATH. No GUI control from the agent, edit
  `.kicad_pcb` / `.kicad_mod` by script and verify with `kicad-cli`.
- `kicad-cli` cannot create a project or update footprints from the library. Patch embedded
  footprints by script, let the `lib_footprint_mismatch` DRC check prove board == library.
- Every `kicad-cli` run rewrites `*.kicad_prl`. Revert it before committing.
- `mise run fab` writes the JLCPCB files. The parent's Makefile exported drills as Gerber and expected
  `.gbr` names that do not match the Protel extensions; replaced 2026-11-22. `board/Makefile` replaced by
  mise tasks on 2026-12-24 (user: only mise): `schematic`, `drc [--details]`, `zmk`, `fab`,
  `check:baseline`, `check`, `firmware`. Output of `fab` identical to the old `make fab` apart from dates.
- `mise run check:baseline` / `mise run check`, i.e. `board/check.sh generate <dir>` / `compare <a> <b>`: DRC JSON, gerbers, drills, position file,
  600 dpi rasters. Acceptance: everything PASS except the deltas the change is supposed to make.
- Track moves need a zone refill afterwards (`kicad-cli pcb drc --refill-zones --save-board`).
- `mnhttn44-unibody.kicad_dru` accepts the ULP pads and XIAO pads straddling their pocket edges.
- Footprint library nickname stays `mnhttn` (footprints and the dru rule reference `mnhttn:`).
- Quick SVG preview without a browser: `qlmanage -t -s 1600 -o <dir> file.svg` writes `file.svg.png`
  (square thumbnail, crops wide pages). For the board: `kicad-cli pcb export svg --layers
  F.Cu,B.Cu,Edge.Cuts --page-size-mode 2 --exclude-drawing-sheet` then `magick -density 220 x.svg
  -background white -flatten x.png` (ImageMagick renders SVG itself, PDF would need ghostscript).
- pcbnew API lessons (for `tools/gen_pcb.py`): pad angles in the file are absolute (frame rotation
  added), `FootprintLoad` gives a library footprint, set `SetFPID(LIB_ID("mnhttn", name))` for the parity
  check. KiCad does not treat two pads with the same number as connected unless copper joins them (the
  PushSwitch pins get a bridge track). Netlist names with `/` show up as `{slash}` in the parity report,
  so pads on `unconnected-*` nets are left without a net. The XIAO footprint's oval pads carry a
  drill offset of 0.475 mm, their copper extends to |x| 9.47 mm, not 9.0.
- Matrix: ROW_0..5 sit on D0..D5 (XIAO pins 1..6), COL_0..7 on the 595 outputs QA..QH. The ZMK
  row-gpios / col-gpios lists follow it.
- Electronics placement (user, 2026-11-22): the XIAO sits in the top left corner with the USB-C
  pointing left out of the board, so it can be charged while typing (pointing at the hinge would
  push the plug into the screen). XIAO centre at well (8, 0.5), rotation 90: the castellated pad
  rows become the top row (5V, GND, 3V3, MOSI, CS, SCK, D7, left to right) and the bottom row
  (D0..D6). Reset switch below it (well (13, 20)). Power switch SW2, battery pads and the battery
  (size still open, no outline drawn) sit in the centre above the 74HC595 (user, 2026-11-22: there is
  room there): SW2 at well (centre - 24, 0.8), pins up, locating pins just below the GND strip
  line (NPTH holes need 0.725 mm to a line), pads at (centre - 22 / - 16, 8), battery
  right of the pads over the register risers. The 74HC595 stays in the
  centre.
- Diodes are SOD-123 (1N4148W, the mnhTTn48 footprint `Diode_SOD123`, pads 1.8 x 1.5 at +-1.7),
  because the user has those in stock (2026-11-22; before: SOD-323 1N4148WS). Block columns
  2.3 mm apart (0.8 mm between pads for hand soldering), innermost column kept at centre -/+ 3.7
  and the block grown outwards (`BLOCK_DX0` 12.9), because the right thumb bus hops over the
  centre at cx + 1.0; cathode via 1.6 mm below the pad centre (a via 1.15 mm beside the column
  needs that to clear the 1.5 mm wide pad).
- `tools/gen_schematic.py` also rewrites `board/mnhttn44-unibody.kicad_pro` from its KiCad 8
  template; the tracked file is KiCad 10's, restore it with `git checkout` unless the template
  changed on purpose.
- Local firmware build: `mise run firmware [--config ../zmk-config/config]` (user, 2026-12-23: podman,
  not docker; reproducible as a mise task). Same steps as ZMK v0.3.0's `build-user-config.yml`
  (image `zmkfirmware/zmk-build-arm:stable`), workspace from ZMK's own manifest in `.zmk/`, this
  checkout via `ZMK_EXTRA_MODULES`, so a branch builds before it is on `main`. Mount it as
  `/mnhttn44-unibody`: `zephyr/module.yml` has no `name`, Zephyr takes the folder name, and
  `/module` collides with ZMK's own `zmk/app/module` ("No shield named ..."). The image is
  2.3 GB; the podman VM disk (93 GB) was full on 2026-12-23, `podman image prune` freed 23 GB.
- `tools/gen_pcb.py` output is not byte-identical to the tracked PCB (footprint order, UUIDs), but
  `board/check.sh compare` shows the same DRC, pos.csv and pixel-identical layers (2026-12-23).
  Gerber X2 `TF.ProjectId` carries the project name, so a rename changes that line in every file.
- Routing lessons (central diode scheme, 2026-11-22): vias need 1.0 mm pitch and 0.725 mm to the
  next track centreline (clearance 0.2, via 0.8, track 0.25), hole clearance 0.575. Tracks that
  share a gap must be nested: the line on the lowest level takes the via nearest the block /
  turns last, otherwise it passes under the other vias (crossbars, band -> margin turn). Between
  splayed cells the band tracks need a staircase in the outer cell (the next cell sits 1-8 mm
  higher or lower), straight segments cross. The staircase lanes must end before the next cell
  starts (middle -> index has no gap, 4 lanes need a 0.5 mm pitch). Tracks run parallel to the
  switch inside a cell and horizontally between cells (user, 2026-11-22). The COL bus does the
  same: it steps to the next cell's bus height inside that cell, parallel to its side edge
  (COL_STEP_X). COL_0 enters register pin 15 straight from a via above it, +BATT runs on F.Cu as
  the top strip line 0.75 mm above SCK (aesthetic review, user picked items 1, 3, 5). The lanes
  turn straight into their register vias where they reach the via height (REGISTER_VIAS), no
  detour over the top any more (user). Strip vias above the register climb left to right (GND,
  3V3, MOSI, CS, SCK): 3V3 rises from VCC pin 16 (SRCLR pin 10 hangs on the tie under the chip and
  feeds C1), the GND line ends left of it and drops to C1's height, then runs on B.Cu past ~OE
  pin 13 to a via at C1's GND pad; a short riser right of the chip joins C1 and GND pin 8 (user:
  sort those vias, variant A, GND need not run out to the right). The 3V3 stub enters C1 from
  below so it does not overlap the GND line. C1 sits
  above the pin row (centre + 6.5, 3 mm higher) with room on all sides (user: too tight before).
- Switch cell copper (ULP footprint, local): pins and pockets at x -2.4..4.6, y 0.4..4.2 on both
  layers; housing pads on F.Cu only at x -7.0..-5.4 (y -5.8..-2.0 and 3.0..6.0) and x 5.3..7.0
  (y -5.95..-4.1 and 4.1..5.95). So B.Cu is free across the cell, F.Cu only in the row gap
  (y 6.3..10.7 with the next row's pads) and at |x| > 7.3. Tracks enter the pads outside the
  pockets: (0.41, 3.65) / (1.75, 3.65) below them, (2.165, 0.75) above pad 2.
- Layer choice (via reduction, 2026-11-22): a crossing on one layer costs two vias, so pick the
  layers by what has to cross. Anode lines cross the COL lanes and the cathode buses, so they
  live on F.Cu and both of those on B.Cu. The row 3 lines leave the inner key right above the
  thumbs on F.Cu, so the thumb anodes stay on B.Cu and their diodes sit in an outer block column
  where no B.Cu bus is in the way. The bottom band order is fixed by the XIAO pad order (D0..D5
  left to right, so ROW_0 is the lowest line); the right block then needs the thumbs' column
  outermost to be hopped once, the left block's buses always cross the lines above their own.
- `Frame.ly_at` finds where a local vertical reaches a global y. Thumb COL lines use
  `point_at_y` (point of a local vertical at a given y of another frame) instead of fixed cell
  corners, the thumbs are rotated 8 deg against the inner column.
  The top strip only carries GND, 3V3, MOSI, CS, SCK (B.Cu at
  0.75 mm pitch, well y -1.4 .. -4.4). +BATT, RST and the SW1 GND leave the XIAO on F.Cu
  through the gaps between the bottom-row pads (D2/D3, D4/D5, D5/D6).
- Checks (2026-11-22): `tools/drc.sh` also runs `tools/check_matrix.py`, which follows every key
  through the netlist (switch pad 2 -> COL net -> 595 output, pad 1 -> diode anode, cathode -> ROW
  net -> XIAO D0..D5) and compares with `tools/matrix.json`: 44 keys, 44 positions, 0 errors; a
  broken copy of matrix.json is reported key by key with exit code 1. Board = schematic is
  covered by the parity check. 3D render (`kicad-cli pcb render`): no parts on the underside, but
  the ULP switch, XIAO and reset switch footprints carry no 3D model (XIAO and SKHLLC STEP files
  sit unused in `board/3d`). Plated holes reach the underside inside the keyboard well: the XIAO's
  20 pads (well x -0.6..15.6, y -7.1..8.1) and the two battery pads (y 8). Solder there can bulge
  below the board over the notebook's top key row; trim flush / solder from the top, or make the
  battery pads SMD, once the keycap gap (pad thickness) is known.
- JLCPCB check (2026-11-22, their capabilities page and KiCad 9 export guide): DRC on a copy of the
  project with copper-to-edge 0.2 (also 0.3), PTH-to-track 0.28, pad hole-to-hole 0.45, silkscreen
  1.0 mm / 0.15 mm: 0 violations after the battery pad labels grew from 0.8 / 0.1 mm to 1.0 / 0.15.
  Open, all inherited from the mnhTTn48 footprints: ULP and XIAO through-hole pads have a 0.19 mm
  annular ring (1.397 / 1.016), JLC wants 0.20 (0.18 absolute minimum, 0.25 recommended); their
  plated holes are cut by the switch pockets / XIAO cutout, which JLC does not document for
  internal cutouts (castellation-like); pocket inner corners have r 0.38 mm, a milling cutter
  rounds them to about 0.5 mm. Order: 2 layers, 1.6 mm, 284.3 x 190 mm.
- DRC with `--schematic-parity` takes ~20 s and needs the `.kicad_sch` next to the board.
- Printing (user, 2026-11-22): macOS prints an SVG about 1 % small (100 mm bar measured 99 mm) and
  offers no scale above 100 %. A print of the PDF measured 103 mm although the PDF is exact
  (rendered at 10 px/mm both bars are 1000 px + line caps): borderless paper or "fill" scaling in
  the print dialog. The drawing now has a vertical ruler too and says "A4 (not borderless)". With
  plain A4 at 100 % the user still measured 101 mm: the old bars had round caps (+0.4 mm end to
  end), now butt caps and 0.1 mm ticks every 10 mm. What is left is printer tolerance (about 1 %,
  often only in the paper feed direction); compensate with the scale field below 100 % if both
  rulers agree.
  `layout.py` therefore also writes `docs/images/layout.pdf` through
  `tools/svg_to_pdf.py` (own SVG subset, Courier text, `/PrintScaling /None`). No SVG->PDF tool
  (rsvg, inkscape, gs) is installed, ImageMagick cannot read PDFs without gs; preview a PDF with
  `qlmanage -t -s 1600 -o <dir> file.pdf`.

## Boards

Two boards from the 2026-11-22 JLCPCB order (1.6 mm, Touch ID window), both reflowed on a hotplate.

### Board 2 (2026-12-22)

- Fully assembled, everything on the hotplate. Short tests clean. Reset via SW1 and bootloader worked
  at once.
- Logging test: 36/44, all 8 ring finger keys (ROW_1) missing. Diodes right way round (0.544 V), D1 to
  cathodes continuous, 3V3 → D1 pressed the whole row → cold joint at the D1 castellation. Re-soldered:
  **all 44 keys work**.
- Battery path continuity OK (BAT+ → XIAO only with SW2 on). Battery fitted, charge LED lights on USB.
- Normal firmware flashed (colemak run 48432273725), shows up as "mnhTTn44 uni".
- zmk-config `79da96b` (colemak, pushed 2026-12-22): `vbatt` / `zmk,battery-nrf-vddh` removed from
  `config/mnhttn44_unibody.keymap`, so the board's voltage divider is used. Flashed 2026-12-23 (run
  51193677767). `mnhttn.keymap` and `re-gret.keymap` still carry the same override.
- Battery: 100 mAh LiPo, the XIAO charges with 50 mA (P0.13 open), about 2-2.5 h from empty.
- Next: BLE test (USB off, SW2 on, pair "mnhTTn44 uni"), battery level via BLE.

### Board 1 (2026-12-10 .. 17)

- Done and verified: XIAO, 595, power, reset (after re-soldering the RST hole on 2026-12-17), battery
  path continuity, all 44 positions worked when bridged by hand before the switches went on, D0/D1
  solder bridge fixed (160 ohm at first, then hard; showed up as pinky and ring keys pressing together).
- Switches were reflowed on a hotplate (very little solder on the contacts), then soldered from below.
  No shorts. **Only 15 of 44 keys register**: 2 5 J L U Z T G E I . / Tab Spc Ret.
  Missing: 1 3 4 6 7 8 9 0 Q W F P B ; A R S M N O Y X C D V K H , Bsp. Every row and column has a
  working key, so traces, 595 and XIAO are fine; the fault is per key.
- Key 1 (SW_L_4_2): the switch closes between its holes when pressed, yet no event. Suspect the hotplate
  re-melted the diodes (shifted, lifted or cold joints) or lifted switch pads. Next: measure the chain of
  key 1 and look at the diodes under a loupe.
- Flashed: the logging build. Battery not fitted.

## Open items

- Later, once keycaps exist: keycap top vs deck on both notebooks; rest pads only after that
  (user, 2026-11-22: no thoughts on pads for now).
- Done 2026-11-22: print test and fit test of `docs/images/layout.pdf` on the notebooks OK
  (user). 44 keys, gap 41.5, thumbs 8,1, outline, trackpad 130 mm + 0.5 clearance.
- Board outline (`board` block in `tools/notebooks.json`, polygon in `board/layout.json`):
  x -2..282.3, top rest strip 10 mm (MBP deck between well and hinge is 12 mm, 2 mm kept free;
  XPS has 7 mm but the board sits wherever it fits there), bottom edge at y 180 so the board
  uses the full XPS depth of 190 mm (user: an edge under the palms would be annoying), trackpad
  notch x 74.65-205.65 (trackpad + `trackpad_clearance` 0.5 per side) open from y 118.6 to the
  bottom edge, so the board is a U with two palm
  rest legs. Window above Touch ID (`holes` in `board/layout.json`), so the top rest strip stays
  whole (user: hole, not a corner cut): x 261.2..277.6, y 2.7..17.7 = Touch ID +
  `touch_id_clearance` 0.5, but the left edge at `touch_id_hole_x0` 261.2, 0.6 mm inside the Touch
  ID key, because SW_L_4_1's housing pad reaches x 260.73. A 4.7 mm bar stays right of it.
  284.3 x 190.0 mm, every corner (holes too) rounded with 3 mm in Edge.Cuts.
  Still to measure on both notebooks: keycap top vs deck (pad thickness follows from it), MBP
  palm rest depth available beside the trackpad.
- Thumb keys 30 / 47 sit on the trackpad notch edge with no rim (switch body still 2 mm away).
- Schematic files are KiCad 8 format (version 20231120) like the parent; KiCad 10 reads them
  and will rewrite them on save. `kicad-cli sch erc` creates `board/*.kicad_prl`, gitignored.
- Board: GND zones, silkscreen labels. Print check: `docs/images/layout.pdf` (A4, board outline
  centred) and the board itself (`kicad-cli pcb export pdf --layers Edge.Cuts,F.Cu`, A4 sheet).
- Battery placement (top side or pocket), must keep the underside flat.
- Whether the mat alone keeps notebook keys from actuating under ~100 g of board.
- Order history: parts ordered 2026-11-22 (74HC595D, 100 nF 0603, keycaps, rest pads). The first PCB
  order was cancelled the same day because the board covered Touch ID (the outline only had the
  trackpad cut out, `layout.py` checks keep-outs against the keys, not the outline); reordered with the
  Touch ID window.
