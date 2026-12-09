# Wzorce slajdów

Typowe typy slajdów do prezentacji kursowych. Używaj ich jako klocków przy tworzeniu konspektu sesji.

## Biblioteka wzorców

### title-slide
**Kiedy:** Pierwszy slajd każdej sesji.
**Układ:** Wyśrodkowana treść, pełne tło slajdu (kolor główny lub gradient PNG).
**Treść:** Nazwa kursu (14 pt), tytuł sesji (32-36 pt pogrubiony), numer sesji, imię prowadzącego (14 pt).

### section-divider
**Kiedy:** Przejście między głównymi tematami w sesji.
**Układ:** Pełnoekranowy blok koloru, wyśrodkowany tytuł.
**Treść:** Tylko nazwa sekcji. Bez punktów.

### content-bullets
**Kiedy:** Nauczanie pojęć, wyliczanie elementów, objaśnianie kroków.
**Układ:** Pasek nagłówka (kolor główny, biały tekst) + lista punktów poniżej.
**Treść:** Tytuł w nagłówku, maksymalnie 4-6 punktów. Każdy punkt w jednej linii.

### content-two-column
**Kiedy:** Porównanie dwóch rzeczy lub połączenie tekstu z obrazem/wykresem.
**Układ:** Pasek nagłówka + dwie kolumny (podział 40/60 lub 60/40).
**Treść:** Tytuł w nagłówku, lewa kolumna na tekst, prawa na wizualizację.

### key-metric
**Kiedy:** Wyróżnienie jednej ważnej liczby lub statystyki.
**Układ:** Duża liczba wyśrodkowana (48-72 pt pogrubiona), krótka etykieta pod spodem (16 pt).
**Treść:** Jedna liczba, jedna etykieta, opcjonalnie źródło.

### definition
**Kiedy:** Wprowadzenie kluczowego terminu.
**Układ:** Termin dużym tekstem (28 pt pogrubiony), definicja pod spodem (16 pt), opcjonalnie przykład.
**Treść:** Jeden termin na slajd. Jeśli to możliwe, dodaj konkretny przykład.

### example-walkthrough
**Kiedy:** Krok po kroku przechodzenie przez konkretny przykład.
**Układ:** Pasek nagłówka + ponumerowane kroki lub treść sekwencyjna.
**Treść:** Tytuł, 3-5 ponumerowanych kroków z krótkimi wyjaśnieniami.

### chart-slide
**Kiedy:** Pokazanie danych, trendów, porównań.
**Układ:** Wykres na cały slajd lub dwie kolumny (tekst po lewej, wykres po prawej).
**Treść:** Tytuł, miejsce na wykres, krótka interpretacja pod wykresem lub obok.
**Uwaga:** Oznacz obszar wykresu jako `class="placeholder"` w etapie 04.

### table-slide
**Kiedy:** Pokazanie uporządkowanych porównań, macierzy cech.
**Układ:** Tabela na cały slajd lub dwie kolumny.
**Treść:** Tytuł, miejsce na tabelę.
**Uwaga:** Oznacz obszar tabeli jako `class="placeholder"` w etapie 04.

### image-slide
**Kiedy:** Pokazanie diagramu, zrzutu ekranu lub ilustracji.
**Układ:** Obraz na cały slajd z nakładką tekstu lub dwie kolumny.
**Treść:** Tytuł, odniesienie do obrazu, krótki podpis.

### summary-slide
**Kiedy:** Ostatni slajd z treścią w każdej sesji. Podsumowanie kluczowych wniosków.
**Układ:** Pasek nagłówka + lista 3-5 kluczowych punktów.
**Treść:** Nagłówek "Kluczowe wnioski", zwięzłe punkty podsumowania odpowiadające celom nauczania.

### end-slide
**Kiedy:** Ostatni slajd każdej sesji.
**Układ:** Wyśrodkowany, minimalistyczny. Nazwa kursu, tytuł sesji, "Pytania?" lub wezwanie do działania.

## Format konspektu

Używaj tego formatu dla każdego slajdu w konspekcie:

```markdown
### Slajd [N]: [Tytuł slajdu]
- **Wzorzec:** [nazwa-wzorca z listy powyżej]
- **Treść:**
  - [Punkt lub tekst dla tego slajdu]
- **Notatki dla prezentera:** [Co mówi prezenter -- 2-4 zdania]
- **Wizualizacja:** [Kolor, wariant układu, flaga wykresu/obrazu jeśli potrzebna]
```
