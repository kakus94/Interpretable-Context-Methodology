# Składnia placeholderów

Jak działa system onboardingu. Workspace'y zawierają zmienne-placeholdery w plikach markdown. Agent onboardingu zastępuje je prawdziwą treścią, gdy użytkownik uruchamia `setup`.

---

## Podstawowa składnia

Placeholdery używają podwójnych nawiasów klamrowych i SCREAMING_SNAKE_CASE:

```
{{BRAND_NAME}}
{{TARGET_AUDIENCE}}
{{PRIMARY_COLOR}}
```

To dosłowne ciągi znaków w plikach markdown. Nie są zmiennymi kodu. Agent onboardingu znajduje je i zastępuje odpowiedziami użytkownika przez podstawienie tekstu.

---

## Zasady zastępowania

1. Agent onboardingu czyta `setup/questionnaire.md`, żeby poznać listę pytań
2. Każde pytanie odpowiada jednemu lub większej liczbie placeholderów
3. Każde pytanie określa, w których plikach występuje jego placeholder
4. Agent zadaje pytania w formie rozmowy i zbiera odpowiedzi
5. Agent zastępuje każde wystąpienie placeholdera odpowiadającą mu odpowiedzią
6. Po wszystkich podstawieniach agent skanuje cały workspace w poszukiwaniu pozostałych wzorców `{{`
7. Jeśli jakieś zostaną, agent je zgłasza i pyta użytkownika o brakujące informacje
8. Onboarding jest zakończony dopiero, gdy nie pozostał żaden placeholder

---

## Gdzie mogą występować placeholdery

Placeholdery mogą występować w dowolnym pliku markdown w workspace'ie:
- Pliki brand vault (voice-rules.md, identity.md)
- Pliki referencyjne (hook-system.md, design-system.md itd.)
- Pliki wspólne (platform-specs.md)
- Pliki CONTEXT.md etapów (tylko w wartościach tabeli Inputs, nie w strukturze routingu)

Placeholderów NIE należy umieszczać w:
- Plikach CLAUDE.md (muszą działać przed onboardingiem)
- Tabelach routingu w głównym CONTEXT.md (muszą działać przed onboardingiem)
- Samym pliku questionnaire.md (pytania są źródłem, a nie celem)

---

## Sekcje warunkowe

Sekcje warunkowe obejmują treść, która zostanie usunięta, jeśli użytkownik wskaże, że nie jest potrzebna.

Składnia:

```markdown
{{?SECTION_NAME}}

## Nagłówek sekcji

Treść, która może być lub nie być istotna...

{{/SECTION_NAME}}
```

**Reguła: bloki warunkowe mogą obejmować tylko całe sekcje.** Sekcja to nagłówek i cała treść pod nim, aż do następnego nagłówka tego samego lub wyższego poziomu.

Poprawnie:

```markdown
{{?VIDEO_PRODUCTION}}

## Ustawienia produkcji wideo

Rozdzielczość, liczba klatek na sekundę i format eksportu dla potoku wideo.

- Rozdzielczość: 1920x1080
- Liczba klatek: 30 fps
- Format eksportu: MP4

{{/VIDEO_PRODUCTION}}
```

Niepoprawnie (nie rób tego):

```markdown
- Pozycja pierwsza
{{?OPTIONAL_ITEM}}
- Pozycja druga (opcjonalna)
{{/OPTIONAL_ITEM}}
- Pozycja trzecia
```

Niepoprawnie (nie rób tego):

```markdown
Głos marki jest {{?FORMAL}}formalny i autorytatywny{{/FORMAL}}
{{?CASUAL}}swobodny i rozmowny{{/CASUAL}}.
```

Dlaczego ta reguła istnieje: usunięcie treści z wnętrza zdania zostawia osierocone znaczniki list, zepsute zdania lub niepoprawny markdown. Obejmowanie całych sekcji sprawia, że usunięcie zawsze zostawia czysty markdown.

---

## Konwencje nazw

Używaj opisowych nazw: `{{BRAND_NAME}}`, a nie `{{BN}}`.

Grupuj powiązane placeholdery wspólnymi prefiksami:
- `{{VOICE_DESCRIPTION}}`, `{{VOICE_ADJECTIVES}}`
- `{{PRIMARY_COLOR}}`, `{{SECONDARY_COLOR}}`, `{{ACCENT_COLOR}}`
- `{{CONTENT_PILLAR_1}}`, `{{CONTENT_PILLAR_2}}`

Nazwy sekcji warunkowych powinny opisywać to, co obejmują:
- `{{?BUILD_STAGE}}` dla sekcji etapu budowy
- `{{?PILLAR_4}}` dla czwartego filara treści

---

## Mapowanie kwestionariusza

Plik `setup/questionnaire.md` łączy pytania z placeholderami. Każdy wpis pytania określa:

- Treść pytania (to, o co pyta agent)
- Placeholder(y), które wypełnia
- Plik(i), w których występują te placeholdery
- Typ wejścia (wolny tekst, wybór wielokrotny, tak/nie)
- Opcjonalnie: pytania uzupełniające przy niejasnych odpowiedziach
- Opcjonalnie: logikę warunkową (jeśli odpowiedź to X, usuń sekcję Y)

Format opisany jest w `_core/templates/questionnaire-template.md`.
