# Course Deck Production

System produkcyjny do tworzenia dopracowanych prezentacji PowerPoint z nieustrukturyzowanego materiału źródłowego. Konfiguruj raz, uruchamiaj dla każdego kursu.

## Routing zadań

| Typ zadania | Przejdź do | Opis |
|-----------|-------|-------------|
| Wyciągnij treść źródłową | `stages/01-extraction/CONTEXT.md` | Pobierz ustrukturyzowane punkty dydaktyczne z PDF-ów, artykułów, notatek |
| Zaprojektuj program kursu | `stages/02-curriculum/CONTEXT.md` | Uporządkuj treść w moduły, sesje i cele nauczania |
| Stwórz konspekty slajdów | `stages/03-outline/CONTEXT.md` | Przygotuj konspekt slajd po slajdzie dla każdej sesji |
| Wygeneruj prezentacje | `stages/04-generation/CONTEXT.md` | Zbuduj pliki .pptx z konspektów przez html2pptx |
| Kontrola i dostarczenie | `stages/05-qa-delivery/CONTEXT.md` | Kontrola wizualna, poprawki, finalne prezentacje |

## Zasoby wspólne

| Zasób | Lokalizacja | Zawiera |
|----------|----------|----------|
| Tożsamość producenta | `shared/producer-identity.md` | Imię/organizacja, typowe źródła, domyślny etap startowy |
| Szablon metadanych kursu | `shared/course-meta.md` | Szablon metadanych każdego kursu (wypełniany przy każdym uruchomieniu) |
| System designu | `design-system/CONTEXT.md` | Paleta kolorów i typografia dla wszystkich prezentacji |
| Skill pptx | `skills/pptx/SKILL.md` | Pełny workflow tworzenia pptx, przewodnik html2pptx, skrypty, edycja OOXML |
| Skill frontend-design | `skills/frontend-design/SKILL.md` | Filozofia designu, estetyka, unikanie generycznego wyglądu AI |
