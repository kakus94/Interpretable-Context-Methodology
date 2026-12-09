# Wzorzec zakończenia

Każde wideo kończy się tym samym bitem: logo + adres strony. Bez nakładki z hasłem, bez końcowego zdania, bez tekstu "AI Realized". Logo to marka, a adres to wezwanie do działania. To cała karta zakończenia.

## Zasoby

- Logo: `{{LOCKUP_PATH}}` (zwykle `public/brand/lockup.svg`)
- URL: `{{WEBSITE_URL}}`

Logo jest w SVG, więc pozostaje ostre w każdej rozdzielczości. Jeśli masz PNG, powiększ go raz przez `vectorize` albo zaakceptuj lekką miękkość; nie wstawiaj PNG inline w JSX.

## Struktura

Plik sceny zakończenia:

```tsx
import {useCurrentFrame, useVideoConfig, spring, Img, staticFile} from 'remotion';

export const EndCard: React.FC = () => {
  const frame = useCurrentFrame();
  const {fps} = useVideoConfig();

  const lockupReveal = spring({frame, fps,
    config: {damping: 200},
    durationInFrames: Math.floor(0.7 * fps)});

  const ruleReveal = spring({frame: frame - Math.floor(0.8 * fps), fps,
    config: {damping: 200},
    durationInFrames: Math.floor(0.5 * fps)});

  const urlReveal = spring({frame: frame - Math.floor(1.1 * fps), fps,
    config: {damping: 200},
    durationInFrames: Math.floor(0.6 * fps)});

  return (
    <AbsoluteFill style={{
      background: BG_COLOR,
      display: 'flex',
      flexDirection: 'column',
      alignItems: 'center',
      justifyContent: 'center',
      gap: 36,
    }}>
      <Img src={staticFile('{{LOCKUP_PATH}}')}
           style={{
             height: 200, width: 'auto',
             opacity: lockupReveal,
             transform: `translateY(${(1 - lockupReveal) * 14}px)`,
           }} />
      <div style={{
        marginTop: 36,
        width: 360,
        height: 2,
        background: ACCENT_COLOR,
        opacity: ruleReveal * 0.75,
        transform: `scaleX(${ruleReveal})`,
        transformOrigin: 'center',
      }} />
      <div style={{
        fontFamily: 'JetBrains Mono, monospace',
        fontSize: 38,
        color: ACCENT_COLOR,
        letterSpacing: 6,
        opacity: urlReveal,
        transform: `translateY(${(1 - urlReveal) * 10}px)`,
      }}>
        {{WEBSITE_URL}}
      </div>
    </AbsoluteFill>
  );
};
```

## Czas

Bit zakończenia trwa ~5,5 sekundy, w ciszy. Najpierw pojawia się logo (0,0 s), rysuje się linia (0,8 s), a potem adres (1,1 s). Pozostałe ~4 sekundy to komfortowe przytrzymanie, żeby widz przeczytał adres. Nie skracaj przytrzymania poniżej 4 sekund; oko potrzebuje czasu.

## Czego ta karta nigdy nie ma

- Hasła ("AI Realized.", "Stay curious." itd.)
- Linii "Zadzwoń" lub "Skontaktuj się"
- Kodu QR
- Profilu społecznościowego

Każdy z tych elementów to osobny bit wcześniej w wideo, a nie część karty z logo.

## Kiedy odstąpić od tego wzorca

Nie odstępuj. Karta zakończenia to marka. Jeśli projekt potrzebuje czegoś innego, to nie ten workspace; zbuduj nowy plik sceny poza standardowym wzorcem i zaakceptuj, że nie będzie pasował do innych wideo z serii.
