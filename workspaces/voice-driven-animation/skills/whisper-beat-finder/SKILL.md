---
name: whisper-beat-finder
description: Transcribe an mp3 with Whisper and convert the word-timestamped transcript into beat boundaries by matching key phrases from the script.
metadata:
  tags: whisper, transcription, audio, beat-timing, animation
---

## Kiedy używać

Używaj tego skilla w etapie 03, zaraz po tym, jak `elevenlabs-narration` wyprodukuje mp3. Produkuje dwie rzeczy:

1. `transcript.json` -- pełny wynik Whispera ze znacznikami czasu na poziomie słów
2. `beat-timings.md` -- bezwzględne znaczniki czasu dla każdej granicy bitu i każdego kluczowego podpisu (sub-callout)

Etap 04 czyta `beat-timings.md`, by wypełnić `timing.ts` i przeliczyć stałe `T` per scena.

## Czego potrzebujesz

- Python z zainstalowanym `openai-whisper`
- Plik mp3 wyprodukowany w etapie 03 (Whisper przyjmuje ścieżkę do pliku)
- Listę fraz do znalezienia (pochodzą ze scenariusza, po jednej na granicę bitu)

Nie jest wymagane GPU. Domyślna konfiguracja uruchamia `medium.en` na CPU, co kończy się w około minutę na minutę nagrania na nowoczesnym laptopie i jest stabilne na różnych sterownikach.

## CPU a GPU

**Skonfigurowany model:** `{{WHISPER_MODEL}}`

Domyślnie używamy `medium.en` na CPU, ponieważ `large-v3` na GPU bywa powodem segfaultów na niektórych kombinacjach sterowników CUDA (jedną z nich była RTX 5080 ze sterownikiem 591.86). `medium.en` jest wystarczająco dokładny do wyodrębniania bitów i się nie wysypuje. Zobacz [`rules/cpu-fallback.md`](rules/cpu-fallback.md).

Jeśli masz stabilną konfigurację GPU i potrzebujesz szybszego czasu realizacji, przełącz na `large-v3` z `device="cuda"`. Jeśli cokolwiek się wysypie, wróć do `medium.en` na CPU.

## Jak to działa

1. Załaduj model: `whisper.load_model("medium.en", device="cpu")`
2. Transkrybuj z `word_timestamps=True`, `language="en"`, `fp16=False`
3. Zapisz pełny wynik do `transcript.json`
4. Dla każdego bitu w scenariuszu przeszukaj strumień słów pod kątem frazy otwierającej bit (dopasowanie podciągu bez rozróżniania wielkości liter na N kolejnych słowach). Zapisz bezwzględny czas startu.
5. Opcjonalnie przeszukaj frazy podpisów (momenty w bicie warte animowania) i zapisz też ich czasy.
6. Zapisz `beat-timings.md` z ustrukturyzowaną tabelą.

Kontrakt dopasowania znajdziesz w [`rules/phrase-matching.md`](rules/phrase-matching.md).

## Skrypty

- [`scripts/transcribe.py`](scripts/transcribe.py) -- transkrybuje mp3, zapisuje `transcript.json`
- [`scripts/find-beats.py`](scripts/find-beats.py) -- mając `transcript.json` i listę fraz bitów, generuje `beat-timings.md`

Skopiuj oba do katalogu głównego projektu i zmień ścieżkę audio oraz listę bitów na górze pliku.

## Format wyjścia

`beat-timings.md` zawiera tabelę markdown, którą etap 04 czyta bezpośrednio:

```
| Bit | Nazwa | Start (abs) | Koniec (abs) | Podpisy |
|------|------|-------------|-----------|--------------|
| 1 | Otwarcie na temat | 0.00 | 21.02 | dziewięć lat @ 9.16, dalej pisze maile @ 13.04 |
| 2 | Zaległości | 21.02 | 46.04 | dyrektorzy ręcznie @ 31.10, rezygnacja @ 36.86 |
```

Koniec ostatniego bitu to całkowita długość audio (z ostatniego słowa `end` w `transcript.json`). Plus krótki ogon, jeśli jest zakończenie.
