# Meow
ESP Meow Button

## Features

* Physical pushbutton for manual playback of two sounds
* Web interface for configuration and controls
* OTA firmware updates
* Displays:
  * Play Sounds
  * Stop Sounds
  * Volume Control
  * Over the Air Update
## Hardware

### ESP32

Classic ESP32-WROOM / ESP32 DevKit.

### MAX98357A

| MAX98357A   | ESP32   |
| ----------- | ------- |
| BCLK        | GPIO26  |
| LRC / WS    | GPIO25  |
| DIN         | GPIO22  |
| VIN         | 5V      |
| GND         | GND     |
| OUT+ / OUT- | Speaker |

### Pushbutton

| Button     | ESP32  |
| ---------- | ------ |
| One side   | GPIO33 |
| Other side | GND    |

The button uses the ESP32 internal pull-up.

## Software

* ESPHome
* ESP32
* ESP-IDF framework
* ESPN API
* MAX98357A I2S amplifier

## Audio

The sounds are stored in the project and compiled into the ESP32 firmware.

Current file:

```text
sounds/lion.mp3
sounds/meow.mp3
```

The file is referenced by the ESPHome `media_player` configuration.

## Project Structure

A typical project layout is:

```text
meow/
├── meow.yaml
├── sounds/
│   └── lion.mp3
│   └── meow.mp3
└── README.md
```
