# Przewodnik po potoku audio

Pełny proces dla etapu 03 wraz z trybami awarii, na jakie natrafiliśmy, i sposobami odzyskania po każdej z nich.

## Wymagania wstępne

```bash
pip install elevenlabs python-dotenv openai-whisper
```

Dla `openai-whisper` potrzebujesz też `ffmpeg` w PATH:
- Windows: `winget install ffmpeg` lub pobierz z gyan.dev
- macOS: `brew install ffmpeg`
- Linux: `apt install ffmpeg`

## Sprawdzenie `.env`

Potwierdź, że `.env` jest w `.gitignore`. Potwierdź, że ma wartości `ELEVEN_API_KEY` i `ELEVEN_VOICE_ID`. **Nie** wypisuj ich w terminalu podczas normalnej pracy.

## Krok 1 -- Dry-run wyodrębnienia bloku PASTE

```bash
python generate-audio.py video1 --dry-run
```

Przeczytaj wynik. Powinna to być dokładnie narracja, którą chcesz usłyszeć. Jeśli widzisz znaczniki bitów, nagłówki notatek o zmianach lub przypadkowe linie blockquote (`>`), blok PASTE w skrypcie jest źle sformatowany. Popraw skrypt i uruchom ponownie.

## Krok 2 -- Wygeneruj audio

```bash
python generate-audio.py video1
```

Zapisuje `audio/video1.mp3` (master) i kopiuje do `remotion/public/audio/video1.mp3` (runtime).

Typowy koszt: ~0,05-0,20 USD za minutę wyjścia, zależnie od poziomu planu. Generuj z możliwie najczystszego tekstu dry-run, bo ponowne generowanie kosztuje kredyty.

Jeśli ElevenLabs zwróci błąd, najbardziej prawdopodobne przyczyny:
- `401 Unauthorized` -- `ELEVEN_API_KEY` jest brakujący lub błędny
- `404 voice not found` -- `ELEVEN_VOICE_ID` jest błędny
- `429 rate limited` -- poczekaj i spróbuj ponownie; rzadko zdarza się to na standardowych planach dla jednego wideo
- Pusta odpowiedź -- tekst PASTE był pusty lub składał się z samych białych znaków

## Krok 3 -- Transkrypcja

Domyślne uruchomienie na CPU:

```bash
python transcribe.py audio/video1.mp3 transcripts/video1.json
```

Trwa tyle co samo audio na nowoczesnym laptopie. Pierwsze uruchomienie pobiera model (~2,5 GB dla `medium.en`); kolejne używają modelu z pamięci podręcznej.

Dla GPU (opcjonalnie, szybciej):

```bash
python transcribe.py audio/video1.mp3 transcripts/video1.json \
  --model large-v3 --device cuda
```

Jeśli uruchomienie na GPU się wysypie (segfault, nielegalny dostęp do pamięci, zawieszenie), wróć do CPU `medium.en`. Zobacz `../../skills/whisper-beat-finder/rules/cpu-fallback.md`.

## Krok 4 -- Wyodrębnij czasy bitów

Edytuj `find-beats.py`, tak by lista `BEATS` odpowiadała znacznikom bitów w scenariuszu. Pole `phrase` każdego wpisu to pierwsze 3-5 słów narracji tego bitu.

```bash
python find-beats.py transcripts/video1.json > stages/03-voice/output/beat-timings.md
```

Otwórz wynikowy markdown. Jeśli jakiś wiersz mówi `NOT FOUND`, popraw frazę dla tego bitu i uruchom ponownie. Typowe poprawki:
- Whisper przepisał nieco inne otwarcie; skróć frazę do pierwszych 2-3 unikalnych słów
- Dwa bity mają to samo otwarcie; użyj bardziej charakterystycznej frazy z tego samego bitu

## Krok 5 -- Kontrola poprawności

Otwórz `beat-timings.md`. Potwierdź:
- Bit 1 startuje w 0,0 lub bardzo blisko
- Start każdego bitu jest ściśle późniejszy niż poprzedniego
- Koniec ostatniego bitu odpowiada długości audio (czas `end` ostatniego słowa Whispera) albo startowi cichej karty zakończenia, zależnie od struktury

Jeśli coś wygląda źle, reszta potoku odziedziczy błąd. Napraw to tutaj.

## Gdy scenariusz się zmienia

Każda edycja bloku PASTE wymaga ponownego uruchomienia kroków 2-4. Etap 04 wtedy wyprowadza na nowo swoje stałe `T`. Nie ma skrótu: audio = oś czasu.
