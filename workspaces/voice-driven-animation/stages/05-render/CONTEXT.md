# Etap 05: Render

Wyrenderuj kompozycję Remotion do mp4. Zweryfikuj, czy wynik odpowiada briefowi i jest gotowy do wysyłki.

## Inputs

| Źródło | Plik/Lokalizacja | Sekcja/Zakres | Dlaczego |
|--------|--------------|---------------|-----|
| Etap 04 | (projekt Remotion) | Kompozycje zarejestrowane w `Root.tsx` | Kompozycje do wyrenderowania |
| Etap 02 | `../02-script/output/[topic-slug]-script.md` | Tylko nagłówek | Potwierdź roboczy tytuł i zamierzoną długość |
| Referencja | `references/render-checklist.md` | Cały plik | Kontrole przed i po renderze |
| Wspólne | `../../shared/platform-specs.md` | Wiersz skonfigurowanej platformy | Potwierdź, że rozdzielczość i fps pasują do celu |

## Process

1. Wykonaj kontrolę przed renderem: potwierdź, że podgląd w Studio jest czysty (bez czarnych klatek, bez brakującego audio, bez migotania zastępczych czcionek), bez błędów w konsoli i że wszystkie bity są obecne.
2. Renderuj: `npm run render:v1` (lub inny skrypt wskazujący kompozycję tego wideo). Wynik trafia domyślnie do `remotion/out/videoN.mp4`.
3. Otwórz wyrenderowany mp4 i obejrzyj go od początku do końca. Szukaj: przyciętych pierwszych/ostatnich klatek, dryfu audio po połowie, różnic w renderowaniu czcionek względem Studio, napisów lub tekstu wychodzącego poza bezpieczny obszar.
4. Porównaj czas trwania z długością podaną w nagłówku scenariusza. Odchylenie ±5% jest w porządku. Więcej oznacza potrzebę ponownego wyznaczenia czasu bitu lub przycięcia scenariusza; wróć do etapu 02 lub 04.
5. Zapisz finalny mp4 obok wcześniejszych wersji. Użyj `output/[topic-slug]-final.mp4` dla deliverable'u.
6. Napisz krótką notatkę do wydania: data renderu, czas trwania, rozmiar pliku, ewentualne zastrzeżenia (otwarte pytania z researchu, które przetrwały, zalecana późniejsza regeneracja).

## Checkpoints

| Po kroku | Agent pokazuje | Człowiek decyduje |
|------------|---------------|---------------|
| 1 | Podsumowanie zaliczone/niezaliczone kontroli przed renderem | Renderuj dalej lub odeślij do etapu 04 |
| 4 | Notatki z przeglądu renderu (czas trwania, czcionki, dryf audio) | Zaakceptuj deliverable lub poproś o ponowny render po poprawkach |

## Audit

| Kontrola | Warunek zaliczenia |
|-------|---------------|
| Kontrola przed renderem | Podgląd w Studio czysty, bez błędów |
| Kod wyjścia renderu | 0 |
| Czas trwania | W granicach 5% od celu z nagłówka scenariusza |
| Synchronizacja audio | Brak widocznego dryfu względem odsłonięć scen na końcu wideo |
| Renderowanie czcionek | Zgodne z podglądem w Studio |
| Karta zakończenia | Logo + `{{WEBSITE_URL}}` widoczne i czytelne przez co najmniej 4 sekundy |
| Integralność pliku | mp4 odtwarza się w VLC i przeglądarce, nie tylko w QuickTime |

## Outputs

| Artefakt | Lokalizacja | Format |
|----------|----------|--------|
| Finalne wideo | `output/[topic-slug]-final.mp4` | mp4 H.264 w skonfigurowanej rozdzielczości |
| Notatki do wydania | `output/[topic-slug]-notes.md` | Krótki markdown |

## Kiedy wrócić

| Objaw | Wróć do |
|---------|--------------|
| Bit wypada poza sygnałem | Etap 04 (wyprowadź ponownie `T` z transkryptu) |
| Audio brzmi źle | Etap 03 (wygeneruj lektor ponownie) |
| Scenariusz czyta się źle | Etap 02 (przepisz, potem 03, potem 04) |
| Twierdzenie nie ma pokrycia | Etap 01 (zacytuj lub usuń) |
