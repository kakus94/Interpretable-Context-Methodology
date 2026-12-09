# Etap 03: Budowa

Weź specyfikację animacji i stwórz kod komponentów Remotion.

<!-- Po wczytaniu dokumentów referencyjnych i reguł skilli poniżej masz pełną referencję.
     Nie czytaj innych plików output/, by poznać wzorce. -->

## Inputs

| Źródło | Plik/Lokalizacja | Sekcja/Zakres | Dlaczego |
|--------|--------------|---------------|-----|
| Poprzedni etap | `../02-spec/output/` | Najnowszy plik specyfikacji (cały) | Specyfikacja do wdrożenia |
| Referencja | `references/build-conventions.md` | Cały plik | Struktura plików, nazewnictwo, wzorce bitów i kompozycji |
| Skill | `../../skills/remotion-best-practices/SKILL.md` | Indeks, potem wczytuj pliki reguł w miarę potrzeby | API Remotion, animacje, czas, sekwencjonowanie, przejścia |
| Skill | `../../skills/frontend-design/SKILL.md` | Cały plik | Myślenie o designie, estetyka |
| Referencja etapu 02 | `../02-spec/references/component-registry.md` | Cały plik | Referencja implementacji komponentów |
| Referencja etapu 02 | `../02-spec/references/design-system.md` | Sekcje "Colors" i "Typography" | Dokładne wartości do kodu |
| Referencja | `references/remotion-setup.md` | Cały plik | Konfiguracja projektu, renderowanie, rozwiązywanie problemów |

## Process

1. Przeczytaj specyfikację z `../02-spec/output/`
2. Utwórz strukturę folderów kompozycji zgodnie z konwencjami budowy
3. Zinterpretuj koncepcje wizualne ze specyfikacji i wdroż każdy bit jako osobny komponent. Specyfikacja określa CO i KIEDY; ty wybierasz JAK (podejście do animacji, układ, wybór komponentów, przejścia)
4. Używaj dokładnych wartości z systemu designu dla wszystkich kolorów, czcionek i rozmiarów
5. Połącz bity w pliku kompozycji głównej z przejściami (bez twardych cięć, chyba że specyfikacja wyraźnie tego wymaga)
6. Przestrzegaj konwencji nazewnictwa plików
7. Wykonaj poniższe kontrole audytu. Jeśli któraś nie przejdzie, popraw przed zapisem
8. Zapisz do output/

## Audit

| Kontrola | Warunek zaliczenia |
|-------|---------------|
| Pokrycie specyfikacji | Każdy bit ze specyfikacji ma odpowiednią implementację |
| Zgodność z systemem designu | Kolory, czcionki i rozmiary odwołują się do wspólnych stałych, a nie wartości wpisanych na sztywno |
| Specyfikacje platform | Wymiary i czas trwania wyniku zgadzają się z wymaganiami platformy |
| Przejścia | Brak twardych cięć między bitami (chyba że specyfikacja wyraźnie tego wymaga) |
| Czytelność na telefonie | Cały tekst czytelny w rozdzielczości telefonu |
| Strefy bezpieczne | Brak kluczowych treści w zewnętrznych 5% kadru |

## Outputs

| Artefakt | Lokalizacja | Format |
|----------|----------|--------|
| Kompozycja Remotion | `output/[topic-slug]/` | Folder z index.tsx, beats/*.tsx i assets/ |

Pliki kodu w `output/` to powierzchnia edycji dla człowieka. Dostosuj animacje, zmień czas, modyfikuj propsy komponentów bezpośrednio.
