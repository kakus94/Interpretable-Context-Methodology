# Dopasowywanie fraz

Mając transkrypt Whispera ze znacznikami czasu na poziomie słów, znajdź frazę ze scenariusza i zwróć jej bezwzględny czas startu. W ten sposób granice bitów są wyprowadzane z audio.

## Dlaczego dopasowanie fraz (a nie diff zdań)

Whisper czasem gubi lub inaczej zapisuje słowo. ElevenLabs czasem opuszcza skrócenie. Bezpośredni diff ze scenariuszem się psuje. Dopasowanie podciągu w krótkim oknie słów jest odporne na oba przypadki.

## Kontrakt dopasowania

```python
def find(words, phrase, after_seconds=0.0):
    """Zwróć bezwzględny czas startu pierwszego wystąpienia `phrase`
    lub None, jeśli nie znaleziono. `words` to lista obiektów {word, start, end}
    z `transcript.json` (spłaszczona po segmentach). `after_seconds`
    pomija dopasowania wcześniej niż ten czas -- przydatne, gdy fraza
    występuje więcej niż raz i chcesz drugie wystąpienie.
    """
    needle = phrase.lower().split()
    n = len(needle)
    cleaned = [(w["start"], w["word"].strip().lower().rstrip(".,!?'"))
               for w in words]
    for i in range(len(cleaned) - n + 1):
        if cleaned[i][0] < after_seconds:
            continue
        if all(needle[j] in cleaned[i + j][1] for j in range(n)):
            return cleaned[i][0]
    return None
```

Trzy rzeczy warte zauważenia:

- `needle[j] in cleaned[i+j][1]` to sprawdzenie podciągu, a nie równość. Obsługuje końcową interpunkcję, którą Whisper czasem dokleja.
- `.rstrip(".,!?'")` usuwa końcową interpunkcję, którą Whisper czasem osadza w tokenie słowa.
- `after_seconds` pozwala znaleźć późniejsze wystąpienia powtarzającej się frazy.

## Wybór fraz

Dla każdego bitu wybierz pierwsze 3-5 słów, które są charakterystyczne w obrębie scenariusza. Unikaj ogólnych otwarć ("Więc my"), bo mogą pojawić się w kilku bitach.

Dobre: `"Jest bot, który w ubezpieczeniach"`, `"Oto, czym był ten bot"`, `"około jeden na pięć"`
Złe: `"A potem"`, `"Ale tutaj"`, `"Więc my"`

## Podpisy (sub-callouts)

W obrębie bitu możesz chcieć drugiego dopasowania dla momentu, który napędza odsłonięcie animacji. Ta sama funkcja, ten sam kontrakt. Zapisz bezwzględny czas, a potem przelicz na czas lokalny bitu w etapie 04 (`local = abs - beat.start`).

## Gdy fraza się nie dopasuje

Transkrypt zapisał ją inaczej. Opcje w kolejności preferencji:

1. Spójrz na `transcript.json` wokół oczekiwanego czasu. Wybierz krótszą lub inną charakterystyczną frazę ze scenariusza i spróbuj ponownie.
2. Jeśli Whisper zniekształcił audio (rzadko), scenariusz wymaga poprawki przed następnym renderem.
3. Ostateczność: przewiń plik audio w edytorze, odczytaj znacznik czasu i wpisz go ręcznie.

Nigdy nie kontynuuj z brakującą granicą bitu. Etap 04 nie może umieścić sceny bez czasu startu.
