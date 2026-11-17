# Proactive questions

The device does not have to wait for a wake word. Home Assistant can make it
speak first and then listen for your answer, so an automation can ask "The garage
door has been open for ten minutes. Should I close it?" and act on a spoken "yes".

This works out of the box: the firmware advertises announcements and
conversation start to Home Assistant, so no extra configuration is needed on the
device. It needs Home Assistant 2025.7 or newer.

## Two actions

| Action | What it does | Best for |
|---|---|---|
| `assist_satellite.ask_question` | Speaks a question, listens once, matches the reply against answers you define and returns the result to the automation. | Yes/no and multiple-choice decisions, with any pipeline, including the local default agent. |
| `assist_satellite.start_conversation` | Speaks a message, then hands the reply to the pipeline's conversation agent as a normal request. | Open-ended follow-ups with an LLM agent, which gets extra context through `extra_system_prompt`. |

## What happens on the device

1. Home Assistant plays a short pre-announce chime (unless `preannounce: false`).
2. The question is spoken; the ring shows the **Replying** effect.
3. The device starts listening right away, without a wake word; the ring shows
   the **Listening** effect.
4. Your reply goes through speech-to-text like any other request, then the ring
   returns to idle.

If nobody answers, the session ends after the usual silence timeout.

## Example: garage door left open

```yaml
automation:
  - alias: Ask to close the garage door
    triggers:
      - trigger: state
        entity_id: cover.garage_door
        to: "open"
        for: "00:10:00"
    actions:
      - action: assist_satellite.ask_question
        data:
          entity_id: assist_satellite.waveshare_voice_assist_satellite
          question: "The garage door has been open for ten minutes. Should I close it?"
          answers:
            - id: "yes"
              sentences:
                - "yes [please]"
                - "close it"
                - "sure"
            - id: "no"
              sentences:
                - "no [thanks]"
                - "leave it [open]"
        response_variable: answer
        continue_on_error: true
      - if:
          - condition: template
            value_template: "{{ answer is defined and answer.id == 'yes' }}"
        then:
          - action: cover.close_cover
            target:
              entity_id: cover.garage_door
```

The response holds three fields:

| Field | Value |
|---|---|
| `answer.id` | The `id` of the matched answer, or empty (`None`) if the reply matched none of them. |
| `answer.sentence` | The reply exactly as speech-to-text heard it. |
| `answer.slots` | Values captured by `{wildcards}` in the matched sentence (see below). |

`continue_on_error: true` matters: when nobody replies, the action raises a "no
answer" error, which would otherwise stop the automation. With it, `answer` is
simply undefined and the `if` falls through.

## Sentence syntax

Answer sentences use the same template syntax as Home Assistant custom sentences:

- `[please]`: an optional word.
- `(close | shut) it`: alternatives.
- `{name}`: a wildcard that captures any words into `answer.slots.name`.

Write the sentences in the language of the device's Assist pipeline; they are
matched against the transcribed reply.

## Example: capturing a value

```yaml
- action: assist_satellite.ask_question
  data:
    entity_id: assist_satellite.waveshare_voice_assist_satellite
    question: "Good morning. What would you like to listen to?"
    answers:
      - id: play
        sentences:
          - "play {artist}"
          - "[some] {artist} [please]"
      - id: nothing
        sentences:
          - "nothing"
          - "no music [today]"
  response_variable: answer
  continue_on_error: true
- if:
    - condition: template
      value_template: "{{ answer is defined and answer.id == 'play' }}"
  then:
    - action: music_assistant.play_media
      target:
        entity_id: media_player.waveshare_voice
      data:
        media_id: "{{ answer.slots.artist }}"
        media_type: artist
```

Put the most specific sentence first: a sentence made only of a wildcard matches
almost anything.

## Example: an open conversation with an LLM

With an LLM conversation agent in the pipeline, `start_conversation` lets the
agent handle whatever the reply is. `extra_system_prompt` tells it what the
question was about; it is not spoken.

```yaml
- action: assist_satellite.start_conversation
  target:
    entity_id: assist_satellite.waveshare_voice_assist_satellite
  data:
    start_message: "You are leaving and the living room lights are still on. Turn them off?"
    extra_system_prompt: >-
      The user is about to leave home. The living room lights (light.living_room)
      are on. If they agree, turn them off. If they ask for something else, do that.
```

With the local default agent this also works, but the reply is treated as an
ordinary command ("turn off the living room lights"), so a bare "yes" does
nothing. Use `ask_question` for that case.

## Tips

- **Entity ids.** The examples use the ids of a device named `Waveshare Voice`
  with Home Assistant in English. Copy yours from the device page: the satellite
  entity is the one in the `assist_satellite` domain.
- **Several satellites.** Ask on the one in the room where it matters, for
  example the one in the same area as the trigger.
- **Quiet hours.** Night mode does not silence the pre-announce chime, which
  comes from Home Assistant. Pass `preannounce: false`, or skip the question
  while Night mode is on:

  ```yaml
  - condition: state
    entity_id: switch.waveshare_voice_night_mode
    state: "off"
  ```

- **Busy device.** If the device is already playing an announcement, the action
  fails with a "satellite busy" error. `continue_on_error: true` covers that too.
