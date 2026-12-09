# Etap 04: Generowanie

Zbuduj pliki .pptx z konspektów sesji przy użyciu pipeline'u html2pptx. Jeden plik JS na sesję.

## Inputs

| Źródło | Plik/Lokalizacja | Sekcja/Zakres | Dlaczego |
|--------|--------------|---------------|-----|
| Poprzedni etap | `../03-outline/output/[session-slug]-outline.md` | Cały plik | Treść slajdów do wygenerowania |
| System designu | `../../design-system/CONTEXT.md` | Kieruje do palety i typografii | Wartości kolorów, czcionek, odstępów |
| Skill | `../../skills/pptx/SKILL.md` | Sekcja "Creating a new PowerPoint presentation without a template" | Workflow html2pptx, zasady designu |
| Skill | `../../skills/pptx/html2pptx.md` | Cały plik | Składnia HTML, API PptxGenJS, przykłady wykresów i tabel |
| Skill | `../../skills/frontend-design/SKILL.md` | Cały plik | Myślenie o designie, estetyka, unikanie generycznego wyglądu |
| Referencja | `references/build-conventions.md` | Cały plik | Struktura i nazewnictwo plików JS |

## Process

1. Przeczytaj konspekt sesji
2. Przeczytaj w całości `../../skills/pptx/SKILL.md` i `../../skills/pptx/html2pptx.md`
3. Przeczytaj `../../skills/frontend-design/SKILL.md`, by poznać kierunek designu
4. Wczytaj system designu (paleta, typografia)
5. Jeśli jakieś slajdy wymagają gradientów lub ikon, najpierw zrastrowyj je do PNG przy użyciu Sharp
6. Utwórz jeden plik HTML na slajd w `output/[session-slug]/` (720pt x 405pt)
7. Przestrzegaj wszystkich zasad HTML: tekst tylko w `<p>`/`<h1>`-`<h6>`/`<ul>`/`<ol>`, bez `<br>`, bez gradientów CSS, tylko czcionki web-safe
8. Utwórz jeden plik JS (`output/[session-slug]/[session-slug].js`), który:
   - Tworzy prezentację PptxGenJS (LAYOUT_16x9)
   - Wywołuje `html2pptx()` dla każdego slajdu HTML (skrypt w `../../skills/pptx/scripts/html2pptx.js`)
   - Dodaje wykresy/tabele w obszarach placeholderów przy użyciu API PptxGenJS
   - Zapisuje do `output/[session-slug]/[session-slug].pptx`
9. Uruchom `node [session-slug].js`, aby wygenerować .pptx
10. Wykonaj poniższe kontrole audytu. Jeśli któraś nie przejdzie, napraw i uruchom plik JS ponownie.
11. Powtórz dla każdej sesji w programie

## Audit

| Kontrola | Warunek zaliczenia |
|-------|---------------|
| Sukces renderowania | Plik JS uruchamia się bez błędów i tworzy plik .pptx |
| Zgodność liczby slajdów | Wygenerowany .pptx ma tyle samo slajdów co konspekt |
| Struktura plików | Folder wyjściowy zawiera: pliki HTML, plik JS, images/ (jeśli potrzebny), .pptx |
| Zgodność czcionek | W HTML używane są wyłącznie czcionki web-safe (bez odwołań do własnych czcionek) |

## Outputs

| Artefakt | Lokalizacja | Format |
|----------|----------|--------|
| Pliki prezentacji sesji | `output/[session-slug]/` | Folder: pliki HTML, plik JS, images/, .pptx |
