# Przewodnik po animacji

Zasady pisania lepszych specyfikacji animacji. Dotyczą budowy w Remotion, After Effects i w każdym innym narzędziu. Wczytuj go przy pisaniu specyfikacji, by podejmować decyzje wizualne, które służą treści.

---

## Zasada główna: Obraz JEST argumentem

Animacja nie powinna ilustrować narracji. Powinna BYĆ wyjaśnieniem. Gdybyś wyciszył audio, widz powinien nadal śledzić główną ideę tylko z obrazu.

- **Zdane:** Przekrój pokazujący dane rozdzielane i składane na nowo. Strzałki pokazujące przepływ między systemami. Diagram, który się przekształca, gdy narrator opisuje, co się dzieje.
- **Niezdane:** Etykiety tekstowe wpływające z rozmyciem ruchu. Fragmenty kodu na ciemnym tle. Ikony wskakujące w kadr.

Pisząc specyfikację, pytaj dla każdego bitu: "Co obraz UDOWADNIA?" Jeśli odpowiedź brzmi "pokazuje nazwę tej rzeczy", obraz jest etykietą, a nie argumentem.

---

## Zasady ruchu

### 1. Jedna rzecz porusza się naraz

Gdy dwa elementy animują się jednocześnie, widz nie wie, gdzie patrzeć. Rozłóż wejścia w czasie co najmniej o 5-10 klatek. Wyjątek: elementy, które koncepcyjnie są jedną jednostką (etykieta przyczepiona do elementu diagramu).

### 2. Wejścia są wolniejsze niż wyjścia

Elementy zasługują na uwagę, wchodząc. Nie powinny jej wymagać, znikając. Wejście 20 klatek z wyjściem 10 klatek wygląda naturalnie. Odwrotność wygląda nerwowo.

### 3. Fizyka sprężyny zamiast liniowego easingu

Ruch liniowy (stała prędkość od początku do końca) wygląda robotycznie. Ruch oparty na sprężynie (szybki start, lekkie przeregulowanie, osiadanie) wygląda fizycznie i żywo.

Przy specyfikowaniu ruchu preferuj:
- `spring` z umiarkowanym tłumieniem (10-15) dla wejść
- `ease-out` dla przesunięć i zmian pozycji
- `ease-in` dla wyjść (przyspieszenie w oddalaniu)

Unikaj: `linear` na czymkolwiek poza paskami postępu i ciągłym przewijaniem.

### 4. Wstrzymanie po wejściu

Gdy element się pojawia, zatrzymaj się na 5-10 klatek, zanim cokolwiek innego się poruszy. Daje to widzowi czas na zarejestrowanie nowego elementu. Bez wstrzymania sekwencje wydają się pośpieszne, nawet przy długim całkowitym czasie.

### 5. Ruch powinien mieć kierunek

Elementy wchodzące z lewej sugerują "co dalej". Elementy wchodzące od dołu sugerują "budowanie w górę". Bądź konsekwentny w obrębie wideo. Jeśli warstwy układają się w dół, każda warstwa powinna wchodzić z góry lub pojawiać się w miejscu. Mieszanie kierunków łamie logikę przestrzenną.

---

## Rytm wizualny

### Zmieniaj wzorzec

Jeśli każdy bit używa tej samej animacji (wjazd z lewej, pojawienie się tekstu, zanik), sekwencja staje się przewidywalna. Gdy widz może przewidzieć, co będzie dalej, traci pilność, by zostać.

Dla każdego bitu zmieniaj co najmniej jedno z:
- Kierunek wejścia (lewo, prawo, góra, dół, powiększenie, zanikanie)
- Kolor (naprzemiennie główny i pomocniczy)
- Typ elementu wizualnego (diagram, potem tekst, potem ilustracja, potem diagram)
- Czas (jeden szybki bit, potem dłuższy)

### Ratunek w połowie

Trzeci lub czwarty bit w sekwencji 5-7 bitów to miejsce, w którym uwaga spada najbardziej. Umieść tu największą zmianę wizualną: zmianę koloru, przybliżenie, zupełnie inny typ elementu. Ratuje uwagę w chwili, gdy jest najbardziej potrzebna.

### Przestrzeń na oddech

Nie każda klatka potrzebuje ruchu. Momenty statyczne (zatrzymany obraz, pauza między bitami) pozwalają widzowi przyswoić to, co się właśnie wydarzyło. Gęsty ruch bez pauz jest męczący w oglądaniu.

---

## Specyfika odsłaniania warstw

Warstwowe odsłanianie to główny format tego workspace'u. Te zasady dotyczą właśnie tej struktury.

### Kierunek układania

Warstwy układają się domyślnie w dół. Pierwsza warstwa pojawia się na górze kadru. Każda nowa warstwa pojawia się poniżej, pchając wizualnie "głębiej". Tworzy to metaforę fizyczną: od powierzchni do głębi.

### Spójność warstw

Każda warstwa powinna mieć taką samą strukturę wizualną: kolorowy pasek lub region, etykietę i krótką wizualizację pokazującą, co warstwa robi. Spójność tworzy wzorzec. Odmiany w ramach wzorca (inne kolory, inne wewnętrzne wizualizacje) utrzymują zainteresowanie.

### Odczucie zejścia

Nagromadzenie warstw JEST argumentem. Nie wyjaśniaj, jak każda warstwa działa od środka. Nazwij ją, pokaż, co robi jednym elementem wizualnym, idź dalej. Siła tkwi w ilości i różnorodności warstw, a nie w głębi w obrębie pojedynczej.

### Progresywna złożoność

Wczesne warstwy mogą być proste (sama etykieta i kolor). Późniejsze powinny być bardziej złożone wizualnie: wewnętrzne diagramy, przepływające przez nie dane, wiele podelementów. Tworzy to poczucie rosnącej złożoności, które odzwierciedla głębię pojęciową.

---

## Typowe błędy w specyfikacjach

**Nadmierne specyfikowanie ruchu.** Pisanie szczegółowych krzywych klatek kluczowych i dokładnych pozycji w pikselach w specyfikacji. Specyfikacja powinna opisywać, co się dzieje ("tekst wjeżdża z lewej"), a nie szczegóły implementacji ("translateX od -200 do 0 w 18 klatkach z cubic-bezier(0.2, 0, 0.1, 1)"). Zostaw implementację etapowi budowy.

**Niedostateczne specyfikowanie wizualizacji.** Pisanie "pokaż diagram" bez opisu, co diagram zawiera, ile ma elementów lub co udowadnia. Specyfikacja powinna być na tyle szczegółowa, by dwóch różnych animatorów stworzyło podobne wizualizacje.

**Ignorowanie synchronizacji audio.** Narracja ma naturalne punkty pauz. Bity powinny się z nimi zgrywać. Jeśli zdanie trwa 3 sekundy, a bit 8 sekund, jest 5 sekund czasu tylko dla obrazu. Opisz, co się dzieje w tym czasie.

**Identyczne bity.** Pisanie tej samej animacji dla każdego bitu. Nawet jeśli struktura treści jest podobna, obróbka wizualna powinna się różnić, by utrzymać uwagę.
