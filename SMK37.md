# LOOM-8 on the M-VAVE SMK-37 (Pro / Elite / MKE)

Ported to the M-Vave SMK-37 by andrii.tsyhanok (ra5ta).

This port brings **LOOM-8** (`fm1-loom`) to the M-VAVE SMK-37 family (`SMK-37 Pro`, `SMK-37 Elite`, and `MKE`) while keeping the M-VAVE FM-1 firmware 100% byte-identical when built without `--board smk37`.

## Supported Models & Packages

All three SMK-37 variants share the same AC7916A hardware and pinout; they differ only in their stock M-UPGRADE USB-MIDI identity string:

| Variant | Stock Identity | Package File |
| --- | --- | --- |
| **SMK-37 Pro** | `SMK-37 Pro_016` | `loom-smk37.fwsc` |
| **SMK-37 Elite** | `SMK-37 Elite_016` | `loom-smk37-elite.fwsc` |
| **MKE** | `MKE_016` | `loom-smk37-mke.fwsc` |

Every SMK-37 `.fwsc` package uses the 36-block (`0x30`-byte stride) marker header expected by the SMK-37 SPL/upgrader (`fm1pkg_make.py --board smk37 --model pro|elite|mke`).

## Building for SMK-37

```sh
./build.sh smk37 pro          # -> app/build/loom-smk37.fwsc
./build.sh smk37 elite        # -> app/build/loom-smk37-elite.fwsc
./build.sh smk37 mke          # -> app/build/loom-smk37-mke.fwsc
./build.sh smk37 all          # builds all three SMK-37 packages
```

Or via environment variables:

```sh
BOARD=smk37 MODEL=pro ./build.sh
BOARD=smk37 MODEL=elite ./build.sh
BOARD=smk37 MODEL=mke ./build.sh
```

Building for the original FM-1 is unchanged:

```sh
./build.sh                    # -> app/build/loom.fwsc (FM-1)
```

## Installing on SMK-37

Install over USB-MIDI using `base/tools/fm1_install.py` (or the web installer):

```sh
python3 base/tools/fm1_install.py app/build/loom-smk37.fwsc
python3 base/tools/fm1_install.py --info
```

- **Recovery / Update Mode**: Hold **OCT−** and **OCT+** for 5 seconds (or while powering on) to enter the Felucca update loader (`ota-SMK-37 Pro_900` / `ota-SMK-37 Elite_900` / `ota-MKE_900`).
- **Hardware Calibration**: Hold **OCT−** and **OCT+** at power-on when prompted to calibrate panel buttons and encoders (`PANEL_MAGIC = "PAN7"`, 18 buttons / 8 encoders).

## Control Mapping (SMK-37 vs FM-1)

### Encoders (Knobs K1–K8)

| SMK-37 Encoder | LOOM-8 Role | Notes |
| --- | --- | --- |
| **K1** | Master Volume | Virtual master pot (`0..1023`, 24 steps/detent; starts at unity) |
| **K2** | `SELECT` | Page turn / list cursor / with `HOME` (`PATCH` or `KNOB BANK`): tempo |
| **K3** | `ALGORITHM` | Track select / list value / with `EDIT` held: engine select |
| **K4** | `PRESETS` | Preset / sound / effect / with `HOME`: scene select |
| **K5** | `KNOB 1` | Page parameter 1 / step velocity / trick 1 |
| **K6** | `KNOB 2` | Page parameter 2 / step length / trick 1 value |
| **K7** | `KNOB 3` | Page parameter 3 / step condition / trick 2 |
| **K8** | `KNOB 4` | Page parameter 4 / step pitch / trick 2 value |

### Buttons (18 Buttons)

| SMK-37 Button | Matrix ID | LOOM-8 Role |
| --- | --- | --- |
| **<** (Left) | 0 | Previous page in the current page group (`page_turn(-1)`) |
| **>** (Right) | 1 | Next page in the current page group (`page_turn(+1)`) |
| **FADER BANK** | 2 | Cycle fader parameter bank (`LEVEL` → `CUTOFF` → `SEND 1` → `SEND 2`) |
| **KNOB BANK** | 3 | Secondary `HOME` / shift modifier, and shifts faders to tracks 5–8 while held |
| **OCT−** | 4 | `OCT-` (bar / octave down / step nudge / step-rec back) |
| **OCT+** | 5 | `OCT+` (bar / octave up / step nudge / step-rec rest) |
| **ARP** | 6 | `ARP` (Players / Weave; with step held: Tricks) |
| **NOTE REPEAT** | 7 | `LFO` (Track LFO / Global LFO) |
| **SCALE** | 8 | `SEL` (Open parameter & action list / confirm prompt) |
| **CHORD** | 9 | `ENV` (Amp envelope / Filter / Filter envelope) |
| **GLOBE** | 10 | `GLO` (Mix / Master EQ / Compressor / Setup / Status) |
| **BT** | 11 | `SAVE` (Save project; hold + white key/pad 1–3 for slot, 1–16 for user preset) |
| **PATCH** | 12 | `HOME` (Arrange / Song; hold for shift shortcuts; cancel prompt) |
| **PARA** | 13 | `EDIT` (Engine pages; with step held: parameter locks) |
| **FX** | 14 | `FX` (Character / Sends / FX I / FX II / Throws) |
| **SEQ** | 15 | `SEQ` (Steps / Bar; hold on Steps to play notes; tap with step held for Chord mode) |
| **PLAY** | 16 | `PLAY` (Start / stop transport; with `HOME`: redo) |
| **REC** | 17 | `REC` (Step record when stopped; live record / motion punch-in while playing; with `HOME`: undo) |

