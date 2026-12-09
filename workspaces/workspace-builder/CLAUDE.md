# Workspace Builder

Ten workspace prowadzi cię przez budowę nowego workspace'u MWP dla dowolnej dziedziny -- od zrozumienia workflow po wygenerowanie kompletnego, zwalidowanego szkieletu workspace'u.

## Mapa folderów

```
workspace-builder/
├── CLAUDE.md              (jesteś tutaj)
├── CONTEXT.md             (zacznij tutaj, by poznać routing zadań)
├── setup/
│   └── questionnaire.md   (onboarding -- pyta o dziedzinę, dla której budujesz workspace)
├── stages/
│   ├── 01-discovery/      (zrozum workflow dziedziny)
│   ├── 02-mapping/        (sformalizuj kontrakty etapów i zależności)
│   ├── 03-scaffolding/    (wygeneruj drzewo folderów i pliki)
│   ├── 04-questionnaire-design/  (zbuduj kwestionariusz onboardingu)
│   └── 05-validation/     (sprawdź zgodność z konwencjami MWP)
└── references/
    ├── conventions-reference.md   (wskaźnik do głównych konwencji MWP)
    └── examples/
        └── script-to-animation-summary.md  (przykład ukończonego workspace'u)
```

## Wyzwalacze

| Słowo kluczowe | Akcja |
|---------|--------|
| `setup` | Uruchom onboarding -- pyta o dziedzinę, dla której chcesz zbudować workspace |
| `status` | Pokaż postęp potoku dla wszystkich pięciu etapów |

### Jak działa `status`

Przeskanuj foldery `stages/*/output/`. Dla każdego etapu, jeśli folder wyjściowy zawiera pliki (inne niż .gitkeep), etap jest ZAKOŃCZONY. W przeciwnym razie OCZEKUJE. Wyrenderuj:

```
Status potoku: workspace-builder

  [01-discovery]  -->  [02-mapping]  -->  [03-scaffolding]  -->  [04-questionnaire]  -->  [05-validation]
      STATUS              STATUS              STATUS                 STATUS                  STATUS
```

## Routing

| Zadanie | Przejdź do |
|------|-------|
| Zacznij budować nowy workspace | `stages/01-discovery/CONTEXT.md` |
| Sformalizuj kontrakty etapów | `stages/02-mapping/CONTEXT.md` |
| Wygeneruj pliki workspace'u | `stages/03-scaffolding/CONTEXT.md` |
| Zaprojektuj kwestionariusz onboardingu | `stages/04-questionnaire-design/CONTEXT.md` |
| Zwaliduj workspace | `stages/05-validation/CONTEXT.md` |

## Co wczytywać

| Zadanie | Wczytaj | NIE wczytuj |
|------|-----------|-------------|
| Odkryj workflow | `references/conventions-reference.md`, `references/examples/script-to-animation-summary.md` | `stages/02-mapping/` do `stages/05-validation/` |
| Sformalizuj kontrakty | `stages/01-discovery/output/`, `references/conventions-reference.md` | `references/examples/`, `stages/03-scaffolding/` do `stages/05-validation/` |
| Wygeneruj szkielet | `stages/02-mapping/output/`, `references/conventions-reference.md`, `/_core/templates/*`, `/_core/placeholder-syntax.md` | `stages/01-discovery/`, `references/examples/` |
| Zaprojektuj kwestionariusz | `stages/01-discovery/output/`, workspace wygenerowany w etapie 03, `/_core/templates/questionnaire-template.md` | `stages/02-mapping/`, `references/examples/` |
| Zwaliduj workspace | Workspace wygenerowany w etapie 03, `stages/04-questionnaire-design/output/`, `/_core/CONVENTIONS.md` | `stages/01-discovery/`, `stages/02-mapping/`, `references/examples/` |

## Przekazania między etapami

Każdy etap zapisuje wynik w swoim folderze `output/`. Następny etap czyta stamtąd. Jeśli edytujesz plik wyjściowy między etapami, następny etap podejmie twoje zmiany.

Typowy przebieg jest sekwencyjny (01 do 05), ale etap 05-validation czyta też bezpośrednio z etapów 03 i 04.
