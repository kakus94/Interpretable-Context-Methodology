# Etap 05: Kontrola jakości i dostarczenie

Wizualnie zweryfikuj wygenerowane prezentacje, napraw problemy i przygotuj pliki do dostarczenia.

## Inputs

| Źródło | Plik/Lokalizacja | Sekcja/Zakres | Dlaczego |
|--------|--------------|---------------|-----|
| Poprzedni etap | `../04-generation/output/[session-slug]/` | Pliki .pptx i kod źródłowy JS | Prezentacje do sprawdzenia i naprawy |
| System designu | `../../design-system/CONTEXT.md` | Kieruje do palety i typografii | Sprawdzenie zgodności z designem |
| Skill | `../../skills/pptx/SKILL.md` | Sekcje "Creating Thumbnail Grids" i "Converting Slides to Images" | Polecenia generowania miniatur |
| Skill | `../../skills/frontend-design/SKILL.md` | Cały plik | Weryfikacja jakości designu |
| Referencja | `references/qa-checklist.md` | Cały plik | Na co zwracać uwagę |

## Process

1. Dla każdego pliku .pptx sesji:
   a. Wygeneruj siatkę miniatur: `python ../../skills/pptx/scripts/thumbnail.py [session].pptx [session]-thumbnails`
   b. Albo przekonwertuj do PDF i obrazów: `soffice --headless --convert-to pdf [session].pptx`, a następnie `pdftoppm -jpeg -r 150 [session].pdf slide`
2. Przeczytaj i sprawdź każdą miniaturę pod kątem problemów (zobacz qa-checklist.md)
3. Jeśli znaleziono problemy:
   a. Napraw plik źródłowy HTML uszkodzonego slajdu
   b. Uruchom ponownie plik JS: `node [session].js`
   c. Wygeneruj miniatury ponownie
   d. Powtarzaj, aż wszystko będzie czyste
4. Zbierz wszystkie zaliczone pliki .pptx do `output/final/`
5. Zapisz manifest dostarczenia i raport QA
6. Przedstaw finalne prezentacje użytkownikowi do zatwierdzenia

## Outputs

| Artefakt | Lokalizacja | Format |
|----------|----------|--------|
| Raport QA | `output/qa-report.md` | Zaliczone/niezaliczone dla każdej sesji, znalezione i naprawione problemy |
| Finalne prezentacje | `output/final/` | Wszystkie zwalidowane pliki .pptx |
| Manifest dostarczenia | `output/delivery-manifest.md` | Lista sesji z liczbą slajdów i rozmiarami plików |
