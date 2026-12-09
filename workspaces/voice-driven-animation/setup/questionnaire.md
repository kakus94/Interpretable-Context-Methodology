# Kwestionariusz onboardingu: Voice-Driven Animation

Przeczytaj ten plik, gdy użytkownik wpisze "setup". Zadaj WSZYSTKIE poniższe pytania w jednym przebiegu rozmowy. Użytkownik powinien móc odpowiedzieć na wszystko w jednej wiadomości. Konfigurują system produkcyjny, a nie konkretne wideo. Tematy poszczególnych wideo podaje się na początku każdego uruchomienia potoku.

Po otrzymaniu odpowiedzi zastąp `{{PLACEHOLDERS}}` w całym workspace'ie, a następnie przedstaw wyprowadzone zasady głosu do przeglądu przez człowieka (proces dwuprzebiegowy na dole tego pliku).

Nigdy nie zapisuj prawdziwego klucza API, ID głosu ani hasła w żadnym pliku zapisywanym do repozytorium. Trafiają do `.env`, który `.gitignore` powinien już wykluczać. `shared/env-template.md` pokazuje zmienne i sposób lokalnego wypełnienia.

---

### Q1: Jak nazywa się twoja marka lub projekt?
- Placeholder: `{{BRAND_NAME}}`
- Pliki: `brand-vault/identity.md`, `brand-vault/voice-rules.md`, `stages/02-script/references/script-template.md`
- Typ: wolny tekst

### Q2: Podaj 2-3 zdania, które brzmią dokładnie jak twoja marka.
- Placeholdery: `{{VOICE_RIGHT_EXAMPLE_1}}`, `{{VOICE_RIGHT_EXAMPLE_2}}`
- Pliki: `brand-vault/voice-rules.md`
- Typ: wolny tekst
- Uwaga: Staną się pozytywnymi przykładami w tabeli Reguł zdań.

### Q3: Podaj 2-3 zdania, których twoja marka nigdy by nie powiedziała.
- Placeholdery: `{{VOICE_WRONG_EXAMPLE_1}}`, `{{VOICE_WRONG_EXAMPLE_2}}`
- Pliki: `brand-vault/voice-rules.md`
- Typ: wolny tekst
- Uwaga: Staną się negatywnymi przykładami w tabeli Reguł zdań.

### Q4: Wymień rzeczy, które w twoich treściach są zawsze błędem. Wzorce, frazy lub nawyki do unikania.
- Placeholdery: `{{VOICE_HARD_CONSTRAINT_1}}`, `{{VOICE_HARD_CONSTRAINT_2}}`, `{{VOICE_HARD_CONSTRAINT_3}}`
- Pliki: `brand-vault/voice-rules.md`
- Typ: wolny tekst
- Uwaga: Staną się ponumerowaną listą błędów w Twardych ograniczeniach. Jeśli użytkownik poda mniej niż 3, wyprowadź je z przykładów Q2/Q3.

### Q5: Jak ma brzmieć twoja treść? (2-3 przymiotniki)
- Placeholder: `{{VOICE_ADJECTIVES}}`
- Pliki: `brand-vault/voice-rules.md`
- Typ: wolny tekst
- Uwaga: Uzupełnienie dla Q2-Q4. Konkretne przykłady są głównym źródłem. Wyprowadź `{{VOICE_PACING_DESCRIPTION}}`, `{{VOICE_ANTI_PATTERN}}` i `{{VOICE_ANTI_PATTERN_DESCRIPTION}}` z tego oraz Q2-Q4.

### Q6: Kto jest twoim odbiorcą, na czym mu zależy i co już wie?
- Placeholdery: `{{TARGET_AUDIENCE}}`, `{{AUDIENCE_CARES_ABOUT}}`, `{{AUDIENCE_KNOWLEDGE_LEVEL}}`
- Pliki: `brand-vault/identity.md`, `brand-vault/voice-rules.md`
- Typ: wolny tekst

### Q7: Co robi twoja marka? Jednym zdaniem.
- Placeholder: `{{BRAND_MISSION}}`
- Pliki: `brand-vault/identity.md`
- Typ: wolny tekst
- Wyprowadź `{{BRAND_POSITIONING}}` i `{{CONTENT_MISSION}}` z Q1 + Q6 + Q7.

### Q8: Jakie są twoje filary treści? (3-5 powtarzających się tematów)
- Placeholdery: `{{CONTENT_PILLAR_1}}` do `{{CONTENT_PILLAR_5}}`
- Pliki: `stages/01-research/references/source-types.md`
- Typ: wolny tekst (lista oddzielona przecinkami)

### Q9: Domyślne znaczniki tonu, które ElevenLabs ma respektować.
- Placeholder: `{{TONE_TAG_VOCABULARY}}`
- Pliki: `stages/02-script/references/beat-markers.md`, `skills/elevenlabs-narration/rules/tone-tags.md`
- Typ: wolny tekst (lista oddzielona przecinkami)
- Przykład: rzeczowy, ironiczny, dociekliwy, ciepły, refleksyjny

### Q10: Docelowa platforma i czas trwania?
- Placeholdery: `{{PRIMARY_PLATFORM}}`, `{{TARGET_DURATION}}`
- Pliki: `shared/platform-specs.md`, `stages/02-script/CONTEXT.md`
- Typ: wolny tekst
- Przykład: YouTube, 2-3 minuty

