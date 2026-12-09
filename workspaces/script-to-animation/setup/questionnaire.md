# Kwestionariusz onboardingu: Script-to-Animation

Przeczytaj ten plik, gdy użytkownik wpisze "setup". Zadaj WSZYSTKIE poniższe pytania w jednym przebiegu rozmowy. Użytkownik powinien móc odpowiedzieć na wszystko w jednej wiadomości. Konfigurują system produkcyjny, a nie konkretne wideo. Tematy poszczególnych wideo podaje się na początku każdego uruchomienia potoku.

---

### Q1: Jak nazywa się twoja marka lub projekt?
- Placeholder: `{{BRAND_NAME}}`
- Pliki: `brand-vault/identity.md`, `brand-vault/voice-rules.md`, `stages/01-script/references/content-pillars.md`, `stages/01-script/references/script-templates.md`, `stages/01-script/references/hook-system.md`, `stages/02-spec/references/design-system.md`
- Typ: wolny tekst

### Q2: Podaj 2-3 zdania, które brzmią dokładnie jak twoja marka.
- Placeholdery: `{{VOICE_RIGHT_EXAMPLE_1}}`, `{{VOICE_RIGHT_EXAMPLE_2}}`
- Pliki: `brand-vault/voice-rules.md`
- Typ: wolny tekst
- Przykład: "Ta sama historia. Trzy warstwy abstrakcji. Każda trudniejsza do skopiowania." / "Spędzili sześć miesięcy na budowie własnego potoku. Potem platforma dodała to natywnie."
- Uwaga: Staną się pozytywnymi przykładami w tabeli Reguł zdań.

### Q3: Podaj 2-3 zdania, których twoja marka nigdy by nie powiedziała.
- Placeholdery: `{{VOICE_WRONG_EXAMPLE_1}}`, `{{VOICE_WRONG_EXAMPLE_2}}`
- Pliki: `brand-vault/voice-rules.md`
- Typ: wolny tekst
- Przykład: "Uspołecznienie podstawowych usług dramatycznie przyspieszyło." / "W tym kompleksowym przewodniku zbadamy transformacyjną moc..."
- Uwaga: Staną się negatywnymi przykładami w tabeli Reguł zdań.

### Q4: Wymień rzeczy, które w twoich treściach są zawsze błędem. Wzorce, frazy lub nawyki do unikania.
- Placeholdery: `{{VOICE_HARD_CONSTRAINT_1}}`, `{{VOICE_HARD_CONSTRAINT_2}}`, `{{VOICE_HARD_CONSTRAINT_3}}`
- Pliki: `brand-vault/voice-rules.md`
- Typ: wolny tekst
- Przykład: "Myślniki długie. Nigdy." / "Pytania retoryczne brzmiące jak narrator dokumentalny." / "Więcej niż jedna struktura 'nie X, lecz Y' w scenariuszu."
- Uwaga: Staną się ponumerowaną listą błędów w Twardych ograniczeniach. Jeśli użytkownik poda mniej niż 3, agent wyprowadzi dodatkowe ograniczenia z przykładów Q2/Q3.

### Q5: Jak ma brzmieć twoja treść? (2-3 przymiotniki jako uzupełnienie)
- Placeholdery: `{{VOICE_ADJECTIVES}}`
- Pliki: `brand-vault/voice-rules.md`
- Typ: wolny tekst
- Przykład: "Konkretna, ciekawa, bezpośrednia"
- Uwaga: Uzupełnienie dla Q2-Q4. Konkretne przykłady są głównym źródłem. Przymiotniki pomagają wypełnić luki.
- Agent wyprowadza z Q2-Q5 razem (bez dodatkowych pytań):
  - `{{VOICE_PACING_DESCRIPTION}}` -- opis rytmu i gęstości
  - `{{VOICE_ANTI_PATTERN}}`, `{{VOICE_ANTI_PATTERN_DESCRIPTION}}` -- przeciwieństwo opisanego głosu

### Q6: Kto jest twoim odbiorcą, na czym mu zależy i co już wie?
- Placeholdery: `{{TARGET_AUDIENCE}}`, `{{AUDIENCE_CARES_ABOUT}}`, `{{AUDIENCE_KNOWLEDGE_LEVEL}}`
- Pliki: `brand-vault/identity.md`, `brand-vault/voice-rules.md`, `stages/01-script/references/content-pillars.md`
- Typ: wolny tekst
- Przykład: "Ciekawscy technologii millenialsi, którzy lubią coś budować. Znają podstawy, ale nie głęboką teorię."

### Q7: Co robi twoja marka? Jednym zdaniem.
- Placeholder: `{{BRAND_MISSION}}`
- Pliki: `brand-vault/identity.md`
- Typ: wolny tekst
- Agent wyprowadza z tego + Q1 + Q6 (bez dodatkowych pytań):
  - `{{BRAND_POSITIONING}}` -- deklaracja pozycjonowania
  - `{{CONTENT_MISSION}}` -- cel pojedynczej treści wyprowadzony z misji marki

### Q8: Jakie są twoje filary treści? (3-5 powtarzających się tematów, wokół których tworzysz)
- Placeholdery: `{{CONTENT_PILLAR_1}}` do `{{CONTENT_PILLAR_5}}`, a dla każdego filara: `{{PILLAR_N_ANGLE}}`, `{{PILLAR_N_TOPICS}}`, `{{PILLAR_N_AUDIENCE_FIT}}`, `{{PILLAR_N_TEMPLATE}}`
- Pliki: `stages/01-script/references/content-pillars.md`
- Typ: wolny tekst (lista oddzielona przecinkami)
- Przykład: "Wyjaśnienia AI, kreatywne programowanie, systemy designu"
- Agent wyprowadza szczegóły każdego filara (kąt, typowe tematy, dopasowanie do odbiorcy, domyślny szablon) z nazw filarów i kontekstu odbiorcy z Q6. Jeśli filarów jest mniej niż 4, usuń sekcję `{{?PILLAR_4}}`. Jeśli mniej niż 5, usuń sekcję `{{?PILLAR_5}}`.

