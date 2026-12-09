# [Nazwa etapu]

[Jedno zdanie: co robi ten etap.]

## Inputs

<!-- Wymień każdy plik, którego agent potrzebuje. Bądź konkretny co do sekcji. -->

| Źródło | Plik/Lokalizacja | Sekcja/Zakres | Dlaczego |
|--------|--------------|---------------|-----|
| Poprzedni etap | `../0N-prev/output/artifact.md` | Cały plik | Artefakt, od którego zaczynamy |
| Referencja | `references/example.md` | "Istotna sekcja" | Co zapewnia |

## Process

<!-- Ponumerowane kroki. Każdy krok to jedna konkretna czynność. Bądź na tyle konkretny,
     by dwóch różnych agentów wykonujących te kroki dało strukturalnie podobne wyniki.

     Zbyt ogólnie: "Napisz scenariusz"
     Dobrze: "Napisz pełny scenariusz za jednym podejściem, a potem sprawdź go pod kątem
              twardych ograniczeń głosu i briefu wartości"

     Zbyt ogólnie: "Wygeneruj pomysły"
     Dobrze: "Zaproponuj 3-5 kątów koncepcji, każdy jednym zdaniem. Oznacz każdy
              typem wartości i formatem." -->

1. Przeczytaj artefakt wejściowy z poprzedniego etapu
2. [Krok drugi]
3. [Krok trzeci]
4. Zapisz do output/

## Checkpoints

<!-- Punkty, w których agent zatrzymuje się na dane od człowieka przed kontynuacją.
     Nie każdy etap potrzebuje checkpointów. Etapy liniowe (ekstrakcja, renderowanie, walidacja)
     często przebiegają bez przerw. Etapy kreatywne (pisanie, design, ideacja)
     korzystają z przynajmniej jednego.

     Format: po którym kroku procesu, co agent pokazuje, co decyduje człowiek.
     Usuń tę sekcję, jeśli etap przebiega bez przerw. -->

| Po kroku | Agent pokazuje | Człowiek decyduje |
|------------|---------------|---------------|
| [nr kroku] | [jakie opcje/wynik pokazać] | [jaki kierunek wybrać] |

## Audit

<!-- Kontrole jakości przed uznaniem wyniku za gotowy. Agent wykonuje je
     po zakończeniu kroków procesu. Jeśli którakolwiek kontrola nie przejdzie, popraw przed zapisem.

     Nie każdy etap potrzebuje audytu. Etapy ekstrakcji danych lub konwersji plików
     mogą na tym nie zyskać. Etapy kreatywne i budowy niemal zawsze korzystają.
     Usuń tę sekcję, jeśli audyt nie ma zastosowania. -->

| Kontrola | Warunek zaliczenia |
|-------|---------------|
| [Nazwa kontroli] | [Jak wygląda "zaliczenie"] |

## Outputs

<!-- Co ten etap produkuje i gdzie trafia. -->

| Artefakt | Lokalizacja | Format |
|----------|----------|--------|
| [Nazwa] | `output/[slug]-[type].md` | [Opis formatu] |

<!-- Cel: utrzymaj ten plik poniżej 80 linii. -->
