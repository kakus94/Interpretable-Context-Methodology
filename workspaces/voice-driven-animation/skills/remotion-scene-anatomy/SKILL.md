---
name: remotion-scene-anatomy
description: Conventions for building a narrated Remotion video where the audio drives the timeline. Covers timing.ts, beat-local time, gap-fill sequences, and the end-card pattern.
metadata:
  tags: remotion, video, animation, narration, react
---

## Kiedy używać

Używaj tego w etapie 04, gdy `beat-timings.md` jest sfinalizowany. Ten skill zawiera cztery wzorce, dzięki którym narracyjne wideo w Remotion zachowuje się poprawnie:

1. **`timing.ts`** -- jedno źródło prawdy dla granic bitów
2. **Czas lokalny bitu** -- każda scena czyta `useCurrentFrame()` wewnątrz swojego `<Sequence>`, więc jej stałe `T` żyją w sekundach lokalnych bitu
3. **Sekwencje wypełniania luk** -- `durationInFrames` każdej sceny sięga do startu następnego bitu, z tłem `AbsoluteFill` pod spodem, więc między scenami nie pojawiają się czarne klatki
4. **Wzorzec zakończenia** -- zawsze logo + adres strony, nigdy nakładka z hasłem

Głębszą referencję API Remotion znajdziesz w upstreamowym skillu `remotion-best-practices` w `../../../script-to-animation/skills/remotion-best-practices/`.

## Reguły

- [`rules/timing-ts.md`](rules/timing-ts.md) -- dokładna struktura `timing.ts`
- [`rules/beat-local-time.md`](rules/beat-local-time.md) -- dlaczego sceny używają stałych `T` w czasie lokalnym bitu i jak przeliczać czas, gdy zmienia się audio
- [`rules/gap-fill-sequence.md`](rules/gap-fill-sequence.md) -- wzorzec `endFrame = next ? Math.floor(next.start*fps) : totalFrames`
- [`rules/end-card-pattern.md`](rules/end-card-pattern.md) -- logo + url, springi, bez hasła

## Anatomia sceny

Każdy plik sceny ma ten sam kształt:

```
// Bit N -- krótki opis (bezwzględny start - koniec w sekundach)
// Podpisy VO (czas lokalny w sekundach): tag = local_t

import React from 'react';
import {useCurrentFrame, useVideoConfig} from 'remotion';

const T = {
  callout1: <sekundy lokalne>,
  callout2: <sekundy lokalne>,
  // ...
};

export const BeatN: React.FC = () => {
  const frame = useCurrentFrame();
  const {fps} = useVideoConfig();
  const t = frame / fps;
  // odsłonięcia powiązane z t i T.*
  return (/* JSX */);
};
```

Gdy audio zostanie wygenerowane ponownie, `beat-timings.md` się zmienia, `timing.ts` się zmienia, a stałe `T` każdej sceny są wyprowadzane na nowo z nowych wartości podpisów (czas bezwzględny minus nowy start bitu).

## Komponent główny

Komponent główny składa każdy bit z sekwencjonowaniem wypełniania luk i montuje audio raz, na górze:

```tsx
<AbsoluteFill>
  <AbsoluteFill style={{background: BG_COLOR}} />
  <Audio src={staticFile('audio/video1.mp3')} />
  {beats.map((b, i) => {
    const from = Math.floor(b.start * fps);
    const next = beats[i + 1];
    const endFrame = next ? Math.floor(next.start * fps) : totalFrames;
    const durationInFrames = endFrame - from;
    return (
      <Sequence key={b.id} from={from} durationInFrames={durationInFrames} premountFor={30}>
        <SCENES[b.id] />
      </Sequence>
    );
  })}
</AbsoluteFill>
```

`premountFor={30}` utrzymuje każdą scenę zamontowaną sekundę przed jej startem, więc wejścia sprężynowe już się liczą, gdy nastąpi cięcie.

## Konwencja zakończenia

Skonfigurowane zasoby: logo w `{{LOCKUP_PATH}}`, strona w `{{WEBSITE_URL}}`. Ostatni bit jest cichy (bez lektora), trwa ~5 sekund, pojawia się logo, rysuje się zielona linia, a potem ujawnia się url. Bez nakładki z hasłem.

## Gdy audio się zmienia

Twarda zasada: **zmiana audio -> wyprowadź wszystko na nowo**. Procedura:

1. Etap 03 produkuje nowe `transcript.json` i `beat-timings.md`.
2. Edytuj `timing.ts` z nowymi wartościami `start`/`end`.
3. Dla każdej sceny przelicz jej stałe `T` z nowych bezwzględnych czasów podpisów.
4. Wyrenderuj ponownie.

Nigdy nie edytuj stałych `T` "na słuch". Pochodzą z transkryptu.
