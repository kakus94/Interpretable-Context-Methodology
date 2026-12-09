# Interpretable Context Methodology (ICM)

Struktura folderów jako architektura agenta.

Pełny artykuł naukowy: https://arxiv.org/abs/2603.16021

ICM zastępuje orkiestrację na poziomie frameworka strukturą plików. Ponumerowane foldery reprezentują etapy. Pliki Markdown zawierają prompty i kontekst, które mówią jednemu agentowi AI, jaką rolę ma odegrać w każdym kroku. Efekt: jeden agent, czytający właściwe pliki we właściwym momencie, wykonuje pracę, która wymagałaby w przeciwnym razie wieloagentowego frameworka.

**Autor: Jake Van Clief**

---

## Dlaczego to powstało

Istnieją dobre frameworki agentowe: CrewAI, LangChain, AutoGen i inne. Obsługują orkiestrację wieloetapową, zarządzanie pamięcią, użycie narzędzi i odzyskiwanie po błędach. Działają, ale w ramach własnych struktur, a zmiana tych struktur wymaga pracy programistycznej. Zmiana kolejności kroków, podmiana promptu, dodanie lub usunięcie etapu zwykle oznaczają edycję kodu, zrozumienie abstrakcji i ponowne wdrożenie.

Dla praktyków, których workflow jest sekwencyjny i wymaga przeglądu przez człowieka na każdym etapie, płaszczyzna sterowania może być znacznie prostsza.

ICM opiera się na obserwacji, która jest niemal za prosta, by ją zapisać: jeśli prompty i kontekst dla każdego etapu workflow już istnieją jako pliki w dobrze zorganizowanej hierarchii folderów, nie potrzebujesz wielu agentów ani warstwy koordynacji. Potrzebujesz jednego agenta, który czyta właściwe pliki we właściwym momencie. Struktura folderów mówi mu, co robić w każdym kroku.

To krok wstecz, zanim pójdzie się naprzód. Zasady, dzięki którym potoki Unixa były skuteczne w latach 70., czyli programy robiące jedną rzecz, wyjście jednego staje się wejściem drugiego, zwykły tekst jako uniwersalny interfejs, stosują się wprost do orkiestracji agentów AI dzisiaj.

## Zasady projektowe

Pięć idei, każda zapożyczona z ugruntowanej praktyki.

**Jeden etap, jedno zadanie.** Każdy etap obsługuje jeden krok. Etap badawczy nie pisze, etap piszący nie buduje. Wynika to z zasady Unixa i kryterium ukrywania informacji Parnasa.

**Zwykły tekst jako interfejs.** Etapy komunikują się przez pliki Markdown. Brak formatów binarnych, połączeń z bazą danych i własnościowej serializacji. Każde narzędzie, które czyta plik tekstowy, może uczestniczyć. Każdy człowiek, który potrafi otworzyć edytor tekstu, może sprawdzić lub zmienić dowolny artefakt.

**Warstwowe ładowanie kontekstu.** Agent ładuje tylko kontekst potrzebny do bieżącego etapu. Mniej nieistotnego kontekstu oznacza lepsze wyniki modelu. To zapobieganie, a nie kompresja.

**Każde wyjście to powierzchnia do edycji.** Wynik pośredni każdego etapu to plik, który człowiek może otworzyć, przeczytać, edytować i zapisać, zanim uruchomi się następny etap. System podejmuje to, co człowiek zostawił.

**Konfiguruj fabrykę, nie produkt.** Workspace konfiguruje się raz, z preferencjami użytkownika, marką, stylem i decyzjami strukturalnymi. Potem każde uruchomienie potoku tworzy nowy wynik przy użyciu tej samej konfiguracji.

## Jak to działa

Agenci schodzą w dół przez pięć warstw i zatrzymują się, gdy mają to, czego potrzebują.

```
Warstwa 0: CLAUDE.md           "Gdzie jestem?"               Zawsze ładowana (~800 tokenów)
Warstwa 1: CONTEXT.md          "Dokąd idę?"                  Czytana przy wejściu (~300 tokenów)
Warstwa 2: CONTEXT.md etapu    "Co mam zrobić?"              Czytana dla każdego zadania (~200-500 tokenów)
Warstwa 3: Materiały referencyjne  "Jakie reguły obowiązują?"  Ładowana selektywnie (zależnie od przypadku)
Warstwa 4: Artefakty robocze   "Z czym pracuję?"             Ładowana selektywnie (zależnie od przypadku)
```

