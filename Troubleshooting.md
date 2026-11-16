# Troubleshooting

## A change I made was not picked up

The core is pulled from GitHub and **cached**. Check `refresh:` in the
`packages:` block of `waveshare-va.yaml`. With `refresh: 0s` every build fetches
the latest version; with `refresh: 1d` (older copies of the example config) a
new release is picked up only once the day has passed. Set it to `0s`.

If the build still uses old code, clear the cache and rebuild:

```
esphome clean waveshare-va.yaml
esphome run   waveshare-va.yaml
```

In the dashboard: **Clean Build Files**, then **Install**.

## Build fails right after upgrading ESPHome

Build files left over from the previous ESPHome version can break the next
build. Run **Clean Build Files**, then **Install** (or `esphome clean` and
rebuild). This is needed once per ESPHome upgrade, not for firmware updates.

## Build fails on ESPHome 2026.10: "invalid conversion from 'const esphome::audio::AudioFile*'"

ESPHome 2026.10 made audio files `const`. Release 1.2.1 and later build on
2026.10, and still on 2026.8 and 2026.9. If you see this error:

1. Make sure the `packages:` block in `waveshare-va.yaml` uses `ref: main`, not
   a release tag such as `v1.2.0` or older.
2. If you added a local `!extend play_sound` workaround, remove it.
3. Run **Clean Build Files**, then **Install** (or `esphome clean` and rebuild).

