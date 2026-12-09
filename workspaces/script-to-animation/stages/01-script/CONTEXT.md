# Etap 01: Pisanie scenariusza

Przyjmij temat lub pomysł na treść i stwórz gotowy scenariusz gotowy do pracy nad specyfikacją animacji.

## Inputs

| Źródło | Plik/Lokalizacja | Sekcja/Zakres | Dlaczego |
|--------|--------------|---------------|-----|
| Użytkownik | (rozmowa) | Temat lub pomysł na treść | Punkt wyjścia |
| Brand vault | `../../brand-vault/voice-rules.md` | Od "Twarde ograniczenia" do "Czym głos NIE jest" | Wskazówki tonu przy pisaniu |
| Brand vault | `../../brand-vault/identity.md` | "Marka w jednym zdaniu" i "Odbiorcy" | Wiedza, dla kogo piszesz |
| Referencja | `references/hook-system.md` | Cały plik | Wzorce haczyków i przykłady |
| Referencja | `references/script-templates.md` | Cały plik | Szablony strukturalne dla typów treści |
| Referencja | `references/content-pillars.md` | Tylko odpowiedni filar | Kontekst tematu i kąt |
| Referencja | `references/value-framework.md` | Cały plik | Typy wartości do walidacji treści |
| Wspólne | `../../shared/platform-specs.md` | Platforma pasująca do {{PRIMARY_PLATFORM}} | Ograniczenia czasu trwania i formatu |

## Process

1. Ustal, do którego filara treści należy ten temat
2. Zaproponuj 3-5 kątów koncepcji, każdy jednym zdaniem, które widz mógłby powtórzyć znajomemu. Dla każdego kąta oznacz, jakie typy wartości naturalnie realizuje i ku jakiemu formatowi się skłania
3. **[Checkpoint 1]** -- Przedstaw kąty człowiekowi do wyboru
4. Weź wybrany kąt i zaproponuj brief wartości: koncepcję, sloty wartości, które ten utwór wypełni (minimum 2), z konkretami dla każdego, format, haczyk w jednym zdaniu i zakończenie w jednym zdaniu
5. **[Checkpoint 2]** -- Przedstaw brief wartości człowiekowi do potwierdzenia
6. Napisz pełny scenariusz za jednym podejściem, zgodnie z zasadami głosu, ograniczeniami odbiorcy i briefem wartości
7. Wykonaj poniższe kontrole audytu. Jeśli któraś nie przejdzie, popraw przed zapisem
8. Dodaj nagłówek metadanych (filar, typ haczyka, szablon, sloty wartości, czas trwania, platforma)
9. Zapisz do output/

## Checkpoints

| Po kroku | Agent pokazuje | Człowiek decyduje |
|------------|---------------|---------------|
| 2 | 3-5 kątów koncepcji, każdy jako jedno zdanie z tagami slotów wartości i formatem | Który kąt realizować, zmodyfikować, połączyć lub przekierować |
| 4 | Brief wartości: koncepcja + sloty wartości z konkretami + format + haczyk + zakończenie | Potwierdzenie kierunku wartości przed rozpoczęciem pisania |

## Audit

| Kontrola | Warunek zaliczenia |
|-------|---------------|
| Ograniczenia głosu | Zero naruszeń twardych ograniczeń z voice-rules.md |
| Dostarczanie wartości | Scenariusz realizuje sloty wartości zablokowane w briefie |
| Czas haczyka | Napięcie lub luka w wiedzy pojawia się w ciągu 2-3 sekund |
| Jakość zakończenia | Ostatnie zdanie to coś, co ktoś mógłby powiedzieć znajomemu |
| Punkty zatrzymania uwagi | Żadna przerwa dłuższa niż 5 sekund bez oznaczonego punktu (Rozpoznanie, Zaskoczenie, Stos, Odwrócenie, Nowy głos, Przeformułowanie, Implikacja) |
| Test udostępnienia | Ktoś, kto dowiedział się tego 5 minut temu, czułby się pewnie, udostępniając to dalej |

## Outputs

| Artefakt | Lokalizacja | Format |
|----------|----------|--------|
| Gotowy scenariusz | `output/[topic-slug]-script.md` | Markdown z nagłówkiem metadanych i treścią scenariusza |

Gotowy scenariusz w `output/` to powierzchnia edycji dla człowieka. Otwórz go, przepisz linie, dostosuj haczyk, zmień uwagi o czasie. Etap 02 czyta to, co jest w tym pliku.
