# System designu: {{BRAND_NAME}}

Dokładne wartości wizualne dla specyfikacji i budów. Gdy specyfikacja mówi "kolor główny" lub "czcionka nagłówków", to są te wartości.

---

## Kolory

| Rola | Wartość | Zastosowanie |
|------|-------|-------|
| Główny | `{{PRIMARY_COLOR}}` | Główny kolor marki. Nagłówki, kluczowe elementy UI, akcenty. |
| Pomocniczy | `{{SECONDARY_COLOR}}` | Kolor wspierający. Tła, elementy drugorzędne. |
| Akcent | `{{ACCENT_COLOR}}` | Kolor wyróżnienia. Wezwania do działania, elementy interaktywne, momenty zaskoczenia. |
| Tło | `{{BACKGROUND_COLOR}}` | Domyślne tło. |
| Tekst | `{{TEXT_COLOR}}` | Domyślny kolor tekstu. Musi mieć wystarczający kontrast względem tła. |

**Zasady kolorów:**
- Główny służy do podkreślenia, a nie do wszystkiego. Jeśli więcej niż 30% kadru to kolor główny, traci siłę.
- Akcent służy do momentów zaskoczenia lub ważności. Używaj oszczędnie.
- Tekst na tle musi być czytelny w rozdzielczości telefonu (minimalny kontrast 4,5:1).

---

## Typografia

| Rola | Czcionka | Grubość | Zakres rozmiarów |
|------|------|--------|------------|
| Nagłówek | `{{HEADING_FONT}}` | Pogrubiona (700) | 36-64 px |
| Tekst główny | `{{BODY_FONT}}` | Zwykła (400) | 24-32 px |
| Napis | `{{BODY_FONT}}` | Średnia (500) | 18-24 px |
| Etykieta | `{{BODY_FONT}}` | Pogrubiona (700) | 14-20 px |

**Zasady typografii:**
- Cały tekst musi być czytelny na 6-calowym ekranie telefonu. Jeśli trzeba mrużyć oczy, tekst jest za mały.
- Nagłówki używają czcionki nagłówków. Cała reszta używa czcionki tekstu. Nie mieszaj dodatkowych czcionek.
- Wysokość linii dla tekstu głównego: 1,4x rozmiar czcionki.
- Maksymalna długość wiersza: 40 znaków w tekście wideo. Krócej jest lepiej.

---

## Ruch

| Właściwość | Domyślnie | Uwagi |
|----------|---------|-------|
| Easing | `ease-out` | Większość przejść. Szybki start, łagodne lądowanie. |
| Czas wejścia | 15-20 klatek | Elementy wchodzące w kadr. |
| Czas wyjścia | 10-15 klatek | Elementy opuszczające kadr. Wyjścia są szybsze niż wejścia. |
| Przenikanie | 15 klatek | Domyślne przejście między bitami. |
| Wstrzymanie po wejściu | 5-10 klatek | Pauza po pojawieniu się elementu, zanim cokolwiek innego się poruszy. |

**Zasady ruchu:**
- Każda animacja służy narracji. Brak ruchu dla dekoracji.
- Porusza się tylko jedna rzecz naraz. Jeśli dwa elementy wchodzą jednocześnie, widz nie wie, gdzie patrzeć.
- Wejścia są wolniejsze niż wyjścia. Elementy zasługują na uwagę, wchodząc; nie powinny jej wymagać, znikając.
- Warstwy odsłaniane układają się w dół. Każda nowa warstwa pojawia się pod poprzednią.

---

## Odstępy i układ

| Właściwość | Wartość | Uwagi |
|----------|-------|-------|
| Strefa bezpieczna kadru | 5% z każdej strony | Trzymaj kluczowe treści w tej granicy. |
| Odstęp elementów | 20-40 px | Między odrębnymi elementami wizualnymi. |
| Dopełnienie tekstu | minimum 16 px | Wokół bloków tekstu i napisów. |
| Siatka | 12 kolumn | Do wyrównania. Nie każdy element musi trzymać się siatki. |

**Zasady układu:**
- Najpierw telefon. 80% widzów ogląda na telefonie. Projektuj pod format pionowy lub kwadratowy, gdy to możliwe.
- Środek kadru ma największą uwagę. Umieść tam najważniejszy element.
- Dolna trzecia część to napisy i informacje drugorzędne. Nie umieszczaj tam głównych wizualizacji.

---

## Przepisy

Konkretne wzorce dla typowych zadań budowy. Kopiuj i dostosuj.

### Stos głębi sceny

Buduj sceny od tyłu do przodu. Każda scena powinna mieć warstwy atmosferyczne za treścią:

