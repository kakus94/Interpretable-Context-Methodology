# Lista kontrolna renderu

Kontrole przed i po renderze. Na finalnym renderze nie pomijaj żadnej. Na szkicu można je pominąć.

## Przed renderem

- [ ] Podgląd w Studio odtwarza się od początku do końca bez błędów w konsoli
- [ ] Brak czarnych klatek między bitami (włączone sekwencjonowanie wypełniania luk)
- [ ] Podkład `AbsoluteFill` jest zamontowany w korzeniu kompozycji głównej
- [ ] Audio zamontowane raz i odtwarza się przez całą kompozycję
- [ ] Wszystkie sceny rejestrują poprawne stałe `T` z najnowszego `beat-timings.md`
- [ ] Karta zakończenia pokazuje logo + `{{WEBSITE_URL}}`
- [ ] Czcionki załadowane (zarejestrowane Google Fonts lub obecny blok `@font-face`)
- [ ] Wymiary kompozycji `width` x `height` x `fps` zgadzają się ze skonfigurowaną specyfikacją platformy

## Komenda renderu

Dla projektu z jednym wideo:

```bash
npm run render
```

Dla projektów serii z wieloma kompozycjami:

```bash
npm run render:v1
npm run render:v2
# ...
```

Albo wyrenderuj wszystko po kolei skryptem `render:all`, jeśli projekt go definiuje.

## Uwagi o wydajności renderu

- Wideo 2-minutowe w 1920x1080/30 fps zwykle renderuje się w 1-3 minuty na nowoczesnym laptopie.
- Pierwszy render w sesji jest wolniejszy (Remotion rozgrzewa pamięć podręczną bundla).
- Długie wideo z ciężkim kompozytowaniem korzysta z `--concurrency` ustawionego na (rdzenie - 2).

## Po renderze

- [ ] Otwórz mp4 w przeglądarce (wideo HTML5) -- wychwytuje problemy z kodowaniem, które ukrywa QuickTime
- [ ] Otwórz mp4 w VLC -- wychwytuje problemy z profilem H.264
- [ ] Obejrzyj pierwsze 5 sekund i ostatnie 10 sekund z pełną uwagą -- w tych klatkach renderowanie najczęściej się rozjeżdża
- [ ] Przejrzyj środek z prędkością 2x w poszukiwaniu oczywistych usterek
- [ ] Potwierdź czas trwania względem celu z briefu (nagłówek etapu 02)
- [ ] Potwierdź, że rozmiar pliku jest rozsądny dla rozdzielczości i długości (1080p/30/2 min powinno mieścić się w 20-60 MB)

## Nazewnictwo i archiwizacja

- Zapisz deliverable jako `output/[topic-slug]-final.mp4`
- Zachowaj wcześniejsze wersje w `output/archive/[topic-slug]-vN.mp4`, jeśli są przydatne
- Napisz jednostronicową notatkę do wydania (`output/[topic-slug]-notes.md`) z datą renderu, czasem trwania i otwartymi zastrzeżeniami

## Co znaczy "gotowe do wysyłki"

- Wszystkie pozycje z kontroli przed renderem sprawdzone
- Kod wyjścia renderu 0
- Kontrole po renderze zaliczone
- Recenzent-człowiek obejrzał cały plik raz i zatwierdził go

Jeśli którykolwiek z tych punktów nie przechodzi, nie dostarczaj. Popraw i wyrenderuj ponownie. Koszt ponownego renderu jest znacznie mniejszy niż koszt wysłania złej wersji.
