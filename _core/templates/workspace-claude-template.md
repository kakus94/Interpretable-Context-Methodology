# [Nazwa workspace'u]

[Jedno zdanie: co robi ten workspace.]

## Mapa folderów

```
[nazwa-workspace]/
├── CLAUDE.md          (jesteś tutaj)
├── CONTEXT.md         (zacznij tutaj, by poznać routing zadań)
├── setup/             (kwestionariusz onboardingu)
├── skills/            (dołączone skille Claude z wiedzą domenową)
├── [folder-kontekstu]/  (wspólne pliki kontekstu)
├── stages/
│   ├── 01-[nazwa]/     ([krótki opis])
│   ├── 02-[nazwa]/     ([krótki opis])
│   └── 03-[nazwa]/     ([krótki opis])
└── shared/            (pliki referencyjne wspólne dla etapów)
```

## Wyzwalacze

| Słowo kluczowe | Akcja |
|---------|--------|
| `setup` | Uruchom kwestionariusz onboardingu |
| `status` | Pokaż postęp potoku dla wszystkich etapów |

## Routing

| Zadanie | Przejdź do |
|------|-------|
| [Typ zadania 1] | `stages/01-[nazwa]/CONTEXT.md` |
| [Typ zadania 2] | `stages/02-[nazwa]/CONTEXT.md` |
| [Typ zadania 3] | `stages/03-[nazwa]/CONTEXT.md` |

## Co wczytywać

<!-- Przypisz każdemu zadaniu minimalny zestaw plików. Wczytywanie większej liczby plików
     rozmywa jakość. Okno kontekstu to pamięć robocza, a nie magazyn. -->

| Zadanie | Wczytaj | NIE wczytuj |
|------|-----------|-------------|
| [Zadanie 1] | [minimalna lista plików] | [czego pominąć i dlaczego] |
| [Zadanie 2] | [minimalna lista plików] | [czego pominąć i dlaczego] |

## Przekazania między etapami

Każdy etap zapisuje wynik w swoim folderze `output/`. Następny etap czyta stamtąd. Jeśli edytujesz plik wyjściowy, następny etap podejmie twoje zmiany.
