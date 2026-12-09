# Paleta kolorów

Wszystkie kolory jako 6-cyfrowe kody hex. W kodzie PptxGenJS używaj bez prefiksu `#`. W HTML/CSS używaj z prefiksem `#`.

## Kolory podstawowe

| Rola | Hex | Zastosowanie |
|------|-----|-------|
| Główny | {{PRIMARY_COLOR}} | Nagłówki, kluczowe kształty, paski akcentów |
| Pomocniczy | {{SECONDARY_COLOR}} | Kształty wspierające, nagłówki drugorzędne |
| Akcent | {{ACCENT_COLOR}} | Wyróżnienia, podkreślenia, elementy interaktywne |

## Kolory neutralne

| Rola | Hex | Zastosowanie |
|------|-----|-------|
| Tło | {{BG_COLOR}} | Tło slajdu |
| Tekst | {{TEXT_COLOR}} | Tekst główny, domyślny kolor tekstu |

## Kolory wykresów

Używaj ich w tej kolejności dla wykresów wieloseryjnych. Wyprowadzone z palety podstawowej:

```
chartColors: ["{{PRIMARY_COLOR}}", "{{SECONDARY_COLOR}}", "{{ACCENT_COLOR}}"]
```

## Zasady kontrastu

- Tekst główny na tle musi mieć kontrast co najmniej 4,5:1
- Tekst nagłówków na kolorowych kształtach musi mieć kontrast co najmniej 3:1
- Nigdy nie stawiaj jasnego tekstu na jasnym tle ani ciemnego tekstu na ciemnym tle