Warstwy 3 i 4 to treści, które agent ładuje podczas wykonywania etapu, ale reprezentują różne rodzaje kontekstu. Warstwa 3 to materiał referencyjny: systemy designu, zasady głosu, konwencje budowania, wiedza domenowa. Te pliki są konfigurowane raz podczas setupu i pozostają takie same przy każdym uruchomieniu. To jest fabryka. Warstwa 4 to artefakty robocze: wyniki poprzedniego etapu, materiał źródłowy dostarczony przez użytkownika, wszystko, co dotyczy tego konkretnego uruchomienia. Zmieniają się za każdym razem.

Rozróżnienie ma znaczenie, bo te warstwy wymagają od modelu różnych rzeczy. Materiał z warstwy 3 trzeba przyswoić jako ograniczenia i wzorce: pisz *tak*, używaj *tych* kolorów, stosuj *te* konwencje. Materiał z warstwy 4 trzeba przetworzyć jako wejście: przekształć *ten research* w scenariusz, zamień *ten scenariusz* na specyfikację.

Agent renderujący może potrzebować tylko warstw 0-2. Agent piszący scenariusz schodzi do warstwy 4, by mieć dostęp zarówno do zasad głosu (warstwa 3), jak i materiału źródłowego (warstwa 4). Żaden agent nie czyta wszystkiego. Łączny kontekst dostarczany na danym etapie zwykle mieści się w przedziale od 2 000 do 8 000 tokenów, czyli dobrze w zakresie, w którym obecne modele działają najlepiej.

Dla porównania: podejście monolityczne, w którym wszystkie instrukcje etapów, wszystkie pliki referencyjne i wszystkie poprzednie wyniki ładowane są do jednego promptu, łatwo sięga 30 000-50 000 tokenów, czyli zakresu, w którym modele zaczynają gubić to, co ważne.

Workspace wygląda tak:

```
workspace/
  CONTEXT.md               # Warstwa 1: routing zadań
  stages/
    01-research/
      CONTEXT.md            # Warstwa 2: kontrakt etapu
      references/           # Warstwa 3: materiał referencyjny dla tego etapu
      output/               # Warstwa 4: artefakty robocze
    02-script/
      CONTEXT.md
      references/
      output/
    03-production/
      CONTEXT.md
      references/
      output/
  _config/                  # Warstwa 3: marka, głos, system designu
  shared/                   # Warstwa 3: zasoby wspólne dla etapów
  skills/                   # Warstwa 3: bundlowana wiedza domenowa
  setup/
    questionnaire.md        # Jednorazowy onboarding
```

Numeracja folderów koduje kolejność wykonania. Granice folderów wymuszają rozdzielenie odpowiedzialności. Foldery `output/` to punkty przekazania warstwy 4: wynik etapu 01 staje się dostępnym wejściem dla etapu 02. Jeśli człowiek edytuje plik w `01-research/output/` przed uruchomieniem etapu 02, agent podejmie zmienioną wersję. Foldery `references/` i `_config/` przechowują materiał warstwy 3, czyli stabilną wiedzę, która utrzymuje się między uruchomieniami.

Warstwa 2 to punkt kontrolny. Każdy kontrakt etapu zawiera tabelę Inputs, która precyzyjnie określa, które pliki z warstw 3 i 4 wczytać oraz które sekcje tych plików są istotne. Bez tego zawężenia agent albo załadowałby wszystko, albo zgadywał. Tabela Inputs czyni wybór jawnym, edytowalnym i audytowalnym.

System plików wykonuje pracę, którą w przeciwnym razie wykonałby framework w kodzie. Sekwencjonowanie etapów to numeracja folderów. Zakres kontekstu to hierarchia folderów. Zarządzanie stanem to pliki na dysku. Koordynacja między etapami to wyjście jednego folderu będące wejściem drugiego.

## Kontrakty etapów

Każdy etap definiuje kontrakt w swoim CONTEXT.md, złożony z trzech części: co czyta, co robi i co zapisuje.

```markdown
## Inputs
|| Źródło | Plik/Lokalizacja | Sekcja/Zakres | Dlaczego |
||--------|--------------|---------------|-----|
|| Poprzedni etap | ../01-research/output/ | Cały plik | Materiał źródłowy |
|| Przewodnik stylu | ../../brand-vault/voice-rules.md | Sekcja Voice Rules | Wskazówki tonu |

## Process
1. Przeczytaj wynik researchu
2. Zidentyfikuj kąt narracyjny
3. Napisz scenariusz zgodnie z voice-rules
4. Uruchom kontrole audytowe
5. Zapisz do output/

## Outputs
|| Artefakt | Lokalizacja | Format |
||----------|----------|--------|
|| Scenariusz | output/[slug]-script.md | Markdown z nagłówkiem metadanych |
```

