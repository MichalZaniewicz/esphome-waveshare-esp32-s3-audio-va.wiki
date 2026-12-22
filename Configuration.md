# Configuration

Two layers: a handful of **substitutions** in your thin `waveshare-va.yaml`, and
the day-to-day settings that live as **Home Assistant entities** (no reflashing
to change them).

## Substitutions (thin config)

These are the only values most people touch. They sit at the top of
`waveshare-va.yaml`.

| Substitution | Default | What it does |
|---|---|---|
| `name` / `friendly_name` | `waveshare-va` / `Waveshare Voice` | Device name. Changing `name` re-creates every entity in Home Assistant. |
| `posix_timezone` | `CET-1CEST,M3.5.0,M10.5.0/3` | Clock zone in POSIX form; the device has no IANA database. DST is automatic. Copy yours from the [posix_tz_db list](https://github.com/nayarsystems/posix_tz_db/blob/master/zones.csv). Home Assistant can also push a zone at runtime, which overrides this and is remembered. |
| `volume_min` / `volume_max` | `0.5` / `0.8` | Media-player volume clamps (0.0 to 1.0). The onboard amp distorts near the top, and the bottom keeps the lowest slider positions audible. |
| `hidden_ssid` | `false` | Set to `true` to enable `fast_connect` for a hidden SSID. |
| `boot_sound_file` | bundled `startup.mp3` | The connect-to-HA chime. Any URL or local file; MP3, FLAC or WAV. See [Boot and wake sounds](#boot-and-wake-sounds). |
| `timer_ring_pause_ms` | `2000` | Silence between repeats of the timer alarm, so the wake word or "Stop" can be heard in the gaps. |

### Replies on another speaker

| Substitution | Default | What it does |
|---|---|---|
| `external_media_player_id` | `media_player.none` | Home Assistant media player that spoken replies can go to. Any player that can play a URL works (Sonos, Google/Nest, Chromecast, Music Assistant). |
| `tts_output_default` | `This device` | Boot default of the **TTS output** select. |
| `external_tts_announce` | `true` | Sends the reply in announce mode, so music on that player pauses for it. Google Cast speakers do not resume a live radio stream afterwards; pointing `external_media_player_id` at the Music Assistant player for that speaker works better. Set `false` for players that refuse announce mode. |
| `external_tts_text_entity` | `none` | For an Amazon Echo: sends the reply text, and the Echo says it in its own voice. Use its `notify.<echo>_speak` entity (Alexa Devices) or `media_player.<echo>` (Alexa Media Player from HACS). Not yet tested on a real Echo. |

Turn on "Allow the device to perform Home Assistant actions" in the options of
the ESPHome integration for this device, then pick where replies go with the
**TTS output** select. Timer alarms and sounds stay on the board.

### Echo cancellation

Not in the example config; add a line to its `substitutions:` only to change one.
See [Audio architecture](Audio-architecture#board-specific-tuning).

| Substitution | Default | What it does |
|---|---|---|
| `aec_mic_slot` | `0` | TDM slot of the mic the canceller processes. Set `'2'` to use the other mic, for example if the default one is weak or dead. |
| `aec_ref_slot` | `1` | TDM slot of the speaker loopback (MIC3), the echo reference. |
| `aec_ref_gain` | `30db` | ES7210 gain on the loopback channel. Lower it if "AEC reference peak" approaches 32767 at full volume. |
| `aec_frame_size` / `aec_filter_length` | `128` / `512` | Canceller frame and echo tail in samples at 16 kHz. Larger values need more internal RAM, which the S3 is short of. |
| `aec_playback_gain_db` | `-12` | Attenuation before the DAC and the echo reference, so the reference does not clip. Closer to 0 is louder but risks a clipped reference. |

Pins, the audio format and the voice-assistant phase ids are substitutions too,
but they live in `base/core.yaml` and you should not need them unless you are
porting to another board. See [Hardware](Hardware) for the pin map.

## Home Assistant entities

After the device is added, these appear under it. Grouped by what they do.

### Voice and audio

| Entity | Type | Notes |
|---|---|---|
| Media player | media_player | Playback and volume. Exposed to Music Assistant. Clamped by `volume_min`/`volume_max`. |
| Microphone Mute | switch | A true mute: the microphone hands every consumer a zero-filled buffer, so the wake word hears silence. The stream keeps running, so there is no restart. |
| Mic gain (ES7210) | number | Analog mic gain, 0 to 36 dB in 3 dB steps (the chip's real granularity). |
| Wake word | select | The active wake word: Alexa (default), Okay Nabu, Hey Jarvis or Hey Mycroft. Created by Home Assistant for every voice satellite; the choice is stored on the device. |
| Wake word sensitivity | select | Slightly / Moderately / Very sensitive, each relative to the model's own default cutoff, or Custom to use the threshold slider. |
| Wake word threshold | number | Detection threshold for the active wake word, 0.50 to 0.99. Used only when the sensitivity is Custom. Lower triggers more easily. |
| Night mode | switch | Dims the ring to Night LED Ring Brightness and skips the wake beep and boot chime. Replies, timers and the alarm are unaffected. |
| Wake sound | switch | The beep played when a wake word is detected. Skipped while Home Assistant verifies the wake word, see [Wake word verification](#wake-word-verification). |
| TTS output | select | Where spoken replies come out: This device, External player or Both. See [Replies on another speaker](#replies-on-another-speaker). |
| Amp off when idle | switch | Makes the amplifier follow playback, for boards that hiss while idle. Adds a faint click at the start and end of each sound. Off by default. |
| Boot sound | switch | The chime played once on connect to Home Assistant. |
| Amplifier | switch | Power to the Class-D amp. Off at boot and turned on automatically when playback starts; you normally leave it alone. |

### Wake word verification

With Home Assistant's Voice Support (a Labs feature), Home Assistant listens to
the wake word again and drops false triggers before Assist starts. Nothing needs
setting on the device. It needs Home Assistant 2026.12 or newer and covers Okay
Nabu, Hey Jarvis and Hey Mycroft, only when every active wake word is one of
them, so it does nothing with Alexa.

While it is active the wake beep is skipped, because it would play before Home
Assistant has decided; the ring lights up right away instead.

### LED ring

| Entity | Type | Notes |
|---|---|---|
| Status Ring | light | The 7-LED ring. Controllable, but the state machine repaints it, so manual changes are transient. |
| LED Ring Brightness | number | Ring brightness, applied by every effect. |
| Night LED Ring Brightness | number | Ring brightness while Night mode is on, 0.2 to 1.0. |
| Listening effect | select | Ring animation while listening. See [LED ring](LED-ring). |
| Thinking effect | select | Ring animation while thinking. |
| Replying effect | select | Ring animation while replying. |
| Ring colour | light | Accent colour of the ring, violet by default. Only the hue is used. See [LED ring](LED-ring#ring-colour). |
| Listening colour / Thinking colour / Replying colour | light | Own colour for that phase. Off by default, which means it follows Ring colour. See [LED ring](LED-ring#a-colour-per-phase). |

### Timers, buttons, system

| Entity | Type | Notes |
|---|---|---|
| Next timer | sensor | Seconds left on the nearest voice timer. |
| Next timer name | sensor | Name of that timer. |
| Timer countdown on ring | switch | Shows a running timer on the ring. Turn off to keep the ring dark, for example for a nap timer. |
| Key1 / Key2 / Key3 | binary_sensor | The three onboard buttons (volume down, play-pause, volume up). |
| Restart | button | Reboot. On a device added to Home Assistant before v1.1.0 the entity stays disabled until you enable it on the device page. |
| Logger Level | select | ESPHome log verbosity. Disabled by default. |
| AEC slot 0 to 3 level | sensor | Diagnostic. Level of each raw TDM slot, for checking which slots carry the mics and the loopback. |
| AEC reference peak | sensor | Diagnostic. Peak of the echo reference; near 32767 means it clips, so lower `aec_ref_gain`. |
| AEC raw slot | select | Diagnostic. Sends one raw TDM slot to the microphone instead of the cleaned signal, for bring-up only. |

### Hidden by default

A daily-alarm engine and some diagnostics are present in the firmware but marked
`internal`, so they do not clutter Home Assistant: the alarm entities (Alarm
time, Alarm on, Alarm action), the device clock, the internal timer-ringing flag,
the diagnostic mic-disable switch and the Factory Reset button. The logic still
runs; only the entities are hidden.

## Boot and wake sounds

The boot chime ships with the repository as `base/sounds/startup.mp3` (16 kHz
mono, about 11 KB). To use your own, point `boot_sound_file` at any URL or local
file in your thin config:

```yaml
substitutions:
  boot_sound_file: https://example.com/my-chime.mp3
```

The media player decodes MP3, FLAC and WAV. Note that the board resamples all
playback to 16 kHz mono, so a high-bitrate stereo source buys nothing on this
speaker; a 16 kHz mono file is the same on playback and far smaller.

The wake beep and the timer-finished sound come from the Home Assistant Voice PE
sound set, referenced by URL in `base/core.yaml`.

## Multiple Wi-Fi networks

The core config sets a single network from `wifi_ssid` and `wifi_password`. To
give the device several access points, remove those two keys and add a
`networks:` list in `waveshare-va.yaml` (it is merged into the core config).
ESPHome does not accept `ssid:` and `networks:` in the same `wifi:` block, which
is why the `!remove` lines are needed:

```yaml
wifi:
  ssid: !remove
  password: !remove
  networks:
    - ssid: !secret wifi_ssid_1
      password: !secret wifi_password_1
    - ssid: !secret wifi_ssid_2
      password: !secret wifi_password_2
```

Add as many entries as you have access points. Inside `networks:` the keys are
`ssid:` and `password:`; the secret names on the right can be anything.

In `secrets.yaml`, keep `wifi_ssid` and `wifi_password` alongside the new
entries. The core config references them when the package loads, before the
`!remove` takes effect, so the build fails with `Secret 'wifi_ssid' not defined`
without them. Any of your networks works there:

```yaml
wifi_ssid: "MainNetwork"
wifi_password: "main-network-password"

wifi_ssid_1: "MainNetwork"
wifi_password_1: "main-network-password"
wifi_ssid_2: "GarageNetwork"
wifi_password_2: "garage-network-password"
```

The device scans at boot and joins the strongest network in range, whatever its
position in the list. Keep `hidden_ssid: 'false'` unless one of the networks is
hidden: `true` turns on `fast_connect`, which skips the scan and tries the
networks in list order, so the strongest one is no longer picked.

## API encryption

The native API is unencrypted by default, which is fine for a LAN-only device. To
enable encryption, uncomment the `encryption:` block under `api:` in
`base/core.yaml`, then add the key to `secrets.yaml`:

```yaml
api_encryption_key: "PUT_YOUR_OWN_BASE64_KEY_HERE"
```

Generate a key from the [ESPHome API docs](https://esphome.io/components/api.html#configuration-variables).
