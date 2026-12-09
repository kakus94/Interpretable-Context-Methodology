# Kwestionariusz onboardingu: Course Deck Production

Przeczytaj ten plik, gdy użytkownik wpisze "setup". Zadaj WSZYSTKIE poniższe pytania w jednym przebiegu rozmowy. Konfigurują system produkcyjny -- a nie konkretny kurs. Szczegóły pojedynczego kursu są zbierane na początku każdego uruchomienia potoku.

---

Zadaj te pytania naraz. Użytkownik powinien móc odpowiedzieć na wszystko w jednej wiadomości.

### Q1: Jaka nazwa lub organizacja ma pojawiać się na prezentacjach?
- Placeholder: `{{PRODUCER_NAME}}`
- Pliki: `shared/producer-identity.md`
- Typ: wolny tekst
- Przykład: "Dr. Smith", "Acme Training Co.", "Katedra Informatyki Uniwersytetu X"

### Q2: Wybierz paletę kolorów (lub podaj własną).
- Placeholdery: `{{PRIMARY_COLOR}}`, `{{SECONDARY_COLOR}}`, `{{ACCENT_COLOR}}`, `{{BG_COLOR}}`, `{{TEXT_COLOR}}`
- Pliki: `design-system/palette.md`
- Typ: wybór lub wolny tekst
- Opcje:
  - **Klasyczny niebieski:** Główny 1C2833, Pomocniczy 2E4053, Akcent 3498DB, Tło F4F6F6, Tekst 2C3E50
  - **Morska zieleń i koral:** Główny 277884, Pomocniczy 5EA8A7, Akcent FE4447, Tło FFFFFF, Tekst 2C3E50
  - **Bordowy luksus:** Główny 5D1D2E, Pomocniczy 951233, Akcent 997929, Tło FAF7F2, Tekst 2C3E50
  - **Leśna zieleń:** Główny 1E5128, Pomocniczy 4E9F3D, Akcent D4A843, Tło FFFFFF, Tekst 191A19
  - **Własna:** podaj pięć wartości hex (główny, pomocniczy, akcent, tło, tekst)

### Q3: Czcionka nagłówków i czcionka tekstu głównego?
- Placeholdery: `{{HEADING_FONT}}`, `{{BODY_FONT}}`
- Pliki: `design-system/typography.md`
- Typ: wybór wielokrotny
- Tylko web-safe: Arial, Georgia, Verdana, Trebuchet MS, Impact, Tahoma, Times New Roman
- Domyślnie: Arial / Arial

### Q4: Z jakiego materiału źródłowego zwykle korzystasz?
- Placeholder: `{{TYPICAL_SOURCES}}`
- Pliki: `shared/producer-identity.md`
- Typ: wolny tekst
- Przykłady: "artykuły naukowe i PDF-y", "moje własne notatki z wykładów", "rozdziały podręczników", "mieszany -- zależnie od kursu"
- Cel: Pomaga agentowi wybrać domyślne strategie ekstrakcji. NIE blokuje -- dla każdego kursu możesz podać dowolny materiał.

### Q5: Od którego etapu zwykle zaczynasz w potoku?
- Placeholder: `{{DEFAULT_START_STAGE}}`
- Pliki: `shared/producer-identity.md`
- Typ: wybór
- Opcje:
  - **Od zera** -- mam surowy materiał i potrzebuję wszystkiego (Etap 01)
  - **Z notatek** -- mam uporządkowaną treść, pomiń ekstrakcję (Etap 02)
  - **Z sylabusa** -- mam już program kursu, potrzebuję tylko prezentacji (Etap 03)
- Cel: Ustawia domyślny punkt startowy. Dla każdego kursu możesz go zmienić.

---

## Po onboardingu

Powiedz użytkownikowi:

"Wszystko skonfigurowane. Oto twoja konfiguracja produkcji:

- **Tożsamość:** [nazwa producenta]
- **Design:** [nazwa palety], [czcionka nagłówków] / [czcionka tekstu]
- **Domyślny start:** Etap [01|02|03]

Aby rozpocząć nowy kurs, po prostu powiedz, co chcesz stworzyć, i podaj materiał źródłowy. Szczegóły kursu (nazwa, odbiorcy, liczba sesji) zbiorę na początku każdego uruchomienia."

Następnie przeskanuj workspace w poszukiwaniu pozostałych wzorców `{{`. Jeśli jakieś zostaną, zapytaj o brakujące informacje.
