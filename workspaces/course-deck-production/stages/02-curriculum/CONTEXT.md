# Etap 02: Program kursu

Uporządkuj wyciągniętą treść w ustrukturyzowany plan kursu z modułami, sesjami i celami nauczania.

## Inputs

| Źródło | Plik/Lokalizacja | Sekcja/Zakres | Dlaczego |
|--------|--------------|---------------|-----|
| Poprzedni etap | `../01-extraction/output/[course-slug]-extraction.md` | Cały plik | Treść do uporządkowania w sesje |
| Poprzedni etap | `../01-extraction/output/[course-slug]-meta.md` | Cały plik | Nazwa kursu, grupa docelowa, docelowa liczba sesji |
| Wspólne | `../../shared/producer-identity.md` | Cały plik | Nazwa producenta |
| Szablon | `../../shared/course-meta.md` | Cały plik | Szablon do zbierania szczegółów kursu (jeśli wchodzisz tutaj) |
| Referencja | `references/curriculum-format.md` | Cały plik | Jak wygląda dobrze zbudowany program kursu |

## Process

1. Jeśli to etap wejściowy (nie istnieje wynik etapu 01), zbierz od użytkownika metadane kursu i zapisz do `output/[course-slug]-meta.md`. W przeciwnym razie przenieś metadane z wyniku etapu 01.
2. Przeczytaj wyciągniętą treść (lub notatki dostarczone przez użytkownika, jeśli wchodzisz na etapie 02)
3. Pogrupuj fragmenty treści w logiczne moduły (według skupisk tematycznych)
4. Uporządkuj moduły według progresji dydaktycznej -- najpierw podstawy, potem zastosowania
5. Podziel każdy moduł na pojedyncze sesje (celuj w liczbę sesji z metadanych)
6. Napisz 2-3 cele nauczania na sesję (co uczeń będzie potrafił po jej zakończeniu)
7. Przypisz konkretne fragmenty treści do każdej sesji
8. Oszacuj czas każdej sesji na podstawie gęstości treści
9. **[Checkpoint]** -- Przedstaw strukturę programu użytkownikowi. Zapytaj: Czy progresja ma sens? Czy trzeba dodać, usunąć lub przestawić sesje?
10. Wykonaj poniższe kontrole audytu. Jeśli któraś nie przejdzie, popraw przed zapisem.
11. Zapisz dokument programu

## Checkpoints

| Po kroku | Agent pokazuje | Człowiek decyduje |
|------------|---------------|---------------|
| 8 | Pełny program: moduły, sesje, cele, przypisanie treści, szacunki czasu | Czy struktura, progresja i równowaga sesji są właściwe |

## Audit

| Kontrola | Warunek zaliczenia |
|-------|---------------|
| Porządek dydaktyczny | Pojęcia podstawowe pojawiają się przed pojęciami, które od nich zależą |
| Równowaga sesji | Żadna sesja nie ma mniej niż 3 ani więcej niż 7 przypisanych fragmentów treści |
| Jasność celów | Każdy cel nauczania zaczyna się od czasownika czynnościowego i opisuje mierzalny efekt |
| Pokrycie treści | Każdy wyciągnięty fragment jest przypisany do co najmniej jednej sesji |

## Outputs

| Artefakt | Lokalizacja | Format |
|----------|----------|--------|
| Metadane kursu | `output/[course-slug]-meta.md` | Przeniesione lub nowo zebrane |
| Program kursu | `output/[course-slug]-curriculum.md` | Markdown: moduły, sesje, cele, przypisanie treści |
