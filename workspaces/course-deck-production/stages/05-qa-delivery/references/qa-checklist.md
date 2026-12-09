# Lista kontrolna QA

Na co zwracać uwagę przy przeglądzie siatek miniatur lub renderów PDF wygenerowanych prezentacji.

## Problemy krytyczne (must fix)

- [ ] **Ucięty tekst:** Tekst widocznie przycięty przez paski nagłówków, kształty lub krawędzie slajdu
- [ ] **Przepełnienie tekstu:** Treść wychodząca poza granice swojego kontenera
- [ ] **Brakujący tekst:** Oczekiwana treść się nie pojawia (prawdopodobnie goły `<div>` lub `<span>` bez tagów tekstowych)
- [ ] **Zepsuty układ:** Nakładające się elementy, niewyrównane kolumny, zwinięte kontenery flex
- [ ] **Nakładanie wykresu/tabeli:** Wizualizacje danych nachodzące na tekst lub inne elementy
- [ ] **Nieczytelny tekst:** Tekst za mały, za jasny lub o niewystarczającym kontraście względem tła

## Ostrzeżenia (should fix)

- [ ] **Niespójne odstępy:** Marginesy lub dopełnienia różnią się między podobnymi typami slajdów
- [ ] **Złe kolory:** Kolory niezgodne z paletą systemu designu
- [ ] **Zastępcza czcionka:** Czcionka spoza web-safe spowodowała podmianę
- [ ] **Nadmierna pusta przestrzeń:** Duże puste obszary, które mogłyby lepiej rozłożyć treść
- [ ] **Wyrównanie punktów:** Punktory o niespójnych wcięciach
- [ ] **Liczba slajdów:** Sesja znacząco powyżej lub poniżej celu 15-25

## Zgodność z designem

- [ ] Paski nagłówków konsekwentnie używają koloru głównego
- [ ] Kolory tekstu zgodne z systemem designu
- [ ] Rozmiary czcionek zgodne z hierarchią typografii
- [ ] Wykresy używają wyznaczonej palety kolorów wykresów
- [ ] Separatory sekcji używają poprawnego wzorca układu
- [ ] Pierwszy slajd odpowiada wzorcowi title-slide
- [ ] Ostatni slajd odpowiada wzorcowi end-slide

## Proces

Dla każdego znalezionego problemu:

1. Zanotuj sesję, numer slajdu i typ problemu
2. Otwórz odpowiedni plik HTML w wyniku etapu 04
3. Napraw CSS/HTML
4. Uruchom ponownie plik JS
5. Wygeneruj miniatury ponownie
6. Zweryfikuj poprawkę
7. Oznacz problem jako rozwiązany w raporcie QA
