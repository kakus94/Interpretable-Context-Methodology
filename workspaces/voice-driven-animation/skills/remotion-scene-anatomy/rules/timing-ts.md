# Struktura timing.ts

`timing.ts` to jedyne źródło prawdy o granicach bitów w projekcie Remotion. Każda scena z niego czyta. Każda zmiana audio wyprowadza go na nowo z `beat-timings.md`.

## Wymagany kształt

```ts
import {canvas} from './brand';

export type Beat = {
  id: number;
  name: string;
  start: number; // sekundy, bezwzględnie
  end: number;   // sekundy, bezwzględnie
  callouts?: {at: number; note: string}[]; // sekundy bezwzględne
};

export const beats: Beat[] = [
  {
    id: 1,
    name: 'Open on the topic',
    start: 0.0,
    end: 21.02,
    callouts: [
      {at: 9.16, note: 'nine years'},
      {at: 13.04, note: 'keeps emailing'},
    ],
  },
  // ...
  {
    id: 8,
    name: 'End card (silent)',
    start: 190.46,
    end: 195.96,
    callouts: [{at: 190.46, note: 'website url reveal'}],
  },
];

export const totalSeconds = 195.96;
export const totalFrames = Math.ceil(totalSeconds * canvas.fps);
```

## Konwencje

- `start` i `end` to sekundy, a nie klatki. Przelicz na klatki w czasie składania kompozycji przez `Math.floor(start * fps)`. Dzięki temu plik jest czytelny.
- `callouts` są opcjonalne, ale przydatne: dokumentują, czym jest każdy sygnał pomocniczy, więc przyszły ty wie, co napędzało czas sceny.
- `totalSeconds` to długość audio plus ogon karty zakończenia (zwykle +5,5 s na przytrzymanie cichego logo).
- `totalFrames` używa `Math.ceil`, by nie obciąć ostatniej klatki.

## Gdy audio się zmienia

Otwórz `stages/03-voice/output/beat-timings.md` i skopiuj wartości do tablicy `beats`. Dopasowuj po nazwie bitu. Nie wklejaj nowych wartości w złe wiersze. Po aktualizacji każdą stałą `T` sceny trzeba wyprowadzić na nowo -- zobacz [`beat-local-time.md`](beat-local-time.md).

## Dodawanie bitu

Jeśli wstawiasz nowy bit, id każdego kolejnego bitu się przesuwa. Zaktualizuj jednocześnie mapę `SCENES` w kompozycji głównej, bo inaczej po cichu zamienisz miejscami sceny.

## Bit zakończenia

Ostatni bit to zawsze cicha karta zakończenia. `start` równa się długości audio (czas `end` ostatniego słowa Whispera). `end` to `start + 5.5` dla komfortowego przytrzymania. Plik sceny zakończenia nie używa ani audio (jest ciche), ani podpisów lokalnych bitu.
