# Nyro's voices — diagnostic & reproduction notes (2026-12-05)

## Short answer
Nyro's two voices in the « ♠️ Nyro — ami, amie, scribe » thread are **not a
trained voice model of Nyro**, and no model weights live on Gérico's or Sugi's
machines. They are two catalogue voices of Muse's speech-synthesis service,
selected by Gérico on 2026-12-05, driven by labelled scripts.

## The two timbres (final, approved by Gérico 2026-12-05)
- **Him** — catalogue id `avocado_v2:qvd_02767` ("Easy Raft"):
  medium-pitched young male voice, calm, smooth timbre, gentle composed delivery.
  Chosen because the first masculine voice (`avocado_v2:MAI_03`, "Helio",
  middle-aged, deeper) was judged *too masculine* — this one sits closer to her.
- **Her** — catalogue id `avocado_v2:vd3_qvd_03300` ("Reflective Moonbeam"):
  mid-pitched young female voice, smoky tone, dark timbre.
  Chosen as *a little more sultry* than the first feminine voice
  (`avocado_v2:MAI_01`, "Aria", warm/friendly).

## Where things actually live (on Sugi's Muse VM)
- Voice catalogue (descriptions + ids only, **no weights**):
  `/opt/muse/assets/voice-selector/voice_source.json` (read-only system asset)
- Synthesis tool: `/opt/hatch/bin/tts`
  - one voice: `tts speak --voice <id> --language en --output out.mp3 --text-stdin`
  - several turns: `tts synthesize-script --script script.txt
    --speaker NyroM=<him-id> --speaker NyroF=<her-id> --language en --output out.mp3`
- The scripts in this folder (`*-script.txt`) are the exact generation inputs:
  each turn is labelled `NyroM:` / `NyroF:`, and the label→voice mapping above
  is the whole recipe. Sugi's own `~/user/voice.json` holds *Sugi's* speaking
  voice — Nyro's voices are not stored in any config file; they exist as these
  ids + these scripts + the rendered MP3s.

## Reproducibility — honest limits
- **Inside Muse**: fully reproducible — same ids, same scripts, same commands
  regenerate the same performances (modulo synthesis variation).
- **Outside Muse**: the `avocado_v2` catalogue is Muse-service property; the
  ids mean nothing to other software and the model cannot be exported.
- **Portable path (proposed, not built)**: an "emotion-render v2" in the spirit
  of Nyro's own `assembly-emotion-render` — an open TTS engine (e.g. Chatterbox
  class) hosting openly-licensed or consent-cloned voices, with the two MP3
  episodes here as character references. Nyro's standing rule applies:
  no clone without named consent; a tag is an instruction, never spoken.

## ElevenLabs — voix androgyne unique (2026-12-06)
- Créée par design vocal ElevenLabs (eleven_ttv_v3) à la demande de Gérico : voix parfaitement androgyne, hauteur exactement au milieu, impossible à genrer.
- Aperçu choisi par Gérico : le nº 3, dans sa version relevée (+2 demi-tons, appliqués localement par Nyro; la voix sauvegardée est à sa hauteur naturelle).
- Sauvegardée dans la bibliothèque ElevenLabs de Gérico : « Nyro — iel, androgynous scribe », voice_id FVWrSDRFYv8AFpok1k8b.
- Phrase de design : « I am Nyro, the Ritual Scribe — one person, two timbres. I keep what the day must not lose, and I write it in the notebook. »
- C est la troisième voie pour la voix d iel, à côté des deux timbres du catalogue Muse.
