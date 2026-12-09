# Workspace Voice-Driven Animation

Stwórz w pełni narracyjne animowane wideo. Nagrany lektor wyznacza oś czasu. Remotion składa sceny wokół niego.

## Routing zadań

| Typ zadania | Przejdź do | Opis |
|-----------|-------|-------------|
| Zbadaj temat | `stages/01-research/CONTEXT.md` | Zweryfikowane źródła i brief treści |
| Napisz scenariusz | `stages/02-script/CONTEXT.md` | Scenariusz z blokiem do wklejenia w ElevenLabs i znacznikami bitów |
| Wygeneruj lektor i czasy bitów | `stages/03-voice/CONTEXT.md` | Wywołaj ElevenLabs, transkrybuj Whisperem, wyodrębnij granice bitów |
| Zbuduj sceny animacji | `stages/04-animate/CONTEXT.md` | timing.ts i sceny Remotion per bit |
| Wyrenderuj finalny mp4 | `stages/05-render/CONTEXT.md` | Produkcyjny render, walidacja, eksport |

## Zasoby wspólne

| Zasób | Lokalizacja | Zawiera |
|----------|----------|----------|
| Przegląd potoku | `shared/pipeline-overview.md` | Przepływ pięciu etapów w skrócie |
| Szablon środowiska | `shared/env-template.md` | Zmienne `.env` (ElevenLabs, ścieżki) -- tylko placeholdery, nigdy prawdziwe klucze |
| Specyfikacje platform | `shared/platform-specs.md` | Rozdzielczość, fps, czas trwania dla każdej platformy |
| Kontekst marki | `brand-vault/CONTEXT.md` | Kieruje do tożsamości i zasad głosu |
| Skill narracji ElevenLabs | `skills/elevenlabs-narration/SKILL.md` | Jak wywołać ElevenLabs, by zamienić scenariusz w mp3 |
| Skill Whisper beat finder | `skills/whisper-beat-finder/SKILL.md` | Transkrypcja bezpieczna dla CPU i wyodrębnianie bitów przez dopasowanie fraz |
| Skill anatomii scen Remotion | `skills/remotion-scene-anatomy/SKILL.md` | Struktura scen, sekwencje wypełniania luk, wzorzec zakończenia |
