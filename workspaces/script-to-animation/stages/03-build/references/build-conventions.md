# Konwencje budowy

Jak zamienić specyfikację animacji w kod Remotion. Specyfikacja określa CO i KIEDY. System designu określa próg jakości. Ty decydujesz JAK.

---

## Swoboda twórcza

Budowniczy ma pełną swobodę w implementacji:

- **Podejście do animacji** -- które API Remotion, konfiguracje spring, krzywe easingu
- **Układ** -- pozycje w pikselach, rozmiary elementów, kompozycja w strefach bezpiecznych
- **Wybór komponentów** -- użyj ponownie, dostosuj lub zbuduj nowe
- **Interpretacja wizualna** -- jak zrealizować koncepcje wizualne ze specyfikacji w prawdziwej animacji
- **Przejścia** -- przenikanie, wsunięcie, przetarcie, przecieki światła lub własne

Czas w specyfikacji jest przybliżony. Wylicz dokładne klatki z czasów bitów w mapie. Produkcyjny standard systemu designu (stos głębi, obróbka powierzchni, wzorce ruchu) to próg jakości: swoboda twórcza oznacza wybór, JAK wdrożyć te wymagania, a nie to, CZY je wdrożyć.

---

## Wspólne stałe

Importuj wartości z pliku wspólnych stałych. Nie wpisuj na sztywno kolorów, czcionek ani wartości czasowych w komponentach bitów.

```tsx
import { COLORS, FONTS } from "../constants";
```

Po onboardingu plik stałych zawiera dokładne wartości marki. Każdy wynik budowy importuje z tego jednego źródła.

Jeśli workspace nie ma jeszcze pliku stałych, zdefiniuj wartości na początku pliku index i zaznacz, że powinny zostać przeniesione do wspólnych stałych.

---

## Struktura projektu

```
output/
├── [slug]/
│   ├── index.tsx              (główna kompozycja -- łączy bity)
│   ├── beats/
│   │   ├── Beat01.tsx         (pierwszy komponent bitu)
│   │   ├── Beat02.tsx
│   │   └── ...
│   ├── constants.ts           (wspólne wartości: kolory, czcionki, czas)
│   └── assets/                (obrazy, czcionki, audio, jeśli potrzebne)
```

Każda specyfikacja staje się własnym folderem. Bity to pojedyncze komponenty składane w głównym pliku index.

---

## Nazewnictwo plików

- Folder kompozycji: `[topic-slug]/` (małe litery z myślnikami, zgodnie ze slugiem scenariusza)
- Pliki bitów: `Beat01.tsx`, `Beat02.tsx` (PascalCase z numerem z zerami wiodącymi)
- Główna kompozycja: `index.tsx`
- Stałe: `constants.ts`
- Pliki zasobów: `[opisowa-nazwa].[ext]` (małe litery z myślnikami)

---

## Wzorzec komponentu bitu

Każdy komponent bitu ma taką strukturę:

```tsx
import { useCurrentFrame, interpolate, spring } from "remotion";
import { COLORS, FONTS } from "../constants";

interface Beat01Props {
  startFrame: number;
  endFrame: number;
}

export const Beat01: React.FC<Beat01Props> = ({ startFrame, endFrame }) => {
  const frame = useCurrentFrame();
  const localFrame = frame - startFrame;
  const duration = endFrame - startFrame;

  const opacity = interpolate(localFrame, [0, 20], [0, 1], {
    extrapolateRight: "clamp",
  });

  return (
    <div style={{ opacity }}>
      {/* Treść bitu */}
    </div>
  );
};
```

Kluczowe wzorce:
- Każdy bit otrzymuje `startFrame` i `endFrame` jako propsy
- Oblicz `localFrame`, odejmując `startFrame` od globalnej klatki
- Używaj `interpolate()` dla wszystkich wartości animowanych
- Zawsze ustawiaj `extrapolateRight: "clamp"`, by wartości nie wychodziły poza cel
- Importuj kolory i czcionki ze wspólnych stałych

---

## Wzorzec kompozycji

Plik index łączy bity. Wylicz zakresy klatek z przybliżonych czasów ze specyfikacji:

```tsx
import { Beat01 } from "./beats/Beat01";
import { Beat02 } from "./beats/Beat02";

// Wyliczone z mapy bitów specyfikacji (~3s haczyk, ~8s budowa przy 30 fps)
const BEATS = {
  HOOK: { start: 0, end: 89 },
  BUILD: { start: 90, end: 329 },
};

export const MainComposition: React.FC = () => {
  return (
    <>
      <Beat01 startFrame={BEATS.HOOK.start} endFrame={BEATS.HOOK.end} />
      <Beat02 startFrame={BEATS.BUILD.start} endFrame={BEATS.BUILD.end} />
    </>
  );
};
```

---

## Konwencje czasu

- 30 fps w całym projekcie. Nie zmieniaj tego.
- Czasy bitów w specyfikacji są przybliżone. Wylicz z nich dokładne zakresy klatek.
- Używaj `<TransitionSeries>` do przejść między scenami. Bez twardych cięć, chyba że specyfikacja wyraźnie tego wymaga.
- Zapisuj czas jako sekundy x fps dla czytelności: `2 * 30`, a nie `60`.

---

## Referencja API Remotion

Wszystkie API Remotion znajdziesz w dołączonym skillu:
- `../../skills/remotion-best-practices/SKILL.md` -- indeks wszystkich plików reguł
- Dla każdej budowy wczytuj `rules/timing.md`, `rules/sequencing.md`, `rules/transitions.md`
- Pozostałe pliki reguł wczytuj w miarę potrzeby (czcionki, audio, wykresy, animacje tekstu, przecieki światła)

Nie pisz ręcznie tego, co już robi pakiet Remotion. Sprawdź `@remotion/paths`, `@remotion/transitions`, `@remotion/light-leaks`, zanim napiszesz własne implementacje.

---

## Testowanie

- Podglądaj pojedyncze bity, tymczasowo ustawiając ich zakres klatek jako czas trwania kompozycji
- Podglądaj całą kompozycję, by sprawdzić przepływ i przejścia
- Oglądaj w prędkości 1x, by sprawdzić, czy tempo zgadza się z zamierzonym czasem
- Sprawdź w widoku mobilnym (pionowym, jeśli platformą jest TikTok/Reels)
- Renderuj finalne wideo: `npx remotion render MyVideo output.mp4`
- Konfigurację projektu i rozwiązywanie problemów znajdziesz w `remotion-setup.md`
