# Audio architecture

This board has one hardware quirk that shapes the entire audio setup, and getting
it right is the difference between a working assistant and one that either crashes
or plays noise. This page explains the design. The annotated config is in the
audio section of `base/core.yaml`.

## The constraint: one shared I2S clock pair

The **ES8311 (DAC, to the speaker)** and the **ES7210 (ADC, from the mics)** are
wired to the **same MCLK (GPIO12), BCLK (GPIO13) and LRCLK (GPIO14)** pins, with
one data line each way. Only one device can drive that clock.

On top of that, **stock `i2s_audio` cannot run a single bus full-duplex**. If a
microphone and a speaker share one bus, each calls `i2s_new_channel` on the I2S
port, and the second one fails at runtime with `Parent bus is busy`. The speaker
then crackles or stays silent.

## The design: one TDM bus with echo cancellation

The firmware runs **one full-duplex, four-slot TDM bus**, owned by the
[aec_speexdsp](https://github.com/matt123p/esphome-aec) component (pinned to a
fork, see below). It is a SpeexDSP acoustic echo canceller for ESPHome.

- The **ESP is the I2S master** and drives MCLK, BCLK and LRCLK.
- The ES8311 and ES7210 use the **stock ESPHome drivers** and slave to that
  clock. The ES7210 runs in its TDM mode (`tdm: true`), which first shipped in
  **ESPHome 2026.11.0**.
- Every 16 kHz frame carries the ES7210's **four inputs**: the two microphones,
  **MIC3** (the board's analog loopback of the speaker output) and an unused
  MIC4. The DAC plays from the same frame.
- SpeexDSP takes one mic slot and the loopback slot, **cancels the device's own
  playback** out of the mic signal, then applies noise suppression and gain
  control. Wake word and Assist only hear the cleaned signal.

Because the echo reference and the mic share one clock, the canceller can line
them up sample for sample. Two separate buses cannot give it that.

```yaml
audio_adc:
  - platform: es7210
    id: adc_mic
    bits_per_sample: 16bit
    sample_rate: 16000
    tdm: true
    channel_gains: [24db, 24db, 30db, 0db]   # MIC3 = loopback, boosted

aec_speexdsp:
  id: aec
  audio_adc: adc_mic
  tdm_slots: 4
  microphone_slots: [0]
  reference_source: analog_slot
  reference_slot: 1
  frame_size: 128
  filter_length: 512

microphone:
  - platform: aec_speexdsp
    id: i2s_mics
    aec_speexdsp_id: aec

speaker:
  - platform: aec_speexdsp
    id: aec_speaker
    aec_speexdsp_id: aec
    audio_dac: es8311_dac    # HA volume and mute act on the DAC
```

## What it makes possible

- The **wake word works while music, a reply or the timer alarm plays**.
- **Barge-in**: saying the wake word mid-reply stops the reply and starts a new
  request.
- **"Stop"**: a dedicated model, armed only while a reply, an announcement or a
  timer alarm plays, ends it without starting a new request. See the
  [FAQ](FAQ#can-i-interrupt-a-reply-by-saying-stop).

## Board-specific tuning

- **Slot map.** Measured with the "AEC slot N level" diagnostic sensors: slots 0
  and 2 follow room sound (the mics), slot 1 is silent except during playback
  (the MIC3 loopback), slot 3 is dead. The canceller processes one mic, slot 0
  by default (`aec_mic_slot`), which halves its CPU cost. Set `aec_mic_slot: '2'`
  to use the other mic.
- **Weak loopback.** At 0 dB a TTS reply reaches only about -50 dBFS on MIC3,
  too quiet for the canceller to model the echo. MIC3 is boosted to 30 dB
  (`aec_ref_gain`) and playback is attenuated by 12 dB before the DAC
  (`aec_playback_gain_db`), which puts the reference near -20 dBFS with headroom.
- **Internal RAM.** SpeexDSP keeps its state in internal RAM, which the S3 has
  little of. Frame 256 / filter 1024 left about 10 KB free and the board
  crash-looped; frame 128 / filter 512 (a 32 ms echo tail, plenty for a speaker
  a few centimetres from the mics) leaves about 65 KB. DSP load is about 25%.
- **Short playback ring.** The canceller's own playback buffer defaults to 4 s,
  which made ducking, "stop" and barge-in take effect about 4 s late. The
  firmware sets it to 0.5 s; the media player already buffers upstream.
- **Mic gain.** The "Mic gain (ES7210)" slider writes the MIC1/MIC2 gain
  registers directly, so the loopback gain never moves.

## Why a fork of aec_speexdsp

The component is pinned to
[MichalZaniewicz/esphome-aec](https://github.com/MichalZaniewicz/esphome-aec),
which adds two changes on top of upstream v1.01:

- **16-byte aligned buffers.** The ESP32-S3's SIMD FFT needs them; with the
  upstream 4-byte alignment it overwrote heap headers, which showed up as a
  stalled API and then a `LoadProhibited` crash.
- **A configurable playback ring** (`playback_buffer`, `playback_rebuffer`), for
  the 4 s lag above.

## Without echo cancellation

On stock `i2s_audio` alone, the layout that works is **two buses** over the
shared pins (with `allow_other_uses`): the **mic bus as the I2S master** (it
always captures for the wake word, so the clock never stops), the **speaker bus
as a slave** (`i2s_mode: secondary`), and the mic pinned to **16-bit** (the
32-bit default doubles the bit clock the DAC expects, and playback comes out as
noise). Making the ES8311 the master instead, with a `force_master`-style patch,
feeds the ESP mic a wrong-rate stream that kills the wake word.

That layout gives simultaneous capture and playback, but no echo reference: the
mic hears the speaker far louder than the user, so the wake word fails over
music and "stop" is detected too late to be useful. Firmware up to v1.2.1 used
it.
