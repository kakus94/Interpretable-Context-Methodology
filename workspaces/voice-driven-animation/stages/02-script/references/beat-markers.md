# Znaczniki bitów

Znaczniki bitów mówią etapowi 03, gdzie kończy się jeden bit, a zaczyna następny. Znajdują się w sekcji "Wersja z oznaczonymi bitami" jako komentarze HTML. Blok PASTE nie ma znaczników (ElevenLabs i tak by je zignorował).

## Format

```
<!-- BEAT 1 -- Otwarcie: nazwij temat (~20s) -->

[matter-of-fact] Pierwsze zdanie bitu 1. Drugie zdanie.

<!-- BEAT 2 -- Problem (~26s) -->

[shift] Pierwsze zdanie bitu 2.
```

Znacznik zawiera:
- Słowo kluczowe `BEAT`
- Numer bitu
- Krótki opis po `--`
- Przybliżony szacunek czasu trwania w nawiasie

Pierwsze 3-5 słów prozy po znaczniku to **fraza kotwicząca**, której etap 03 szuka w transkrypcie.

## Wybór fraz kotwiczących

Pierwsze 3-5 słów każdego bitu musi być na tyle charakterystyczne, by nie pojawiało się nigdzie indziej w scenariuszu. Dopasowywacz fraz używa dopasowania podciągów w kolejnych słowach transkryptu.

Dobre pierwsze linie: `"Jest bot, który"`, `"Oto, co ten bot"`, `"Większość firm, które kupują"`
Złe pierwsze linie: `"A potem"`, `"Więc my"`, `"Ale tutaj"` -- prawdopodobnie powtarzają się w bitach.

Jeśli dwa bity zaczynają się podobnie, zmień jeden. Edytuj scenariusz; nie obchodź tego w etapie 03.

## Znaczniki podpowiedzi w bicie (opcjonalne)

Dla chwil w środku bitu, które warto animować (odsłonięcie statystyki, wymienienie nazwy, zwrot w bicie), dodaj lekkie znaczniki w linii:

```
[matter-of-fact] Zespół operacyjny był przytłoczony. <!-- callout: ops buried -->
Płacili dostawcom z kilkumiesięcznym opóźnieniem. <!-- callout: months late -->
```

Etap 03 wyłapuje je, szukając oznaczonej frazy. Nie są wymagane; dodawaj je tylko tam, gdzie etap 04 potrzebuje konkretnego sygnału animacji.

## Bit zakończenia

Ostatni bit ma znacznik, ale bez prozy:

```
<!-- BEAT N -- Zakończenie (ciche): logo + nlplogix.com (~5s) -->
```

Blok PASTE nie ma tekstu po ostatnim bicie narracji; cisza to zakończenie.
