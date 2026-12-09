# Konwencje MWP

Zasady budowania i utrzymania workspace'ów MWP. To kanoniczne źródło. Każdy workspace stosuje te wzorce.

---

## Pięciowarstwowa architektura routingu

Agenci schodzą w dół przez warstwy. Zatrzymują się, gdy mają to, czego potrzebują.

```
Warstwa 0: CLAUDE.md           -> "Gdzie jestem?"               (zawsze ładowana, ~800 tokenów)
Warstwa 1: CONTEXT.md          -> "Dokąd idę?"                  (czytana przy wejściu, ~300 tokenów)
Warstwa 2: CONTEXT.md etapu    -> "Co mam zrobić?"              (czytana dla każdego zadania, ~200-500 tokenów)
Warstwa 3: Materiały referencyjne -> "Jakie reguły obowiązują?" (ładowane selektywnie, zależnie od przypadku)
Warstwa 4: Artefakty robocze   -> "Z czym pracuję?"             (ładowane selektywnie, zależnie od przypadku)
```

**Warstwa 0 -- CLAUDE.md** jest automatycznie ładowana przez Claude Code do każdej rozmowy. Zawiera mapę folderów, konwencje nazw i tabelę routingu wskazującą pliki na poziomie workspace'u. Jeden na workspace.

**Warstwa 1 -- główny CONTEXT.md** to pierwszy plik, który agent czyta po wejściu do workspace'u. Zawiera tabelę routingu zadań, która mapuje typy zadań na konkretne foldery etapów. Jeden na workspace.

**Warstwa 2 -- CONTEXT.md etapów** znajdują się w folderach etapów. Zawierają definicję zakresu, tabele tego, co wczytać, i krok po kroku proces. Jeden na etap. Warstwa 2 jest punktem kontroli systemu -- jej tabela Inputs określa dokładnie, które pliki z warstw 3 i 4 agent wczytuje.

**Warstwa 3 -- materiały referencyjne** to trwały kontekst: systemy designu, zasady głosu, konwencje budowania, przewodniki stylu, wiedza domenowa zapakowana jako pliki skilli. Te pliki są konfigurowane raz podczas setupu workspace'u i pozostają stabilne przy każdym uruchomieniu potoku. Znajdują się w folderach `references/` w etapach, w folderach konfiguracyjnych na poziomie workspace'u (jak `brand-vault/` czy `design-system/`), w `shared/` i w `skills/`. Większe kolekcje referencji mogą mieć własne pliki routingu CONTEXT.md, które pomagają agentom poruszać się po kolekcji.

**Warstwa 4 -- artefakty robocze** to kontekst jednego uruchomienia: wyniki poprzednich etapów, materiał źródłowy dostarczony przez użytkownika, wszystko, co dotyczy tego konkretnego przebiegu. Pliki te powstają i są zużywane podczas wykonania, a zmieniają się przy każdym uruchomieniu potoku. Znajdują się w folderach `output/`.

Rozróżnienie warstw 3 i 4 ma znaczenie, bo wymagają od modelu czegoś innego. Materiał warstwy 3 trzeba przyswoić jako ograniczenia i wzorce: pisz tak, używaj tych kolorów, stosuj te konwencje. Materiał warstwy 4 trzeba przetworzyć jako wejście: zamień ten research w scenariusz, przekształć ten scenariusz w specyfikację. Warstwa 3 to fabryka. Warstwa 4 to produkt.

Agent renderujący może potrzebować tylko warstw 0-2. Agent piszący scenariusz schodzi do warstwy 4, żeby mieć dostęp zarówno do zasad głosu (warstwa 3), jak i do materiału źródłowego (warstwa 4). Żaden agent nie czyta wszystkiego.

Każdy token nieistotnego kontekstu to token rozproszonej uwagi. Pliki CLAUDE.md workspace'ów powinny jawnie mapować każde zadanie na jego minimalny zestaw plików. Wczytywanie większej ilości kontekstu nie poprawia wyników. Pogarsza je.

---

## Wzorzec 1: Kontrakty etapów

Każdy CONTEXT.md etapu ma ten sam trzyczęściowy kształt:

