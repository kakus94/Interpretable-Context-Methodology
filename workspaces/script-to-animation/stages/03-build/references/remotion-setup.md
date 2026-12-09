# Przewodnik konfiguracji Remotion

Jak zainstalować Remotion i uruchomić projekt. Wykonaj to przed pierwszym uruchomieniem etapu 03.

## Wymagania wstępne

1. **Node.js** (v18 lub nowszy) -- pobierz z [nodejs.org](https://nodejs.org)
2. **Claude Code** -- narzędzie CLI od Anthropic

Sprawdź, czy oba są zainstalowane:

```bash
node --version
claude --version
```

## Utwórz projekt Remotion

```bash
npx create-video@latest
```

Gdy zostaniesz zapytany:
- **Szablon:** Wybierz "Blank"
- **TailwindCSS:** Wybierz tak
- **Install Skills:** Wybierz tak (daje Claude Code wiedzę o animacjach)

## Instalacja i uruchomienie

```bash
cd my-video
npm install
npm run dev
```

Otworzy to Remotion Studio w przeglądarce, gdzie podglądasz kompozycje i renderujesz wideo.

## Struktura projektu

```
my-video/
├── src/
│   ├── Root.tsx          (rejestruje wszystkie kompozycje)
│   ├── Composition.tsx   (główny komponent wideo)
│   └── ...
├── public/               (zasoby statyczne: obrazy, czcionki)
├── package.json
└── remotion.config.ts    (ustawienia renderowania)
```

Rejestruj kompozycje w `src/Root.tsx` z szerokością, wysokością, fps (30) i durationInFrames.

## Użycie wyniku etapu 03

Gdy etap 03 wygeneruje kod, trafia do `output/[topic-slug]/`. Aby go użyć:

1. Skopiuj komponenty bitów z `output/[slug]/beats/` do folderu `src/`
2. Skopiuj kompozycję główną z `output/[slug]/index.tsx` do `src/`
3. Zarejestruj kompozycję w `Root.tsx`
4. Uruchom `npm run dev`, aby podejrzeć

Albo, jeśli pracujesz bezpośrednio w projekcie Remotion, etap 03 może zapisywać pliki prosto do `src/`.

## Renderowanie finalnego wideo

```bash
npx remotion render MyVideo output.mp4
```

Opcje: `--codec=h264`, `--image-format=jpeg`, `--concurrency=4`

## Rozwiązywanie problemów

- **"Module not found":** Uruchom ponownie `npm install`
- **Podgląd jest pusty:** Sprawdź, czy kompozycja jest zarejestrowana w `Root.tsx` z pasującym `id`
- **Wolne renderowanie:** Niższa rozdzielczość do testów, pełna tylko do finalnego renderu
- **Zła liczba klatek:** Upewnij się, że `fps: 30` jest w rejestracji kompozycji

Referencję API Remotion (animacje, czas, sekwencjonowanie itd.) znajdziesz w dołączonym skillu: `../../skills/remotion-best-practices/SKILL.md`.