### 37-Key Velocity Keybed & 16 RGB Pads

- **Inner 27 Keys (`F3..G5`, keys 5..31)**: Mapped to the FM-1's 27-key layout (`0..26`) with full velocity sensitivity (`1..127` from the dual-contact keybed timer and factory `USRTRIM` curve at `0xC1000`).
- **Outer 10 Keys (`C3..E3` keys 0..4 and `G#5..C6` keys 32..36)**: Play and step-record chromatic notes below `F3` and above `G5` on melodic tracks and the conductor (`AUX_BRAIN`), trigger drum sounds on kit tracks, and fire throws on `AUX_PUNCH` / `Throws`.
- **16 Velocity-Sensitive RGB Pads**:
  - **Step Grid Mode** (on `Steps`, `Bar`, `Arrange`, `Song`, `Weave`, `Global LFO`, or while `SAVE` is held): Pad 1–8 (top row) and Pad 9–16 (bottom row) map directly to steps/scenes/slots 1–16 (`WHITE_K[0..15]`).
  - **Play Mode** (on sound/play pages, or on `Steps` with `SEQ` held or recording): Bottom row pads play white keys 1–8, top row pads play white keys 9–16 with pad velocity (`1..127`).
  - **RGB Pad LEDs**: Driven in the selected track's colour (`trk_ink`), showing active steps, scenes, mutes, playhead (bright white on the current step), and fader bank (`1..4` when `FADER BANK` is held).

### 4 Faders & Pitch / Mod Wheels

- **4 Faders (`F1..F4`)**: Control tracks 1–4 (or tracks 5–8 while **KNOB BANK** is held) with soft takeover (pickup within ±6) and deadband filtering:
  - Bank 1: Track `LEVEL`
  - Bank 2: Filter `CUTOFF`
  - Bank 3: `SEND 1` (FX I)
  - Bank 4: `SEND 2` (FX II)
- **Pitch Wheel**: Self-calibrating center at boot with deadzone; bends the active instrument track (`±200` cents).
- **Mod Wheel**: Self-calibrating rest minimum at boot with deadzone; controls the active instrument track's LFO amount (`TP_LAMT`, `0..127`).

## Flash Map & Safety Guards (SMK-37 1 MiB NOR)

| Offset Range | Size | Region | Policy |
| --- | --- | --- | --- |
| `0x00000–0x03FFF` | 16 KB | Bootloader / SPL / `isd_config` | **NEVER** touched (`FL_PROTECTED`) |
| `0x04000–0x9CFFF` | 612 KB | Firmware application XIP (`loom.bin`: ~548 KB) | Written by update loader only (`FL_APP`) |
| `0x9D000–0xAEFFF` | 72 KB | Store objects `0..8` (`OBJ_PANEL`, `OBJ_PRESETS`, `OBJ_PROJ0 + 0..6`, 9 A/B pairs) | `FL_DATA` |
| `0xAF000–0xAFFFF` | 4 KB | Cross-port ownership tag (`SMK37DATALOOM8\0\0`) | `FL_DATA` |
| `0xB0000–0xB0FFF` | 4 KB | Reserved (BLE bond area) | Skipped by store & ownership wipe |
| `0xB1000–0xBAFFF` | 40 KB | Store objects `9..13` (`OBJ_PROJ0 + 7..11`, 5 A/B pairs) | `FL_DATA` |
| `0xBB000–0xBFFFF` | 20 KB | M-UPGRADE OTA loader staging (`0xBB000..0xBFEEF`) + record (`0xBFF00`) | `FL_OTA` |
| `0xC0000–0xC0FFF` | 4 KB | `BTIF` (factory Bluetooth config) | **NEVER** touched (`FL_PROTECTED`) |
| `0xC1000–0xC1FFF` | 4 KB | `USRTRIM` (`trimdat`: factory key/pad/wheel calibration) | **NEVER** touched (`FL_PROTECTED`, read-only) |
| `0xC2000–0xD3FFF` | 72 KB | Store objects `14..22` (`OBJ_PROJ0 + 12..20`, 9 A/B pairs) | `FL_SMP` |
| `0xD4000–0xE9FFF` | 88 KB | User sample bank windows (`SMP_REG0=64 KB`, `SMP_REG1=16 KB`, `SMP_REG2=8 KB`) | `FL_SMP` (`PLAT_XDATA0`) |
| `0xF4000–0xFDFFF` | 40 KB | `USR` (stock resources kept for rollback) | **NEVER** touched (`FL_PROTECTED`) |
| `0xFF000–0xFFFFF` | 4 KB | `key_mac` (factory MAC / chip key) | **NEVER** touched (`FL_PROTECTED`) |
