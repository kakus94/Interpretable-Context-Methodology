# Etap 01: Research

Weź temat i przygotuj zweryfikowany brief treści. Brief zasila etap 02 (pisanie scenariusza). Brief to plan; źródła z cytowaniami są autorytetem.

## Inputs

| Źródło | Plik/Lokalizacja | Sekcja/Zakres | Dlaczego |
|--------|--------------|---------------|-----|
| Użytkownik | (rozmowa) | Temat i ewentualne wskazówki do źródeł | Punkt wyjścia |
| Brand vault | `../../brand-vault/identity.md` | "Odbiorcy" i "Misja treści" | Wiedza, co odbiorca już wie; unikaj powtarzania |
| Referencja | `references/source-types.md` | Cały plik | Co liczy się jako zweryfikowane źródło |
| Referencja | `references/citation-format.md` | Cały plik | Jak zapisywać źródła w briefie |

## Process

1. Sformułuj temat w jednym zdaniu, by użytkownik mógł potwierdzić zakres, zanim zaczniesz zbierać źródła.
2. Zidentyfikuj 3-7 źródeł podstawowych (recenzowane artykuły, studia przypadków firm, oficjalna dokumentacja, nazwane osoby cytowane w renomowanych mediach). Pomiń niejasne źródła wtórne (listy top-N, blogi generowane przez AI).
3. Wyciągnij konkretne twierdzenia, których zamierzasz użyć. Każde ma link do źródła i dosłowny cytat, jeśli jest liczbą lub bezpośrednim argumentem. Liczby w szczególności wymagają dokładnych cytowań.
4. Zanotuj sprzeczne źródła. Jeśli dwa renomowane źródła różnią się w liczbie, oznacz to. Scenariusz nie może udawać, że rozbieżności nie ma.
5. Napisz szkic briefu: jednoakapitowe podsumowanie, twierdzenia, których użyjesz (z cytowaniami), kąt (główny wniosek) i otwarte pytania do człowieka.
6. Zapisz do `output/[topic-slug]-brief.md`.

## Checkpoints

| Po kroku | Agent pokazuje | Człowiek decyduje |
|------------|---------------|---------------|
| 1 | Temat sformułowany w jednym zdaniu | Potwierdź lub przekieruj |
| 5 | Szkic briefu z twierdzeniami i cytowaniami | Zatwierdź, poproś o więcej źródeł lub zmień kąt |

## Audit

| Kontrola | Warunek zaliczenia |
|-------|---------------|
| Jakość źródeł | Każde twierdzenie ma źródło podstawowe lub renomowane wtórne. Brak "według niektórych badań" bez cytowania. |
| Dokładność liczb | Każde twierdzenie ilościowe jest dosłownym cytatem lub wyliczoną wartością z nazwanego źródła. |
| Dopasowanie do odbiorcy | Brief zakłada tylko to, co sekcja Odbiorcy w `identity.md` mówi, że odbiorca już wie. |
| Ujawnianie konfliktów | Jeśli źródła się różnią, rozbieżność jest w briefie, a nie ukryta. |

## Outputs

| Artefakt | Lokalizacja | Format |
|----------|----------|--------|
| Brief treści | `output/[topic-slug]-brief.md` | Markdown z sekcjami Podsumowanie / Twierdzenia / Kąt / Otwarte pytania |

Etap 02 czyta z `output/`. Jeśli człowiek edytuje brief między etapami, pisarz scenariusza podejmie te zmiany.
