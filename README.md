# Three Reasons, Please

I made this as a birthday gift for my girlfriend. Every time she presses the button, it tells her **three random things I love about her**. That's where the name comes from: three reasons, please.

Inside is a **Raspberry Pi Pico** and an MP3 module. One press plays three randomly chosen clips from a microSD card, one after another, and no clip repeats until every clip has been played once.

<table>
  <tr>
    <td align="center" width="33%"><img src="docs/images/before-hygge-knap.jpg" alt="The original store-bought HYGGE-KNAP talking button in its box" width="260"><br><sub><b>The starting point:</b> a store-bought "HYGGE-KNAP" talking button</sub></td>
    <td align="center" width="33%"><img src="docs/images/inside-build.jpg" alt="The opened case with the Pico, MP3 module, speaker and button wiring, connected to a laptop over USB" width="260"><br><sub><b>The rebuild:</b> original electronics out, Pico + MP3 module + speaker in, firmware uploading over USB</sub></td>
    <td align="center" width="33%"><img src="docs/images/bottom-batteries.jpg" alt="The bottom of the finished device with a 3×AAA battery holder and the speaker grille" width="260"><br><sub><b>Finished:</b> runs on 3×AAA batteries, speaker grille on the bottom</sub></td>
  </tr>
</table>

![What happens when you press the button](docs/images/how-it-works.svg)

## Features

- **One button, three clips.** Each press plays three clips in a row.
- **No repeats.** Clips already played this round are skipped until all of them have been used, then the list starts over.
- **Waits its turn.** It reads the MP3 module's `BUSY` pin and only starts the next clip once the current one has finished.
- **LED feedback.** An LED toggles on every press, so you can see the press was registered.
- **Simple debounce.** Only the moment the button goes down counts (not the release), checked every 20 ms.

## Hardware

| Part | Purpose |
|------|---------|
| "HYGGE-KNAP" talking button | The case, the big button and the speaker grille (original electronics removed) |
| Raspberry Pi Pico (RP2040) | Runs the firmware |
| FN-M16P MP3 module | Plays the clips from a microSD card |
| microSD card | Holds the audio clips |
| Small speaker | Connected to the module's `SPK1` / `SPK2` |
| Push button | Starts the three clips |
| LED + resistor (about 330 Ω) | Shows each press |
| 3×AAA battery holder (about 4.5 V) | Powers everything, so no cable is needed |

### Wiring

![Wiring diagram](docs/images/wiring.svg)

| Pico pin | Connects to | Set in `src/main.cpp` as |
|----------|-------------|---------------------------|
| GP16 (UART0 TX) | FN-M16P `RX` | `UART_TX_PIN` |
| GP11 | FN-M16P `BUSY` | `BUSY_PIN` |
| GP15 | Push button, other leg to GND | `BUTTON_PIN` |
| GP13 | LED (through the resistor), other leg to GND | `LED_PIN` |
| VSYS / GND | 3×AAA battery pack `+` / `−`, also FN-M16P `VCC` / `GND` | — |

The button uses the Pico's internal pull-up resistor, so no extra resistor is needed for it.

The finished device runs on **3×AAA batteries (about 4.5 V)**, wired to the Pico's `VSYS` pin. `VSYS` accepts roughly 1.8–5.5 V and the FN-M16P runs on about 3.2–5 V, so the pack can feed both directly.

## Tech stack

- **C++** with the **Arduino** framework
- **[PlatformIO](https://platformio.org/)** for building and uploading
- **[Arduino-Pico core](https://arduino-pico.readthedocs.io/)** (earlephilhower) for RP2040 support
- **UART** at 9600 baud to talk to the FN-M16P

## Getting started

### 1. Prepare the microSD card

Put the audio clips on the card, numbered `001.mp3`, `002.mp3`, … `006.mp3`. The module plays tracks by number, and on many of these modules that number follows the **order the files were copied**, so copy them one by one in order.

The firmware currently picks from **6 clips**. To use a different number, change the `6`s in `src/main.cpp` (the size of `littleArray`, the range in `random(0, 6)` and the reset check).

### 2. Install PlatformIO

The easiest way is the [PlatformIO extension for VS Code](https://platformio.org/install/ide?install=vscode). This repo already recommends it in `.vscode/extensions.json`, so VS Code will suggest it when you open the folder.

### 3. Build

From the project folder:

```bash
pio run
```

The first build downloads the RP2040 toolchain, so it takes a while. Later builds take a few seconds.

### 4. Upload to the Pico

Plug in the Pico while holding its **BOOTSEL** button, then run:

```bash
pio run --target upload
```

### 5. Press the button

Wait about 2 seconds after power-up (the module needs time to read the SD card), then press the button and listen.

## How it works

The Pico sends the FN-M16P an 8-byte "play track N" command over UART:

```
7E FF 06 03 00 00 NN EF
```

`7E` and `EF` mark the start and end, `03` means "play track by number", and `NN` is the track number. The full flow is in `loop()` in `src/main.cpp`:

1. Detect a new button press (the pin goes from HIGH to LOW).
2. Toggle the LED.
3. Three times: wait until `BUSY` is HIGH (nothing playing), pick a random clip that hasn't played yet this round, and send the play command.
4. Once all 6 clips have been used, clear the "already played" list.

## Project structure

```
ThreeReasonsPlease-/
├── src/
│   └── main.cpp          # All the firmware: pins, button handling, random pick, UART commands
├── include/              # Header files (empty for now)
├── lib/                  # Private libraries (empty for now)
├── test/                 # Unit tests (empty for now)
├── docs/
│   └── images/           # Photos and diagrams used in this README
├── platformio.ini        # Board (pico), framework (arduino) and core settings
└── .vscode/
    └── extensions.json   # Recommends the PlatformIO extension
```

## Roadmap

- Grow the clip library to **24 clips**.
- Start each round with a **"3 REASONS"** intro clip.
