# Szablon środowiska

Potok czyta sekrety z lokalnego pliku `.env`. **Nigdy nie commituj `.env`.** Ten plik pokazuje, jakie zmienne wypełnić lokalnie.

## Wymagana zawartość `.env`

Utwórz plik o nazwie `.env` w katalogu głównym projektu (obok `package.json` lub katalogu z plikami Python) z tymi kluczami:

```
# ElevenLabs (wymagane dla generowania lektora w etapie 03)
ELEVEN_API_KEY=
ELEVEN_VOICE_ID=

# Ustawienia głosu ElevenLabs (opcjonalne -- pokazane wartości domyślne)
ELEVEN_MODEL_ID=eleven_v3
ELEVEN_STABILITY=0.5
ELEVEN_SIMILARITY_BOOST=0.75
ELEVEN_SPEED=1.0
ELEVEN_OUTPUT_FORMAT=mp3_44100_128
```

## Jak zdobyć wartości

- `ELEVEN_API_KEY` -- panel ElevenLabs, menu profilu, "API Keys". Wygeneruj nowy klucz tylko dla tego projektu.
- `ELEVEN_VOICE_ID` -- panel ElevenLabs, "Voices", kliknij swój głos, skopiuj ID z adresu URL lub z panelu ustawień głosu.

## `.gitignore`

Przed czymkolwiek innym upewnij się, że `.env` jest w `.gitignore`:

```
.env
.env.local
.env.*.local
```

## Czego oczekują etapy

| Etap | Czyta z `.env` | Uwagi |
|-------|-------------------|-------|
| 03-voice | `ELEVEN_API_KEY`, `ELEVEN_VOICE_ID` oraz opcjonalne zmienne ustawień głosu | Skrypt Python `skills/elevenlabs-narration/scripts/generate-audio.py` wczytuje je przez `python-dotenv`. |
| Wszystkie pozostałe | Nic | Etapy 01, 02, 04 i 05 nie wywołują żadnej płatnej usługi. |

## Czego NIE wpisujemy do `.env`

Treści kreatywnej dla konkretnego wideo (tekst scenariusza, czasy bitów, kod scen). Te żyją w wynikach etapów i są commitowane normalnie. `.env` służy wyłącznie do danych uwierzytelniających.
