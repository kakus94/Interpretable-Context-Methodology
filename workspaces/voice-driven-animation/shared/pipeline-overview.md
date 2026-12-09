# Przegląd potoku

Pięć etapów, co każdy zużywa i produkuje oraz gdzie znajduje się prawda na każdym kroku.

```
[01-research] -> [02-script] -> [03-voice] -> [04-animate] -> [05-render]
   brief         script.md        audio.mp3      Video1.tsx     out/videoN.mp4
                                  transcript     timing.ts
                                  beat-timings
```

## Źródło prawdy na każdym etapie

| Etap | Źródło prawdy | Dlaczego |
|-------|-----------------|-----|
| 01-research | Zweryfikowane zewnętrzne źródła cytowane w briefie | Brief to plan, a nie cytat |
| 02-script | Scenariusz w `stages/02-script/output/` | Generowanie lektora czyta tylko ten plik |
| 03-voice | Wyrenderowany `audio.mp3` | Jeśli audio różni się od scenariusza, wygrywa audio. Transkrypt odzwierciedla to, co faktycznie zostało powiedziane. |
| 04-animate | Wyprowadzony z transkryptu `beat-timings.md` | Czas jest zablokowany do audio, a nie do scenariusza |
| 05-render | Wynik kompozycji Remotion `Video1` | Deliverable to mp4 |

## Dlaczego audio wygrywa nad scenariuszem

ElevenLabs czasem pomija słowo, zmienia skrót albo mówi zdanie szybciej, niż oczekiwano. Transkrypt zapisuje to, co nagranie faktycznie mówi. Bity animacji są zablokowane do transkryptu, więc sygnały trafiają w wypowiadane słowo.

Jeśli audio zostanie wygenerowane ponownie, cała oś czasu w dalszych etapach jest przeliczana z nowego transkryptu. Etap 03 produkuje świeży `beat-timings.md`. Etap 04 czyta ten plik. Stałe `T` sceny pochodzą z niego.

## Wejścia per uruchomienie

Użytkownik rozpoczyna uruchomienie, podając temat (a w przypadku serii -- temat dla każdego wideo). Wszystko inne jest konfigurowane raz przez `setup/questionnaire.md`.
