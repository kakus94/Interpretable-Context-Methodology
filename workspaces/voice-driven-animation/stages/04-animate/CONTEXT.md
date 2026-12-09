# Etap 04: Animacja

Weź `beat-timings.md` z etapu 03 i zbuduj sceny Remotion. Każdy bit to jeden plik sceny ze stałymi `T` w czasie lokalnym bitu, wyprowadzonymi z podpisów. Kompozycja główna składa je z sekwencjonowaniem wypełniania luk.

## Inputs

| Źródło | Plik/Lokalizacja | Sekcja/Zakres | Dlaczego |
|--------|--------------|---------------|-----|
| Etap 03 | `../03-voice/output/beat-timings.md` | Cała tabela | Granice bitów i bezwzględne czasy podpisów |
| Etap 03 | `../03-voice/output/audio.mp3` | Tylko ścieżka | Audio montuje się w kompozycji głównej |
| Referencja | `references/scene-template.md` | Cały plik | Kształt, jaki przyjmuje każdy plik sceny |
| Skill | `../../skills/remotion-scene-anatomy/SKILL.md` | Cały plik | Przegląd wzorców |
| Skill | `../../skills/remotion-scene-anatomy/rules/timing-ts.md` | Cały plik | Struktura `timing.ts` |
| Skill | `../../skills/remotion-scene-anatomy/rules/beat-local-time.md` | Cały plik | Jak przeliczyć bezwzględne czasy na lokalne `T` |
| Skill | `../../skills/remotion-scene-anatomy/rules/gap-fill-sequence.md` | Cały plik | Wzorzec `<Sequence>` |
| Skill | `../../skills/remotion-scene-anatomy/rules/end-card-pattern.md` | Cały plik | Scena zakończenia |
| Zewnętrzne | `../../../script-to-animation/skills/remotion-best-practices/SKILL.md` | Gdy potrzebna głębsza pomoc z API Remotion | Użyj upstreamowego skilla zamiast kopiować go ponownie |

## Process

1. Zbuduj `timing.ts` z `beat-timings.md`. `start`, `end` i `callouts[]` każdego bitu pochodzą z tabeli.
2. Dla każdego bitu utwórz `scenes/BeatN.tsx` na podstawie szablonu sceny. Oblicz lokalne stałe `T`: `T.callout = absolute_callout_time - beat.start`.
3. Zbuduj kompozycję główną `Video1.tsx`. Zamontuj audio raz. Zmapuj każdy bit przez `<Sequence from={Math.floor(b.start*fps)} durationInFrames={endFrame-from}>`. Klatka końcowa to start następnego bitu, a dla ostatniego bitu `totalFrames`.
4. Połóż tło `AbsoluteFill` na górze kompozycji głównej, by między sekwencjami nie mogły przeciec czarne klatki.
5. Zbuduj scenę zakończenia według `rules/end-card-pattern.md`. Cicha, ~5 s, logo + url + zielona linia.
6. Zarejestruj kompozycję w `Root.tsx`. W projektach serii zarejestruj jedną kompozycję na wideo.
7. Uruchom `npm run dev` (Remotion Studio) i podglądaj każdy bit. Dopasuj stałe `T`, jeśli odsłonięcie wypada poza sygnałem. Nigdy nie dopasowuj "na czuja"; pobierz poprawiony czas bezwzględny z transkryptu i przelicz.
8. Zapisz sceny w `output/scenes/` (lub zapisz bezpośrednio w `src/scenes/` żywego projektu Remotion i traktuj to jako kanoniczną lokalizację).

## Checkpoints

| Po kroku | Agent pokazuje | Człowiek decyduje |
|------------|---------------|---------------|
| 1 | `timing.ts` do przeglądu względem `beat-timings.md` | Zatwierdź lub popraw rozbieżności |
| 6 | Podgląd całej kompozycji w Studio | Zatwierdź, poproś o korekty scen lub odeślij bit do etapu 02, jeśli lektor wymaga przepisania |

## Audit

| Kontrola | Warunek zaliczenia |
|-------|---------------|
| Liczba bitów | Długość tablicy `beats` zgadza się z liczbą zarejestrowanych plików scen |
| Wyprowadzenie lokalnych `T` | Każda stała `T` jest obliczona jako `absolute - beat.start`; żadna wartość nie jest zgadywana |
| Wypełnianie luk | `durationInFrames` każdej sekwencji sięga do startu następnego bitu |
| Podkład tła | Kompozycja główna ma `<AbsoluteFill style={{background: BG}} />` pod wszystkim |
| Karta zakończenia | Ostatni bit to scena logo + url zgodna z `end-card-pattern.md` |
| Podgląd w Studio | Wszystkie bity się odtwarzają, brak czarnych klatek, odsłonięcia trafiają w sygnały |

## Outputs

| Artefakt | Lokalizacja | Format |
|----------|----------|--------|
| Sceny i kompozycja główna | `output/scenes/` i `output/Video1.tsx` (lub odpowiednik w żywym projekcie Remotion) | TSX |
| Zaktualizowany czas | `output/timing.ts` | TS |

Etap 05 odczytuje kompozycję po nazwie z `Root.tsx`. Nie jest wymagane żadne przekazanie plików poza zaliczonym podglądem w Studio.