### Q9: Jaką wartość zwykle dostarcza twoja treść? (wybierz co najmniej 2)
- Placeholdery: `{{VALUE_NOVEL_DESCRIPTION}}`, `{{VALUE_USABLE_DESCRIPTION}}`, `{{VALUE_QUESTION_DESCRIPTION}}`, `{{VALUE_INTERESTING_DESCRIPTION}}`
- Pliki: `stages/01-script/references/value-framework.md`
- Typ: wolny tekst
- Przykład: "Uczymy czegoś nowego (NOWATORSKIE) i dajemy narzędzie lub model myślowy do natychmiastowego użycia (PRZYDATNE)."
- Uwaga: Agent wypełnia opisy dla wszystkich czterech typów wartości, zaznaczając, ku którym marka się skłania. Typy, o których użytkownik nie wspomniał, dostają krótki ogólny opis, żeby ramy pozostały kompletne.

### Q10: Domyślny styl haczyka?
- Placeholder: `{{HOOK_STYLE}}`
- Pliki: `stages/01-script/references/hook-system.md`
- Typ: wybór
- Opcje: Wejście rytualne (zacznij od znajomej czynności), Śmiałe twierdzenie (podważ założenie), Niemożliwe pytanie (postaw zagadkę), Paradoks semantyczny (połącz nieprawdopodobne pojęcia), Brak domyślnego (wybór per temat)

### Q11: Jaka platforma i docelowy czas trwania?
- Placeholdery: `{{PRIMARY_PLATFORM}}`, `{{TARGET_DURATION}}`
- Pliki: `shared/platform-specs.md`, `stages/01-script/CONTEXT.md`
- Typ: wolny tekst
- Przykład: "YouTube, 5-8 minut" lub "TikTok/Reels, 30-60 sekund"

### Q12: Kolory marki? (główny, pomocniczy, akcent, tło, tekst jako kody hex)
- Placeholdery: `{{PRIMARY_COLOR}}`, `{{SECONDARY_COLOR}}`, `{{ACCENT_COLOR}}`, `{{BACKGROUND_COLOR}}`, `{{TEXT_COLOR}}`
- Pliki: `stages/02-spec/references/design-system.md`, `stages/02-spec/references/component-registry.md`, `stages/03-build/references/build-conventions.md`
- Typ: wolny tekst (kody hex)
- Jeśli użytkownik poda tylko 1-2 kolory, wypełnij resztę rozsądnymi wartościami domyślnymi.

### Q13: Czcionka nagłówków i czcionka tekstu głównego?
- Placeholdery: `{{HEADING_FONT}}`, `{{BODY_FONT}}`
- Pliki: `stages/02-spec/references/design-system.md`, `stages/02-spec/references/component-registry.md`, `stages/03-build/references/build-conventions.md`
- Typ: wolny tekst
- Domyślnie: Inter dla tekstu głównego, pogrubiony bezszeryfowy dla nagłówków.

### Q14: Czy chcesz, żeby potok generował kod animacji w Remotion?
- Typ: tak/nie
- Jeśli TAK: Zostaw `stages/03-build/` i sekcję `{{?BUILD_STAGE}}`. Wskaż użytkownikowi `stages/03-build/references/remotion-setup.md`.
- Jeśli NIE: Usuń folder `stages/03-build/` w całości. Usuń `{{?BUILD_STAGE}}...{{/BUILD_STAGE}}` z `CONTEXT.md`.

---

## Po onboardingu (proces dwuprzebiegowy)

**Przebieg 1:** Zbierz wszystkie odpowiedzi powyżej i zastąp bezpośrednie placeholdery.

**Przebieg 2 (przegląd głosu):** Po zastąpieniu placeholderów przedstaw użytkownikowi wygenerowane zasady głosu:

"Oto zasady głosu, które wyprowadziłem z twoich przykładów. Przejrzyj je i popraw wszystko, co nie pasuje do tego, jak naprawdę brzmisz:"

Pokaż wypełnione Twarde ograniczenia, tabelę Reguł zdań i sekcję Tempo. Użytkownik edytuje je, zanim zasady zostaną sfinalizowane. Daje to lepsze zasady niż jednorazowe wyprowadzenie, bo użytkownik wychwyci błędne interpretacje.

**Po obu przebiegach:** Wyprowadź i uzupełnij pozostałe pola:
1. Opis tempa i antywzorce (z Q2-Q5)
2. Pozycjonowanie marki i misję treści (z Q1, Q6, Q7)
3. Szczegóły każdego filara: kąt, tematy, dopasowanie do odbiorcy, szablon (z Q8 + Q6)
4. Opisy ram wartości (z Q9)

Następnie przeskanuj każdy plik `.md` w poszukiwaniu pozostałych wzorców `{{`. Jeśli jakieś zostaną, rozwiąż je. Powiedz użytkownikowi:

"Gotowe. Twój system produkcyjny jest skonfigurowany z głosem [nazwa marki], paletą [paleta] i platformą [platforma]. Aby zrobić wideo, po prostu podaj mi temat."
