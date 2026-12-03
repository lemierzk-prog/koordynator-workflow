# Koordynator projektu — skill dla Claude Code

Skill do prowadzenia projektu programistycznego przez **jednego koordynatora** i **1–4 agentów-specjalistów** (np. backend, frontend, grafika, testy). Każdy z nich pracuje w osobnym czacie Claude Code, a cała ciągłość pracy jest zapisana w plikach w folderze `docs/` — dzięki temu po `clear` (wyczyszczeniu kontekstu) każdy wraca do pracy dokładnie tam, gdzie skończył.

> *English summary:* a Claude Code skill (written in Polish) for running a software project with one **coordinator** chat and 1–4 **role agents** in separate chats. The coordinator writes docs, splits work into numbered tasks (`T-001`…), answers agents' questions, reviews diffs, runs the full test suite and commits. Agents keep short handoff files so any chat can be cleared and resumed. Built to save tokens: strict length limits, risk-based review levels, Sonnet/Opus suggestions per task, quiet test commands and no polling loops.

## Jak to działa

```
 Ty (użytkownik)
   │  przenosisz jednolinijkowe komunikaty między czatami
   ▼
 Koordynator ──► „Weź T-008. docs/tasks/T-008-…/TASK.md” ──► Agent (np. Backend)
      ▲                                                          │
      └──────────── „T-008 (backend) gotowe do review.” ◄────────┘
```

1. **Koordynator** analizuje projekt (albo układa nowy z opisu), pisze dokumentację, proponuje role agentów i rozpisuje zadania.
2. **Agent** dostaje jedno zadanie, robi je, uruchamia swoje testy i pisze krótki raport.
3. **Koordynator** robi review (lekkie / standard / pełne — zależnie od ryzyka), uruchamia pełne testy, zatwierdza i robi commit.
4. Pytania, blokady i decyzje zawsze lądują w plikach, nigdy tylko w czacie.

## Najważniejsze cechy

- **Jedno źródło prawdy o statusach** — `docs/ACTIVE_TASKS.md` (`TODO → W TOKU → DO REVIEW → ZATWIERDZONE`, plus `DO POPRAWY`, `ZABLOKOWANE`). Zmienia go tylko koordynator.
- **Handoff** — każda rola ma swój plik stanu, aktualizowany automatycznie po każdym zadaniu i na słowo `handoff`. Po `clear` wystarczy jedna wiadomość startowa.
- **Poziomy review dopasowane do ryzyka** — drobne zmiany sprawdzane szybko, bezpieczeństwo, płatności i zmiany bazy danych dokładnie.
- **Oszczędność tokenów** — limity długości raportów i handoffów, precyzyjne listy plików do przeczytania, ciche komendy testów, testy w tle bez odpytywania w pętli, zbiorcze testy co 3 małe zadania.
- **Dobór modelu** — koordynator podpowiada dla każdego zadania Sonnet albo Opus (i poziom wysiłku), z automatyczną propozycją przejścia na Opus, gdy zadanie wraca do poprawy drugi raz.
- **Pomysły na później** — „mamy pomysł…” zapisuje pomysł w `IDEAS.md` (z krótką, szczerą oceną), zamiast od razu go robić. Zrobione i odrzucone trafiają do archiwum.
- **Prosty język** — koordynator i agenci rozmawiają z użytkownikiem bez żargonu, a decyzje podają jako wybór z rekomendacją.
- **Bezpieczne commity** — commit tylko z plikami danego zadania (bez `git add -A`), `git push` wyłącznie na prośbę użytkownika.
- **Porządki** — co ~10 zadań koordynator proponuje odchudzenie dokumentacji, żeby pliki nie puchły.

## Instalacja

Skopiuj folder `koordynator-projektu/` (z plikiem `SKILL.md`) do folderu ze skillami Claude Code:

- dla wszystkich projektów: `~/.claude/skills/koordynator-projektu/`
- tylko dla jednego projektu: `<projekt>/.claude/skills/koordynator-projektu/`

```bash
git clone https://github.com/lemierzk-prog/koordynator-workflow.git
mkdir -p ~/.claude/skills
cp -r koordynator-workflow/koordynator-projektu ~/.claude/skills/
```

W aplikacji Claude możesz też dodać skill przez ustawienia skilli, wgrywając folder `koordynator-projektu/` jako plik `.zip`.

## Jak zacząć

W czacie koordynatora napisz jedno z poniższych:

| Co chcesz zrobić | Co napisać |
|---|---|
| Wdrożyć workflow w istniejącym projekcie | `analizuj projekt` |
| Zacząć nowy projekt | `nowy projekt: <opis>` |
| Dodać zadanie | `nowe zadanie: <opis>` |
| Sprawdzić gotowe zadanie | `review T-003` |
| Zobaczyć stan prac | `status` |
| Zapisać pomysł na później | `mamy pomysł: <opis>` |
| Przejrzeć pomysły | `jakie mamy pomysły` |
| Odchudzić dokumentację | `zrób porządki` |
| Zapisać stan przed `clear` | `handoff` |

Koordynator na koniec wypisze gotowe wiadomości startowe dla agentów, np.:

```
Jesteś agentem roli Backend. Przeczytaj docs/roles/backend.md i wykonaj „Start sesji”.
```

Wklej ją w nowym czacie Claude Code — i gotowe.

## Struktura dokumentacji tworzonej w projekcie

```
docs/
  INDEX.md          ← mapa dokumentacji
  ACTIVE_TASKS.md   ← statusy zadań (tylko koordynator)
  DECISIONS.md      ← log decyzji
  IDEAS.md          ← pomysły na później
  IDEAS_ARCHIVE.md  ← pomysły zrobione i odrzucone
  roles/            ← koordynator.md + 1–4 role agentów
  handoffs/         ← jeden plik stanu na rolę
  tasks/T-001-<slug>/
    TASK.md           ← opis zadania + pytania i odpowiedzi
    raport-<rola>.md  ← raport agenta
    review.md         ← werdykt koordynatora
```

Wszystkie szablony tych plików są na końcu `SKILL.md`.

## Wersja

Protokół ról: **v10**. Przy starszej wersji w projekcie koordynator sam zaproponuje migrację.

## Licencja

MIT — zobacz [LICENSE](LICENSE).
