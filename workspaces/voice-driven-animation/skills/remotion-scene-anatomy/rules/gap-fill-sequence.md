# Sekwencja wypełniania luk

Jeśli `durationInFrames` sceny ustawiono na jej własne `(end - start)`, a start następnej sceny jest nawet odrobinę późniejszy niż koniec poprzedniej, między nimi pojawia się czarna klatka. Rozwiązanie: rozciągnij każdą sekwencję do startu następnego bitu i połóż pod całą kompozycją jednolite tło.

## Wzorzec

```tsx
<AbsoluteFill>
  {/* Podkład tła -- zapobiega czarnym błyskom */}
  <AbsoluteFill style={{background: BG_COLOR}} />

  <Audio src={staticFile('audio/video1.mp3')} />

  {beats.map((b, i) => {
    const from = Math.floor(b.start * fps);
    const next = beats[i + 1];
    // Rozciągnij tę sekwencję do startu następnego bitu; ostatni bit
    // trwa do totalFrames.
    const endFrame = next ? Math.floor(next.start * fps) : totalFrames;
    const durationInFrames = endFrame - from;
    const Scene = SCENES[b.id];
    return (
      <Sequence
        key={b.id}
        from={from}
        durationInFrames={durationInFrames}
        premountFor={30}
      >
        <Scene />
      </Sequence>
    );
  })}
</AbsoluteFill>
```

## Dlaczego to działa

Animacja sceny zwykle kończy się na długo przed naturalnym końcem bitu. Potem jej widoczne elementy trzymają się na ekranie, aż wetnie się następna sekwencja. Dzięki wypełnianiu luk cięcie następuje **dokładnie** w chwili startu następnej sekwencji. Między nimi nie zmieści się czarna klatka.

Tło `AbsoluteFill` to zabezpieczenie na wszelki wypadek. Nawet jeśli przez szczelinę pod-klatkową coś się prześlizgnie, podkład wyrenderuje kolor marki zamiast czerni.

## `premountFor`

`premountFor={30}` montuje nadchodzącą scenę 30 klatek (1 sekunda przy 30 fps) przed jej `from`. Wejścia sprężynowe zaczynają się liczyć wcześnie, więc gdy cięcie wypada, wejście jest już w toku, zamiast wyskakiwać sztywno.

## Montaż audio

Audio montuje się raz, w korzeniu kompozycji, a nie w każdej sekwencji. Licznik klatek każdej sekwencji jest lokalny dla sekwencji; zegar audio jest globalny dla kompozycji. Pozostają zsynchronizowane, bo oba zegary tykają z `fps`.

## Projekty serii

W projekcie wielowideo każde wideo ma własny plik kompozycji głównej (`Video1.tsx`, `Video2.tsx` itd.) z własnym `<Audio src={...} />`. Zarejestruj je jako osobne kompozycje w `Root.tsx`.
