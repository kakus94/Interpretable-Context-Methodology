# Rejestr komponentów

Dostępne komponenty animacji. Specyfikacje i budowy powinny odwoływać się wyłącznie do komponentów wymienionych tutaj. Jeśli potrzebujesz komponentu, którego nie ma, najpierw dodaj go do rejestru.

---

## Komponenty tekstowe

### TextReveal

Animuje pojawianie się tekstu na ekranie, znak po znaku lub słowo po słowie.

**Propsy:**
- `text` (string) -- Tekst do wyświetlenia
- `position` (string) -- Miejsce na ekranie: "center", "bottom-third", "top-third", "left", "right"
- `style` (string) -- "heading" używa {{HEADING_FONT}}, "body" używa {{BODY_FONT}}
- `revealMode` (string) -- "character", "word" lub "line"
- `color` (string) -- Kolor tekstu, wartość hex

### TextBlock

Statyczny blok tekstu. Bez animacji.

**Propsy:**
- `text` (string) -- Tekst do wyświetlenia
- `position` (string) -- Pozycja na ekranie
- `style` (string) -- "heading" lub "body"
- `color` (string) -- Kolor tekstu
- `maxWidth` (number) -- Maksymalna szerokość jako procent kadru (domyślnie: 80)

### Caption

Napis w dolnej trzeciej części kadru z paskiem tła.

**Propsy:**
- `text` (string) -- Tekst napisu
- `background` (string) -- Kolor paska (domyślnie: {{PRIMARY_COLOR}})
- `textColor` (string) -- Kolor tekstu (domyślnie: biały)

---

## Komponenty wizualne

### BackgroundGradient

Gradient tła na cały kadr.

**Propsy:**
- `from` (string) -- Kolor początkowy, hex
- `to` (string) -- Kolor końcowy, hex
- `direction` (string) -- "top-to-bottom", "left-to-right", "radial"

### LayerDiagram

Diagram przekroju pokazujący ułożone warstwy. Kluczowy komponent formatu Warstwowe odsłanianie.

**Propsy:**
- `layers` (array) -- Lista obiektów warstw: { name, color, icon }
- `activeLayer` (number) -- Która warstwa jest aktualnie podświetlona (indeksowane od 0)
- `revealMode` (string) -- "stack-down" (warstwy pojawiają się od góry do dołu) lub "stack-up"
- `spacing` (number) -- Odstęp w pikselach między warstwami

### IconElement

Pojedyncza ikona lub mała ilustracja.

**Propsy:**
- `icon` (string) -- Nazwa ikony z zestawu ikon
- `position` (string) -- Pozycja na ekranie
- `size` (number) -- Rozmiar w pikselach
- `color` (string) -- Kolor ikony

### ImageFrame

Wyświetla obraz z opcjonalną ramką.

**Propsy:**
- `src` (string) -- Ścieżka do pliku obrazu
- `frame` (string) -- "none", "phone", "browser", "monitor"
- `position` (string) -- Pozycja na ekranie
- `scale` (number) -- Współczynnik skali (1.0 = pełny rozmiar)

---

## Komponenty ruchu

### SlideIn

Wsuwa element w kadr spoza ekranu.

**Propsy:**
- `direction` (string) -- "left", "right", "top", "bottom"
- `duration` (number) -- Liczba klatek na ukończenie wsuwania
- `easing` (string) -- Funkcja easingu (domyślnie: "ease-out")

### FadeTransition

Przejście zanikające między dwoma stanami lub elementami.

**Propsy:**
- `duration` (number) -- Liczba klatek zanikania
- `from` (number) -- Początkowa przezroczystość (0-1)
- `to` (number) -- Końcowa przezroczystość (0-1)

### ScaleUp

Skaluje element od małego do pełnego rozmiaru (lub odwrotnie).

**Propsy:**
- `from` (number) -- Początkowa skala (np. 0.5)
- `to` (number) -- Końcowa skala (np. 1.0)
- `duration` (number) -- Klatki
- `easing` (string) -- Funkcja easingu

### TapRipple

Rozszerzające się koło z punktu dotyku. Używany w momentach "użytkownik dotyka czegoś".

**Propsy:**
- `origin` (string) -- Miejsce dotknięcia
- `color` (string) -- Kolor fali
- `expandTo` (number) -- Jak duża staje się fala (mnożnik)
- `duration` (number) -- Klatki

---

## Komponenty układu

### SplitScreen

Dzieli kadr na dwa panele.

**Propsy:**
- `split` (string) -- "vertical" lub "horizontal"
- `ratio` (string) -- "50-50", "60-40", "70-30"
- `gap` (number) -- Odstęp w pikselach między panelami

### FullBleed

Element wypełnia cały kadr od krawędzi do krawędzi.

**Propsy:**
- `padding` (number) -- Wewnętrzne dopełnienie w pikselach (domyślnie: 0)

### Overlay

Umieszcza element na istniejącej treści.

**Propsy:**
- `position` (string) -- "center", "top-left", "bottom-right" itd.
- `opacity` (number) -- Przezroczystość nakładki tła (0-1)
- `blur` (number) -- Rozmycie tła w pikselach (domyślnie: 0)

---

## Dodawanie komponentów

Aby dodać nowy komponent, postępuj zgodnie z tym formatem:

1. Wybierz odpowiednią kategorię (Text, Visual, Motion, Layout)
2. Nadaj mu nazwę w PascalCase
3. Napisz jednozdaniowy opis
4. Wypisz wszystkie propsy z typami i wartościami domyślnymi
5. Dodaj go do tego rejestru, zanim odwołasz się do niego w jakiejkolwiek specyfikacji
