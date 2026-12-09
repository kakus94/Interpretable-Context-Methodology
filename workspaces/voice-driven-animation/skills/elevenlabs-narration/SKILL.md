---
name: elevenlabs-narration
description: Render a written script to mp3 voiceover via the ElevenLabs API. Reads a PASTE-block convention from a script.md file, calls the API, saves a master and a runtime copy.
metadata:
  tags: elevenlabs, voice, audio, narration, tts
---

## Kiedy używać

Używaj tego skilla w etapie 03 (voice). Bierze gotowy scenariusz (wynik etapu 02) i produkuje mp3.

## Czego potrzebujesz przed wywołaniem

1. Plik `.env` z wypełnionymi `ELEVEN_API_KEY` i `ELEVEN_VOICE_ID` lokalnie. Zobacz `../../shared/env-template.md`.
2. Python z zainstalowanymi `elevenlabs` i `python-dotenv`.
3. Plik scenariusza w workspace'ie zawierający nagłówek `## ► PASTE THIS into ElevenLabs`, po którym są dwie linie `---`. Narracja znajduje się między nimi.

Skill nigdy nie zapisuje klucza API ani ID głosu do pliku przeznaczonego do commita. Dane uwierzytelniające zostają w `.env`.

## Jak to działa

1. Przeczytaj plik scenariusza.
2. Znajdź nagłówek `PASTE THIS into ElevenLabs`. Dopasowanie nie rozróżnia wielkości liter i obsługuje prefiksy `► `, `▶ ` lub `> `.
3. Wyodrębnij wszystko między kolejnymi dwiema liniami `---`. Usuń linie zaczynające się od `>` (notatki w blockquote dla człowieka).
4. Wczytaj `.env` przez `python-dotenv`.
5. Wywołaj `client.text_to_speech.convert(text=..., voice_id=..., model_id=..., output_format=..., voice_settings=VoiceSettings(...))`.
6. Zapisz zwrócone audio do `audio/{videoN}.mp3` (master).
7. Skopiuj ten plik do `remotion/public/audio/{videoN}.mp3` (wersja runtime, by `staticFile()` go znalazł).

Implementacja referencyjna znajduje się w [`scripts/generate-audio.py`](scripts/generate-audio.py). Skopiuj ją do katalogu głównego projektu i dostosuj mapowanie `SCRIPTS` do swojego układu plików.

## Ustawienia głosu

Ten workspace jest skonfigurowany na:

- Etykieta głosu: `{{ELEVEN_VOICE_LABEL}}` (faktyczne ID jest w `.env`)
- Model: `{{ELEVEN_MODEL_ID}}`
- Stabilność: `{{ELEVEN_STABILITY}}`
- Similarity boost: `{{ELEVEN_SIMILARITY_BOOST}}`
- Prędkość: `{{ELEVEN_SPEED}}`
- Wyjście: `{{ELEVEN_OUTPUT_FORMAT}}`

Każdą z tych wartości możesz nadpisać, ustawiając odpowiednią zmienną `ELEVEN_*` w `.env` przed wywołaniem.

## Reguły

- [`rules/paste-block.md`](rules/paste-block.md) -- dokładny format, jakiego musi używać scenariusz, by ekstrakcja działała
- [`rules/tone-tags.md`](rules/tone-tags.md) -- znaczniki `[nawiasowe]`, które ElevenLabs honoruje i których nie honoruje

## Po wywołaniu

Etap 03 przekazuje dalej do skilla Whisper. Od tego momentu plik głosu jest prawdą o osi czasu.