Etapy kreatywne zawierają też **checkpointy** (miejsca, w których agent się zatrzymuje, by człowiek mógł nim pokierować) oraz **audyty** (listy kontrolne jakości, które agent wykonuje przed zapisem wyniku). Nie każdy etap ich potrzebuje. Etapy liniowe, jak ekstrakcja czy renderowanie, często przebiegają bez przerw. Ale każdy etap, w którym model podejmuje decyzje twórcze, korzysta z przynajmniej jednego checkpointu i bramki jakości.

## Obserwowalność

Najbardziej użyteczna właściwość tego podejścia może być tą, która nie została zaprojektowana jako funkcja. Ponieważ każdy wynik pośredni to zwykły plik, system jest domyślnie obserwowalny. Nie trzeba budować warstwy logowania, konfigurować dashboardu ani używać specjalnych narzędzi, by sprawdzić stan potoku. Otwierasz folder i czytasz pliki.

To glass-box workflow AI. Nie stał się przejrzysty dzięki dodaniu warstwy wyjaśnień. Nigdy nie był nieprzejrzysty, bo każdy artefakt to zwykły plik tekstowy, który człowiek może przeczytać.

Jeśli etap 3 daje słabe wyniki, wiesz dokładnie, gdzie szukać. Możesz przeczytać CONTEXT.md etapu, by zobaczyć, jakie instrukcje otrzymał. Możesz przeczytać pliki wejściowe, by zobaczyć, z czym pracował. Możesz edytować wynik i ponownie uruchomić następny etap. Cały stan systemu jest widoczny przez cały czas, bo stanem systemu jest system plików.

## Przenośność

Workspace to folder. Można go skopiować na inną maszynę, zacommitować do Gita, wysłać jako zip lub zsynchronizować przez dowolną usługę chmurową. Zawiera własne prompty, własną strukturę kontekstu i własne definicje etapów. Nie ma serwera do skonfigurowania, środowiska do odtworzenia ani kroku wdrożenia.

Każda zmiana promptu, każda edycja wyniku etapu i każda zmiana konfiguracji jest możliwa do porównania i cofnięcia przez standardową kontrolę wersji. Wyniki etapów można commitować po każdym uruchomieniu, tworząc historię wersji zachowania całego potoku w czasie.

Jeśli zbudujesz workspace dla cotygodniowego raportowania u klienta, przekazanie go oznacza skopiowanie folderu. Klient może go uruchomić, edytować prompty, by dopasować je do zmieniających się potrzeb, i modyfikować etapy bez udziału dewelopera.

## Gdzie to działa

ICM obsługuje sekwencyjne, wieloetapowe workflow, w których człowiek sprawdza wynik na każdym etapie. Potoki produkcji treści. Workflow researchu i analizy. Systemy monitoringu i digestów. Procesy raportowe. Tworzenie materiałów szkoleniowych.

Wspólny mianownik: te workflow są sekwencyjne (krok 2 następuje po kroku 1), podlegają przeglądowi (człowiek powinien sprawdzić wynik każdego kroku) i są powtarzalne (ten sam potok uruchamia się regularnie z innym wejściem).

## Gdzie to nie działa

ICM nie zastępuje wieloagentowych frameworków we wszystkich kontekstach.

**Współpraca wielu agentów w czasie rzeczywistym**, gdzie agenci muszą komunikować się dynamicznie w ciasnych pętlach, wymaga infrastruktury przesyłania wiadomości, jaką zapewniają frameworki takie jak AutoGen. Przekazywanie przez pliki jest dla tego zbyt wolne.

**Systemy o wysokiej współbieżności**, gdzie wielu użytkowników uderza jednocześnie w ten sam potok, potrzebują kolejkowania, izolacji stanu i infrastruktury wdrożeniowej. ICM z założenia działa lokalnie.

**Złożona logika rozgałęzień**, gdzie zautomatyzowane decyzje w trakcie potoku determinują następny krok, jest w ICM niewygodna. Człowiek może podejmować decyzje o rozgałęzieniu między etapami, ale zautomatyzowane rozgałęzienie wymagałoby skryptowania, które przesunęłoby ICM w stronę bycia frameworkiem.

Teza nie brzmi, że ICM zastępuje istniejące narzędzia we wszystkich przypadkach. Teza brzmi, że dla dużej i powszechnej klasy workflow istniejące narzędzia dają więcej złożoności, niż problem wymaga, a ta złożoność ma realne koszty.

