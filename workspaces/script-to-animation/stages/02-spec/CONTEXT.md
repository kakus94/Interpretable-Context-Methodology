# Etap 02: Specyfikacja animacji

Weź gotowy scenariusz i stwórz specyfikację, która określa koncepcje wizualne i czasy dla każdego bitu. Specyfikacja jest kontraktem: określa CO i KIEDY, a nie JAK.

## Inputs

| Źródło | Plik/Lokalizacja | Sekcja/Zakres | Dlaczego |
|--------|--------------|---------------|-----|
| Poprzedni etap | `../01-script/output/` | Najnowszy plik scenariusza (cały) | Scenariusz do przełożenia na specyfikację |
| Referencja | `references/spec-format.md` | Cały plik | Format kontraktu, wymagane sekcje, zasady |
| Referencja | `references/design-system.md` | Sekcje "Colors" i "Typography" | Wartości wizualne do przepływu kolorów |
| Referencja | `references/animation-guide.md` | Cały plik | Zasady ruchu, rytm wizualny |
| Skill | `../../skills/frontend-design/SKILL.md` | Cały plik | Myślenie o designie, estetyka, kierunek wizualny |

## Process

1. Przeczytaj scenariusz z `../01-script/output/`
2. Zidentyfikuj główną metaforę wizualną: jedna idea wizualna, dzięki której wideo działa bez dźwięku?
3. Podziel scenariusz na bity (jedno pojęcie na bit) z przybliżonymi czasami trwania
4. Napisz tabelę mapy bitów z narracją, przybliżonym czasem i nastrojem
5. Napisz filozofię wizualną: co powinien zrozumieć widz bez dźwięku i jaką gęstość wizualną wymaga to wideo (3-5 akapitów)
6. Zidentyfikuj 2-3 kluczowe momenty, które MUSZĄ wybrzmieć, i wyjaśnij, dlaczego każdy z nich ma znaczenie
7. Zmapuj punkty synchronizacji audio: konkretne słowa narracji na zdarzenia wizualne
8. Napisz przepływ kolorów: dominujący kolor i nastrój dla każdej sceny
9. Wykonaj poniższe kontrole audytu. Jeśli któraś nie przejdzie, popraw przed zapisem
10. Zapisz do output/

## Audit

| Kontrola | Warunek zaliczenia |
|-------|---------------|
| Test wyciszenia | Koncepcje wizualne budzą ciekawość bez dźwięku |
| Jedno pojęcie na bit | Żaden bit nie wyjaśnia dwóch rzeczy |
| Czystość kontraktu | Specyfikacja nie zawiera nazw komponentów, numerów klatek ani definicji propsów |
| Kluczowe momenty | Zidentyfikowano 2-3 niepodlegające negocjacji animacje z jasnym uzasadnieniem |
| Synchronizacja audio | Co najmniej 3 konkretne słowa narracji zmapowane na zdarzenia wizualne |
| Przepływ kolorów | Każda scena ma przypisany dominujący kolor i nastrój |

## Outputs

| Artefakt | Lokalizacja | Format |
|----------|----------|--------|
| Specyfikacja animacji | `output/[topic-slug]-spec.md` | Markdown w formacie kontraktu (mapa bitów, filozofia wizualna, kluczowe momenty, punkty synchronizacji, przepływ kolorów) |

Plik specyfikacji w `output/` to powierzchnia edycji dla człowieka. Dostosuj czasy, zmień koncepcje wizualne, dopracuj łuk kolorów. Etap 03 czyta to, co jest w tym pliku.
