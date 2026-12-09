# Interpreted-Context-Methdology

ICM to framework do budowania uporządkowanych, wieloetapowych workflow AI z plików markdown i konwencji folderów. Każdy workspace daje agentom AI właściwy kontekst na każdym etapie zadania i daje ludziom czytelne powierzchnie do edycji między etapami.

## Mapa folderów

```
model-workspace-protocol/
├── CLAUDE.md                          (jesteś tutaj)
├── README.md                          (przegląd projektu)
├── LICENSE
├── _core/                             (wspólne konwencje i szablony)
│   ├── CONVENTIONS.md                 (źródło prawdy dla wszystkich wzorców)
│   ├── placeholder-syntax.md          (jak działają {{VARIABLES}})
│   └── templates/                     (puste punkty startowe dla nowych workspace'ów)
└── workspaces/
    ├── script-to-animation/           (pomysł na treść -> animowane wideo)
    ├── course-deck-production/        (materiał nieustrukturyzowany -> prezentacje szkoleniowe PowerPoint)
    └── workspace-builder/             (buduje nowe workspace'y MWP)
```

## Routing

| Chcesz... | Przejdź do |
|-----------------|-------|
| Tworzyć treści w script-to-animation | `workspaces/script-to-animation/CLAUDE.md` |
| Budować prezentacje szkoleniowe z materiału źródłowego | `workspaces/course-deck-production/CLAUDE.md` |
| Zbudować nowy workspace dla dowolnej dziedziny | `workspaces/workspace-builder/CLAUDE.md` |
| Przeczytać pełną specyfikację MWP | `_core/CONVENTIONS.md` |
| Zrozumieć system placeholderów | `_core/placeholder-syntax.md` |
| Użyć szablonu do nowego workspace'u | `_core/templates/` |

## Wyzwalacze

| Słowo kluczowe | Akcja |
|---------|--------|
| `setup` | Uruchom onboarding w bieżącym workspace'ie |
| `status` | Pokaż postęp potoku dla bieżącego workspace'u |

## Jak to działa

Każdy workspace jest samodzielny i ma własny CLAUDE.md. Po wejściu do folderu workspace'u obowiązuje jego CLAUDE.md. Gdy jesteś już w workspace'ie, nie musisz czytać tego pliku głównego.