Thanks to [@clemenszwerg](https://github.com/clemenszwerg) for tracking this
down ([#11](https://github.com/MichalZaniewicz/esphome-waveshare-esp32-s3-audio-va/issues/11)).

## Build fails with "Killed signal terminated program cc1plus"

```
xtensa-esp-elf-g++: fatal error: Killed signal terminated program cc1plus
ninja: build stopped: subcommand failed.
```

The machine that runs ESPHome ran out of memory and the operating system killed
the compiler. The firmware is fine. The wake word engine (`esp-tflite-micro`)
has some heavy C++ files, and ESPHome compiles with one process per CPU core, so
a host with little free RAM can run out: a Raspberry Pi 4 running Home
Assistant, the ESPHome add-on and other add-ons is a typical case.

Try these in order:

1. Limit ESPHome to one compiler process. Add this to `waveshare-va.yaml`
   (it is merged into the core config), then **Clean Build Files** and
   **Install**. The build needs much less memory but takes far longer: about
   an hour on a Raspberry Pi 4, with the other add-ons still running. This is
   the fix confirmed to work.

   ```yaml
   esphome:
     compile_process_limit: 1
   ```

2. Build on a stronger machine and flash the result over OTA. The ESPHome
   dashboard can pair with another dashboard on the same network (for example
   ESPHome in Docker on a PC) and send the compile there, while the install
   still runs from the original dashboard. See
   [Send builds to another dashboard](https://github.com/esphome/device-builder/#send-builds-to-another-dashboard)
   in the ESPHome docs.
3. Add swap on the build host. Stopping other add-ons alone may not free
   enough memory: on the Raspberry Pi 4 in
   [#12](https://github.com/MichalZaniewicz/esphome-waveshare-esp32-s3-audio-va/issues/12)
   the build still failed with most add-ons stopped.

Thanks to [@Firespray-31](https://github.com/Firespray-31) for confirming the
cause and both fixes on a Raspberry Pi 4
([#12](https://github.com/MichalZaniewicz/esphome-waveshare-esp32-s3-audio-va/issues/12)).

## The device does not come back after flashing

Right after an OTA reboot, the API port is closed for a few seconds while the
device boots. That is normal. Give it up to a minute.

If it never returns and pings but refuses the API port, or you see repeated
resets, it is crash-looping. Read on.

## Boot loop, safe mode, or "OTA rollback detected"

The firmware has two safety nets:

- **Safe mode**: after several failed boots in a row the device boots a minimal
  safe mode (Wi-Fi and OTA only) so you can flash a fix. The log says
  `SAFE MODE IS ACTIVE`.
- **OTA rollback**: if a freshly flashed image resets before the boot is marked
  successful, ESP-IDF automatically reverts to the previous working image. The log
  says `OTA rollback detected`.

Both mean the new firmware crashed early. To recover and diagnose:

1. Flash a known-good build. Over USB is most reliable, and it also gives you the
   serial boot log.
2. Watch the serial console during boot and look for `Guru Meditation Error`,
   `abort()` or a `Backtrace:` line just before the reset. That names the cause.

If you customised the config, the usual culprits are actions that run during
setup before their components exist (for example a `select` or `switch` trigger
that touches the LED ring or the voice assistant at boot). Guard such triggers
with the firmware's `init_in_progress` flag so they only run after `on_boot`.

## Wake word is detected but nothing happens

- The most common cause: **no Assist pipeline is assigned**. On the device page in
  Home Assistant, choose **Configure** and pick a pipeline.
- If you added a standalone boot announcement, note that playing one at boot can
  leave the media player stuck "announcing", after which a wake word only stops
  that phantom announcement. This firmware avoids it by playing the boot chime
  only after the mic is clocking; do not move that logic earlier.
- If the device reaches `STREAMING_MICROPHONE` and then stalls with no
  `Starting STT by VAD` line, see
  [Stuck in STREAMING_MICROPHONE, speech-to-text never starts](#stuck-in-streaming_microphone-speech-to-text-never-starts).

## Stuck in STREAMING_MICROPHONE, speech-to-text never starts

Symptom: the wake word is detected, the chime plays, the microphone starts and
the device reaches `STREAMING_MICROPHONE`, then stalls. `Starting STT by VAD` and
`STT by VAD end` never appear in the log. The session ends only on a second wake
word or on the Home Assistant pipeline timeout (around five minutes).

Two unrelated causes produce a near-identical log. Rule out the first before
touching the second.

### Home Assistant is HTTPS-only and the device cannot fetch audio

If Home Assistant is served over HTTPS on port 8123 with a certificate that
covers a public domain (a DuckDNS or Let's Encrypt hostname, say) but not the LAN
address the device connects to, every announcement and text-to-speech fetch fails
certificate verification. The pipeline never completes, so the device holds in
`STREAMING_MICROPHONE`. The signature in the device log is:

```
esp-x509-crt-bundle: Failed to verify certificate
esp-tls-mbedtls: mbedtls_ssl_handshake returned -0x3000
HTTP_CLIENT: Connection failed, sock < 0
```

The media player validates the server certificate against a bundled CA set and
cannot accept a certificate issued for a hostname while it is reaching Home
Assistant by bare IP.

Give the device a plain-HTTP path to Home Assistant:

- Set the Home Assistant **Internal URL** (Settings, System, Network) to
  `http://<home-assistant-ip>:8123` and leave the built-in HTTP server
  unencrypted.
- If the local network must use HTTPS, terminate TLS at a reverse proxy (the
  Nginx Proxy Manager add-on, for example) and keep the Home Assistant `http:`
  server plain behind it.

Once the device can reach Home Assistant over plain HTTP the whole round trip
works: chime, streaming, speech-to-text, response.

### End-of-speech detection (VAD) closes the stream late or never

End of speech is decided on the device by the `vad` model under
`micro_wake_word`, not by Home Assistant. The defaults
(`probability_cutoff: 0.50`, `sliding_window_size: 5`) are not reliable in every
room: depending on the noise floor they either cut a speaker off after a short
pause, or never fall below the threshold and hold the stream open until the Home
Assistant timeout.

To try looser values, override them in your own config, then run **Clean Build
Files** and **Install**:

```yaml
micro_wake_word:
  vad:
    probability_cutoff: 0.3
    sliding_window_size: 10
```

## Wake word is never detected

- Check **Microphone Mute** is off.
- Raise **Wake word sensitivity**.
- Check which word is selected under **Wake word** on the device page, and
  speak it clearly.
- Confirm the mic came up in the boot log (`ES7210 audio ADC`). If it did not,
  see the cold-boot note in [Hardware](Hardware).

## Playback is noise or static

On the stock config this should not happen. If you changed the audio section,
the mic must stay pinned to 16-bit: as the I2S master it sets the frame width, and
a 32-bit frame against the 16-bit DAC plays back as noise. See
[Audio architecture](Audio-architecture).

## A faint hiss at boot

The amplifier is gated off until the first playback for exactly this reason. A
hiss before any sound has played usually means the amp gating was changed; the
`amp_enable` switch should be `ALWAYS_OFF` at boot and turned on by the media
player `on_state`.

## A Pulse effect shows a steady colour instead of pulsing

Its `update_interval` is shorter than its transition. Set `update_interval` to
roughly twice `transition_length`. The bundled effects are already tuned.

## Cannot flash over USB

- Hold **BOOT** while plugging the board in to force download mode.
- Make sure nothing in your config drives expander pins **EXIO6 or EXIO7**;
  driving them can disable USB. A camera left in the DVP connector can also block
  boot (it sits on strapping pins).

## Getting logs

Use the ESPHome dashboard log view, or stream over the native API with
`scripts/esplog.py` from the repository, which reads the API key from
`secrets.yaml` and is better for catching boot-time races than the dashboard view.
For a crash backtrace, use the USB serial console.