### Q11: Kolory marki? (główny, akcent, tło, tekst jako kody hex)
- Placeholdery: `{{PRIMARY_COLOR}}`, `{{ACCENT_COLOR}}`, `{{BACKGROUND_COLOR}}`, `{{TEXT_COLOR}}`
- Pliki: `stages/04-animate/references/scene-template.md`
- Typ: wolny tekst

### Q12: Czcionka nagłówków i czcionka tekstu głównego?
- Placeholdery: `{{HEADING_FONT}}`, `{{BODY_FONT}}`
- Pliki: `stages/04-animate/references/scene-template.md`
- Typ: wolny tekst
- Domyślnie: Inter dla tekstu głównego, pogrubiona bezszeryfowa dla nagłówków.

### Q13: Ustawienia głosu ElevenLabs (ID głosu zostaje w `.env`, nigdy tutaj).
- Placeholdery: `{{ELEVEN_VOICE_LABEL}}`, `{{ELEVEN_MODEL_ID}}`, `{{ELEVEN_STABILITY}}`, `{{ELEVEN_SIMILARITY_BOOST}}`, `{{ELEVEN_SPEED}}`, `{{ELEVEN_OUTPUT_FORMAT}}`
- Pliki: `skills/elevenlabs-narration/SKILL.md`, `shared/env-template.md`
- Typ: strukturalny
- Przykład: etykieta głosu "Jake (Pro Voice Clone)", model `eleven_v3`, stability 0.5, similarity_boost 0.75, speed 1.0, output `mp3_44100_128`
- Uwaga: `{{ELEVEN_VOICE_LABEL}}` to wyłącznie czytelna nazwa. Faktyczne ID jest w `.env` pod `ELEVEN_VOICE_ID`.

### Q14: Preferencja transkrypcji Whisper?
- Placeholder: `{{WHISPER_MODEL}}`
- Pliki: `skills/whisper-beat-finder/SKILL.md`, `stages/03-voice/references/audio-pipeline.md`
- Typ: wybór
- Opcje: `medium.en` na CPU (domyślnie -- bezpieczne dla każdego GPU), `large-v3` na GPU (szybsze, ale na niektórych sterownikach CUDA może powodować segfault; w razie awarii przełącz na medium.en na CPU), `tiny.en` na CPU (tylko szkice)

### Q15: Zasób logo zakończenia i adres strony.
- Placeholdery: `{{LOCKUP_PATH}}`, `{{WEBSITE_URL}}`
- Pliki: `skills/remotion-scene-anatomy/rules/end-card-pattern.md`, `stages/04-animate/references/scene-template.md`
- Typ: wolny tekst
- Przykład: `public/brand/lockup.svg`, `twojafirma.pl`
- Uwaga: Zakończenie to zawsze logo + adres strony, nigdy nakładka z hasłem. Jeśli marka używała wcześniej hasła ("AI Realized." itd.), żyje ono gdzie indziej, a nie na zakończeniu.

### Q16: Projekt wielowideo czy pojedyncze wideo naraz?
- Placeholder: `{{PROJECT_SHAPE}}`
- Pliki: `stages/02-script/CONTEXT.md`, `stages/04-animate/references/scene-template.md`
- Typ: wybór
- Opcje: pojedyncze (jedno wideo na uruchomienie workspace'u), seria (wiele powiązanych wideo dzielących markę i sceny -- nazwy plików używają `videoN.mp3`, `Video1.tsx` itd.)

---

## Po onboardingu (proces dwuprzebiegowy)

**Przebieg 1:** Zbierz wszystkie odpowiedzi powyżej i zastąp bezpośrednie placeholdery w całym workspace'ie.

**Przebieg 2 (przegląd głosu):** Przedstaw wygenerowany `brand-vault/voice-rules.md` użytkownikowi:

"Oto zasady głosu, które wyprowadziłem z twoich przykładów. Przeczytaj je i popraw wszystko, co nie pasuje do tego, jak naprawdę brzmisz."

Pokaż wypełnione sekcje Twardych ograniczeń, tabelę Reguł zdań, Tempo i Czym głos NIE jest. Użytkownik edytuje je, zanim zasady zostaną sfinalizowane. Pozwala to wcześnie wychwycić błędne interpretacje.

**Po obu przebiegach:** Wyprowadź i uzupełnij pozostałe pola:
1. Opis tempa i antywzorce (z Q2-Q5)
2. Pozycjonowanie marki i misję treści (z Q1, Q6, Q7)
3. Wpisy kontekstu filarów (z Q8 + Q6)

Następnie przeskanuj każdy plik `.md` w poszukiwaniu pozostałych wzorców `{{`. Jeśli jakieś zostaną, rozwiąż je.

**Na końcu:** Przypomnij użytkownikowi, by wypełnił `.env` według `shared/env-template.md`. Lokalnie wkleja tam prawdziwe `ELEVEN_API_KEY` i `ELEVEN_VOICE_ID`. Nie zapisuj tych wartości w żadnym pliku przeznaczonym do commita.

Powiedz użytkownikowi: "Gotowe. Aby zrobić wideo, podaj mi temat, a zaczniemy od etapu 1."
