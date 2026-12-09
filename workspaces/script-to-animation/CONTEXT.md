# Workspace Script-to-Animation

Przeprowadź pomysł na treść przez pisanie scenariusza, specyfikację animacji i budowę.

## Routing zadań

| Typ zadania | Przejdź do | Opis |
|-----------|-------|-------------|
| Napisz nowy scenariusz | `stages/01-script/CONTEXT.md` | Przyjmuje temat i tworzy gotowy scenariusz |
| Stwórz specyfikację animacji | `stages/02-spec/CONTEXT.md` | Przyjmuje scenariusz i tworzy specyfikację wizualną bit po bicie |
| Zbuduj kod animacji | `stages/03-build/CONTEXT.md` | Przyjmuje specyfikację i tworzy komponenty Remotion |

{{?BUILD_STAGE}}

### Etap budowy

Etap budowy (03-build) zamienia specyfikacje w kod komponentów Remotion. Jeśli twój workflow nie obejmuje generowania kodu, ten etap można usunąć podczas onboardingu.

{{/BUILD_STAGE}}

## Zasoby wspólne

| Zasób | Lokalizacja | Zawiera |
|----------|----------|----------|
| Kontekst marki | `brand-vault/CONTEXT.md` | Kieruje do zasad głosu i tożsamości marki |
| Specyfikacje platform | `shared/platform-specs.md` | Rozdzielczość, czas trwania, format dla każdej platformy |
| Skill Remotion | `skills/remotion-best-practices/SKILL.md` | Pełna referencja API Remotion, 35 plików reguł z przykładami kodu |
| Skill frontend-design | `skills/frontend-design/SKILL.md` | Filozofia designu, estetyka, unikanie generycznego wyglądu AI |
