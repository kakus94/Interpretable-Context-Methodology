# Przejście na CPU dla Whispera

`medium.en` na CPU to domyślny wybór tego workspace'u, ponieważ nie wysypał się w żadnej konfiguracji, jakiej używaliśmy. `large-v3` na GPU jest szybsze, ale wywalało się na RTX 5080 ze sterownikiem CUDA 591.86 (i innymi niedawnymi kombinacjami sterownik+model). Wybierz jedną strategię:

## Domyślna (bezpieczna)

```python
import whisper
m = whisper.load_model("medium.en", device="cpu")
result = m.transcribe("audio.mp3",
                      word_timestamps=True,
                      language="en",
                      fp16=False,
                      verbose=False)
```

`fp16=False` jest wymagane przy działaniu na CPU. Bez tego Whisper wyświetla ostrzeżenie i po cichu zwalnia.

Przepustowość to mniej więcej 1 minuta nagrania na 1 minutę czasu rzeczywistego na nowoczesnym procesorze laptopa. Przy 3-minutowym wideo to wystarcza. Przy 30-minutowym nagraniu długiej formy może być potrzebne GPU.

## Opcjonalna ścieżka GPU

```python
m = whisper.load_model("large-v3", device="cuda")
result = m.transcribe("audio.mp3",
                      word_timestamps=True,
                      language="en",
                      fp16=True,
                      verbose=False)
```

Jeśli `whisper.load_model("large-v3")` wywala proces Pythona (segfault, abort lub ciche wyjście), natychmiastowym powrotem jest `medium.en` na CPU. Nie trać czasu na walkę ze sterownikiem w trakcie terminu.

Typowe sygnatury awarii, jakie widzieliśmy:
- Proces kończy się bez śladu stosu (segfault przy ładowaniu modelu)
- `cudaErrorIllegalAddress` podczas pierwszej partii dekodowania
- Proces zawiesza się po załadowaniu modelu, bez postępu

We wszystkich tych przypadkach przełącz na `medium.en` na CPU i kontynuuj.

## Dlaczego nie `tiny.en` ani `base.en`

Są szybsze, ale dają bardziej zaszumione czasy słów, zwłaszcza na granicach zdań. Dopasowywanie fraz bitów staje się mniej wiarygodne. Używaj ich tylko do szkiców sprawdzających.

## Zużycie pamięci

- `tiny.en` -- ~500 MB
- `base.en` -- ~600 MB
- `small.en` -- ~1 GB
- `medium.en` -- ~2,5 GB
- `large-v3` -- ~5 GB plus VRAM GPU

Uruchomienia `medium.en` na CPU potrzebują około 4 GB wolnej pamięci RAM dla bezpieczeństwa.
