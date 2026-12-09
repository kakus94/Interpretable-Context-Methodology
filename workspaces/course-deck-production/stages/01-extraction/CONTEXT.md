# Etap 01: Ekstrakcja

Wyciągnij ustrukturyzowaną treść dydaktyczną z nieustrukturyzowanego materiału źródłowego.

## Inputs

| Źródło | Plik/Lokalizacja | Sekcja/Zakres | Dlaczego |
|--------|--------------|---------------|-----|
| Użytkownik | (przesłane pliki lub wklejony tekst) | Cała treść | Surowe PDF-y, artykuły, notatki, skrypty do ekstrakcji |
| Wspólne | `../../shared/producer-identity.md` | Cały plik | Nazwa producenta, typowe rodzaje źródeł |
| Szablon | `../../shared/course-meta.md` | Cały plik | Szablon do zbierania szczegółów kursu |
| Referencja | `references/extraction-rules.md` | Cały plik | Jak dzielić na fragmenty, oznaczać i organizować treść |

## Process

1. Jeśli to etap wejściowy tego uruchomienia kursu, zbierz od użytkownika metadane kursu: nazwa, opis, grupa docelowa, liczba sesji, czas trwania sesji. Zapisz je do `output/[course-slug]-meta.md` na podstawie szablonu z `shared/course-meta.md`.
2. Przeczytaj materiał źródłowy użytkownika
3. Zidentyfikuj kluczowe koncepcje, definicje, fakty, przykłady i punkty dydaktyczne
4. Oznacz każdy fragment obszarem tematycznym i poziomem złożoności (wprowadzający, średniozaawansowany, zaawansowany)
5. Pogrupuj fragmenty według powiązań tematycznych
6. Dodaj cytowania źródeł, skąd pochodzi materiał
7. **[Checkpoint]** -- Przedstaw wyciągniętą treść użytkownikowi do przeglądu. Zapytaj: Czy czegoś brakuje? Czy tagi są poprawne? Czy coś usunąć?
8. Wykonaj poniższe kontrole audytu. Jeśli któraś nie przejdzie, popraw przed zapisem.
9. Zapisz ustrukturyzowany dokument ekstrakcji

## Checkpoints

| Po kroku | Agent pokazuje | Człowiek decyduje |
|------------|---------------|---------------|
| 6 | Gotową ekstrakcję z oznaczonymi, pogrupowanymi fragmentami i cytowaniami źródeł | Czy treść jest poprawna, kompletna i właściwie zakwalifikowana |

## Audit

| Kontrola | Warunek zaliczenia |
|-------|---------------|
| Pokrycie treści | Każdy główny temat z materiału źródłowego ma co najmniej jeden fragment |
| Dokładność tagów | Tag złożoności każdego fragmentu (wprowadzający/średniozaawansowany/zaawansowany) odpowiada jego treści |
| Cytowania źródeł | Każdy fragment prowadzi do konkretnego dokumentu źródłowego lub sekcji |
| Granularność fragmentów | Żaden fragment nie obejmuje więcej niż jednego odrębnego pojęcia |

## Outputs

| Artefakt | Lokalizacja | Format |
|----------|----------|--------|
| Metadane kursu | `output/[course-slug]-meta.md` | Nazwa kursu, grupa docelowa, liczba sesji, czas trwania |
| Wyciągnięta treść | `output/[course-slug]-extraction.md` | Markdown z oznaczonymi, pogrupowanymi fragmentami treści |
