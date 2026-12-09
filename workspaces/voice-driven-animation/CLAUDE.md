# Voice-Driven Animation

Ten workspace produkuje narracyjne wideo wyjaśniające, w których nagrany lektor jest źródłem prawdy. Scenariusz to plan; audio to oś czasu; transkrypt wyznacza granice scen; Remotion to złożenie całości.

## Kiedy używać tego workspace'u

Użyj go, gdy wynikiem jest animowane wideo o długości 1-6 minut z pełną narracją (bez materiału z kamery), a czas ma być zablokowany do faktycznie nagranego lektora. Dobre do wideo wyjaśniających, studiów przypadków, prezentacji produktów, pitchy doradczych. Nie nadaje się do krótkich form social, gdzie atutem jest twarz przed kamerą, ani do zdjęć na żywo.

Jeśli wideo nie ma narracji, użyj `script-to-animation`.

## Mapa folderów

```
voice-driven-animation/
|-- CLAUDE.md              (jesteś tutaj)
|-- CONTEXT.md             (zacznij tutaj, by poznać routing zadań)
|-- setup/
|   `-- questionnaire.md   (uruchom poleceniem "setup")
|-- brand-vault/
|   |-- CONTEXT.md
|   |-- identity.md        (marka, odbiorca, pozycjonowanie)
|   `-- voice-rules.md     (ton, twarde ograniczenia, przykłady)
|-- skills/
|   |-- elevenlabs-narration/   (generowanie lektora ze scenariusza w bloku PASTE)
|   |-- whisper-beat-finder/    (transkrypcja bezpieczna dla CPU + wyodrębnianie bitów)
|   `-- remotion-scene-anatomy/ (sekwencje wypełniania luk, czas lokalny bitu, zakończenie)
|-- shared/
|   |-- pipeline-overview.md   (diagram pięciu etapów)
|   |-- env-template.md        (zmienne .env we wszystkich etapach)
|   `-- platform-specs.md      (rozdzielczość, fps, czas trwania dla każdej platformy)
`-- stages/
    |-- 01-research/   (temat -> zweryfikowany brief z cytowaniami)
    |-- 02-script/     (brief -> scenariusz + blok PASTE + znaczniki bitów)
    |-- 03-voice/      (scenariusz -> audio.mp3 + transkrypt + czasy bitów)
    |-- 04-animate/    (czasy bitów -> timing.ts + sceny per bit)
    `-- 05-render/     (sceny -> wyrenderowany mp4)
```

Każdy etap ma `CONTEXT.md`, `output/` i `references/`. Wyniki są powierzchnią edycji dla człowieka między etapami.

## Wyzwalacze

| Słowo kluczowe | Akcja |
|---------|--------|
| `setup` | Uruchom kwestionariusz onboardingu. Konfiguruje markę, głos, ID głosu ElevenLabs, preferencję Whispera, zasoby zakończenia. |
| `status` | Przeskanuj `stages/*/output/`. Pokaż każdy etap jako ZAKOŃCZONY, jeśli jego folder wyjściowy ma pliki inne niż `.gitkeep`, w przeciwnym razie OCZEKUJE. |

## Routing

| Zadanie | Przejdź do |
|------|-------|
| Zbadaj temat i przygotuj brief | `stages/01-research/CONTEXT.md` |
| Napisz scenariusz z blokiem PASTE | `stages/02-script/CONTEXT.md` |
| Wygeneruj lektora i znajdź granice bitów | `stages/03-voice/CONTEXT.md` |
| Zbuduj sceny Remotion | `stages/04-animate/CONTEXT.md` |
| Wyrenderuj finalny mp4 | `stages/05-render/CONTEXT.md` |
| Skonfiguruj ten workspace | `setup/questionnaire.md` |

## Co wczytywać

| Zadanie | Wczytaj | NIE wczytuj |
|------|-----------|-------------|
| Research | `brand-vault/identity.md` (Odbiorca), `stages/01-research/references/*` | voice-rules, skille, późniejsze etapy |
| Scenariusz | `brand-vault/voice-rules.md` (od "Twarde ograniczenia" do "Czym głos NIE jest"), `brand-vault/identity.md` (Marka w jednym zdaniu + Odbiorca), `stages/01-research/output/`, `stages/02-script/references/*` | skille, animate, render |
| Lektor | `stages/02-script/output/`, `stages/03-voice/references/audio-pipeline.md`, `skills/elevenlabs-narration/SKILL.md`, `skills/whisper-beat-finder/SKILL.md` | brand-vault, referencje animate |
| Animacja | `stages/03-voice/output/`, `stages/04-animate/references/*`, `skills/remotion-scene-anatomy/SKILL.md` | brand-vault, wcześniejsze etapy |
| Render | `stages/04-animate/output/`, `stages/05-render/references/render-checklist.md` | wszystko inne |

## Przekazania między etapami

Każdy etap zapisuje do swojego `output/`. Następny etap czyta stamtąd. Jeśli edytujesz plik wyjściowy (przepisujesz linię scenariusza, przesuwasz bit, zmieniasz stałe `T` sceny), następny etap automatycznie podejmie zmianę. To główna powierzchnia sterowania.

Plik audio `stages/03-voice/output/audio.mp3` jest prawdą o czasie. Jeśli audio zostanie wygenerowane ponownie, wszystkie zależne czasy (timing.ts, stałe `T` lokalne dla sceny) trzeba wyprowadzić na nowo z nowego transkryptu. Robi to skrypt dopasowania fraz w `skills/whisper-beat-finder/scripts/`.
