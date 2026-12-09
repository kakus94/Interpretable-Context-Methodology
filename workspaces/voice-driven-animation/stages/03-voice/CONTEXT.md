# Etap 03: Głos

Weź gotowy scenariusz, wygeneruj lektor przez ElevenLabs, transkrybuj go Whisperem i wyprodukuj `beat-timings.md`. Od tego etapu audio jest prawdą o osi czasu.

## Inputs

| Źródło | Plik/Lokalizacja | Sekcja/Zakres | Dlaczego |
|--------|--------------|---------------|-----|
| Etap 02 | `../02-script/output/[topic-slug]-script.md` | Cały plik | Blok PASTE + znaczniki bitów |
| Referencja | `references/audio-pipeline.md` | Cały plik | Krok po kroku, z trybami awarii |
| Skill | `../../skills/elevenlabs-narration/SKILL.md` | Cały plik | Jak wywołać ElevenLabs |
| Skill | `../../skills/whisper-beat-finder/SKILL.md` | Cały plik | Jak transkrybować i dopasowywać frazy |
| Wspólne | `../../shared/env-template.md` | Cały plik | Potwierdź, że `.env` ma lokalnie wypełnione `ELEVEN_API_KEY` i `ELEVEN_VOICE_ID` |

## Process

1. Potwierdź, że `.env` istnieje i jest w `.gitignore`. Jeśli nie, zatrzymaj się i poproś człowieka o jego wypełnienie. Nigdy nie commituj danych uwierzytelniających.
2. Najpierw uruchom generator ElevenLabs w trybie dry-run, by sprawdzić, czy blok PASTE wyodrębnia się poprawnie: `python generate-audio.py {topic-slug} --dry-run`. Przeczytaj wynik. Jeśli wyjdzie zły tekst, popraw umieszczenie bloku PASTE w skrypcie, zanim wydasz kredyty API.
3. Uruchom generator naprawdę. Zapisz mp3 do `output/audio.mp3` i skopiuj też tam, skąd czyta runtime Remotion (`remotion/public/audio/videoN.mp3`).
4. Transkrybuj mp3: `python transcribe.py output/audio.mp3 output/transcript.json`. Domyślny model to `medium.en` na CPU (około 1 minuty na minutę audio).
5. Wyodrębnij bity: `python find-beats.py output/transcript.json > output/beat-timings.md`. Lista BEATS w skrypcie musi odzwierciedlać znaczniki bitów w pliku script.md.
6. Sprawdź `beat-timings.md`. Jeśli jakaś fraza bitu mówi NOT FOUND, popraw listę BEATS i uruchom ponownie.
7. Jeśli później człowiek poprosi o ponowne wygenerowanie audio (edycje scenariusza), powtórz wszystkie sześć kroków. Każdy zależny czas pochodzi z nowego transkryptu.

## Checkpoints

| Po kroku | Agent pokazuje | Człowiek decyduje |
|------------|---------------|---------------|
| 2 | Wyodrębniony tekst PASTE (wynik dry-run) | Zatwierdź lub popraw scenariusz, zanim wydasz kredyty API |
| 6 | Końcową tabelę `beat-timings.md` | Zatwierdź lub poproś o zmianę frazy i ponowne uruchomienie |

## Audit

| Kontrola | Warunek zaliczenia |
|-------|---------------|
| Dane uwierzytelniające | `.env` istnieje lokalnie; żaden prawdziwy klucz nie jest w pliku przeznaczonym do commita |
| Zgodność dry-run | Wynik dry-run odpowiada temu, co człowiek chce usłyszeć |
| Kompletność transkryptu | `transcript.json` pokrywa całe audio (czas `end` ostatniego słowa zgadza się z długością pliku w granicach 1 s) |
| Wszystkie bity znalezione | Każdy bit w BEATS ma liczbowy czas startu |
| Kolejność bitów | Start bitu N jest ściśle mniejszy niż start bitu N+1 |

## Outputs

| Artefakt | Lokalizacja | Format |
|----------|----------|--------|
| Master audio | `output/audio.mp3` | mp3 (domyślnie 44,1 kHz, 128 kb/s) |
| Transkrypt | `output/transcript.json` | JSON Whispera ze znacznikami czasu słów |
| Czasy bitów | `output/beat-timings.md` | Tabela markdown z id, nazwą, startem, końcem, podpisami |

Etap 04 czyta `beat-timings.md`. Jeśli audio zostanie wygenerowane ponownie, ten plik się zmienia i każda zależna stała `T` jest wyprowadzana na nowo.
