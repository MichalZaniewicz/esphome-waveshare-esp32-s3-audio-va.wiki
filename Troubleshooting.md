# Troubleshooting

## A change I made was not picked up

The core is pulled from GitHub and **cached**. After editing the `ref:` in
`waveshare-va.yaml` (or after a new release), clear the cache before building:

```
esphome clean waveshare-va.yaml
esphome run   waveshare-va.yaml
```

In the dashboard: **Clean Build Files**, then **Install**. Skipping this is the
single most common reason a build seems unchanged.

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

## Wake word is never detected

- Check **Microphone Mute** is off.
- Raise **Wake word sensitivity**.
- Speak the wake word clearly: `alexa` or `okay_nabu`.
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
