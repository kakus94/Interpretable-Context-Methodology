# Script-to-Animation

Ten workspace prowadzi cię od pomysłu na treść przez pisanie scenariusza, specyfikację animacji i budowę -- jeden etap na raz.

## Mapa folderów

```
script-to-animation/
├── CLAUDE.md              (jesteś tutaj)
├── CONTEXT.md             (zacznij tutaj, by poznać routing zadań)
├── setup/
│   └── questionnaire.md   (onboarding -- uruchom poleceniem "setup")
├── skills/                (dołączone skille Claude do budowy i designu)
│   ├── remotion-best-practices/  (pełny skill Remotion: SKILL.md + 35 plików reguł)
│   └── frontend-design/   (filozofia designu i estetyka: SKILL.md)
├── brand-vault/
│   ├── CONTEXT.md         (kieruje do plików głosu i tożsamości)
│   ├── voice-rules.md     (styl i ton pisania)
│   └── identity.md        (nazwa marki, odbiorca, pozycjonowanie)
├── stages/
│   ├── 01-script/         (temat -> gotowy scenariusz)
│   │   ├── CONTEXT.md
│   │   ├── output/
│   │   └── references/    (system haczyków, szablony, filary)
│   ├── 02-spec/           (scenariusz -> specyfikacja animacji)
│   │   ├── CONTEXT.md
│   │   ├── output/
│   │   └── references/    (format specyfikacji, komponenty, system designu)
│   └── 03-build/          (specyfikacja -> kod Remotion)
│       ├── CONTEXT.md
│       ├── output/
│       └── references/    (konwencje budowy)
└── shared/
    └── platform-specs.md  (rozdzielczość, czas trwania, format dla każdej platformy)
```

## Wyzwalacze

| Słowo kluczowe | Akcja |
|---------|--------|
| `setup` | Uruchom kwestionariusz onboardingu -- konfiguruje markę, głos, odbiorcę, platformę |
| `status` | Pokaż postęp potoku dla wszystkich trzech etapów |

### Jak działa `status`

Przeskanuj foldery `stages/*/output/`. Dla każdego etapu, jeśli folder wyjściowy zawiera pliki (inne niż .gitkeep), etap jest ZAKOŃCZONY. W przeciwnym razie OCZEKUJE. Wyrenderuj:

```
Status potoku: script-to-animation

  [01-script]  ------>  [02-spec]  ------>  [03-build]
     STATUS               STATUS              STATUS
  (pliki...)            (pliki...)           (pliki...)
```

## Routing

| Zadanie | Przejdź do |
|------|-------|
| Napisz scenariusz | `stages/01-script/CONTEXT.md` |
| Stwórz specyfikację animacji | `stages/02-spec/CONTEXT.md` |
| Zbuduj kod Remotion | `stages/03-build/CONTEXT.md` |
| Skonfiguruj ten workspace | `setup/questionnaire.md` |

## Co wczytywać

| Zadanie | Wczytaj | NIE wczytuj |
|------|-----------|-------------|
| Napisz scenariusz | `brand-vault/voice-rules.md`, `brand-vault/identity.md`, `stages/01-script/references/*`, `shared/platform-specs.md` | `skills/remotion-best-practices/`, `stages/02-spec/references/`, `stages/03-build/references/` |
| Stwórz specyfikację animacji | `stages/01-script/output/`, `stages/02-spec/references/*`, `skills/frontend-design/SKILL.md` | `brand-vault/`, `stages/01-script/references/`, `stages/03-build/references/`, `skills/remotion-best-practices/` |
| Zbuduj kod Remotion | `stages/02-spec/output/`, `stages/03-build/references/*`, `skills/remotion-best-practices/SKILL.md`, `stages/02-spec/references/design-system.md` | `brand-vault/`, `stages/01-script/`, `stages/02-spec/references/spec-format.md`, `stages/02-spec/references/animation-guide.md` |

## Przekazania między etapami

Każdy etap zapisuje wynik w swoim folderze `output/`. Następny etap czyta stamtąd. Jeśli edytujesz plik wyjściowy między etapami, następny etap podejmie twoje zmiany. To główny sposób sterowania potokiem.
