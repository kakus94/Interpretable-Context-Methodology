# Szablon scenariusza

Struktura, której przestrzega każdy plik script.md. Generator audio etapu 03 wyodrębnia tylko blok PASTE; reszta jest dla człowieka.

## Szkielet

```markdown
# Scenariusz -- {{Roboczy tytuł}}

**Status:** szkic / poprawiony / finalny
**Długość:** ~{{words}} słów / ~{{minutes}} przy tempie ElevenLabs
**Głos:** {{ELEVEN_VOICE_LABEL}}
**System wizualny:** {{odniesienie do filaru/tożsamości}}

---

## ► PASTE THIS into ElevenLabs

> Skopiuj wszystko między dwiema poziomymi liniami poniżej. Znaczniki tonu w `[nawiasach]` są celowe, zostaw je.

---

[matter-of-fact] {{Pierwsze zdanie narracji.}} {{Drugie zdanie.}}

[shift] {{Otwarcie bitu 2.}} {{...}}

[pointed] {{Zwrot bitu 3.}}

[warm] {{Zakończenie.}}

---

## Wersja z oznaczonymi bitami (robocza)

<!-- BEAT 1 -- Otwarcie (~20s) -->

[matter-of-fact] {{Ta sama proza bitu 1, powtórzona tutaj dla kontekstu edycji.}}

<!-- BEAT 2 -- {{opis}} (~Ns) -->

[shift] {{Proza bitu 2.}}

...

<!-- BEAT N -- Zakończenie (ciche) (~5s) -->

---

## Co zmieniło się względem poprzedniej wersji (jeśli dotyczy)

| Poprzedni bit | Los | Uwaga |
|------------|------|------|
| {{n}} | Zachowany / Poprawiony / Usunięty / Zastąpiony | {{powód}} |

## Uwagi dotyczące głosu i rzemiosła

- {{Wszelkie wyraźne ograniczenia, których przestrzegano}}
- {{Sprawdzenie liczby antytez}}
- {{Liczba słów vs cel}}
```

## Dlaczego dwie kopie prozy

Blok PASTE to to, co widzi ElevenLabs: czysty, bez znaczników, gotowy do API. Wersja z bitami to to, co widzą ludzie i etap 03: ta sama proza, ze znacznikami `<!-- BEAT N -->`, by krok dopasowania fraz miał stabilne punkty zaczepienia.

Edytując, najpierw edytuj wersję z bitami, a potem przenieś zmiany do bloku PASTE. Albo pisz w bloku PASTE i wyprowadź z niego ponownie wersję z bitami. Obie kolejności są poprawne; ważne, by obie wersje pozostawały zsynchronizowane.

## Znaczniki tonu

Używaj skonfigurowanego słownika: {{TONE_TAG_VOCABULARY}}.

Jeden znacznik na bit wystarczy. Nakładanie znaczników lub oznaczanie każdego zdania spłaszcza kontrast. Zobacz `../../skills/elevenlabs-narration/rules/tone-tags.md`.

## Bit zakończenia

Zawsze ostatni. Cichy. Blok PASTE nie ma tekstu dla tego bitu. Wersja z bitami ma znacznik plus `(ciche zakończenie -- logo + adres)`, by człowiek wiedział, że to celowe.