```markdown
## Inputs

| Źródło | Plik/Lokalizacja | Sekcja/Zakres | Dlaczego |
|--------|--------------|---------------|-----|
| ... | ... | ... | ... |

## Process

1. Krok pierwszy
2. Krok drugi
3. Krok trzeci

## Outputs

| Artefakt | Lokalizacja | Format |
|----------|----------|--------|
| ... | ... | ... |
```

To jest kontrakt. Jest na tyle prosty, że nietechniczny użytkownik może go przeczytać i zrozumieć, co się dzieje. Jest na tyle ustrukturyzowany, że agent może go wiernie wykonać. Każdy etap ma dokładnie ten kształt. Bez wyjątków.

---

## Wzorzec 2: Przekazania między etapami przez foldery wyjściowe

Każdy etap ma podfolder `output/`. Agent zapisuje tam swój artefakt. Następny etap czyta z folderu `output/` poprzedniego etapu.

Konwencja:
- Etap N produkuje: `stages/0N-nazwa/output/nazwa-artefaktu.md`
- CONTEXT.md etapu N+1 mówi: "Przeczytaj `../0N-nazwa/output/nazwa-artefaktu.md` jako swoje wejście"

To jest przekazanie. Człowiek może otworzyć plik wyjściowy, edytować go, a następny etap podejmie zmienioną wersję. Brak zarządzania stanem. Brak warstwy orkiestracji. Tylko pliki w przewidywalnych miejscach.

Nazewnictwo plików w folderach wyjściowych: `[slug-tematu]-[typ-artefaktu].md`
- Przykład: `hello-world-script.md`, `hello-world-spec.md`

---

## Wzorzec 3: Jednokierunkowe referencje

Każdy folder wskazuje na zewnątrz, na to, czego potrzebuje. Żaden folder nie wskazuje z powrotem.

Jeśli etap 03 odwołuje się do rejestru komponentów etapu 02, etap 02 NIE odwołuje się do niczego w etapie 03. Jeśli brand-vault jest używany przez wiele etapów, brand-vault NIE odwołuje się do żadnego etapu.

Zapobiega to wzrostowi liczby referencji z kwadratową złożonością, gdy system się skaluje. Przy dodawaniu nowej referencji sprawdź: "Czy plik docelowy już odwołuje się do mojego folderu?" Jeśli tak, przebuduj strukturę.

---

## Wzorzec 4: Selektywne kierowanie do sekcji

Tabele Inputs w CONTEXT.md nie mówią tylko "wczytaj voice-rules.md". Mówią "wczytaj sekcję Voice Rules z voice-rules.md".

Dzięki temu koszt tokenów jest niski. Plik na 150 linii może mieć tylko 60 linii praktycznych reguł dla konkretnego etapu. Pozostałe 90 linii uzasadnień strategicznych nie jest wczytywane.

Format w tabelach Inputs w CONTEXT.md:

```
| Plik | Sekcja do wczytania | Dlaczego |
|------|----------------|-----|
| voice-rules.md | "Voice Rules" do "What the Voice Is NOT" | Wskazówki tonu |
| identity.md | Sekcje "One-Sentence Brand" i "Audience" | Kontekst odbiorcy |
```

Gdy potrzebny jest cały plik, w kolumnie Sekcja/Zakres wpisz "Full file" (Cały plik).

---

## Wzorzec 5: Kanoniczne źródła

Każda informacja ma JEDNO miejsce. Inne pliki wskazują na nie. Nie powielają jej.

Jeśli musisz zaktualizować regułę, aktualizujesz ją w jednym miejscu. Każdy inny plik ma wskaźnik. Jeśli znajdziesz tę samą informację w dwóch plikach, jeden z nich powinien zostać zastąpiony odwołaniem do drugiego.

Test: przeszukaj repozytorium pod kątem konkretnej frazy. Jeśli pojawia się w więcej niż jednym pliku i oba wystąpienia mają być autorytatywne, jedno musi stać się wskaźnikiem.

---

## Wzorzec 6: CONTEXT.md = routing, a nie treść

Pliki CONTEXT.md odpowiadają na trzy pytania:
1. Czym jest ten folder?
2. Co wczytuję?
3. Jaki jest proces?

Nigdy nie zawierają faktycznego materiału referencyjnego. Żadnych definicji. Żadnych reguł. Żadnych rozbudowanych przykładów. Żadnych wytycznych dotyczących głosu. Dzięki temu są małe (25-80 linii) i nie dezaktualizują się, gdy treść, którą inaczej by powielały, zostanie zaktualizowana.

