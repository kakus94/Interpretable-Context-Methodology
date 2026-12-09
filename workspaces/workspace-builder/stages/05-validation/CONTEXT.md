# Etap 05: Walidacja

Sprawdź wygenerowany workspace pod kątem konwencji MWP i napraw problemy, zanim workspace zostanie wydany.

## Inputs

| Źródło | Plik/Lokalizacja | Sekcja/Zakres | Dlaczego |
|--------|--------------|---------------|-----|
| Wynik scaffoldingu | `../03-scaffolding/output/` | Cały wygenerowany workspace | Workspace do walidacji |
| Wynik kwestionariusza | `../04-questionnaire-design/output/questionnaire.md` | Cały plik | Sprawdzenie pokrycia placeholderów |
| Konwencje bazowe | `/_core/CONVENTIONS.md` | Cały plik | Reguły, względem których walidujemy |
| Składnia placeholderów | `/_core/placeholder-syntax.md` | Cały plik | Reguły sekcji warunkowych |

## Process

Wykonaj każdą kontrolę poniżej. Zapisz wynik zaliczenia lub niezaliczenia i znalezione problemy.

1. **Spójność odwołań.** Każda ścieżka pliku wymieniona w tabeli Inputs dowolnego CONTEXT.md musi wskazywać na istniejący plik w wygenerowanym workspace'ie. Wypisz zepsute odwołania.
2. **Brak cyklicznych zależności.** Prześledź graf referencji. Jeśli etap A odwołuje się do etapu B, etap B nie może odwoływać się do etapu A (bezpośrednio ani przez inne etapy). Narysuj graf zależności i potwierdź, że jest skierowanym grafem acyklicznym.
3. **Pokrycie placeholderów.** Przeskanuj wszystkie pliki markdown w poszukiwaniu wzorców `{{PLACEHOLDER}}`. Każdy znaleziony placeholder musi mieć odpowiadające pytanie w kwestionariuszu. Każde pytanie musi odwoływać się do co najmniej jednego pliku zawierającego jego placeholder. Wypisz osierocone placeholdery lub osierocone pytania.
4. **Poprawność sekcji warunkowych.** Każdy blok `{{?SECTION}}...{{/SECTION}}` musi obejmować całą sekcję (nagłówek i całą treść pod nim). Brak warunkowych wstawek w linii. Oznacz naruszenia.
5. **Ciąg przekazań między etapami.** Sprawdź, czy ciąg jest nieprzerwany: lokalizacja wyjścia etapu N musi odpowiadać temu, do czego odwołuje się tabela Inputs etapu N+1. Wypisz ciąg i oznacz luki.
6. **Czystość CONTEXT.md.** Sprawdź, czy żaden plik CONTEXT.md nie zawiera właściwej treści referencyjnej (definicji, rozbudowanych reguł, przykładów, wytycznych). Powinny zawierać tylko: tytuł, opis, tabelę Inputs, kroki Process, tabelę Checkpoints (opcjonalnie), tabelę Audit (opcjonalnie) i tabelę Outputs.
7. **Checkpointy w etapach kreatywnych.** Sprawdź, czy etapy wykonujące pracę kreatywną (pisanie, design, ideacja) mają przynajmniej jeden checkpoint. Sprawdź, czy tabele checkpointów odwołują się do istniejących numerów kroków procesu. Etapy liniowe (ekstrakcja, renderowanie, walidacja) mogą pominąć checkpointy.
8. **Audyty w etapach kreatywnych i budowy.** Sprawdź, czy etapy wykonujące pracę kreatywną lub budowę mają sekcję Audit z konkretnymi, jednoznacznymi warunkami zaliczenia. Sprawdź, czy audyt uruchamia się po krokach procesu i przed zapisem wyniku.
9. **Czystość kontraktu w etapach specyfikacji.** Jeśli workspace ma etap specyfikacji, sprawdź, czy jego format wyjściowy definiuje CO i KIEDY, a nie JAK. Sprawdź pliki referencyjne specyfikacji pod kątem nazw komponentów, numerów klatek, definicji propsów lub konfiguracji spring. To szczegóły implementacyjne, które należą do etapu budowy.
10. **Kontrola liczby linii.** Oznacz każdy CONTEXT.md powyżej 80 linii. Oznacz każdy plik referencyjny powyżej 200 linii.
11. **Konwencje nazw.** Wszystkie nazwy folderów i plików to małe litery z myślnikami. Foldery etapów używają numerów z zerami wiodącymi (01-, 02-). Puste foldery output/ mają pliki .gitkeep.
12. **Wymagania narzędziowe.** Jeśli workspace ma folder prerequisites/ lub przewodniki instalacji narzędzi: sprawdź, czy prerequisites/CONTEXT.md wymienia każde narzędzie, czy każde wymienione narzędzie ma przewodnik, czy przewodniki zawierają kroki instalacji i polecenia weryfikacyjne oraz czy kwestionariusz pyta, czy potrzebne są opcjonalne narzędzia (żeby można było usunąć etapy warunkowe).
13. **Skan jakości.** Sprawdź myślniki długie (zastąp -- ), żargon bez wyjaśnienia i problemy z formatowaniem markdown.

Jeśli znajdziesz problemy, napraw je w plikach wygenerowanego workspace'u, a następnie ponownie uruchom nieudane kontrole, by potwierdzić poprawkę.

## Outputs

| Artefakt | Lokalizacja | Format |
|----------|----------|--------|
| Raport walidacji | `output/validation-report.md` | Lista kontrolna z wynikiem dla każdej kontroli, znalezionymi problemami i zastosowanymi poprawkami |
