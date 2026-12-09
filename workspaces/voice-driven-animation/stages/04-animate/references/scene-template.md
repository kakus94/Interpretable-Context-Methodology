# Szablon sceny

Każdy plik sceny dla bitu ma ten kształt. Komentarz nagłówkowy dokumentuje zarówno czasy bezwzględne, jak i lokalne bitu, dzięki czemu przyszły edytor (ty za trzy miesiące) może wyprowadzić wszystko na nowo z `beat-timings.md`.

## Szkielet

```tsx
// Bit N -- {krótka etykieta} (abs {start}s do {end}s)
// Podpisy VO (sekundy lokalne bitu):
//   {tag1} {value1}, {tag2} {value2}, ...
//
// Źródło: stages/03-voice/output/beat-timings.md
// Jeśli to zmieniasz, wyprowadź je ze świeżego transkryptu.

import React from 'react';
import {useCurrentFrame, useVideoConfig} from 'remotion';

// Sekundy lokalne bitu. Obliczone jako (bezwzględny czas podpisu) - (start bitu).
const T = {
  tag1: 0.20,
  tag2: 6.50,
  // ...
};

export const BeatN: React.FC = () => {
  const frame = useCurrentFrame();
  const {fps} = useVideoConfig();
  const t = frame / fps;

  // Przykład: odsłonięcie, które wjeżdża w T.tag2
  // (Użyj prymitywu <Reveal /> z projektu albo interpoluj inline.)

  return (
    <AbsoluteFill style={{background: '{{BACKGROUND_COLOR}}'}}>
      {/* Treść specyficzna dla bitu tutaj */}
    </AbsoluteFill>
  );
};
```

## Nazewnictwo

- Pliki: `BeatN.tsx`, eksportujące `export const BeatN`
- W projekcie wielowideo grupuj według wideo: `scenes/video1/BeatN.tsx`
- Identyfikatory kompozycji w `Root.tsx` używają myślników, nigdy podkreśleń (Remotion odrzuca podkreślenia w identyfikatorach kompozycji)

## Kolor tła

Skonfigurowane tło: `{{BACKGROUND_COLOR}}`. Kompozycja główna kładzie ten kolor przez `<AbsoluteFill>`, więc żadna scena nie musi go ponownie malować, ale nie zaszkodzi, jeśli sceny też go ustawią -- zabezpieczenie na wszelki wypadek.

## Branding

Skonfigurowane akcenty:
- Główny: `{{PRIMARY_COLOR}}`
- Akcent: `{{ACCENT_COLOR}}`
- Tekst: `{{TEXT_COLOR}}`

Czcionki:
- Nagłówki: `{{HEADING_FONT}}`
- Tekst główny: `{{BODY_FONT}}`

Ładuj czcionki przez `@remotion/google-fonts` przy starcie aplikacji albo podlinkuj ręcznie w kompozycji. Lokalne czcionki używają standardowego bloku `@font-face` w plikach CSS na najwyższym poziomie.

## Bit zakończenia

Ostatni bit to karta zakończenia. Użyj szablonu z `../../skills/remotion-scene-anatomy/rules/end-card-pattern.md`. Jest cicha, trwa ~5,5 s, bez podpisów i bez interakcji z audio.

## Gdy stałe `T` są błędne

Jeśli odsłonięcie wypada poza sygnałem w podglądzie w Studio, nie przesuwaj wartości `T` "na czuja". Otwórz `beat-timings.md`, znajdź bezwzględny czas podpisu, odejmij `beat.start` i zastąp `T`. Dzięki temu plik sceny i transkrypt są zsynchronizowane.
