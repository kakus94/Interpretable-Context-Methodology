# Etap 02: Mapping

Zamień mapę workflow w formalne kontrakty etapów i zweryfikuj graf zależności.

## Inputs

| Źródło | Plik/Lokalizacja | Sekcja/Zakres | Dlaczego |
|--------|--------------|---------------|-----|
| Poprzedni etap | `../01-discovery/output/workflow-map.md` | Cały plik | Workflow do sformalizowania |
| Konwencje bazowe | `/_core/CONVENTIONS.md` | "Wzorzec 1: Kontrakty etapów" i "Wzorzec 3: Jednokierunkowe referencje" | Zasady pisania kontraktów |

## Process

1. Przeczytaj mapę workflow z wyniku discovery
2. Dla każdego etapu napisz formalny kontrakt Inputs/Process/Outputs zgodnie ze wzorcem kontraktu etapu
3. Zmapuj referencje między etapami: które etapy czytają z których innych etapów?
4. Zidentyfikuj kanoniczne źródła: gdzie żyje każda informacja? (jedno miejsce na fakt)
5. Sprawdź cykle referencji: narysuj graf zależności i zweryfikuj, czy płynie tylko w jedną stronę
6. Zweryfikuj, czy wyjście każdego etapu jest zużywane przez co najmniej jeden etap następny (albo jest ostatecznym wynikiem)
7. **[Checkpoint]** -- Przedstaw diagram zależności i kontrakty użytkownikowi. Zapytaj: Czy przepływ ma sens? Brakuje jakichś połączeń?
8. Wykonaj poniższe kontrole audytu. Jeśli któraś nie przejdzie, popraw przed zapisem.
9. Przygotuj dokument kontraktów z diagramem zależności

## Checkpoints

| Po kroku | Agent pokazuje | Człowiek decyduje |
|------------|---------------|---------------|
| 6 | Diagram zależności i szkic kontraktów wszystkich etapów | Czy przepływ zależności i definicje kontraktów są poprawne |

## Audit

| Kontrola | Warunek zaliczenia |
|-------|---------------|
| Brak cyklicznych referencji | Graf zależności płynie tylko w jednym kierunku |
| Zużycie wyjść | Wyjście każdego etapu czyta co najmniej jeden etap następny albo jest ostatecznym produktem |
| Kompletność kontraktów | Każdy etap ma sekcje Inputs, Process i Outputs bez pustych pól |
| Kanoniczne źródła | Żadna informacja nie jest zdefiniowana jako autorytatywna w więcej niż jednym etapie |

## Outputs

| Artefakt | Lokalizacja | Format |
|----------|----------|--------|
| Kontrakty etapów | `output/stage-contracts.md` | Formalne bloki Inputs/Process/Outputs dla każdego etapu oraz diagram zależności w ASCII |
