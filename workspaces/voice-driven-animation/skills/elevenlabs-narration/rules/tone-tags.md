# Znaczniki tonu

Znaczniki w linii, które ElevenLabs honoruje, gdy model to `eleven_v3` lub nowszy. Znacznik kształtuje sposób wypowiedzi kolejnych zdań aż do następnego znacznika.

## Format

Umieść znacznik w nawiasach kwadratowych na początku zdania lub akapitu, w którym ton się zmienia. Znacznik **nie** jest wypowiadany.

```
[matter-of-fact] Większość firm, które kupują AI, nigdy nie widzi wartości.
[shift] Ale te, którym się udaje, mają pod spodem strukturę.
```

## Słownik dla tego workspace'u

Skonfigurowane znaczniki: {{TONE_TAG_VOCABULARY}}

Typowe znaczniki ogólnego przeznaczenia, na które możesz liczyć:

| Znacznik | Do czego |
|-----|---------|
| `matter-of-fact` | Domyślna narracja. Neutralna wypowiedź, równe tempo. |
| `wry` | Pokazywanie wzorca porażki z dystansem. Lekko ironiczne. |
| `shift` | Zwrot tonalny. Często używany, by przejść od problemu do rozwiązania. |
| `pointed` | Pojedyncza linia z naciskiem. Wolniej, wyraźnie. |
| `thoughtful` | Refleksyjnie. Trochę wolniej, z większym oddechem. |
| `warm` | Zakończenie lub zaproszenie. Mniej urwane, przyjaźniejsze. |
| `conversational` | Lżejszy tryb. Dobre do studiów przypadków i anegdot. |
| `pause` | Krótki odpoczynek, przydatny między długimi zdaniami. |

## Czego ElevenLabs NIE honoruje

- Didaskalia ("(uśmiecha się)", "(ciężko wzdycha)") -- ignorowane.
- Długie opisowe znaczniki, np. `[in a voice that feels both confident and inviting]` -- ignorowane lub traktowane jako szum.
- Nakładane znaczniki `[matter-of-fact] [pause]` w jednej linii -- przebija się tylko pierwszy.

## Bitowe pauzy

Dla dłuższego odpoczynku niż daje podział akapitu, napisz `[pause]` w osobnej linii między zdaniami. Używaj oszczędnie. Transkrypt odzwierciedli to jako ciszę między słowami.

## Gęstość znaczników

Mniej więcej jeden znacznik na bit (40-80 słów). Oznaczenie każdego akapitu spłaszcza kontrast. Jeden znacznik na minutę sprawia, że wypowiedź wraca do domyślnej.
