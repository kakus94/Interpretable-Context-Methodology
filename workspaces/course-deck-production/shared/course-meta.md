# Metadane kursu

Ten plik jest szablonem. Agent wypełnia go na początku każdego nowego uruchomienia kursu, pytając użytkownika w formie rozmowy. NIE umieszczaj tutaj placeholderów -- to dane per kurs, a nie konfiguracja systemu.

## Jak używać

Na początku etapu 01 (lub etapu, na który wchodzi użytkownik) zbierz te informacje od użytkownika i zapisz kopię do folderu wyjściowego bieżącego etapu jako `[course-slug]-meta.md`:

```markdown
# [Nazwa kursu]

- **Opis:** [jedno zdanie]
- **Grupa docelowa:** [kto i na jakim poziomie]
- **Liczba sesji:** [liczba, domyślnie 8]
- **Czas trwania sesji:** [minuty, domyślnie 45]
- **Slajdy na sesję:** 15-25
- **Proporcje:** 16:9 (720pt x 405pt)
- **Materiał źródłowy:** [co użytkownik dostarczył w tym uruchomieniu]
```

Ten plik z metadanymi podróżuje dalej przez potok. Każdy etap czyta go z wyjścia poprzedniego etapu.
