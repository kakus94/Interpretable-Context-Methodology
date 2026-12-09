# Etap 04: Projektowanie kwestionariusza

Zbuduj kwestionariusz onboardingu, który wypełnia zmienne-placeholdery nowego workspace'u.

## Inputs

| Źródło | Plik/Lokalizacja | Sekcja/Zakres | Dlaczego |
|--------|--------------|---------------|-----|
| Wynik discovery | `../01-discovery/output/workflow-map.md` | Sekcja "User-Specific Variables" | Zmienne wymagające pytań onboardingu |
| Wynik scaffoldingu | `../03-scaffolding/output/` | Wszystkie pliki zawierające wzorce `{{PLACEHOLDER}}` | Wiedza, gdzie znajduje się każdy placeholder |
| Szablon | `/_core/templates/questionnaire-template.md` | Cały plik | Format i zasady projektowania do zastosowania |
| Składnia | `/_core/placeholder-syntax.md` | Cały plik | Reguły placeholderów i sekcji warunkowych |

## Process

1. Przeczytaj sekcję zmiennych specyficznych dla użytkownika z mapy workflow
2. Przeskanuj wszystkie pliki markdown wygenerowanego workspace'u w poszukiwaniu wzorców `{{PLACEHOLDER}}`. Zbuduj pełną listę.
3. Podziel zmienne na dwa koszyki:
   - **Poziom systemu:** Rzeczy, które pozostają takie same przy każdym uruchomieniu (tożsamość, marka, design, narzędzia, preferencje workflow). Stają się pytaniami setupu.
   - **Per uruchomienie:** Rzeczy, które zmieniają się przy każdym uruchomieniu potoku (nazwa projektu, temat, odbiorca, zakres). NIE stają się pytaniami setupu. Zamiast tego CONTEXT.md etapu wejściowego powinien zbierać je rozmownie na początku każdego uruchomienia.
4. Dla każdego placeholdera poziomu systemu napisz pytanie:
   - Treść pytania zrozumiała dla osoby nietechnicznej
   - Placeholder(y), które wypełnia
   - Pliki, w których występują te placeholdery
   - Typ wejścia (wolny tekst, wybór wielokrotny, tak/nie)
   - Rozsądną wartość domyślną lub przykład, żeby użytkownik mógł pominąć, jeśli mu nie zależy
5. Dla pytań o głos i styl proś o konkretne przykłady zamiast opisów. "Podaj 2-3 zdania, które brzmią jak twoja marka" daje reguły nadające się do dopasowania wzorcem. "Opisz swój głos" daje abstrakcję, którą agent musi zinterpretować. Zobacz Zasadę 7 w szablonie kwestionariusza.
6. Jeśli pole można wyprowadzić z innej odpowiedzi, wpisz je jako pole wyprowadzone pod pytaniem źródłowym. Agent wypełnia pola wyprowadzone bez pytania.
7. Zapisz WSZYSTKIE pytania jako płaską, ponumerowaną listę, bez grupowania w kategorie. Użytkownik powinien móc odpowiedzieć na wszystko w jednej wiadomości.
8. Dodaj logikę warunkową dla opcjonalnych etapów: pytania tak/nie, które usuwają foldery lub bloki `{{?SECTION}}`.
9. Jeśli workspace ma reguły głosu/stylu z polami wyprowadzonymi, dodaj proces dwuprzebiegowy: po tym, jak agent wypełni reguły z odpowiedzi, przedstawia je użytkownikowi do przeglądu przed finalizacją. Wychwytuje to błędne interpretacje.
10. Sprawdź, czy każdy placeholder poziomu systemu ma odpowiadające pytanie
11. Sprawdź, czy placeholdery per uruchomienie są obsługiwane przez pliki CONTEXT.md etapów, a nie przez kwestionariusz
12. Wykonaj poniższe kontrole audytu. Jeśli któraś nie przejdzie, popraw przed zapisem.
13. Zapisz questionnaire.md

## Audit

| Kontrola | Warunek zaliczenia |
|-------|---------------|
| Pokrycie placeholderów | Każdy placeholder poziomu systemu w workspace'ie ma odpowiadające pytanie |
| Rozdział per uruchomienie | Żadne zmienne per uruchomienie nie pojawiają się w kwestionariuszu (należą do plików CONTEXT.md etapów) |
| Płaska struktura | Wszystkie pytania są w jednej ponumerowanej liście bez grupowania w kategorie |
| Wartości domyślne | Każde pytanie ma rozsądną wartość domyślną lub przykład |

## Outputs

| Artefakt | Lokalizacja | Format |
|----------|----------|--------|
| Kwestionariusz | `output/questionnaire.md` | Płaski, jednorazowy kwestionariusz do folderu setup/ nowego workspace'u |
