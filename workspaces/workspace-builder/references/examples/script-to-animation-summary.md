# Przykładowy workspace: Script-to-Animation

Skondensowane podsumowanie workspace'u script-to-animation. Używaj go jako odniesienia przy budowie nowych workspace'ów, by zrozumieć, jak wygląda ukończony workspace MWP.

---

## Przegląd

**Co robi:** Prowadzi pomysł na treść przez trzy etapy do animowanego wideo.
**Etapy:** 3 (pisanie scenariusza, specyfikacja animacji, budowa kodu)
**Docelowy użytkownik:** Twórcy treści, którzy produkują edukacyjne i objaśniające materiały wideo
**Dołączone skille:** remotion-best-practices (API Remotion, 35 plików reguł), frontend-design (filozofia designu)

---

## Podsumowanie etapów

### 01-script: Temat do gotowego scenariusza
- **Wejście:** Temat lub pomysł na treść od użytkownika
- **Załadowane referencje:** Zasady głosu (Twarde ograniczenia, Reguły zdań, Tempo), tożsamość marki, system haczyków, szablony scenariuszy, filary treści (tylko odpowiedni filar), ramy wartości, specyfikacje platform
- **Checkpointy:**
  - Po ideacji: agent przedstawia 3-5 kątów koncepcji z tagami slotów wartości, człowiek wybiera kierunek
  - Po briefie wartości: agent przedstawia koncepcję + sloty wartości + format + haczyk + zakończenie, człowiek potwierdza
- **Audyt:** Naruszenia ograniczeń głosu, dostarczanie wartości, czas haczyka, jakość zakończenia, punkty zatrzymania uwagi (brak 5-sekundowej przerwy bez punktu), test udostępnienia
- **Wyjście:** Scenariusz w markdown z nagłówkiem metadanych (filar, typ haczyka, szablon, sloty wartości, czas trwania, platforma)
- **Powierzchnia edycji dla człowieka:** Gotowy scenariusz. Użytkownik może przepisać linie, zmienić haczyk, dostosować czas.

### 02-spec: Scenariusz do specyfikacji animacji
- **Wejście:** Gotowy scenariusz z 01-script/output/
- **Załadowane referencje:** Format specyfikacji (styl kontraktu), system designu (kolory, typografia), przewodnik po animacji, skill frontend-design
- **Audyt:** Test wyciszenia, jedna koncepcja na bit, czystość kontraktu (zero nazw komponentów i numerów klatek), zidentyfikowane kluczowe momenty, punkty synchronizacji audio, przepływ kolorów
- **Wyjście:** Specyfikacja w formacie kontraktu z mapą bitów, filozofią wizualną, kluczowymi momentami, punktami synchronizacji audio i przepływem kolorów
- **Powierzchnia edycji dla człowieka:** Plik specyfikacji. Użytkownik może dostosować czas, zmienić koncepcje wizualne, dopracować łuk kolorów.
- **Kluczowa zasada:** Specyfikacja definiuje CO i KIEDY, a nie JAK. Brak nazw komponentów, numerów klatek, pozycji w pikselach i definicji propsów.

### 03-build: Specyfikacja do kodu Remotion
- **Wejście:** Specyfikacja animacji z 02-spec/output/
- **Załadowane referencje:** Konwencje budowy, skill remotion-best-practices (ładuje pliki reguł w miarę potrzeby), skill frontend-design, rejestr komponentów (z etapu 02), system designu z przepisami (z etapu 02), remotion-setup.md
- **Audyt:** Pokrycie specyfikacji, zgodność z systemem designu (wspólne stałe), specyfikacje platform, przejścia (brak twardych cięć), czytelność na telefonie, strefy bezpieczne
- **Wyjście:** Folder komponentów Remotion/React (pliki .tsx) ze wspólnymi stałymi
- **Powierzchnia edycji dla człowieka:** Pliki kodu. Użytkownik może bezpośrednio poprawiać animacje.
- **Uwaga:** Ten etap jest opcjonalny. Niektórzy użytkownicy zatrzymują się na etapie specyfikacji.
- **Kluczowa zasada:** Budowniczy ma swobodę twórczą co do JAK w ramach specyfikacji (CO/KIEDY) i systemu designu (próg jakości). Nie czyta innych plików output/, by nauczyć się wzorców.

---

## Wspólny kontekst

### Brand vault (brand-vault/)
Dwa pliki, z których każdy ma selektywnie wczytywane sekcje:
- **voice-rules.md** -- Ustrukturyzowany jako Twarde ograniczenia (ponumerowana lista błędów), Reguły zdań (pary błędne/poprawne z dosłownymi przykładami) i Tempo. Plus "Czym głos NIE jest" i "Uzasadnienie strategiczne". Agenci wczytują sekcje reguł, nie uzasadnienie strategiczne.
- **identity.md** -- Nazwa marki, odbiorca, pozycjonowanie, misja treści.

Brand vault ma własny CONTEXT.md, który mówi agentom, które sekcje których plików wczytać.

### Pliki wspólne (shared/)
- **platform-specs.md** -- Rozdzielczość, czas trwania, format dla każdej platformy. Używany przez etap 01 (dla ograniczeń czasu trwania) i domyślnie przez etapy 02-03 (dla ograniczeń wizualnych).

---

## Dołączone skille (skills/)

Skille są kopiowane z lokalnych instalacji lub klonowane z GitHuba podczas tworzenia szkieletu workspace'u. Zastępują własne dokumenty referencyjne, gdy skill obejmuje ten sam obszar.

