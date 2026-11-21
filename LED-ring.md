# LED ring

The 7-LED WS2812 ring is driven by a single state machine (the `control_leds`
script in `base/core.yaml`). Nothing paints the ring directly; every state change
calls that one script, so the ring always reflects the true device state.

## What each state looks like

| State | Colour | Effect |
|---|---|---|
| Booting (no Wi-Fi yet) | red | Rainbow Slow |
| Booting (Wi-Fi up) | violet | Rainbow Slow |
| BLE provisioning | warm white | Pulse Medium |
| No Wi-Fi or no Home Assistant | red | Pulse Medium |
| Listening (awake, then speech detected) | ring colour | **Listening effect** (default Comet) |
| Thinking | ring colour, dimmer | **Thinking effect** (default Pulse Fast) |
| Replying | ring colour, dimmer | **Replying effect** (default Wipe) |
| Timer counting down | ring colour, dimmer | Pulse Slow (off with **Timer countdown on ring**) |
| Timer or alarm ringing | ring colour, dimmer | Pulse Fast |
| Pipeline error | red | Pulse Fast |
| Assistant not ready | red | Pulse Slow |
| Volume changed | green | brief Pulse Fast, then back to state |
| Idle | off | off |

**Ring colour** is the accent colour picked in Home Assistant, violet by default.
Listening uses it at 80% and the other rows at 60%, so listening stands out. The
three bold rows are the phases you can restyle from Home Assistant; the animation
changes, the colour stays the accent.

## Ring colour

The **Ring colour** entity on the device page is a colour picker. The chosen hue
applies live to listening, thinking, replying, the timer countdown and the
alarm, and is saved on the device. Its own on/off and brightness are ignored:
**LED Ring Brightness** sets the brightness, and picking black falls back to
violet. Red for errors or a lost connection, green for a volume change and the
boot rainbow stay fixed so they keep their meaning.

## Picking effects from Home Assistant

Three `select` entities choose the animation for each phase:

- **Listening effect**
- **Thinking effect**
- **Replying effect**

Each offers the full effect list below. Changing one takes effect immediately, and
the choice is remembered across reboots. **LED Ring Brightness** sets the ring
brightness that every effect uses.

## The effect list: solid plus 14 animations

| Effect | Kind |
|---|---|
| solid | steady colour |
| Pulse Slow / Pulse Medium / Pulse Fast | brightness pulse, three speeds |
| Breathe | smooth sine fade (custom) |
| Wipe | colour wipe around the ring |
| Scan | a dot sweeping back and forth |
| Spinner | a bright dot with a dim trailing pixel (custom) |
| Comet | a head with an exponential fading tail (custom) |
| Twinkle | random pixels twinkle |
| Random Twinkle | twinkle in random colours |
| Fireworks | sparks that burst and fade |
| Fire | a flickering fire pattern (custom) |
| Rainbow Slow / Rainbow Fast | a rotating rainbow, two speeds |

The four marked custom are `addressable_lambda` effects written for this project;
the rest are ESPHome built-ins. Effects that follow the ring colour (solid,
pulses, Breathe, Wipe, Scan, Spinner, Comet) keep reading as the current phase;
the rainbows, Fire and the twinkles use their own colours.

## Notes

- The **Pulse** effects need an `update_interval` longer than their transition, or
  they look like a steady colour instead of pulsing. The bundled ones are already
  tuned this way. If you add your own pulse, keep `update_interval` at roughly
  twice the `transition_length`.
- The ring boots dark on purpose: the amplifier is gated off until the first
  playback, which also keeps the ring silent at boot. See
  [Audio architecture](Audio-architecture).
