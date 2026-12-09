# Specyfikacje platform

Ograniczenia rozdzielczości, czasu trwania i formatu dla każdej platformy. Agenci odwołują się do tego, by scenariusze i specyfikacje pasowały do docelowego formatu.

---

## Aktywna platforma

Ten workspace jest skonfigurowany dla **{{PRIMARY_PLATFORM}}** z docelowym czasem trwania **{{TARGET_DURATION}}**.

---

## TikTok / Reels (pionowe, krótkie formy)

| Właściwość | Wartość |
|----------|-------|
| Rozdzielczość | 1080 x 1920 (9:16) |
| FPS | 30 |
| Optymalny czas trwania | 45-60 sekund |
| Zakres czasu trwania | 30-90 sekund |
| Format eksportu | MP4, H.264 |
| Maks. rozmiar pliku | 287 MB (TikTok), 250 MB (Reels) |

**Strefy bezpieczne:**
- Górne 15% -- nakłada się interfejs platformy (nazwa użytkownika, opis)
- Dolne 10% -- nakłada się pasek nawigacji
- Trzymaj kluczowe treści w środkowych 75% kadru

**Zasady tekstu:**
- Minimalny rozmiar tekstu: 36 px przy szerokości 1080
- Maksymalnie 3 linie tekstu widoczne jednocześnie
- Wysoki kontrast wymagany (ciemny tekst na jasnym lub jasny na ciemnym)

---

## YouTube (poziome, długie formy)

| Właściwość | Wartość |
|----------|-------|
| Rozdzielczość | 1920 x 1080 (16:9) |
| FPS | 30 |
| Optymalny czas trwania | 5-8 minut |
| Zakres czasu trwania | 3-15 minut |
| Format eksportu | MP4, H.264 |
| Maks. rozmiar pliku | 256 GB |

**Strefy bezpieczne:**
- Minimalne. YouTube nie nakłada interfejsu na sam film.
- Dolne 10% -- pasek postępu i kontrolki pojawiają się po najechaniu
- Trzymaj napisy powyżej dolnych 15%

**Zasady tekstu:**
- Minimalny rozmiar tekstu: 24 px przy wysokości 1080
- Większa gęstość tekstu jest akceptowalna niż w krótkich formach
- Fragmenty kodu są czytelne przy tej rozdzielczości, jeśli mają 20 linii lub mniej

---

## YouTube Shorts (pionowe, krótkie formy)

| Właściwość | Wartość |
|----------|-------|
| Rozdzielczość | 1080 x 1920 (9:16) |
| FPS | 30 |
| Optymalny czas trwania | 30-45 sekund |
| Zakres czasu trwania | 15-60 sekund |
| Format eksportu | MP4, H.264 |

Te same zasady stref bezpiecznych co w TikTok/Reels.

---

## Uwagi dla wielu platform

Jeśli produkujesz na wiele platform:
- Najpierw twórz wersję pionową (9:16). Jest bardziej ograniczona.
- Wersje poziome mogą wykorzystać dodatkową szerokość do układów obok siebie.
- Scenariusz pozostaje ten sam. Specyfikacja zmienia układ i czasy, by pasowały do formatu.
- Utrzymuj osobne pliki specyfikacji dla każdej platformy: `[slug]-spec-vertical.md` i `[slug]-spec-horizontal.md`.
