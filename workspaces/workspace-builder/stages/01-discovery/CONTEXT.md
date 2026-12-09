# Etap 01: Discovery

Zrozum workflow dziedziny w rozmowie z użytkownikiem.

## Inputs

| Źródło | Plik/Lokalizacja | Sekcja/Zakres | Dlaczego |
|--------|--------------|---------------|-----|
| Użytkownik | (rozmowa) | Pełny opis workflow | Dziedzina, dla której budujemy workspace |
| Referencja | `../../references/conventions-reference.md` | Cały plik | Znajomość wzorców MWP, do których zmierzamy |
| Referencja | `../../references/examples/script-to-animation-summary.md` | Cały plik | Konkretny przykład ukończonego workspace'u |

## Process

1. Poproś użytkownika o opisanie workflow od początku do końca. Od czego zaczyna, czym kończy?
2. Zidentyfikuj odrębne etapy. Gdzie kończy się jedno zadanie, a zaczyna drugie? Szukaj naturalnych punktów przekazania, w których człowiek może chcieć sprawdzić lub edytować wynik przed kontynuacją.
3. Dla każdego etapu zapytaj:
   - Co wchodzi? (pliki, wejście od użytkownika, wynik poprzedniego etapu)
   - Co wychodzi? (artefakt, który produkuje ten etap)
   - Co agent musi wiedzieć? (materiały referencyjne, reguły, ograniczenia)
4. Zidentyfikuj kontekst wspólny. Jakie informacje są używane w wielu etapach? (głos marki, system designu, dane o odbiorcy)
5. Zidentyfikuj szczegóły specyficzne dla użytkownika. Co różni się między użytkownikami? (nazwa marki, kolory, odbiorca, platforma). Te stają się zmiennymi-placeholderami.
6. Zidentyfikuj opcjonalne etapy. Czy są etapy, które niektórzy użytkownicy mogą pominąć? Stają się sekcjami warunkowymi.
7. Zidentyfikuj wymagania narzędziowe. Dla każdego etapu zapytaj: czy etap potrzebuje zewnętrznych narzędzi? (np. Node.js, Python, LibreOffice, ffmpeg). Dla każdego narzędzia zanotuj: który etap go potrzebuje, czy jest wymagane czy opcjonalne i do czego służy. Stają się przewodnikami instalacji w wygenerowanym workspace'ie.
8. Znajdź odpowiednie skille. Na podstawie dziedziny szukaj skilli Claude Code, które dadzą agentom wiedzę domenową:
   a. Przeskanuj `~/.claude/skills/` i `~/.agents/skills/` w poszukiwaniu lokalnie zainstalowanych skilli pasujących do dziedziny
   b. Przeszukaj GitHub pod kątem popularnych repozytoriów skilli (np. "remotion skill", "pptx skill", "[dziedzina] claude skill")
   c. Przedstaw kandydatów użytkownikowi z krótkim opisem tego, co daje każdy skill
   d. Pozwól użytkownikowi wybrać, które skille dołączyć do workspace'u
   e. Uwaga: skille mogą zastąpić własne dokumenty referencyjne i wymagania wstępne, gdy obejmują ten sam obszar (np. skill pptx zawiera skrypty, które inaczej wymagałyby osobnego kroku instalacji)
9. **[Checkpoint]** -- Przedstaw użytkownikowi szkic mapy workflow. Zapytaj: Czy uchwycono wszystkie etapy? Brakuje wejść lub wyjść? Czy któreś etapy połączyć lub podzielić?
10. Wykonaj poniższe kontrole audytu. Jeśli któraś nie przejdzie, popraw przed zapisem.
11. Zapisz mapę workflow podsumowującą wszystko, co odkryto.

## Checkpoints

| Po kroku | Agent pokazuje | Człowiek decyduje |
|------------|---------------|---------------|
| 8 | Szkic mapy workflow: wszystkie etapy z wejściami/wyjściami, kontekst wspólny, zmienne, narzędzia, skille | Czy podział na etapy, punkty przekazania i kontekst wspólny są poprawne |

## Audit

| Kontrola | Warunek zaliczenia |
|-------|---------------|
| Jasność etapów | Każdy etap ma jasną, pojedynczą odpowiedzialność i nazwany artefakt wyjściowy |
| Łańcuch wejść/wyjść | Wejścia każdego etapu są albo podane przez użytkownika, albo wyprodukowane przez wcześniejszy etap |
| Kontekst wspólny zidentyfikowany | Zasoby międzyetapowe (marka, design, odbiorca) są wymienione osobno od referencji specyficznych dla etapu |
| Pokrycie zmiennych | Każdy szczegół specyficzny dla użytkownika jest uchwycony jako nazwany zmienny placeholder |

## Outputs

| Artefakt | Lokalizacja | Format |
|----------|----------|--------|
| Mapa workflow | `output/workflow-map.md` | Ustrukturyzowany dokument: etapy z wejściami/wyjściami, kontekst wspólny, zmienne specyficzne dla użytkownika, opcjonalne etapy, wymagania narzędziowe, wybrane skille |
