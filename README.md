# ESP32-S3 I2S Audio System | Microphone Loopback & Wi-Fi Radio

![ESP32-S3 audio system with INMP441 microphone and MAX98357A amplifier](docs/cover.jpg)

### Hardware demo · Play with sound

https://github.com/user-attachments/assets/a5d7b358-de19-4c74-a59d-5fe369306a43

Listen for the repeated “hello” and counting as the speaker reproduces the input.

I built this system to get live microphone audio through an ESP32-S3 and out of a speaker while controlling background noise and acoustic feedback. The same amplifier also plays an internet radio stream using a separate sketch.

## Two ways to use the hardware

![Local loopback and separate Wi-Fi radio audio paths](docs/I2S-modes.svg)

| Mode | Firmware | PlatformIO target | What to expect |
|---|---|---|---|
| Microphone loopback | [Audio_Test.ino](Audio_Test.ino) | `loopback` | Local audio playback and a serial level meter. No network required. |
| Internet radio | [Speaker_Test.ino](Speaker_Test.ino) | `speaker` | Wi-Fi streaming through the MAX98357A using ESP32-audioI2S. |

The video demonstrates loopback. Radio playback depends on Wi-Fi and the configured station being available.

## Hardware and wiring

I used an ESP32-S3, an INMP441 digital microphone and a MAX98357A I2S Class-D amplifier with a 4 Ω or 8 Ω speaker.

![Module wiring and GPIO assignments](docs/ESP32-wiring.svg)

| Module | Power and channel | Bit clock | Word select | Audio data |
|---|---|---|---|---|
| INMP441 | VDD to 3.3 V, L/R to GND | SCK → GPIO18 | WS → GPIO17 | SD → GPIO15 |
| MAX98357A | VIN to 5 V | BCLK → GPIO3 | LRC → GPIO8 | DIN → GPIO16 |

Connect the module grounds to ESP32 ground. Connect the speaker between OUT+ and OUT−. Keep OUT− isolated from ground. The drawing shows signal connections rather than physical header positions.

<img src="docs/bench.jpg" alt="Original bench photograph of the hardware" width="420">

## How the real-time audio path works

![I2S receive and transmit signals and clock directions](docs/I2S-signals.svg)

The ESP32-S3 drives the clocks on both buses. I2S 1 captures microphone data and I2S 0 sends audio to the amplifier. DMA buffers let the firmware process samples in blocks.

| Processing step | Setting in the loopback sketch |
|---|---|
| Capture | 16 kHz, 32-bit I2S microphone input |
| Buffer | 256 frames, equivalent to 16 ms of samples at 16 kHz |
| Scaling | Right shift by 14 bits before conversion to 16-bit samples |
| Noise gate | Silence samples with absolute amplitude below 1,000 |
| Peak protection | Mute the block when the peak exceeds 20,000 |
| Output | Unity gain, 16-bit I2S playback and serial level monitoring |

The block duration describes buffering. End-to-end latency was not measured. The peak guard can also mute loud speech, so speaker placement still matters.

## Build and test

Install PlatformIO and connect the board with a USB data cable. The [build configuration](platformio.ini) targets the ESP32-S3 DevKitC-1 with Arduino C++ and OPI PSRAM. Each environment compiles one sketch through its own [wrapper](pio-src).

### 1. Check the speaker and radio

Set `WIFI_SSID` and `WIFI_PASSWORD` locally in `Speaker_Test.ino`. Keep credentials out of commits. Check the stream URL if the station has changed.

```sh
pio run -e speaker -t upload
pio device monitor -b 115200
```

Look for the Wi-Fi connection and stream messages. If the connection succeeds but the speaker stays silent, check VIN, DIN and the two clock connections.

### 2. Run local loopback

Close the serial monitor, separate the microphone and speaker, then upload the loopback firmware.

```sh
pio run -e loopback -t upload
pio device monitor -b 115200
```

Speak toward the microphone and watch the meter. A moving bar with audible playback checks both sides of the signal path. If it stays at zero, check 3.3 V, L/R and GPIO15. If it shows `MUTED-FEEDBACK`, increase physical separation before adjusting the gate.

## Related project

[VoiceCore](https://github.com/AnasHussaink/Voice_Core_ESP32_Edge_AI_Voice-Assistant) uses the same microphone and amplifier for an ESP32-S3 voice assistant with WAV recording, speech recognition and synthesized replies.

[Development and CI checks](CONTRIBUTING.md) · Built by **Anas Hussain Khan**.

[![Repository quality](https://github.com/AnasHussaink/ESP32-S3-I2S-Audio-System-Microphone-Speaker-Loopback/actions/workflows/quality.yml/badge.svg)](https://github.com/AnasHussaink/ESP32-S3-I2S-Audio-System-Microphone-Speaker-Loopback/actions/workflows/quality.yml)
