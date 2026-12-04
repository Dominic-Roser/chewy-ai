# Spec: Office speaker (`speaker-office`)

The ESPHome media player that plays music, Chewbacca's replies and announcements in the office.
Config: [`devices/esphome/speaker-office.yaml`](../../devices/esphome/speaker-office.yaml).

## Hardware

| Part | Detail |
|---|---|
| Board | ESP32-S3 dev board, **N16R8** module: 16 MB flash, 8 MB octal PSRAM |
| DAC | PCM5102A I2S DAC board (pins: SCK, BCK, LCK, DIN, VIN, GND) |
| Previous board | Plain ESP32 (`esp32dev`), no PSRAM. Replaced in December 2026 |

### Wiring (DAC → ESP32-S3)

| DAC pin | ESP32-S3 | Notes |
|---|---|---|
| LCK | GPIO4 | I2S word select / LRCLK |
| BCK | GPIO5 | I2S bit clock |
| DIN | GPIO6 | I2S data out |
| SCK | GND | Grounded: the PCM5102A makes its own system clock |
| VIN | 5V | 3V3 also works |
| GND | GND | |

The S3 has no GPIO22–25, which the old board used. GPIO4/5/6 avoid the flash and PSRAM pins (26–37),
the native USB pins (19/20) and the strapping pins (0, 3, 45, 46).

## Firmware requirements

1. **PSRAM must be declared** (`psram: mode: octal, speed: 80MHz`). Without it ESPHome ignores the PSRAM.
2. **Media buffer 1,000,000 bytes**, held in PSRAM. On the old board it was cut to 30,000 bytes for lack of RAM.
3. **Both media player pipelines advertise exactly one format: FLAC, 48 kHz, 2 channels.**
   - Music Assistant picks its stream format from the formats the speaker advertises. While the
     announcement pipeline was WAV 16 kHz mono, Music Assistant sent *all music* as 16 kHz WAV
     (thin sound, and the speaker had to resample it).
   - ESPHome only compiles decoders for formats used in the config. With WAV removed, a WAV stream
     fails with `ESP_ERR_NOT_SUPPORTED`. Add a WAV or MP3 pipeline only if you mean to accept that format again.
   - Home Assistant converts its own announcements (Piper TTS, the roar clip) to the advertised format.
4. **Audio chain:** media player → resampler (pass-through at 48 kHz) → mixer (2 ch) → I2S DAC
   (48 kHz, stereo, 32-bit slots, 100 ms buffer, `timeout: never`).
5. **Ducking:** during an announcement the music is lowered 20 dB over 0.5 s, then restored over 1 s.
6. **CPU 240 MHz** with the 64 KB data cache (the S3 defaults to 160 MHz), and **Wi-Fi `power_save_mode: none`**.
   Neither fixed the choppy playback (see the network spec), but both are kept for headroom on a mains-powered speaker.
7. Logging stays at the default level. VERBOSE logging was only used temporarily for debugging, and it costs performance.

## Home Assistant / Music Assistant identity

| What | Value |
|---|---|
| Device name | `speaker-office` (IP `10.0.0.125`, reserved in the router) |
| ESPHome media player entity | `media_player.living_room_speaker_office_office_speaker` |
| Music Assistant player entity | `media_player.speaker_office_office_speaker` (MA's copy; never select it as a source player in MA) |

When the board was replaced, Home Assistant's "device replaced" prompt was answered with
**Migrate configuration to new device**, which keeps entity IDs, history and automations.

## Building and flashing

```powershell
cd devices/esphome
esphome run speaker-office.yaml
```

- **First flash of a new board** must be over USB, using the **COM/UART** port (USB-serial chip). The
  native "USB" port often needs BOOT+RST. After that, updates go over Wi-Fi.
- **Windows build quirk:** the ESP-IDF toolchain fails when its cache path contains a space (the Windows
  user name "Dominic Roser"): `XTENSA_GNU_CONFIG and -dynconfig= ... pointed different files`. Point the
  toolchain at a path without spaces:

  ```powershell
  $env:ESPHOME_ESP_IDF_PREFIX = 'C:\esphome-idf'
  ```

  After a board change, run `esphome clean speaker-office.yaml` once. The old build folder caches the previous chip.

## Acceptance checks

- Boot log shows `PSRAM: Available: YES, Size: 8192 KB`.
- When playback starts: `Reading FLAC file type` and `Decoded audio has 2 channels, 48000 Hz sample rate`.
- Music Assistant playback runs smoothly for a whole song. A Chewbacca reply ducks the music and then restores it.