- **remotion-best-practices/** -- Indeks SKILL.md + 35 plików reguł obejmujących animacje, czasy, sekwencjonowanie, przejścia, czcionki, audio, wykresy, animacje tekstu, 3D, napisy i więcej. Zawiera przykładowe zasoby .tsx. Zastępuje ręcznie pisaną referencję API Remotion.
- **frontend-design/** -- SKILL.md z filozofią designu, wytycznymi estetycznymi, unikaniem generycznego wyglądu AI. Używany przez etapy 02 i 03 jako wskazówka wizualna.

Pliki CONTEXT.md etapów odwołują się do skilli w tabeli Inputs:
```
| Skill | `../../skills/remotion-best-practices/SKILL.md` | Indeks, potem wczytuj reguły w miarę potrzeby | API Remotion |
| Skill | `../../skills/frontend-design/SKILL.md` | Cały plik | Myślenie o designie |
```

---

## Strategia plików referencyjnych

Każdy etap ma własny folder `references/` z plikami specyficznymi dla workspace'u:
- 01-script: hook-system.md, script-templates.md, content-pillars.md, value-framework.md
- 02-spec: spec-format.md, component-registry.md, design-system.md (z przepisami, antywzorcami i listą kontrolną produkcji), animation-guide.md
- 03-build: build-conventions.md, remotion-setup.md

**Kluczowe decyzje projektowe:**
- component-registry.md znajduje się w etapie 02. Etap 03 odwołuje się do niego jednokierunkową ścieżką (`../02-spec/references/component-registry.md`). Jedno kanoniczne źródło, bez duplikacji.
- design-system.md zawiera Przepisy (stos głębi, obróbka powierzchni, orkiestracja bitów, przejścia), tabelę Antywzorców i Listę kontrolną produkcji. Audyt etapu budowy odwołuje się do tej listy.
- Format specyfikacji używa stylu kontraktu (mapa bitów, filozofia wizualna, kluczowe momenty, punkty synchronizacji audio, przepływ kolorów). Bez nazw komponentów ani numerów klatek.
- Konwencje budowy ustalają swobodę twórczą: specyfikacja = CO/KIEDY, system designu = próg jakości, budowniczy = JAK.

**Skille a referencje:** Skill remotion-best-practices obsługuje całą wiedzę o API Remotion (interpolate, spring, Sequence itd.). Specyficzny dla workspace'u build-conventions.md obsługuje strukturę folderów, wzorce bitów i integrację wspólnych stałych, które są unikalne dla tego workflow.

---

## Strategia placeholderów

**Co dostało placeholdery:** Nazwa marki, twarde ograniczenia głosu (3), przykłady głosu (2 pary błędne/poprawne), opis tempa głosu, antywzorzec głosu, docelowy odbiorca, misja marki, filary treści, opisy typów wartości (4), styl haczyka, główna platforma, docelowy czas trwania, kolory (5 wartości), czcionki (2 wartości), pozycjonowanie, misja treści.

**Co zostało zahardkodowane:** Struktura plików, kroki procesu, nagłówki sekcji, wzorzec kontraktu etapu, wpisy rejestru komponentów, struktura formatu specyfikacji, konwencje budowy, kontrole audytu, tabele checkpointów, przepisy systemu designu.

**Reguła kciuka:** Jeśli różni się u poszczególnych użytkowników, jest placeholderem. Jeśli jest częścią struktury frameworka, jest zahardkodowane.

---

## Sekcje warunkowe

Dwa typy opcjonalnej treści:
- **Usunięcie etapu:** Jeśli użytkownik nie potrzebuje etapu budowy, cały folder `stages/03-build/` jest usuwany podczas onboardingu. CONTEXT.md workspace'u ma blok `{{?BUILD_STAGE}}...{{/BUILD_STAGE}}` wokół wpisu routingu etapu budowy.
- **Częściowa treść:** Jeśli użytkownik ma mniej niż 5 filarów treści, nieużywane sekcje filarów w content-pillars.md są usuwane przez `{{?PILLAR_4}}...{{/PILLAR_4}}` i `{{?PILLAR_5}}...{{/PILLAR_5}}`.

Oba bloki warunkowe obejmują całe sekcje (nagłówek + treść), zgodnie z regułą sekcji warunkowych.

---

## Onboarding

14 płaskich pytań zadanych naraz. Użytkownik odpowiada jedną wiadomością:
- Nazwa marki, przykładowe zdania (poprawne i błędne), wzorce błędów, przymiotniki, odbiorca, misja, filary treści, typy wartości, styl haczyka, platforma/czas trwania, kolory, czcionki, tak/nie dla Remotion

Pytania o głos wyciągają konkretne reguły, a nie opisy. "Podaj 2-3 zdania, które brzmią jak twoja marka" daje przykłady nadające się do dopasowania wzorcem. "Opisz swój głos" daje abstrakcję, którą agent musi zinterpretować.

**Proces dwuprzebiegowy:** Po zebraniu odpowiedzi agent wypełnia reguły głosu i przedstawia sekcje Twardych ograniczeń, Reguł zdań i Tempa do przeglądu przez użytkownika. Użytkownik edytuje je, zanim reguły zostaną sfinalizowane. Dzięki temu wychwytywane są błędne interpretacje i powstają lepsze ograniczenia niż przy jednorazowym wyprowadzeniu.

Po onboardingu: agent skanuje pozostałe wzorce `{{`, by wyłapać wszystko, co zostało pominięte.
