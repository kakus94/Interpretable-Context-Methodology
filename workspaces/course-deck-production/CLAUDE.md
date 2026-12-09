# Course Deck Production

System produkcyjny do zamiany nieustrukturyzowanego materiału źródłowego (PDF-y, artykuły, notatki, skrypty) w dopracowane prezentacje PowerPoint. Uruchom `setup` raz, aby skonfigurować swoją tożsamość i design. Potem możesz rozpocząć nowy kurs w dowolnym momencie -- wystarczy podać materiał źródłowy i temat.

## Mapa folderów

```
course-deck-production/
├── CLAUDE.md              (jesteś tutaj)
├── CONTEXT.md             (zacznij tutaj, by poznać routing zadań)
├── setup/
│   └── questionnaire.md   (jednorazowy onboarding -- tożsamość i design)
├── skills/                (dołączone skille Claude do generowania i designu)
│   ├── pptx/              (pełny skill pptx: SKILL.md, html2pptx.md, ooxml.md, scripts/)
│   └── frontend-design/   (filozofia designu i estetyka: SKILL.md)
├── design-system/         (kolory i typografia dla twojej marki)
│   ├── CONTEXT.md
│   ├── palette.md
│   └── typography.md
├── shared/
│   ├── producer-identity.md  (kim jesteś -- ustawiane podczas setupu)
│   └── course-meta.md        (szablon metadanych każdego kursu)
├── stages/
│   ├── 01-extraction/     (materiał źródłowy -> ustrukturyzowana treść)
│   ├── 02-curriculum/     (ustrukturyzowana treść -> plan kursu)
│   ├── 03-outline/        (plan kursu -> konspekty slajdów)
│   ├── 04-generation/     (konspekty -> .pptx przez html2pptx)
│   └── 05-qa-delivery/    (kontrola wizualna, poprawki, dostarczenie)
```

## Wyzwalacze

| Słowo kluczowe | Akcja |
|---------|--------|
| `setup` | Uruchom jednorazowy onboarding -- konfiguruje tożsamość, system designu i domyślny workflow |
| `status` | Pokaż postęp potoku dla wszystkich pięciu etapów |

### Jak działa `status`

Przeskanuj foldery `stages/*/output/`. Dla każdego etapu, jeśli folder wyjściowy zawiera pliki (inne niż .gitkeep), etap jest ZAKOŃCZONY. W przeciwnym razie OCZEKUJE. Wyrenderuj:

```
Status potoku: course-deck-production

  [01-extraction]  -->  [02-curriculum]  -->  [03-outline]  -->  [04-generation]  -->  [05-qa-delivery]
      STATUS               STATUS               STATUS              STATUS               STATUS
```

## Rozpoczynanie nowego kursu

Każdy kurs to nowe uruchomienie potoku. Podaj materiał źródłowy i temat. Agent zbiera szczegóły kursu (nazwa, odbiorcy, liczba sesji) rozmownie na początku etapu, do którego wchodzisz, i zapisuje `[course-slug]-meta.md` w wyjściu tego etapu. Te metadane podróżują dalej przez cały potok.

Domyślny etap startowy ustawiasz podczas setupu (zobacz `shared/producer-identity.md`). Możesz go zawsze zmienić dla konkretnego kursu.

Aby rozpocząć czyste uruchomienie, wyczyść foldery wyjściowe z poprzedniego kursu.

## Routing

| Zadanie | Przejdź do |
|------|-------|
| Wyciągnij treść z materiału źródłowego | `stages/01-extraction/CONTEXT.md` |
| Zaprojektuj plan kursu | `stages/02-curriculum/CONTEXT.md` |
| Stwórz konspekty slajdów dla sesji | `stages/03-outline/CONTEXT.md` |
| Wygeneruj prezentacje PowerPoint | `stages/04-generation/CONTEXT.md` |
| Wykonaj kontrolę wizualną i dostarcz | `stages/05-qa-delivery/CONTEXT.md` |

## Co wczytywać

| Zadanie | Wczytaj | NIE wczytuj |
|------|-----------|-------------|
| Wyciągnij treść | `stages/01-extraction/references/*`, `shared/producer-identity.md`, `shared/course-meta.md` | `design-system/`, `skills/pptx/`, `stages/03-outline/` do `stages/05-qa-delivery/` |
| Zaprojektuj plan | `stages/01-extraction/output/`, `stages/02-curriculum/references/*` | `design-system/`, `skills/pptx/`, `stages/03-outline/` do `stages/05-qa-delivery/` |
| Stwórz konspekty slajdów | `stages/02-curriculum/output/`, `stages/03-outline/references/*`, `design-system/palette.md`, `design-system/typography.md` | `skills/pptx/`, `stages/01-extraction/`, `stages/04-generation/`, `stages/05-qa-delivery/` |
| Wygeneruj PowerPoint | `stages/03-outline/output/`, `stages/04-generation/references/*`, `design-system/*`, `skills/pptx/SKILL.md` | `stages/01-extraction/`, `stages/02-curriculum/` |
| Wykonaj QA i dostarcz | `stages/04-generation/output/`, `stages/05-qa-delivery/references/*`, `design-system/*` | `stages/01-extraction/`, `stages/02-curriculum/`, `stages/03-outline/` |

## Przekazania między etapami

Każdy etap zapisuje wynik w swoim folderze `output/`. Następny etap czyta stamtąd. Jeśli edytujesz plik wyjściowy między etapami, następny etap podejmie twoje zmiany.

Typowy przebieg jest sekwencyjny (01 do 05). Użytkownik może wejść na dowolnym etapie, zależnie od tego, co już ma.
