# Installation

The firmware is split in two: a small config file you keep locally
(`waveshare-va.yaml`) and the always-on core (`base/core.yaml`), which is pulled
from GitHub at compile time. You only ever edit the thin file.

> Requires ESPHome 2026.12.1 or newer.

## 1. Get the two local files

From the [repository](https://github.com/MichalZaniewicz/esphome-waveshare-esp32-s3-audio-va),
take:

- `waveshare-va.yaml`: your config.
- `secrets.example.yaml`: the template for credentials.

Copy `secrets.example.yaml` to `secrets.yaml` and fill in your Wi-Fi:

```yaml
wifi_ssid: "YOUR_WIFI_SSID"
wifi_password: "YOUR_WIFI_PASSWORD"
```

More than one access point? See
[Configuration](Configuration#multiple-wi-fi-networks).

The native API is unencrypted by default (this is a LAN-only device). If you want
encryption, enable it in the commented block in `base/core.yaml` and add the
base64 key to `secrets.yaml` as well. See [Configuration](Configuration#api-encryption).

## 2. Edit the thin config

Open `waveshare-va.yaml` and set the substitutions at the top:

```yaml
substitutions:
  name: waveshare-va
  friendly_name: "Waveshare Voice"
  posix_timezone: "CET-1CEST,M3.5.0,M10.5.0/3"   # your zone in POSIX form
  volume_min: '0.5'
  volume_max: '0.8'
  hidden_ssid: 'false'
```

Every field is explained in [Configuration](Configuration). The `packages:` block
below tracks `main` so you get fixes; leave it as is.

## 3. First flash over USB

The first flash has to happen over USB; after that, updates go over the network.

With the ESPHome command line:

```
esphome run waveshare-va.yaml
```

Or with the ESPHome dashboard: drop `waveshare-va.yaml` and `secrets.yaml` into
`/config/esphome/`, open the device and hit **Install**, then **Plug into this
computer** for the first flash.

The board flashes over its USB-C port. If the board does not appear as a serial
port, hold **BOOT** while plugging it in to force download mode.

## 4. Add it in Home Assistant

1. The new ESPHome device is discovered automatically. Add it.
2. Open the device, choose **Configure**, and assign an **Assist pipeline**
   (your STT, conversation agent and TTS).
3. Optionally assign it to an **Area** so voice intents can target "this room".

## 5. Test

Say **"Alexa"**. The ring should turn violet and you should
hear the wake beep. Ask something, and the reply plays back through the speaker.

If nothing happens, see [Troubleshooting](Troubleshooting).

## Updating

The example config tracks `main` with `refresh: 0s`:

```yaml
packages:
  core:
    url: https://github.com/MichalZaniewicz/esphome-waveshare-esp32-s3-audio-va
    ref: main
    files:
      - base/core.yaml
    refresh: 0s
```

Every build fetches the latest `main`, so updating is just **Install** in the
dashboard, or:

```
esphome run waveshare-va.yaml
```

No clean build is needed. Older copies of the example config used
`refresh: 1d`, which re-checks GitHub only once a day; change it to `0s`.

Keep `ref: main`. Release tags are snapshots and never receive fixes, so a
config pinned to a tag stays on that version, including any build breakage from
a newer ESPHome.

### Upgrading to v1.3.0

Upgrading from v1.2.x or older to v1.3.0 (echo cancellation) needs three
changes, all listed under "Before you update" in the
[CHANGELOG](https://github.com/MichalZaniewicz/esphome-waveshare-esp32-s3-audio-va/blob/main/CHANGELOG.md):

1. Update ESPHome to **2026.12.1 or newer**, then clean and rebuild.
2. Remove a `microphone:` block with `!extend i2s_mics` from `waveshare-va.yaml`
   if you added one. To use the other mic, set `aec_mic_slot: '2'` instead.
3. Change `volume_min: '0.4'` to `'0.5'` (or delete the line), or the bottom of
   the volume slider is inaudible.

### Upgrading to v1.4.0

From v1.3.0 the only requirement is ESPHome **2026.12.1 or newer**. Skip
2026.12.0: it has a Wi-Fi bug that keeps boards from rejoining some routers.

### After upgrading ESPHome itself

Build files left over from the previous ESPHome version can make the next build
fail with errors that have nothing to do with this firmware. ESPHome usually
cleans them up on its own, but not always. If a build fails right after an
ESPHome upgrade, clean once and rebuild:

```
esphome clean waveshare-va.yaml
esphome run   waveshare-va.yaml
```

In the dashboard: **Clean Build Files**, then **Install**.
