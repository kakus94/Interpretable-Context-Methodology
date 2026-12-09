# Etap 03: Scaffolding

Wygeneruj kompletną strukturę folderów workspace'u, pliki CONTEXT.md i pliki referencyjne z placeholderami.

## Inputs

| Źródło | Plik/Lokalizacja | Sekcja/Zakres | Dlaczego |
|--------|--------------|---------------|-----|
| Poprzedni etap | `../02-mapping/output/stage-contracts.md` | Cały plik | Kontrakty do wdrożenia jako foldery i pliki |
| Wynik discovery | `../01-discovery/output/workflow-map.md` | Sekcje "Tool Prerequisites" i "Selected Skills" | Narzędzia wymagające przewodników, skille do dołączenia |
| Szablon | `/_core/templates/stage-context-template.md` | Cały plik | Szablon CONTEXT.md etapów (zawiera sekcje Checkpoints i Audit) |
| Szablon | `/_core/templates/workspace-claude-template.md` | Cały plik | Szablon CLAUDE.md workspace'u (zawiera sekcję Co wczytywać) |
| Szablon | `/_core/templates/workspace-context-template.md` | Cały plik | Szablon CONTEXT.md workspace'u |
| Składnia | `/_core/placeholder-syntax.md` | Cały plik | Jak pisać zmienne-placeholdery |

## Process

1. Przeczytaj kontrakty etapów z wyniku mapowania
2. Utwórz strukturę folderów workspace'u:
   - Katalog główny: CLAUDE.md, CONTEXT.md, setup/
   - Folder kontekstu (brand-vault lub jego odpowiednik dla dziedziny) z własnym CONTEXT.md
   - stages/ z jednym ponumerowanym podfolderem na etap, każdy zawiera CONTEXT.md, output/ i references/
   - shared/ dla plików referencyjnych wspólnych dla etapów
   - skills/, jeśli podczas discovery wybrano jakieś skille
3. Wypełnij CONTEXT.md każdego etapu na podstawie szablonu, uzupełniając go wejściami, procesem i wyjściami z kontraktu. Dla każdego etapu określ:
   - **Checkpointy:** Czy etap skorzysta na tym, że człowiek kieruje pracą między krokami? Etapy kreatywne (pisanie, design, ideacja) powinny mieć przynajmniej jeden checkpoint. Etapy liniowe (ekstrakcja, renderowanie, walidacja) mogą pominąć tę sekcję.
   - **Audyt:** Czy etap potrzebuje kontroli jakości przed zapisem wyniku? Etapy kreatywne i budowy powinny mieć tabelę audytu z konkretnymi warunkami zaliczenia. Etapy ekstrakcji danych lub konwersji plików mogą pominąć tę sekcję.
   - Usuń sekcje Checkpoints lub Audit z szablonu, jeśli etap ich nie potrzebuje.
4. Utwórz CLAUDE.md workspace'u na podstawie szablonu: mapa folderów, wyzwalacze, tabela routingu i sekcja Co wczytywać mapująca każde zadanie na jego minimalny zestaw plików
5. Utwórz CONTEXT.md workspace'u na podstawie szablonu: tabela routingu zadań, zasoby wspólne
6. Utwórz pliki referencyjne z placeholderami dla każdego etapu, z zmiennymi `{{PLACEHOLDER}}` dla treści specyficznej dla użytkownika
7. Dla workspace'ów produkujących treść utwórz plik referencyjny ramy wartości (zobacz Wzorzec 13)
8. Dla workspace'ów produkujących kod utwórz plik wspólnych stałych lub wzorzec (zobacz Wzorzec 15)
9. Utwórz folder kontekstu (odpowiednik brand-vault) z plikami placeholderów. Jeśli workspace produkuje treści o głosie lub stylu, ustrukturyzuj reguły głosu z sekcjami Twarde ograniczenia, Reguły zdań i Tempo (a nie jednym placeholderem opisowym)
10. Jeśli podczas discovery wybrano skille, utwórz folder skills/:
    - Dla lokalnych skilli (w `~/.claude/skills/` lub `~/.agents/skills/`): skopiuj cały folder skilla do `skills/[nazwa-skilla]/`
    - Dla skilli z GitHuba: sklonuj repozytorium i skopiuj folder skilla, albo zapisz polecenie klonowania w przewodniku instalacji
    - Usuń własne pliki referencyjne, które skill zastępuje (unikaj duplikacji)
    - Zaktualizuj tabele Inputs w CONTEXT.md etapów, by odwoływały się do `../../skills/[nazwa]/SKILL.md` zamiast usuniętych plików referencyjnych
11. Jeśli zidentyfikowano narzędzia wymagające instalacji systemowej (Node.js, Python, LibreOffice), napisz przewodnik instalacji w folderze `references/` odpowiedniego etapu. Narzędzia dołączone w skillach nie wymagają osobnych przewodników.
12. Dodaj pliki .gitkeep we wszystkich folderach output/
13. Wykonaj poniższe kontrole audytu. Jeśli któraś nie przejdzie, popraw przed zapisem.
14. Zapisz wszystko do output/

## Audit

| Kontrola | Warunek zaliczenia |
|-------|---------------|
| Struktura folderów | Każdy etap ma CONTEXT.md, output/ i references/ |
| Zgodność z kontraktem | CONTEXT.md każdego etapu odpowiada kontraktom z etapu 02 |
| Składnia placeholderów | Wszystkie placeholdery używają formatu `{{SCREAMING_SNAKE_CASE}}` |
| Pokrycie .gitkeep | Każdy folder output/ zawiera plik .gitkeep |
| Rozmiar CONTEXT.md | Żaden plik CONTEXT.md nie przekracza 80 linii |
| Konwencje nazw | Wszystkie foldery i pliki używają formatu małe-litery-z-myślnikami |

## Outputs

| Artefakt | Lokalizacja | Format |
|----------|----------|--------|
| Wygenerowany workspace | `output/` | Kompletna struktura folderów ze wszystkimi plikami. Gotowy do projektowania kwestionariusza. |
