# Format bloku PASTE

Plik scenariusza musi zawierać nagłówek `PASTE THIS into ElevenLabs`, a po nim narrację między dwiema liniami poziomymi `---`. Ekstraktor znajduje nagłówek (bez rozróżniania wielkości liter, ignorując prefiksy `► `, `▶ ` lub `> `), a następnie bierze wszystko między pierwszą a drugą linią `---` poniżej.

## Wymagany układ

```markdown
# Scenariusz -- Roboczy tytuł

[ustawienia / notatki tutaj -- ignorowane przez ekstraktor]

## ► PASTE THIS into ElevenLabs

> Skopiuj wszystko między dwiema poziomymi liniami poniżej. Znaczniki tonu w `[nawiasach]` są celowe, zostaw je.

---

[matter-of-fact] Pierwsze zdanie narracji. Drugie zdanie.

[shift] Nowy akapit podejmuje zmianę tonu.

---

## Wersja z oznaczonymi bitami (dla człowieka)

[Wszystko poniżej drugiej linii `---` jest ignorowane przez ekstraktor. Umieść tu znaczniki
bitów, notatki scen, historię zmian itd.]
```

## Co jest wysyłane

Tylko linie między dwiema liniami `---`. Linie zaczynające się od `>` są usuwane (to notatki autora dla człowieka, a nie narracja).

Puste linie między akapitami stają się naturalnymi pauzami w mowie. ElevenLabs interpretuje podziały akapitów jako oddechy.

## Czego NIE jest wysyłane

- Tytuł H1 (`# Scenariusz -- ...`)
- Linia instrukcji w blockquote `>`
- Sam nagłówek `## ► PASTE THIS`
- Wszystko poniżej zamykającej linii `---` (wersja z bitami, dziennik zmian, notatki o głosie)

## Jeden nagłówek na plik

Ekstraktor znajduje pierwsze dopasowanie. Nie umieszczaj wielu sekcji `PASTE THIS` w jednym pliku. Dla serii użyj jednego pliku na wideo (`script-video1.md`, `script-video2.md` itd.).

## Weryfikacja przed wydaniem tokenów

Najpierw uruchom ekstraktor w trybie `--dry-run`. Wypisuje wyodrębniony tekst bez wywoływania API. Jeśli wynik dry-run wygląda źle, popraw umieszczenie linii reguł, zanim uruchomisz go naprawdę.
