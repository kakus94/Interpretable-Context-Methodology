# Czas lokalny bitu

Każda scena czyta `useCurrentFrame()` wewnątrz swojego `<Sequence>`. Remotion zwraca klatkę liczoną od startu sekwencji, a nie od startu kompozycji. Więc `t = frame / fps` to sekundy **lokalne bitu**. Wszystkie stałe `T` w pliku sceny są lokalne bitu.

## Dlaczego to ważne

Jeśli zapisałeś `T.callout1 = 9.16`, myśląc, że to czas bezwzględny, podpis odpali się 9,16 sekundy od startu bitu, czyli w czasie bezwzględnym `start + 9.16`. Zwykle nie o to chodziło.

Poprawne wyliczenie `T`:

```
T.callout = (czas bezwzględny podpisu) - (beat.start)
```

Transkrypt podaje czasy bezwzględne. Bit startuje w `beat.start`. Odejmij.

## Przykład

Bit 5 trwa od bezwzględnie 101,86 do 136,12. Podpis "at machine speed" jest w bezwzględnym 113,94. Czas lokalny bitu:

```
T.machineSpeed = 113.94 - 101.86 = 12.08
```

W pliku sceny:

```ts
const T = {
  machineSpeed: 12.08,
  // ...
};
```

Odsłonięcie uruchamia się, gdy `t >= T.machineSpeed`.

## Gdy audio się zmienia

Transkrypt regeneruje się z nowymi znacznikami czasu słów. Bit może teraz startować w 102,45, a "at machine speed" może wypaść w 114,20. Nowy czas lokalny:

```
T.machineSpeed = 114.20 - 102.45 = 11.75
```

Zaktualizuj plik sceny. Nigdy nie dopasowuj "na czuja".

## Komentarz nagłówkowy

Każdy plik sceny dokumentuje oba czasy w komentarzu na górze, żeby konwersja była jawna:

```
// Bit 5 -- AI dziedziczy wszystko (bezwzględnie 101,86 do 136,12 s)
// Podpisy (czas lokalny bitu):
//   machineSpeed 12.08, ifRules 14.28, truthSerum 27.66, faster 32.12
```

## Wzorzec odsłonięcia

Użyj opakowania `<Reveal at={T.callout}>` dla odsłonięć z wsunięciem i zanikaniem opartych na sprężynie, albo oblicz krycie z `interpolate(t, [T.x - 0.1, T.x + 0.3], [0, 1], {extrapolateLeft: 'clamp', extrapolateRight: 'clamp'})` dla odsłonięć wbudowanych.

W obu przypadkach wartość `T` to sekundy lokalne bitu.