Jeśli piszesz w CONTEXT.md więcej niż jedno zdanie opisu, ta treść należy do osobnego pliku, na który wskazuje CONTEXT.md.

---

## Wzorzec 7: Wymagania narzędziowe

Niektóre etapy wymagają zewnętrznych narzędzi (Node.js, LibreOffice, ffmpeg itd.). Przewodniki instalacji tych narzędzi znajdują się w folderze `references/` etapu, który ich używa (np. `stages/03-build/references/remotion-setup.md`).

Przewodniki instalacji pisane są dla kogoś, kto nigdy nie instalował tego narzędzia: czym jest (jedno zdanie), kroki instalacji, jak sprawdzić, czy działa, i jak workspace z niego korzysta.

Jeśli narzędzie jest potrzebne wielu etapom, może znajdować się w `shared/`. Proces `setup` powinien sprawdzić, jakich narzędzi wymagają odpowiedzi użytkownika, i wskazać właściwy przewodnik.

Uwaga: gdy workspace zawiera skille (wzorzec 9), wiele narzędzi, które wymagałyby osobnych wymagań wstępnych (skrypty, biblioteki, narzędzia pomocnicze), jest dołączonych w folderze skilla. Tylko narzędzia wymagające instalacji systemowej (Node.js, Python, LibreOffice) nadal potrzebują przewodników.

---

## Słowa kluczowe wyzwalające

Każdy workspace rozpoznaje te wyzwalacze:

**`setup`** -- Uruchamia kwestionariusz onboardingu. Agent czyta `setup/questionnaire.md`, zadaje pytania w formie rozmowy, zbiera odpowiedzi, zastępuje placeholdery w całym workspace'ie i weryfikuje, że nie zostały żadne placeholdery.

**`status`** -- Pokazuje postęp potoku. Agent skanuje wszystkie foldery `stages/*/output/` i renderuje diagram potoku w ASCII:

```
Status potoku: [nazwa-workspace'u]

  [01-nazwa-etapu]  ------>  [02-nazwa-etapu]  ------>  [03-nazwa-etapu]
     ZAKOŃCZONY                 OCZEKUJE                  OCZEKUJE
  (artefakt.md)              (pusty)                  (pusty)
```

Dla każdego etapu: jeśli folder wyjściowy zawiera pliki (inne niż .gitkeep), etap jest ZAKOŃCZONY i wypisywane są nazwy plików. Jeśli folder wyjściowy jest pusty lub zawiera tylko .gitkeep, etap OCZEKUJE.

Workspace'y mogą definiować dodatkowe słowa kluczowe wyzwalające we własnym CLAUDE.md.

---

## Konwencje nazw

- Foldery i pliki: `małe-litery-z-myślnikami` (lowercase-with-hyphens)
- Foldery etapów: numer z zerami wiodącymi: `01-`, `02-`, `03-`
- Placeholdery: `{{SCREAMING_SNAKE_CASE}}`
- Artefakty wyjściowe: `[slug-tematu]-[typ-artefaktu].md`
- Bez spacji w nazwach plików i folderów

---

## Wzorzec 8: Projektowanie kwestionariusza

Kwestionariusze onboardingu konfigurują system produkcyjny, a nie konkretne uruchomienie. Obowiązują następujące zasady:

1. **Płaska struktura.** Bez grupowania w kategorie. Tylko ponumerowana lista pytań.
2. **Wszystko naraz.** Każde pytanie pojawia się w jednym przebiegu. Użytkownik powinien móc odpowiedzieć na wszystko w jednej wiadomości.
3. **Tylko poziom systemu.** Pytania konfigurują rzeczy, które są takie same przy każdym uruchomieniu: tożsamość, markę, design, preferencje narzędzi, domyślny workflow. Szczegóły pojedynczego uruchomienia (nazwa projektu, temat, odbiorca, zakres) są zbierane rozmownie na początku każdego przebiegu potoku przez etap wejściowy.
4. **Wyprowadzaj, nie pytaj.** Jeśli pole można wywnioskować z innej odpowiedzi, agent wypełnia je sam. Wyprowadzone pola wypisz pod pytaniem, od którego zależą. Nie dodawaj osobnego pytania.
5. **Rozsądne wartości domyślne.** Każde pytanie powinno mieć wartość domyślną lub przykład, żeby użytkownik mógł pominąć to, czego nie potrzebuje.
6. **Pytaj raz, nigdy ponownie.** Po setupie użytkownik nie powinien już widzieć tych pytań. Odpowiedzi trwale wpisują się w pliki workspace'u.