## Uwaga o MCP

Warto odróżnić ICM od Model Context Protocol (MCP) Anthropic. MCP standaryzuje sposób, w jaki modele uzyskują dostęp do zewnętrznych narzędzi i źródeł danych, czyli problem integracji między systemami AI a usługami, których potrzebują. ICM dotyczy innej warstwy: jak strukturyzować i dostarczać kontekst agentowi w wieloetapowym workflow. Oba podejścia się uzupełniają. Etap ICM może używać połączeń MCP do dostępu do zewnętrznych usług, a struktura folderów etapu określa, jaki kontekst agent otrzymuje w tym czasie.

---

## Jak zacząć

1. Sklonuj to repozytorium
2. `cd workspaces/script-to-animation` (lub dowolny inny workspace)
3. Otwórz [Claude Code](https://docs.anthropic.com/en/docs/claude-code)
4. Wpisz `setup`
5. Odpowiedz na pytania onboardingu - wszystkie naraz, jednym przebiegiem
6. Twoje odpowiedzi wypełnią pliki workspace'u
7. Zacznij produkcję - podaj agentowi temat i przejdź przez etapy

Każdy etap tworzy plik wyjściowy. Możesz go edytować przed przejściem dalej. Następny etap czyta to, co po sobie zostawiłeś.

## Dostępne workspace'y

| Workspace | Co robi | Etapy |
|-----------|-------------|--------|
| [script-to-animation](workspaces/script-to-animation/) | Pomysł na treść przez pisanie scenariusza, specyfikację animacji i kod Remotion | 3 |
| [course-deck-production](workspaces/course-deck-production/) | Materiał nieustrukturyzowany (PDF-y, artykuły, notatki) w dopracowane prezentacje PowerPoint | 5 |
| [workspace-builder](workspaces/workspace-builder/) | Budowa nowego workspace'u ICM dla dowolnej dziedziny | 5 |

## Zbuduj własny workspace

Workspace-builder to workspace, którego wynikiem jest nowy workspace. Stosuje konwencje ICM, by tworzyć workspace'y zgodne z konwencjami ICM.

1. `cd workspaces/workspace-builder`
2. Wpisz `setup`, by opisać swoją dziedzinę
3. Przejdź przez pięć etapów: discovery, mapping, scaffolding, projektowanie kwestionariusza i walidację
4. Wynikiem jest kompletny, gotowy do użycia workspace

Wzorzec przenosi się na dowolny powtarzalny, wieloetapowy workflow: generowanie raportów, procedury audytowe, tworzenie programu nauczania, dokumentowanie kodu lub dowolny proces, w którym ktoś wykonuje tę samą sekwencję kroków z każdym razem innym materiałem wejściowym.

## Konwencje

Każdy workspace stosuje 15 wzorców zdefiniowanych w [`_core/CONVENTIONS.md`](_core/CONVENTIONS.md). To stare idee: rozdzielenie odpowiedzialności, jednokierunkowe zależności, kanoniczne źródła, architektura pipe-and-filter, zastosowane do konkretnego problemu strukturyzowania kontekstu dla agentów AI.

### Architektura

- **Kontrakty etapów** - Każdy CONTEXT.md etapu ma Inputs, Process i Outputs. Na tyle proste, że każdy je przeczyta. Na tyle ustrukturyzowane, że agent może je wiernie wykonać.
- **Przekazania między etapami** - Foldery wyjściowe łączą etapy. Edytujesz dowolne wyjście, a następny etap podejmuje twoje zmiany.
- **Jednokierunkowe referencje** - Jeśli A odwołuje się do B, B nie odwołuje się do A. Zapobiega to cyklicznym zależnościom i skaluje się liniowo.
- **Selektywne kierowanie do sekcji** - Tabele Inputs w CONTEXT.md określają, które sekcje których plików wczytać. Nie cały plik. Sekcję, której potrzebujesz.
- **Kanoniczne źródła** - Każda informacja ma jedno miejsce. Inne pliki wskazują na nie. Gdy ta sama reguła istnieje w dwóch plikach, zaczynają się rozjeżdżać.

### Jakość

- **Specyfikacje są kontraktami** - Etapy specyfikacji definiują CO i KIEDY. Nie opisują JAK. Etap budowy ma swobodę twórczą w ramach progu jakości zdefiniowanego przez system designu.
- **Checkpointy** - Etapy kreatywne zatrzymują się, by człowiek mógł nimi kierować. Agent kończy jednostkę pracy, przedstawia opcje, a człowiek koryguje kierunek przed rozpoczęciem następnej.
- **Audyty etapów** - Listy kontrolne jakości, które agent wykonuje po zakończeniu etapu, ale przed zapisem wyniku. Każde sprawdzenie ma jednoznaczny warunek zaliczenia.
- **Walidacja wartości** - Etapy treściowe definiują, jakie typy wartości może dostarczyć ich wynik. Typy wartości są ustalane przed rozpoczęciem pracy twórczej.
- **Dokumentacja ponad wyniki** - Dokumenty referencyjne (system designu, konwencje budowania, reguły skilli) są autorytatywnym źródłem tego, jak budować. Agenci nie czytają poprzednich wyników, by nauczyć się wzorców. Wczesne wyniki są najgorsze. Jeśli przyszli agenci się z nich uczą, jakość nigdy nie rośnie.

### Onboarding

- **Projektowanie kwestionariusza** - Płaski, jednorazowy, tylko na poziomie systemu. Konfiguruj fabrykę, nie produkt. Pytania o głos wyciągają konkretne przykłady, a nie opisy.
- **Wspólne stałe** - Workspace'y produkujące kod definiują wspólne pliki stałych, z których importują wszystkie wyniki. Zmień wartość raz, zaktualizuje się wszędzie.

## Wkład w projekt

**Nowe workspace'y to główny wkład.** Jeśli masz powtarzalny workflow, który korzysta z etapowej automatyzacji AI z udziałem człowieka, prawdopodobnie pasuje tutaj.

### Jak dodać workspace

1. Zrób fork repozytorium
2. Użyj workspace-buildera do stworzenia workspace'u:
   ```
   cd workspaces/workspace-builder
   # Wpisz "setup", opisz swoją dziedzinę, przejdź przez wszystkie 5 etapów
   ```
3. Builder wygeneruje zwalidowany workspace w `workspaces/[twój-workspace]/`
4. Przetestuj: uruchom `setup` w nowym workspace'ie, a potem przejdź potok przynajmniej raz
5. Otwórz PR

### Co czyni dobry workspace

- **Powtarzalny workflow.** Coś, co ty lub inni uruchomicie wiele razy, a nie jednorazowe zadanie.
- **Wyraźne granice etapów.** Każdy etap daje odrębny artefakt, który człowiek może chcieć sprawdzić lub edytować przed przejściem dalej.
- **Konfiguracja na poziomie systemu.** Kwestionariusz konfiguruje system produkcyjny (tożsamość, design, preferencje), a nie konkretne uruchomienie.
- **Stosuje konwencje ICM.** Workspace-builder wymusza to automatycznie. Pełna specyfikacja w [`_core/CONVENTIONS.md`](_core/CONVENTIONS.md).

### Lista kontrolna PR

- [ ] Workspace zbudowany przy użyciu workspace-buildera (nie ręcznie składany)
- [ ] `setup` uruchamia się bez błędów i wszystkie placeholdery są rozwiązane
- [ ] Przynajmniej jedno pełne uruchomienie od początku do końca zakończyło się sukcesem
- [ ] Brak zacommitowanych wyników etapów (foldery output zawierają tylko `.gitkeep`)
- [ ] Wszystkie pliki CONTEXT.md mają mniej niż 80 linii
- [ ] Wszystkie pliki referencyjne mają mniej niż 200 linii
- [ ] Etapy kreatywne mają przynajmniej jeden checkpoint i sekcję audytu
- [ ] Brak cyklicznych zależności między etapami

### Inne wkłady

- **Poprawki błędów** w istniejących workspace'ach lub konwencjach
- **Ulepszenia** samego workspace-buildera
- **Nowe wzorce** do `_core/CONVENTIONS.md` (najpierw zaproponuj je w issue)

## Pochodzenie

ICM wyrósł z [systemu produkcji treści](https://github.com/RinDig/Content-Agent-Routing-Promptbase), który stosuje rozdzielenie odpowiedzialności do okien kontekstowych AI zamiast do modułów kodu. System ten prowadzi pełną operację contentową: scenariusze, specyfikacje animacji, budowy Remotion, zarządzanie marką. ICM to wersja ogólnego przeznaczenia - wyekstrahowane wzorce strukturalne, dzięki którym każdy może budować własne workflow.

Wykład akademicki: [Model Workspace Protocol: Folder Structure as Agent Architecture](link-to-paper) (Van Clief, 2026).

## Licencja

Licencja MIT. Szczegóły w [LICENSE](LICENSE).
