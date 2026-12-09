# Kwestionariusz onboardingu

<!-- Instrukcje dla agenta: Przeczytaj ten plik, gdy użytkownik wpisze "setup". Zadaj WSZYSTKIE
     pytania w jednym przebiegu rozmowy. Użytkownik powinien móc odpowiedzieć na wszystko w jednej
     wiadomości. Zbierz odpowiedzi. Zastąp placeholdery we wskazanych plikach. Po wszystkich
     podstawieniach sprawdź, czy w workspace'ie nie zostały wzorce {{PLACEHOLDER}}. -->

<!-- Zasady projektowania kwestionariusza:
     1. PŁASKA STRUKTURA: Bez grupowania w kategorie. Tylko ponumerowana lista pytań.
     2. WSZYSTKO NARAZ: Każde pytanie pojawia się w jednym przebiegu. Użytkownik odpowiada jedną wiadomością.
     3. TYLKO POZIOM SYSTEMU: Pytania konfigurują system produkcyjny, a nie konkretne uruchomienie.
        Szczegóły pojedynczego uruchomienia (nazwa projektu, temat, odbiorca) są zbierane rozmownie
        na początku każdego przebiegu potoku przez etap wejściowy.
     4. WYPROWADZAJ, NIE PYTAJ: Jeśli pole można wyprowadzić z innych odpowiedzi, agent wypełnia je
        bez pytania. Wyprowadzone pola wypisz pod pytaniem, od którego zależą.
     5. ROZSĄDNE DOMYŚLNE WARTOŚCI: Każde pytanie powinno mieć wartość domyślną lub przykład, żeby
        użytkownik mógł pominąć to, czego nie potrzebuje.
     6. PYTAJ RAZ, NIGDY WIĘCEJ: Po setupie użytkownik nie powinien już widzieć tych pytań.
        Odpowiedzi trwale wpisują się w pliki workspace'u.
     7. PRZYKŁADY ZAMIAST OPISÓW: Dla pytań o głos i styl proś o konkretne przykłady
        (zdania, które brzmią dobrze, zdania, które brzmią źle, konkretne wzorce błędów)
        zamiast abstrakcyjnych opisów. Przykłady są łatwe do dopasowania wzorcem. Opisy
        wymagają interpretacji i dają słabsze ograniczenia. -->

### Q1: [Treść pytania]
- Placeholder: `{{PLACEHOLDER_NAME}}`
- Pliki: `path/to/file1.md`, `path/to/file2.md`
- Typ: wolny tekst
- Domyślnie: [Wartość domyślna, jeśli użytkownik chce pominąć]

### Q2: [Treść pytania]
- Placeholder: `{{PLACEHOLDER_NAME}}`
- Pliki: `path/to/file.md`
- Typ: wybór
- Opcje: Opcja A, Opcja B, Opcja C

### Q3: [Pytanie o opcjonalną funkcję -- tak/nie]
- Typ: tak/nie
- Jeśli NIE: Usuń `stages/0N-name/` w całości
- Jeśli TAK: Zostaw

---

## Po onboardingu

[Powiedz użytkownikowi, co zostało skonfigurowane i gdzie zacząć.]

Po wszystkich podstawieniach przeskanuj cały workspace w poszukiwaniu pozostałych wzorców `{{`. Jeśli jakieś zostaną, zapytaj o brakujące informacje.