Szablon kwestionariusza `_core/templates/questionnaire-template.md` koduje te zasady.

---

## Wzorzec 9: Dołączone skille

Workspace'y mogą dołączać skille Claude Code bezpośrednio do folderu `skills/`. Daje to agentom wiedzę domenową (API, dobre praktyki, przykłady kodu) bez konieczności instalowania skilli globalnie przez użytkownika.

```
workspace/
├── skills/
│   ├── [nazwa-skilla]/          (skopiowany z ~/.claude/skills/ lub sklonowany z GitHuba)
│   │   ├── SKILL.md           (punkt wejścia skilla)
│   │   ├── rules/             (szczegółowe pliki reguł, jeśli są)
│   │   └── scripts/           (skrypty pomocnicze, jeśli są)
│   └── [inny-skill]/
│       └── SKILL.md
```

**Wykrywanie:** Podczas budowy workspace'u (etap 01) builder identyfikuje odpowiednie skille, przeszukując:
1. `~/.claude/skills/` i `~/.agents/skills/` w poszukiwaniu lokalnie zainstalowanych skilli
2. GitHub w poszukiwaniu repozytoriów skilli pasujących do dziedziny workspace'u (np. "remotion skill", "pptx skill")
3. Prezentując kandydatów użytkownikowi do wyboru

**Dołączanie:** Wybrane skille są kopiowane (lokalnie) lub klonowane (z GitHuba) do folderu `skills/` workspace'u podczas scaffoldingu (etap 03). Dzięki temu workspace jest samodzielny.

**Odwoływanie się:** Pliki CONTEXT.md etapów odwołują się do skilli w tabeli Inputs:

```
| Skill | `../../skills/[nazwa]/SKILL.md` | Indeks, potem wczytuj reguły w miarę potrzeby | [Co zapewnia] |
```

Skille zastępują własne dokumenty referencyjne, gdy oficjalny skill obejmuje ten sam obszar. Pliki specyficzne dla workspace'u (systemy designu, konfiguracja marki, konwencje budowania) trzymaj obok skilli, a nie wewnątrz nich.

**Kiedy NIE dołączać:** Nie dołączaj skilli dotyczących wyłącznie samego Claude Code (np. skill-creator, mcp-builder). Dołączaj tylko skille dające wiedzę domenową, której agenci workspace'u potrzebują w czasie działania.

---

## Wzorzec 10: Specyfikacje są kontraktami

Etapy specyfikacji definiują, CO ma osiągnąć wynik i KIEDY coś się dzieje. Nie opisują, JAK to zaimplementować. Etap budowy ma swobodę twórczą w ramach progu jakości zdefiniowanego przez system designu.

Specyfikacja zawiera:
- **Mapę bitów** z przybliżonymi czasami trwania, narracją i nastrojem
- **Filozofię wizualną** opisującą, co wyciszony widz powinien zrozumieć
- **Kluczowe momenty**, które MUSZĄ wybrzmieć, i powód, dla którego każdy z nich ma znaczenie
- **Punkty synchronizacji audio** mapujące słowa narracji na zdarzenia wizualne
- **Przepływ kolorów** z dominującym kolorem i nastrojem dla każdej sceny

Specyfikacja NIE zawiera: numerów klatek, nazw komponentów, pozycji w pikselach, konfiguracji spring ani definicji propsów. To decyzje implementacyjne, które należą do etapu budowy.

---

## Wzorzec 11: Checkpointy

Etapy kreatywne powinny zawierać przynajmniej jeden checkpoint, w którym agent się zatrzymuje, a człowiek kieruje pracą. Agent kończy pełną jednostkę pracy, przedstawia opcje lub szkic, a człowiek koryguje kierunek, zanim rozpocznie się następna jednostka. Checkpointy idą między krokami procesu, a nie wewnątrz nich.

Nie każdy etap potrzebuje checkpointów. Etapy liniowe (ekstrakcja, renderowanie, walidacja) często przebiegają bez przerw. Etapy kreatywne (pisanie, design, ideacja) korzystają z przynajmniej jednego.

