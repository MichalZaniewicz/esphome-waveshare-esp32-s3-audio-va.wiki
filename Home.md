# ESPHome Voice Assistant for the Waveshare ESP32-S3-AUDIO-Board

A Home Assistant voice satellite running on the
[Waveshare ESP32-S3-AUDIO-Board](https://www.waveshare.com/esp32-s3-audio-board.htm),
the smart-speaker devkit with a dual-mic array, an ES8311 codec, three buttons
and a 7-LED RGB ring. It is pure ESPHome with no custom C firmware: an always-on
core you pull as a package, plus one thin config file you edit.

This wiki is the full guide. For a quick overview and the source, see the
[repository README](https://github.com/MichalZaniewicz/esphome-waveshare-esp32-s3-audio-va).

## What it does

- **Voice assistant**: on-device wake word via `micro_wake_word` (Alexa, Okay
  Nabu, Hey Jarvis or Hey Mycroft, picked in Home Assistant), the full Home Assistant Assist pipeline (STT, intent, TTS),
  a wake beep and music ducking while it listens.
- **Simultaneous music and announcements**: a mixer speaker blends the media and
  announcement pipelines, so an announcement ducks the music instead of fighting
  it. Both are exposed to Music Assistant.
- **LED ring**: a single state machine drives it. Boot, no Wi-Fi, no HA,
  listening, thinking, replying, timer counting, ringing and volume changed are
  each a distinct colour or effect. Brightness, plus the colour and
  animation for the listening, thinking and replying phases, are pickable from
  Home Assistant: solid plus 14 animations.
- **Replies on another speaker**: spoken replies can go to any Home Assistant
  media player, or to an Amazon Echo, instead of or as well as the board.
- **Wake word verification**: with Home Assistant's Voice Support, false wake
  words are dropped before Assist starts.
- **Timers**: set by voice, with an on-ring countdown and a "Next timer" sensor
  in Home Assistant.
- **Buttons**: the three onboard keys do volume down, play-pause, volume up.
- **Boot chime**: a short sound once the device connects to Home Assistant,
  toggleable and swappable.
- **Night mode**: one switch dims the ring and skips the wake beep and boot chime.
- **Tunable live from Home Assistant**: the wake word, microphone mute, mic gain,
  LED brightness and wake-word sensitivity are entities, so there is no reflashing to tune it.

## Where to go next

- **[Installation](Installation)**: first flash, Home Assistant setup, updating.
- **[Configuration](Configuration)**: every substitution and every Home Assistant
  entity.
- **[Proactive questions](Proactive-questions)**: let automations ask something
  out loud and act on the spoken answer, no wake word needed.
- **[Audio architecture](Audio-architecture)**: the TDM bus and echo cancellation, in
  depth.
- **[LED ring](LED-ring)**: the state machine and every ring effect.
- **[Hardware](Hardware)**: pinout, I2C map and sourced gotchas.
- **[Troubleshooting](Troubleshooting)**: boot loops, no sound, wake word, safe
  mode.
- **[FAQ](FAQ)**: short answers to common questions.

## Requirements

- A Waveshare ESP32-S3-AUDIO-Board.
- Home Assistant with the ESPHome integration and an Assist pipeline.
- ESPHome 2026.12.1 or newer.
