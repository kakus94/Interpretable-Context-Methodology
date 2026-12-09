# Podręcznik konwencji MWP

Kanoniczne konwencje MWP znajdują się w `/_core/CONVENTIONS.md`. Pełną specyfikację przeczytaj w tym pliku.

Ten plik jest wskaźnikiem, a nie kopią. Nie powielaj tu treści z CONVENTIONS.md.

## Szybki przegląd

Najważniejsze konwencje przy budowie nowego workspace'u:

- **Pięciowarstwowy routing**: CLAUDE.md (Warstwa 0) -> CONTEXT.md (Warstwa 1) -> CONTEXT.md etapu (Warstwa 2) -> Materiały referencyjne (Warstwa 3) -> Artefakty robocze (Warstwa 4). Warstwa 3 to trwały kontekst (systemy designu, zasady głosu, konwencje). Warstwa 4 to kontekst jednego uruchomienia (wyniki poprzednich etapów, materiał źródłowy). Zobacz "Pięciowarstwowa architektura routingu" w `/_core/CONVENTIONS.md`.

- **Kontrakty etapów**: Każdy CONTEXT.md etapu ma sekcje Inputs, Process i Outputs. Bez wyjątków. Zobacz "Wzorzec 1: Kontrakty etapów" w `/_core/CONVENTIONS.md`.

- **Przekazania między etapami**: Foldery wyjściowe łączą etapy. Etap N zapisuje do output/, etap N+1 czyta stamtąd. Zobacz "Wzorzec 2: Przekazania między etapami" w `/_core/CONVENTIONS.md`.

- **Jednokierunkowe referencje**: Jeśli A odwołuje się do B, B nie może odwoływać się do A. Zobacz "Wzorzec 3: Jednokierunkowe referencje" w `/_core/CONVENTIONS.md`.

- **Selektywne wczytywanie**: Tabele w CONTEXT.md określają sekcje w plikach, a nie tylko nazwy plików. Zobacz "Wzorzec 4: Selektywne kierowanie do sekcji" w `/_core/CONVENTIONS.md`.

- **Jedno kanoniczne miejsce**: Każda informacja żyje w jednym miejscu. Inne pliki wskazują na nie. Zobacz "Wzorzec 5: Kanoniczne źródła" w `/_core/CONVENTIONS.md`.

- **CONTEXT.md = tylko routing**: Brak definicji, reguł ani rozbudowanej treści w plikach CONTEXT.md. Zobacz "Wzorzec 6: CONTEXT.md = routing, a nie treść" w `/_core/CONVENTIONS.md`.

- **Wymagania narzędziowe**: Jeśli etapy wymagają narzędzi systemowych (Node.js, Python, LibreOffice), napisz przewodniki instalacji w folderze references/ odpowiedniego etapu. Zobacz "Wzorzec 7: Wymagania narzędziowe" w `/_core/CONVENTIONS.md`.

- **Dołączone skille**: Kopiuj odpowiednie skille Claude Code do folderu skills/. Skille dają wiedzę domenową (API, dobre praktyki, przykłady kodu) i mogą zastąpić własne dokumenty referencyjne. Wykrywaj lokalne skille i przeszukuj GitHub podczas etapu 01. Zobacz "Wzorzec 9: Dołączone skille" w `/_core/CONVENTIONS.md`.

- **Specyfikacje są kontraktami**: Etapy specyfikacji definiują CO i KIEDY, a nie JAK. Brak nazw komponentów, numerów klatek czy definicji propsów w specyfikacjach. Etap budowy ma swobodę twórczą w ramach progu jakości. Zobacz "Wzorzec 10: Specyfikacje są kontraktami" w `/_core/CONVENTIONS.md`.

- **Checkpointy**: Etapy kreatywne powinny zatrzymywać się między krokami procesu, by człowiek mógł nimi kierować. Agent kończy jednostkę pracy, przedstawia opcje, a człowiek koryguje kierunek. Zobacz "Wzorzec 11: Checkpointy" w `/_core/CONVENTIONS.md`.

- **Audyty etapów**: Etapy kreatywne i budowy zawierają listę kontrolną jakości, którą agent wykonuje przed zapisem do output/. Każda kontrola ma jednoznaczny warunek zaliczenia. Zobacz "Wzorzec 12: Audyty etapów" w `/_core/CONVENTIONS.md`.

- **Walidacja wartości**: Etapy produkujące treść definiują typy wartości i ustalają, które z nich dany utwór będzie dostarczał, zanim rozpocznie się pisanie. Zobacz "Wzorzec 13: Walidacja wartości" w `/_core/CONVENTIONS.md`.

- **Dokumentacja ponad wyniki**: Dokumenty referencyjne są autorytatywnym źródłem tego, jak budować. Agenci nie czytają innych plików output/, by nauczyć się wzorców. Zobacz "Wzorzec 14: Dokumentacja ponad wyniki" w `/_core/CONVENTIONS.md`.

- **Wspólne stałe**: Workspace'y produkujące kod definiują wspólne pliki stałych (kolory, czcionki, czasy), z których importują wszystkie wyniki. Zobacz "Wzorzec 15: Wspólne stałe" w `/_core/CONVENTIONS.md`.

- **Składnia placeholderów**: `{{SCREAMING_SNAKE_CASE}}` dla zmiennych. `{{?SECTION}}...{{/SECTION}}` dla bloków warunkowych (tylko całe sekcje). Zobacz `/_core/placeholder-syntax.md`.

- **Zasady jakości**: CONTEXT.md poniżej 80 linii, pliki referencyjne poniżej 200 linii, brak myślników długich (em dash), nazwy w formacie małe-litery-z-myślnikami.
