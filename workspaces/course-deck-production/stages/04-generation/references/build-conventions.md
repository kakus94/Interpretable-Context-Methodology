# Konwencje budowy

Jak strukturyzować plik JS i pliki HTML dla każdej prezentacji sesji.

## Nazewnictwo plików

```
output/
└── session-01-intro/
    ├── slide-01-title.html
    ├── slide-02-overview.html
    ├── slide-03-concepts.html
    ├── ...
    ├── images/
    │   ├── gradient-bg.png
    │   └── icon-check.png
    ├── session-01-intro.js
    └── session-01-intro.pptx
```

- Foldery sesji: `[session-slug]/`, zgodne z nazwą pliku konspektu
- Pliki HTML: `slide-[NN]-[krotka-nazwa].html` (z zerami wiodącymi, dwie cyfry)
- Obrazy: wszystkie zrastrowane PNG trafiają do podfolderu `images/`
- Plik JS: ta sama nazwa co folder sesji
- Wynikowy pptx: ta sama nazwa co folder sesji

## Struktura pliku JS

```javascript
const pptxgen = require('pptxgenjs');
const html2pptx = require('../../skills/pptx/scripts/html2pptx.js');
const sharp = require('sharp');

async function build() {
    const pptx = new pptxgen();
    pptx.layout = 'LAYOUT_16x9';
    pptx.author = '[INSTRUCTOR_NAME]';
    pptx.title = '[SESSION_TITLE]';

    // Krok 1: Zrastrowanie gradientów lub ikon
    // await createGradient(...);
    // await rasterizeIcon(...);

    // Krok 2: Konwersja slajdów HTML na PowerPoint
    await html2pptx('slide-01-title.html', pptx);
    const { slide: s2, placeholders: p2 } = await html2pptx('slide-02-data.html', pptx);

    // Krok 3: Dodanie wykresów/tabel w obszarach placeholderów
    if (p2.length > 0) {
        s2.addChart(pptx.charts.BAR, chartData, { ...p2[0] });
    }

    // Krok 4: Zapis
    await pptx.writeFile({ fileName: '[session-slug].pptx' });
    console.log('Done');
}

build().catch(console.error);
```

## Szablon HTML

Każdy slajd HTML zaczyna się od tej bazy:

```html
<!DOCTYPE html>
<html>
<head>
<style>
html { background: #ffffff; }
body {
    width: 720pt; height: 405pt; margin: 0; padding: 0;
    font-family: [BODY_FONT], Arial, sans-serif;
    display: flex;
}
</style>
</head>
<body>
<!-- Treść slajdu tutaj -->
</body>
</html>
```

## Lista kontrolna przed uruchomieniem

- [ ] Cały tekst jest w `<p>`, `<h1>`-`<h6>`, `<ul>` lub `<ol>`
- [ ] Nigdzie nie ma tagów `<br>`
- [ ] Brak gradientów CSS (wszystkie gradienty są obrazami PNG)
- [ ] Brak ręcznych symboli punktorów
- [ ] Wszystkie czcionki są web-safe
- [ ] Kody hex w PptxGenJS NIE mają prefiksu `#`
- [ ] Obszary wykresów/tabel używają `class="placeholder"`
- [ ] Wymiary body zgodne: 720pt x 405pt