```
Tło          -- Kolor bazowy, gradient, siatka, pole cząstek, winieta
Środek       -- Treść centralna: diagram, ilustracja SVG, wizualizacja danych, animacja
Pierwszy plan -- Adnotacje: etykiety tekstowe, liczby, wyróżnienia, ziarno filmu
```

Środek to warstwa centralna. Tło i pierwszy plan powinny być bogate, a nie puste. Płaskie tło w jednolitym kolorze bez niczego wygląda tanio. Środek bez treści wizualnej to slajd tekstowy.

### Obróbka powierzchni

Bloki wizualne (karty, panele, elementy diagramów) powinny mieć warstwowe powierzchnie, a nie płaskie prostokąty w jednym kolorze. Podstawowa obróbka powierzchni zawiera:

1. Gradient bazowy (subtelny, w kolorze elementu o niskiej przezroczystości)
2. Podświetlenie krawędzi (cienka linia wzdłuż górnej krawędzi dla efektu szkła/głębi)
3. Zaokrąglenie rogów (spójne dla wszystkich elementów)

Płaski prostokąt w jednym kolorze z tekstem w środku to najczęstszy błąd jakości. Nawet minimalna obróbka powierzchni (gradient + krawędź) to naprawia.

### Orkiestracja bitów

Stopniuj wejścia elementów w obrębie bitu. Wszystko pojawiające się naraz wygląda tanio. Wszystko wchodzące po kolei, z małymi opóźnieniami, wygląda na wyreżyserowane:

```
Element A wchodzi na początku bitu
Element B wchodzi 10-15 klatek później
Element C wchodzi 10-15 klatek po B
Etykieta pojawia się 5 klatek po swoim elemencie nadrzędnym
```

### Wzorce przejść

Używaj przejść między scenami między bitami, a nie twardych cięć. Typowe wzorce:
- **Przenikanie** -- standardowe, działa w większości przejść
- **Wsunięcie** -- jedna scena wypycha drugą, dobre do liniowej progresji
- **Przetarcie** -- odsłonięcie następnej sceny, dobre do odsłonięć
- **Skala** -- przybliżenie lub oddalenie elementu, by połączyć sceny

---

## Antywzorce

| Błąd | Dlaczego zawodzi |
|-------|-------------|
| **Slajd tekstowy** | Brak wizualizacji w środku. Scena to tylko tekst na tle. Brak treści, brak argumentu. |
| **Otwarcie z przejścia od czerni** | Klatka 1 jest martwa. Widz przewija, zanim cokolwiek się pojawi. |
| **Haczyk zależny od dźwięku** | Większość widzów przewija bez dźwięku. Obraz + tekst muszą działać same. |
| **Płaska scena** | Tło to jednolity kolor, brak warstw atmosferycznych, brak obróbki powierzchni. Wygląda amatorsko. |
| **Jedna ścieżka animacji** | Jedna rzecz się porusza, a wszystko inne jest statyczne. Wiele równoległych ścieżek tworzy życie. |
| **Wszystko naraz** | Wszystkie elementy pojawiają się w tej samej klatce. Stopniuj wejścia dla wrażenia choreografii. |
| **Kod jako element centralny** | Wyklucza osoby niebędące programistami. Kod to tekstura lub znacznik autentyczności, a nie treść. |
| **Statyczna klatka + lektor** | Martwy ekran. Zawsze miej ruch, nawet subtelny dryf kamery lub pulsowanie elementu. |

---

## Lista kontrolna produkcji

Wykonaj to, zanim uznasz budowę za gotową. Odwołuje się do tego audyt etapu budowy.

- [ ] Haczyk działa bez dźwięku (wizualizacja budzi ciekawość bez audio)
- [ ] Klatka 1 ma aktywny ruch (bez przejścia od czerni)
- [ ] Każda scena ma wizualizację w środku (bez slajdów tekstowych)
- [ ] Każda scena ma głębię atmosferyczną (nie płaskie tło w jednym kolorze)
- [ ] Bloki wizualne mają obróbkę powierzchni (nie płaskie prostokąty w jednym kolorze)
- [ ] Na scenę działa wiele ścieżek animacji (nie tylko jedna rzecz się porusza)
- [ ] Wejścia bitów są stopniowane (nie wszystko pojawia się naraz)
- [ ] Typografia spełnia minimalne rozmiary dla docelowego formatu
- [ ] Kluczowe treści mieszczą się w strefach bezpiecznych
- [ ] Jedno centralne pojęcie na bit
- [ ] Przejścia między scenami między bitami (bez twardych cięć)
- [ ] Cały ruch przez spring/interpolate (bez animacji CSS)