Sekcja Checkpoints w CONTEXT.md etapu to tabela:

```
| Po kroku | Agent pokazuje | Człowiek decyduje |
|------------|---------------|---------------|
| [nr kroku] | [co pokazać] | [co wybrać] |
```

---

## Wzorzec 12: Audyty etapów

Etapy kreatywne i budowy powinny zawierać sekcję Audit: listę kontrolną, którą agent wykonuje po zakończeniu procesu, ale przed zapisem do `output/`. Audyty wychwytują problemy jakościowe, zanim rozprzestrzenią się na kolejne etapy. Każda kontrola powinna być na tyle konkretna, by wynik zaliczenia lub niezaliczenia był jednoznaczny.

Nie każdy etap potrzebuje audytu. Etapy ekstrakcji danych lub konwersji plików mogą na tym nie zyskać. Etapy kreatywne i budowy niemal zawsze korzystają.

Sekcja Audit w CONTEXT.md etapu to tabela:

```
| Kontrola | Warunek zaliczenia |
|-------|---------------|
| [Nazwa kontroli] | [Jak wygląda "zaliczenie"] |
```

Jeśli którakolwiek kontrola nie przejdzie, agent poprawia wynik przed zapisem do `output/`.

---

## Wzorzec 13: Walidacja wartości

Etapy produkujące treść powinny definiować, jakie typy wartości może dostarczyć ich wynik. Zanim zacznie się główna praca twórcza (najlepiej na checkpointcie), agent i człowiek powinni uzgodnić, które typy wartości ten konkretny utwór ma spełniać. Zapobiega to wynikom, które są "interesujące, ale nic nie robią".

Typy wartości są specyficzne dla workspace'u. Workspace z treściami może używać: NOWATORSKIE, PRZYDATNE, GENERUJĄCE PYTANIA, INTERESUJĄCE. Workspace szkoleniowy może używać: UCZY, ĆWICZY, WYZWANIE. Ramy są zdefiniowane raz w pliku referencyjnym i używane na każdym checkpoincie.

---

## Wzorzec 14: Dokumentacja ponad wyniki

Dokumenty referencyjne (system designu, konwencje budowania, reguły skilli) są autorytatywnym źródłem tego, jak budować. Wyniki poprzednich etapów w folderach `output/` są artefaktami, a nie szablonami. Agenci nie powinni czytać innych wyników, żeby nauczyć się wzorców.

Zapobiega to kopiowaniu ze starszej, gorszej pracy i gwarantuje, że dokumenty pozostają jedynym źródłem prawdy o standardach jakości. Wczesne wyniki są najgorsze. Jeśli przyszli agenci się z nich uczą, jakość nigdy nie rośnie.

---

## Wzorzec 15: Wspólne stałe

Workspace'y produkujące kod powinny definiować wzorzec stałych. Wartości konfigurowalne (kolory, czcionki, czasy, układ) znajdują się we wspólnych plikach, z których importują wszystkie wyniki budowania. Kwestionariusz wypełnia te pliki raz podczas onboardingu. Zmień wartość raz, a zaktualizuje się wszędzie.

Jest to Wzorzec 5 (Kanoniczne źródła) zastosowany do wartości w kodzie. Bez wspólnych stałych ten sam kod heksadecymalny lub nazwa czcionki jest zahardkodowana w każdym pliku wynikowym. Zmiana koloru marki oznacza wyszukiwanie i zamianę we wszystkich plikach, jakie kiedykolwiek powstały.

Dla workspace'ów niekodowych (pisanie treści, projektowanie kursów) ten wzorzec nie ma zastosowania. Wspólne wartości znajdują się w dokumentach referencyjnych.

---

## Wytyczne jakości

- Pliki CONTEXT.md: poniżej 80 linii
- Pliki referencyjne: poniżej 200 linii (jeśli są dłuższe, podziel je na kilka plików)
- Pisz prostym językiem. Unikaj żargonu. Jeśli termin wymaga wyjaśnienia, jest zbyt specjalistyczny.
- Nigdzie w repozytorium nie używaj myślników długich (em dash)
- Każdy folder, który ma przetrwać, ale zaczyna pusty, dostaje plik `.gitkeep`
- Każdy plik markdown powinien być czytelny dla kogoś, kto rozumie markdown i podstawy gita, ale nie ma głębokiego zaplecza inżynierskiego
