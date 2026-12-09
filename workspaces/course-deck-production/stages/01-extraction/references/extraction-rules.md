# Zasady ekstrakcji

Jak wyciągać ustrukturyzowaną treść dydaktyczną z nieustrukturyzowanego materiału źródłowego.

## Typy fragmentów

| Typ | Opis | Przykład |
|------|-------------|---------|
| Koncepcja | Kluczowa idea lub zasada | "Propagacja wsteczna to sposób, w jaki sieci neuronowe uczą się na błędach" |
| Definicja | Formalna definicja terminu | "Spadek wzdłuż gradientu: algorytm optymalizacji, który..." |
| Fakt | Konkretna dana lub twierdzenie | "GPT-3 ma 175 miliardów parametrów" |
| Przykład | Konkretna ilustracja | "Na przykład w filtrze spamu..." |
| Procedura | Proces krok po kroku | "Aby dostroić model: 1. Przygotuj dane, 2. Ustaw hiperparametry..." |
| Wizualizacja | Coś, co powinno stać się wykresem, diagramem lub obrazem | "Krzywa dokładności pokazuje, że poprawa wypłaszcza się w epoce 50" |

## Format tagowania

Każdy fragment dostaje blok tagów:

```markdown
### [Tytuł fragmentu]

- **Typ:** koncepcja | definicja | fakt | przykład | procedura | wizualizacja
- **Temat:** [obszar tematyczny, np. "sieci neuronowe", "przygotowanie danych"]
- **Złożoność:** wprowadzający | średniozaawansowany | zaawansowany
- **Źródło:** [skąd pochodzi -- numer strony, sekcja lub "oryginał"]

[Treść fragmentu]
```

## Grupowanie

Po wyciągnięciu wszystkich fragmentów pogrupuj je według tematu. Tematy stają się kandydatami na moduły w etapie 02.

Ułóż tematy od podstawowych do zaawansowanych. Jeśli fragment odwołuje się do innego pojęcia, temat tego pojęcia powinien być wcześniej.

## Czego pomijać

- Bibliografii i list źródeł (chyba że potrzebne jest konkretne cytowanie)
- Treści administracyjnych (noty o autorach, informacje o publikacji)
- Powtórzeń między źródłami (zachowaj najczytelniejszą wersję)
- Treści zbyt specjalistycznych dla grupy docelowej

## Długość wyniku

Celuj w 3-8 fragmentów na oczekiwaną sesję. Jeśli wyciągniesz 100 fragmentów dla kursu na 10 sesji, to mniej więcej w porządku. Jeśli masz 300, skonsoliduj.
