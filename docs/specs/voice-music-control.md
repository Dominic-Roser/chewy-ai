# Spec: Voice-controlled music ("Chewbacca, play …")

Lets you say *"Chewbacca, play Dreams by Fleetwood Mac"* and have Music Assistant play it on the
office speaker, with Chewbacca's roar and spoken reply over the music.

## Voice path

```
mic-node1 (ReSpeaker XVF3800, wake word "chewbacca")
  → Home Assistant "Chewbacca" Assist pipeline
      STT:  Whisper (wyoming, docker service `whisper`, model small-int8)
      Agent: Home Assistant built-in conversation agent (local intents preferred)
      TTS:  Piper (wyoming, docker service `piper`, voice en_US-mike-medium)
  → automation "Chewbacca play music" (sentence trigger)
  → Music Assistant → office speaker
  → reply: script.chewbacca_reply (roar + TTS, as announcements)
```

## Requirements

1. **Sentences:** `(play|played|plays) {song}` and `put on {song}`. "played"/"plays" are there because
   Whisper often mishears "play".
2. **Song/artist split:** split on the **last** " by ". `dreams by fleetwood mac` becomes song `dreams`,
   artist `fleetwood mac`. Known limit: a title containing "by" said *without* an artist splits wrongly
   ("Stand by Me" becomes *Stand* by *Me*). Saying the artist avoids it.
3. **Target player:** the Music Assistant `media_player` entity whose ID contains `office`, found when
   the automation runs (`integration_entities('music_assistant')`). If none is found, Chewbacca says
   "I can't find the office speaker in Music Assistant."
4. **Playback:** `music_assistant.play_media`, `media_type: track`, `enqueue: replace`, plus `artist` when given.
5. **Reply:** "Playing {song} by {artist}" (or "Playing {song}").
6. **Replies must not stop the music.** `chewbacca_reply` plays the roar and the TTS with
   `announce: true`, so they go through the speaker's announcement pipeline and duck the music.
7. **Whisper model `small-int8`** (set in `devices/esphome/docker-compose.yml`). `base-int8` heard
   "play Dreams by Fleetwood Mac" as "Played dreams vitally went back."

## Where the config lives

`devices/esphome/data/` is ignored by git, so the Home Assistant parts are reproduced here.
`devices/esphome/pre-roar-script.yaml` is a tracked copy of the reply script.

### `data/homeassistant/automations.yaml`

```yaml
- id: chewbacca_play_music
  alias: Chewbacca play music
  description: "Voice: 'play Dreams by Fleetwood Mac' -> Music Assistant on the office speaker"
  mode: restart
  triggers:
    - trigger: conversation
      command:
        # Whisper sometimes hears "play" as "played" or "plays"
        - "(play|played|plays) {song}"
        - "put on {song}"
  actions:
    - variables:
        raw: "{{ trigger.slots.song | trim }}"
        # "dreams by fleetwood mac" -> song "dreams", artist "fleetwood mac"
        song: "{{ raw.rsplit(' by ', 1)[0] | trim if ' by ' in raw else raw }}"
        artist: "{{ raw.rsplit(' by ', 1)[1] | trim if ' by ' in raw else '' }}"
        player: >-
          {{ integration_entities('music_assistant')
             | select('match', 'media_player\.')
             | select('search', 'office')
             | first | default('') }}
    - if:
        - condition: template
          value_template: "{{ player == '' }}"
      then:
        - set_conversation_response: "I can't find the office speaker in Music Assistant."
        - stop: Office speaker not found in Music Assistant
    - if:
        - condition: template
          value_template: "{{ artist != '' }}"
      then:
        - action: music_assistant.play_media
          target:
            entity_id: "{{ player }}"
          data:
            media_id: "{{ song }}"
            artist: "{{ artist }}"
            media_type: track
            enqueue: replace
        - set_conversation_response: "Playing {{ song }} by {{ artist }}"
      else:
        - action: music_assistant.play_media
          target:
            entity_id: "{{ player }}"
          data:
            media_id: "{{ song }}"
            media_type: track
            enqueue: replace
        - set_conversation_response: "Playing {{ song }}"
```

### `data/homeassistant/scripts.yaml` (`chewbacca_reply`)

```yaml
chewbacca_reply:
  alias: Chewbacca reply
  mode: restart
  fields:
    url:
      description: Link to the reply audio
  sequence:
  - action: media_player.play_media
    target:
      entity_id: media_player.living_room_speaker_office_office_speaker
    data:
      media_content_id: media-source://media_source/local/chewie_roar.wav
      media_content_type: music
      announce: true
  - delay: '00:00:02.8'
  - action: media_player.play_media
    target:
      entity_id: media_player.living_room_speaker_office_office_speaker
    data:
      media_content_id: '{{ url }}'
      media_content_type: music
      announce: true
```

`mic-node1.yaml` calls it from `voice_assistant: on_tts_end`, passing the TTS URL.

After editing either file: **Developer tools → YAML → reload Automations / Scripts** (a green check means it worked).
Validate first with:

```powershell
docker exec homeassistant python -m homeassistant --script check_config -c /config
```

Save the YAML files as UTF-8 **without** a byte-order mark. PowerShell 5.1's `Set-Content -Encoding utf8` adds one.

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Chewbacca says "I understand you're referring to the … area" | The sentence didn't match, usually a mishearing. Check **Settings → Voice assistants → Chewbacca → ⋮ → Debug**, Speech-to-text section. |
| "I can't find the office speaker in Music Assistant" | Music Assistant isn't connected to Home Assistant, or the speaker isn't enabled under MA's **Home Assistant MediaPlayers** provider. |
| Mic node ring: **bright red twinkle** (voice assistant "not ready") | Home Assistant is connected but dropped its voice-assistant subscription, for example after a network change. Restart Home Assistant (`docker restart homeassistant`) or reload the mic node's ESPHome integration. |
| Mic node ring: **dim, faster red twinkle** | No Wi-Fi, or no API connection to Home Assistant. |

## Acceptance checks

- "Chewbacca, play Dreams by Fleetwood Mac" → roar, "Playing Dreams by Fleetwood Mac", then the song.
- A second command while music plays: the reply is heard over ducked music, and the music continues afterwards.
