# Etap 03: Konspekt

Przygotuj szczegółowy konspekt slajd po slajdzie dla każdej sesji z programu.

## Inputs

| Źródło | Plik/Lokalizacja | Sekcja/Zakres | Dlaczego |
|--------|--------------|---------------|-----|
| Poprzedni etap | `../02-curriculum/output/[course-slug]-curriculum.md` | Cały plik | Struktura sesji i przypisanie treści |
| Poprzedni etap | `../02-curriculum/output/[course-slug]-meta.md` | Cały plik | Nazwa kursu, grupa docelowa, liczba sesji |
| Wspólne | `../../shared/producer-identity.md` | Cały plik | Nazwa producenta |
| Szablon | `../../shared/course-meta.md` | Cały plik | Szablon do zbierania szczegółów kursu (jeśli wchodzisz tutaj) |
| System designu | `../../design-system/CONTEXT.md` | Kieruje do palety i typografii | Kierunek wizualny |
| Skill | `../../skills/pptx/SKILL.md` | Zasady designu, ograniczenia układu | Reguły układu slajdów |
| Skill | `../../skills/frontend-design/SKILL.md` | Cały plik | Myślenie o designie, estetyka |
| Referencja | `references/slide-patterns.md` | Cały plik | Typowe typy slajdów i kiedy każdego używać |

## Process

1. Jeśli to etap wejściowy (nie istnieje wynik etapu 02), zbierz od użytkownika metadane kursu i zapisz do `output/[course-slug]-meta.md`. Poproś też o program kursu lub niech użytkownik podsunie go bezpośrednio.
2. Przeczytaj dokument programu kursu
3. Wczytaj system designu przez jego CONTEXT.md
4. Dla każdej sesji w programie:
   a. Określ liczbę slajdów (celuj w 15-25)
   b. Wybierz typ slajdu dla każdego slajdu z biblioteki wzorców
   c. Napisz treść każdego slajdu (tytuł, punkty, notatki dla prezentera)
   d. Dodaj wskazówki wizualne (jakie kolory, wariant układu, czy potrzebny wykres/obraz)
   e. Oznacz każdy slajd wymagający wykresu, tabeli lub obrazu (w etapie 04 stanie się to `class="placeholder"`)
5. Sprawdź, czy nie ma układów jednokolumnowych z wykresem pod tekstem (ograniczenie z SKILL.md pptx)
6. **[Checkpoint]** -- Przedstaw konspekty użytkownikowi. Zapytaj: Czy przepływ slajdów ma sens? Czy trzeba dodać, usunąć lub przebudować slajdy?
7. Wykonaj poniższe kontrole audytu. Jeśli któraś nie przejdzie, popraw przed zapisem.
8. Zapisz jeden plik konspektu na sesję

## Checkpoints

| Po kroku | Agent pokazuje | Człowiek decyduje |
|------------|---------------|---------------|
| 5 | Kompletne konspekty slajdów dla wszystkich sesji z typami, treścią i wskazówkami wizualnymi | Czy przepływ slajdów, gęstość treści i kierunek wizualny są właściwe |

## Audit

| Kontrola | Warunek zaliczenia |
|-------|---------------|
| Liczba slajdów | Każda sesja ma 15-25 slajdów |
| Zgodność z układem | Brak układów jednokolumnowych z wykresem pod tekstem (ograniczenie skilla pptx) |
| Kierunek wizualny | Każdy slajd ma określony schemat kolorów i wariant układu |
| Kompletność treści | Każdy cel nauczania z programu jest adresowany przez co najmniej jeden slajd |

## Outputs

| Artefakt | Lokalizacja | Format |
|----------|----------|--------|
| Metadane kursu | `output/[course-slug]-meta.md` | Przeniesione lub nowo zebrane |
| Konspekty sesji | `output/[session-slug]-outline.md` (jeden na sesję) | Markdown: slajd po slajdzie z typem, treścią, notatkami i kierunkiem wizualnym |
