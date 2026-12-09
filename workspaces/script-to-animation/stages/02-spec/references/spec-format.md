# Referencja formatu specyfikacji

Jak napisać specyfikację animacji. Specyfikacja to kontrakt między nagraniem głosu a animacją. Określa, CO wynik osiąga i KIEDY coś się dzieje. NIE narzuca, JAK to zaimplementować. Etap budowy ma swobodę twórczą w ramach progu jakości systemu designu.

---

## Nagłówek pliku specyfikacji

Każdy plik specyfikacji zaczyna się od metadanych:

```markdown
---
title: [Tytuł wideo]
format: short-form | long-form
resolution: 1080x1920 | 1920x1080
fps: 30
core-metaphor: [Jedno zdanie -- idea wizualna, wokół której zbudowane jest całe wideo]
color-arc: [Progresja koloru/nastroju scena po scenie, np. "Niebieski (odkrycie) > Bursztynowy (porównanie) > Czerwony (ustępstwo) > Niebieski (lustro)"]
source-script: [nazwa pliku z 01-script/output/]
---
```

---

## Wymagane sekcje

### Mapa bitów

Kontrakt czasowy. Każdy bit ma nazwę, przybliżony czas trwania, tekst narracji i nastrój. Czasy są przybliżone. Builder wylicza dokładne klatki.

```markdown
| Bit | ~Czas | Narracja (kluczowe linie) | Nastrój |
|------|-----------|----------------------|------|
| Haczyk | ~3s | "Kliknąłeś wyślij." | Napięcie, intryga |
| Budowa | ~8s | "To uruchomiło 12 000 operacji..." | Eskalacja, odsłonięcie |
| Rdzeń | ~12s | "Oto, co naprawdę się dzieje." | Jasność, gęstość |
| Zakończenie | ~4s | "Pytanie nigdy nie brzmiało..." | Rozwiązanie, kompresja |
```

**Odniesienie czasowe przy 30 fps:**
- Krótki bit (etykieta, przejście): ~2-3 sekundy
- Standardowy bit (jedno pojęcie): ~5-8 sekund
- Długi bit (złożona wizualizacja): ~8-12 sekund

### Filozofia wizualna

Dwie rzeczy do opisania w 3-5 akapitach:

1. **Co powinien zrozumieć widz bez dźwięku?** Które pojęcia wymagają opracowania wizualnego (diagramy, SVG, wizualizacje danych, ilustracje metafor), a które adnotacji tekstowej? Gdybyś wyciszył audio, jaki byłby argument wizualny?

2. **Jaką gęstość wizualną wymaga to wideo?** Własne ilustracje SVG z animowanymi detalami? Porównania na podzielonym ekranie? Płynne przejścia między pojęciami? Warstwowe diagramy budowane w czasie? Zasygnalizuj poziom ambicji.

### Kluczowe momenty

2-3 animacje, które MUSZĄ wybrzmieć, żeby wideo zadziałało. To niepodlegające negocjacji wymagania twórcze. Dla każdej wyjaśnij, czym jest i dlaczego ma znaczenie dla argumentu.

```markdown
1. **[Nazwa momentu]** -- [Czym jest i dlaczego ma znaczenie]
2. **[Nazwa momentu]** -- [Czym jest i dlaczego ma znaczenie]
```

### Elementy trwałe

Wszystko, co obejmuje kilka scen: powtarzający się element wizualny, element tła, który ewoluuje, licznik, który działa non-stop. Usuń tę sekcję, jeśli nic nie jest trwałe.

### Punkty synchronizacji audio

Konkretne słowa lub frazy narracji zmapowane na zdarzenia wizualne. To precyzyjna warstwa wyrównania między głosem a animacją.

```markdown
- "dokładny cytat z narracji" > [zdarzenie wizualne, które powinno się wydarzyć]
- "dokładny cytat" > [zdarzenie wizualne]
```

### Przepływ kolorów

Kolor i nastrój scena po scenie. Dominujący kolor i emocjonalny rejestr dla każdego bitu. Bez kodów hex dla każdego elementu.

```markdown
| Scena | Dominujący kolor | Nastrój |
|-------|---------------|------|
| Haczyk | Niebieski | Napięcie, tajemnica |
| Budowa | Bursztynowy | Eskalacja |
| Zakończenie | Niebieski | Lustro, rozwiązanie |
```

---

## Czego specyfikacja NIE zawiera

- **Numerów klatek.** Czasy są przybliżone. Builder wylicza dokładne klatki.
- **Nazw komponentów.** Specyfikacja opisuje koncepcje wizualne, a nie to, których komponentów użyć.
- **Pozycji w pikselach.** Układ to decyzja budowy.
- **Konfiguracji spring ani wartości easingu.** Implementacja animacji to decyzja budowy.
- **Definicji propsów.** Specyfikacja opisuje, co ma się wydarzyć, a nie jakie propsy przekazać.

Etap budowy ma system designu (próg jakości) i reguły skilla (referencja API). Nie potrzebuje, żeby specyfikacja mówiła mu, jakich narzędzi użyć.

---

## Przykładowy bit (styl kontraktu)

```markdown
### Haczyk (~3s)

**Narracja:** "Kliknąłeś wyślij."

**Wizualizacja:** Ekran telefonu na środku kadru. Palec dotyka przycisku wyślij. Po dotknięciu energia rozchodzi się od przycisku, sugerując ukrytą złożoność pod prostą czynnością. Widz powinien poczuć "chwila, co się właśnie stało?"

**Nastrój:** Napięcie, intryga. Intymna skala (jeden palec, jeden ekran) gotowa się rozszerzyć.
```

Porównaj z tym, czego NIE pisać:

```markdown
### Bit 1 [0-90]
Komponenty: PhoneFrame, TapRipple, TextReveal
Propsy:
- PhoneFrame: { screen: "message-app", scale: 0.8 }
- TapRipple: { origin: "send-button", color: "#3B82F6", expandTo: 1.5 }
```

Pierwsza wersja mówi builderowi, jaki jest zamysł twórczy. Druga mówi, jakich narzędzi użyć. Pierwsza daje lepszy wynik, bo builder może wybrać najlepszą implementację.

---

## Zasady

1. Jedno pojęcie na bit. Jeśli bit wyjaśnia dwie rzeczy, podziel go.
2. Wizualizacja musi nieść argument. Gdybyś wyciszył audio, widz powinien nadal śledzić główną ideę tylko z obrazu.
3. Narracja musi działać jako mowa. Przeczytaj ją na głos.
4. Opisuj koncepcje wizualne, a nie implementację. "Energia rozchodzi się na zewnątrz", a nie "TapRipple z expandTo: 1.5".
5. Czasy są przybliżone. Nie blokuj ich do konkretnych klatek.
