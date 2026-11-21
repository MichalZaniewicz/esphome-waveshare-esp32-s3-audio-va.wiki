# FAQ

### Which wake words are supported?

Alexa (the default), Okay Nabu, Hey Jarvis and Hey Mycroft, all on-device via
`micro_wake_word`. Pick the active one with the **Wake word** select on the
device page in Home Assistant. Any slot can be replaced with another
microWakeWord v2 model from your own config; see *Custom wake word models* in
the README.

### Two satellites react to the same wake word and one only beeps

Home Assistant ignores a wake word it already heard within the last two seconds,
on any device. When two satellites share a wake word and both hear you, the
second one beeps and does nothing. Give each satellite a different **Wake word**.

### Does it need the cloud?

Only as much as your Assist pipeline does. The wake word runs entirely on the
device. Speech-to-text, the conversation agent and text-to-speech are whatever you
assign in Home Assistant, which can be fully local.

### My Home Assistant only serves HTTPS. Does that matter?

Yes. If the certificate does not cover the LAN address the device connects to,
the device cannot fetch announcements or text-to-speech and the assistant stalls
after the wake word, with `Failed to verify certificate` in the log. Point the
Home Assistant Internal URL at `http://<ip>:8123`, or terminate TLS at a reverse
proxy and keep the built-in HTTP server plain. See
[Troubleshooting](Troubleshooting#stuck-in-streaming_microphone-speech-to-text-never-starts).

### Can I interrupt a reply by saying "stop"?

Yes. While a reply, an announcement or a timer alarm plays, saying **"Stop"**
ends it without starting a new request. The `stop` model is armed only during
those sounds, is not in the **Wake word** select and keeps its own threshold.

To ask something else instead, say the wake word: the reply stops, the device
beeps and listens again. Both work because the firmware cancels its own
playback out of the mic. See [Audio architecture](Audio-architecture).

### Can I use my own boot sound?

Yes. Point the `boot_sound_file` substitution at any URL or local MP3, FLAC or WAV
in your thin config. The board resamples playback to 16 kHz mono, so a small
16 kHz mono file sounds the same as a large stereo one on this speaker. See
[Configuration](Configuration#boot-and-wake-sounds).

### Why is the core pulled from GitHub instead of being one file?

So you keep only a small config (`waveshare-va.yaml`) with your settings, and the
maintained core is shared. To update, you just rebuild. If you
prefer a fully local copy, download `base/core.yaml` and include it directly
instead of using the `packages:` block.

### Should I pin a release tag instead of `main`?

No. Use `ref: main`, as in the example config. `main` is what gets fixes, for
example when a new ESPHome release changes something the firmware depends on.
Release tags are snapshots and are never updated, so a config pinned to one
stops getting fixes. See [Installation](Installation#updating).

### Can I run several of these?

Yes. Give each a unique `name` in its thin config. Each becomes its own device and
its own voice satellite in Home Assistant.

### Is Bluetooth audio (A2DP) possible?

No. The ESP32-S3 has BLE only, not Bluetooth Classic, so there is no A2DP sink.

### Can I read the battery level?

Effectively no. The battery divider needs a 0 Ohm resistor soldered, and enabling
it makes the camera unusable. Treat battery monitoring as unavailable. See
[Hardware](Hardware).

### The three buttons do volume and play-pause. Can I change them?

Yes, in the `binary_sensor:` button handlers in `base/core.yaml`. The BOOT button
(GPIO0) is also free to use at runtime if you want a fourth function.

### Is the API encrypted?

Not by default, since this is a LAN-only device. You can enable encryption in
`base/core.yaml` and add the key to `secrets.yaml`. See
[Configuration](Configuration#api-encryption).
