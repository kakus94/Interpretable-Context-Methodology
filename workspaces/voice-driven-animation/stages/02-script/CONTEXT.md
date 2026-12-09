# Etap 02: Scenariusz

Weź zweryfikowany brief i napisz scenariusz gotowy do ElevenLabs. Scenariusz ma dwie twarze: czysty blok PASTE, który trafia do API, oraz wersję z oznaczonymi bitami, która idzie dalej w potoku.

## Inputs

| Źródło | Plik/Lokalizacja | Sekcja/Zakres | Dlaczego |
|--------|--------------|---------------|-----|
| Etap 01 | `../01-research/output/[topic-slug]-brief.md` | Cały plik | Źródło twierdzeń i cytowań |
| Brand vault | `../../brand-vault/voice-rules.md` | Od "Twarde ograniczenia" do "Czym głos NIE jest" | Dyscyplina tonu |
| Brand vault | `../../brand-vault/identity.md` | "Marka w jednym zdaniu" i "Odbiorcy" | Do kogo mówimy |
| Referencja | `references/script-template.md` | Cały plik | Wymagana struktura pliku scenariusza |
| Referencja | `references/beat-markers.md` | Cały plik | Jak wyznaczać bity, by etap 03 znalazł granice |
| Skill | `../../skills/elevenlabs-narration/rules/paste-block.md` | Cały plik | Dokładny format bloku PASTE |
| Skill | `../../skills/elevenlabs-narration/rules/tone-tags.md` | Słownik znaczników | Jakie znaczniki w `[nawiasach]` honoruje ElevenLabs |
| Wspólne | `../../shared/platform-specs.md` | Docelowy czas trwania | Budżet liczby słów |

## Process

1. Oblicz budżet słów. ElevenLabs działa z tempem ~150-170 słów na minutę wraz z pauzami. Pomnóż przez `{{TARGET_DURATION}}`, by uzyskać docelową liczbę słów.
2. Nakreśl bity: otwarcie, problem, dowody (z cytowaniami z briefu), zwrot, wniosek, zakończenie. Ponumeruj je.
3. Napisz blok PASTE za jednym podejściem, utrzymując każdy bit w mniej więcej jego części budżetu. Używaj znaczników `[matter-of-fact]`, `[shift]`, `[pointed]`, `[warm]` oszczędnie (jeden na bit w zupełności wystarczy).
4. Odwzoruj blok PASTE poniżej w sekcji "Wersja z oznaczonymi bitami", używając znaczników HTML-owych `<!-- BEAT N -- opis (~Ns) -->` między akapitami. To wersja robocza. Dopasowanie fraz w etapie 03 używa pierwszych 3-5 słów każdego bitu.
5. Wykonaj audyty względem zasad głosu. Przepisz każdą linię, która narusza zasady.
6. Zapisz do `output/[topic-slug]-script.md`.

## Checkpoints

| Po kroku | Agent pokazuje | Człowiek decyduje |
|------------|---------------|---------------|
| 2 | Zarys bitów (jedna linia na bit) | Zatwierdź lub przebuduj strukturę |
| 5 | Pełny szkic z wynikami audytu | Zatwierdź, poproś o przepisanie lub zmień ton |

## Audit

| Kontrola | Warunek zaliczenia |
|-------|---------------|
| Ograniczenia głosu | Zero naruszeń twardych ograniczeń z `voice-rules.md` |
| Liczba antytez | Najwyżej jeden wzorzec "nie X, lecz Y" w całym scenariuszu |
| Liczba myślników długich | Zero myślników długich w całym tekście |
| Budżet słów | W granicach +/-10% z `{{TARGET_DURATION}}` * ~160 słów/min |
| Twierdzenia ze źródłami | Każde twierdzenie ilościowe prowadzi do cytowania w briefie |
| Blok PASTE | Poprawnie wyodrębnia się przez `--dry-run` z ElevenLabs |

## Outputs

| Artefakt | Lokalizacja | Format |
|----------|----------|--------|
| Plik scenariusza | `output/[topic-slug]-script.md` | Markdown z blokiem PASTE, referencją bitów i uwagami o zmianach |

Człowiek edytuje blok PASTE. Następny etap wyodrębnia go ponownie, gdy użytkownik wygeneruje audio.
