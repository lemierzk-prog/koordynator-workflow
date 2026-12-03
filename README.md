# Koordynator projektu — skill dla Claude Code

**Prowadź projekt programistyczny jak mały zespół: jeden „kierownik” i kilku „specjalistów” — każdy w osobnym czacie Claude Code.**

Skill zamienia Claude Code w zespół: jeden czat jest **koordynatorem** (planuje, rozdziela pracę, sprawdza i zatwierdza), a 1–4 inne czaty to **agenci** (np. Backend, Frontend, Grafika, Testy), którzy wykonują konkretne zadania. Wszystko, co ważne, jest zapisywane w plikach w folderze `docs/`, więc żaden czat niczego nie „zapomina” — nawet po wyczyszczeniu rozmowy.

> **English summary:** a Claude Code skill (written in Polish) for running a software project with one **coordinator** chat and 1–4 **role agents** in separate chats. The coordinator writes the docs, splits work into numbered tasks (`T-001`…), answers agents' questions, reviews diffs, runs the full test suite and commits. Agents keep short handoff files, so any chat can be cleared and resumed without losing context. It is built to save tokens: strict length limits, risk-based review levels, a Sonnet/Opus suggestion per task, quiet test commands and no polling loops.

---

## Spis treści

1. [Po co to jest](#po-co-to-jest)
2. [Najważniejsza idea w 30 sekund](#najważniejsza-idea-w-30-sekund)
3. [Kto jest kim](#kto-jest-kim)
4. [Instalacja](#instalacja)
5. [Pierwsze uruchomienie krok po kroku](#pierwsze-uruchomienie-krok-po-kroku)
6. [Życie jednego zadania — przykład od początku do końca](#życie-jednego-zadania--przykład-od-początku-do-końca)
7. [Komunikaty między czatami](#komunikaty-między-czatami)
8. [Statusy zadań](#statusy-zadań)
9. [Pytania i blokady agentów](#pytania-i-blokady-agentów)
10. [Review — jak koordynator sprawdza pracę](#review--jak-koordynator-sprawdza-pracę)
11. [Testy](#testy)
12. [Wybór modelu (Sonnet / Opus)](#wybór-modelu-sonnet--opus)
13. [Handoff i `clear` — jak nie tracić kontekstu](#handoff-i-clear--jak-nie-tracić-kontekstu)
14. [Pomysły na później](#pomysły-na-później)
15. [Commity i wysyłanie na GitHuba](#commity-i-wysyłanie-na-githuba)
16. [Porządki w dokumentacji](#porządki-w-dokumentacji)
17. [Oszczędzanie tokenów](#oszczędzanie-tokenów)
18. [Wszystkie komendy koordynatora](#wszystkie-komendy-koordynatora)
19. [Pliki, które powstają w projekcie](#pliki-które-powstają-w-projekcie)
20. [Najczęstsze pytania](#najczęstsze-pytania)
21. [Wskazówki](#wskazówki)

---

## Po co to jest

Gdy budujesz coś większego z Claude Code w jednym czacie, szybko pojawiają się problemy:

- rozmowa robi się bardzo długa, model zaczyna gubić wcześniejsze ustalenia,
- po `clear` (wyczyszczeniu rozmowy) trzeba wszystko tłumaczyć od nowa,
- jeden czat robi naraz backend, wygląd, grafiki i testy — i robi to coraz gorzej,
- nikt nie sprawdza, czy zmiana nie zepsuła czegoś innego,
- limity zużywają się szybko, bo model wciąż czyta te same długie rzeczy.

Ten skill rozwiązuje to podziałem pracy i dyscypliną:

- **każdy czat ma jedną rolę** i zna tylko swój kawałek projektu,
- **każda praca to ponumerowane zadanie** z jasnym opisem i kryteriami „kiedy jest skończone”,
- **wszystko ląduje w plikach**, nie tylko w rozmowie,
- **koordynator sprawdza każdą zmianę** i dopiero wtedy ją zatwierdza,
- **pliki mają limity długości**, więc czytanie ich nie zjada limitu.

## Najważniejsza idea w 30 sekund

```
                 ┌──────────────────────────────┐
                 │          Ty (człowiek)       │
                 │  przenosisz krótkie          │
                 │  komunikaty między czatami   │
                 └──────────────┬───────────────┘
                                │
          ┌─────────────────────┼──────────────────────┐
          ▼                     ▼                      ▼
   ┌─────────────┐      ┌──────────────┐       ┌──────────────┐
   │ KOORDYNATOR │      │ Agent:       │       │ Agent:       │
   │ planuje,    │◄────►│ Backend      │       │ Frontend     │ ...
   │ sprawdza,   │      │ robi zadania │       │ robi zadania │
   │ commituje   │      └──────────────┘       └──────────────┘
   └─────────────┘
          │                    wszyscy czytają i piszą
          ▼                              ▼
   ┌───────────────────────────────────────────────────────────┐
   │ docs/  — zadania, raporty, decyzje, stan każdej roli      │
   └───────────────────────────────────────────────────────────┘
```

Czaty **nie rozmawiają ze sobą bezpośrednio**. Ty kopiujesz między nimi **jednolinijkowe komunikaty**, np.:

```
Weź T-008. docs/tasks/T-008-logowanie-google/TASK.md
```

Cała treść (co zrobić, jak, dlaczego) jest w pliku, na który komunikat wskazuje. Dzięki temu kopiujesz jedną linijkę, a nie ściany tekstu.

## Kto jest kim

### Koordynator (1 czat)

Jedyny, który korzysta z tego skilla. Jego zadania:

- analizuje projekt albo układa nowy z Twojego opisu,
- pisze dokumentację w `docs/` i proponuje role agentów,
- dzieli pracę na zadania `T-001`, `T-002`… i każde dokładnie opisuje,
- prowadzi jedyną listę statusów: `docs/ACTIVE_TASKS.md`,
- odpowiada na pytania agentów i rozwiązuje blokady,
- sprawdza wykonaną pracę (review), uruchamia pełne testy,
- zatwierdza zadanie i robi commit,
- prowadzi listę pomysłów na później,
- **rozmawia z Tobą prostym językiem** — bez żargonu; decyzje podaje jako wybór z 2–3 opcji i swoją rekomendacją.

Koordynator **sam nie programuje** (poza drobnymi poprawkami przy review, np. literówką).

### Agenci (1–4 czaty)

Specjaliści od jednego obszaru, np.:

| Przykładowa rola | Co robi |
|---|---|
| Backend | serwer, baza danych, logika |
| Frontend / UI | ekrany, wygląd, interakcje |
| Grafika | ikony, sprite'y, assety |
| Testy / QA | testy automatyczne, sprawdzanie błędów |

Role dobiera koordynator do projektu (zwykle 2–3 wystarczą, maksymalnie 4). **Agenci nie znają skilla** — wszystko, co muszą wiedzieć, mają w pliku swojej roli `docs/roles/<rola>.md`. Agent:

- bierze jedno zadanie, robi je i uruchamia **swoje** testy,
- pisze krótki raport,
- wysyła jednolinijkowy komunikat „gotowe do review”,
- **nie zmienia statusów i nie robi commitów** — to robi koordynator.

### Ty

Decydujesz, akceptujesz propozycje koordynatora i przenosisz komunikaty między czatami. Nie musisz znać się na technikaliach — koordynator tłumaczy wszystko po ludzku, a jeśli musisz coś zrobić sam (np. utworzyć klucz w jakimś serwisie), dostajesz ponumerowane kroki: gdzie kliknąć, co wpisać, co powinno się pokazać.

## Instalacja

Skopiuj folder `koordynator-projektu/` (z plikiem `SKILL.md`) do folderu ze skillami Claude Code:

- dla wszystkich projektów: `~/.claude/skills/koordynator-projektu/`
- tylko dla jednego projektu: `<projekt>/.claude/skills/koordynator-projektu/`

```bash
git clone https://github.com/lemierzk-prog/koordynator-workflow.git
mkdir -p ~/.claude/skills
cp -r koordynator-workflow/koordynator-projektu ~/.claude/skills/
```

W aplikacji Claude możesz też dodać skill w ustawieniach skilli, wgrywając folder `koordynator-projektu/` spakowany do `.zip`.

Skill uruchamia się sam, gdy mówisz o koordynatorze, agentach, zadaniach `T-XXX`, handoffie, review itp. Możesz go też wywołać wprost: `/koordynator-projektu`.

## Pierwsze uruchomienie krok po kroku

### Wariant A: masz już projekt

1. Otwórz Claude Code w folderze projektu. To będzie **czat koordynatora**.
2. Napisz: `analizuj projekt`.
3. Koordynator:
   - przegląda kod, README, konfigurację i testy,
   - ustala komendy do testów i uruchamia je raz, żeby zapisać, co działało „na starcie” (dzięki temu później wiadomo, czy coś zepsuło nowe zadanie, czy było zepsute wcześniej),
   - pisze Ci prosto: co to za projekt, co działa, czego brakuje, co jest ryzykowne,
   - proponuje role agentów (z uzasadnieniem) i **pyta o zgodę**,
   - pyta, czy dodać automatyczne sprawdzanie kodu na GitHubie (CI).
4. Po Twojej akceptacji tworzy folder `docs/`, pliki ról, pierwsze 3–6 zadań i wypisuje **wiadomości startowe** dla agentów.
5. Dla każdej roli otwórz **nowy czat** Claude Code w tym samym folderze i wklej jego wiadomość startową, np.:
   ```
   Jesteś agentem roli Backend. Przeczytaj docs/roles/backend.md i wykonaj „Start sesji”.
   ```
6. Agent przeczyta swoją rolę, powie krótko, jaki jest stan, i poczeka na zadanie.

### Wariant B: zaczynasz od zera

1. Otwórz Claude Code w pustym folderze.
2. Napisz: `nowy projekt: <opis tego, co chcesz zbudować>`.
3. Koordynator zada maksymalnie 3–5 pytań naraz (tylko o rzeczy, które zmieniają sposób budowy), zaproponuje technologie — tłumacząc, co dają Tobie, a nie same nazwy — strukturę i role, i zapyta o akceptację.
4. Po akceptacji tworzy dokumentację, plan architektury i pierwsze zadania. Zwykle `T-001` to szkielet projektu z działającymi testami.
5. Dalej jak w wariancie A, od punktu 5.

## Życie jednego zadania — przykład od początku do końca

Załóżmy, że chcesz dodać logowanie przez Google.

**1. Ty → koordynator**

```
nowe zadanie: logowanie przez Google
```

**2. Koordynator tworzy zadanie.** Ocenia, czy nie jest za duże (jeśli tak — dzieli je na kilka), ustala poziom sprawdzania (tu: `pełne`, bo chodzi o logowanie) i model (tu: Opus). Tworzy plik `docs/tasks/T-008-logowanie-google/TASK.md`, w którym jest:

- cel w 1–3 zdaniach,
- co wchodzi w zakres, a co nie,
- **kryteria akceptacji** — sprawdzalna lista „kiedy jest gotowe”,
- jakie testy uruchomić i jakie dopisać,
- **dokładna lista plików do przeczytania** (konkretne pliki i funkcje, nie „cały folder”),
- czy może iść równolegle z innymi zadaniami,
- notatki koordynatora (ostrzeżenia, kontekst, kroki dla Ciebie).

Potem pisze Ci np.:

> Przed wklejeniem ustaw w czacie agenta: model **Opus**, wysiłek **wysoki** (logowanie wymaga ostrożności).
> ```
> Weź T-008. docs/tasks/T-008-logowanie-google/TASK.md
> ```

**3. Ty → agent Backend.** Ustawiasz model i wklejasz tę jedną linijkę.

**4. Agent pracuje.** Czyta `TASK.md` i wskazane pliki, programuje, uruchamia swoje testy. Jeśli czegoś nie wie (np. „czy zapamiętywać zalogowanie na 30 dni?”), **nie zgaduje** — wpisuje pytanie do `TASK.md` i wysyła:

```
T-008 (backend): pytanie w TASK.md.
```

Przenosisz to do koordynatora, on dopisuje odpowiedź w tym samym pliku i daje Ci komunikat zwrotny `T-008: odpowiedź w TASK.md.`

**5. Agent kończy.** Pisze raport `raport-backend.md` (co zrobił, **pełna lista zmienionych plików**, jak sprawdzić, wynik testów, kryteria odhaczone), aktualizuje swój handoff i wysyła:

```
T-008 (backend) gotowe do review.
```

**6. Ty → koordynator.** Wklejasz ten komunikat.

**7. Koordynator robi review.**

- porównuje listę plików z raportu z tym, co faktycznie się zmieniło,
- czyta zmiany (dokładność zależy od poziomu review),
- w tle uruchamia pełne testy,
- sprawdza kryteria akceptacji, oczywiste błędy, czy agent nie ruszył cudzych obszarów.

Potem jedno z dwóch:

- **drobiazg** (literówka, brakujący import) → poprawia sam i zatwierdza,
- **coś większego** → status `DO POPRAWY`, ponumerowana lista w `review.md` i komunikat dla agenta:
  ```
  T-008 do poprawy. docs/tasks/T-008-logowanie-google/review.md
  ```
  Agent poprawia, dopisuje „Poprawkę 1” do raportu i znów zgłasza gotowość.

**8. Zatwierdzenie.** Gdy wszystko jest OK i testy są zielone: werdykt w `review.md`, status `ZATWIERDZONE`, commit tylko z plikami tego zadania. Koordynator pisze Ci po ludzku, co się zmieniło, np. *„Teraz da się zalogować przez Google.”*

## Komunikaty między czatami

Zasada: **zawsze jedna linijka**, a cała treść w pliku. Chcesz coś dopowiedzieć? Dopisz to do pliku, nie do komunikatu.

| Kto → komu | Komunikat |
|---|---|
| koordynator → agent: zlecenie | `Weź T-008. docs/tasks/T-008-dostawcy-ai/TASK.md` |
| koordynator → agent: poprawki | `T-008 do poprawy. docs/tasks/T-008-dostawcy-ai/review.md` |
| koordynator → agent: odpowiedź | `T-008: odpowiedź w TASK.md.` |
| agent → koordynator: gotowe | `T-008 (backend) gotowe do review.` |
| agent → koordynator: pytanie | `T-008 (backend): pytanie w TASK.md.` |
| agent → koordynator: blokada | `T-008 (backend) ZABLOKOWANE — szczegóły w TASK.md.` |
| start agenta po `clear` | `Jesteś agentem roli Backend. Przeczytaj docs/roles/backend.md i wykonaj „Start sesji”.` |

## Statusy zadań

Statusy są **tylko** w `docs/ACTIVE_TASKS.md` i zmienia je **tylko koordynator**.

```
TODO ──► W TOKU ──► DO REVIEW ──► ZATWIERDZONE
              ▲          │
              │          ▼
              └──── DO POPRAWY

W TOKU ──► ZABLOKOWANE ──► (po rozwiązaniu) W TOKU
```

| Status | Znaczenie |
|---|---|
| `TODO` | zadanie opisane, czeka na zlecenie |
| `W TOKU` | agent nad nim pracuje |
| `DO REVIEW` | agent skończył, koordynator sprawdza |
| `DO POPRAWY` | koordynator znalazł problemy, agent poprawia |
| `ZABLOKOWANE` | agent nie może iść dalej (brak decyzji, klucza, innego zadania…) |
| `ZATWIERDZONE` | sprawdzone, testy zielone, jest commit |

`ACTIVE_TASKS.md` trzyma tylko **5 ostatnio zatwierdzonych** — starsze są w historii gita i w folderach zadań.

## Pytania i blokady agentów

- Agent **nie zgaduje** w sprawach zakresu i architektury.
- Pytanie wpisuje do sekcji **„Pytania i odpowiedzi”** w `TASK.md` — to jedyna sekcja zadania, którą agent może zmieniać.
- Koordynator odpowiada pod spodem (`O: …`). Ważne decyzje trafiają też do `docs/DECISIONS.md`, żeby nie ustalać tego samego dwa razy.
- **Blokada** (np. „brakuje klucza do API”) — agent zapisuje, czego potrzebuje, i nie robi zablokowanej części. Koordynator ustawia `ZABLOKOWANE` z powodem, a po rozwiązaniu wraca do `W TOKU`. Czasem tworzy osobne zadanie odblokowujące.

## Review — jak koordynator sprawdza pracę

Nie każda zmiana wymaga tej samej uwagi. Poziom koordynator ustala **przy tworzeniu zadania** i może go podnieść, jeśli zmiana okaże się większa niż zakładał.

| Poziom | Kiedy | Co sprawdza |
|---|---|---|
| **lekkie** | teksty, wygląd bez logiki, grafiki, dokumentacja, mała izolowana zmiana | raport + lista zmienionych plików + rzut oka na zmiany; pełne testy później, zbiorczo |
| **standard** | zwykła nowa funkcja | przegląd zmian + pełne testy |
| **pełne** | bezpieczeństwo, logowanie, hasła i klucze, płatności, zmiany w bazie danych, kod używany w wielu miejscach, duża zmiana (> ~300 linijek lub > ~8 plików) | dokładny przegląd + pełne testy + build/lint |

Jeśli zadanie wraca do poprawy **trzeci raz**, koordynator proponuje zatwierdzenie tego, co działa, i wydzielenie reszty jako nowego zadania — bo prawdopodobnie było za duże.

## Testy

- **Agent** uruchamia tylko testy związane ze swoją zmianą — nie całą suitę.
- **Koordynator** uruchamia pełne testy przy review `standard` i `pełne`.
- **Zadania `lekkie`** trafiają na listę „Czeka na zbiorcze testy”. Gdy uzbierają się 3 takie zadania (albo przed wysłaniem na GitHuba), koordynator uruchamia pełne testy raz dla wszystkich. Jeśli coś padnie, szuka winnego wśród ostatnich commitów i tworzy zadanie naprawcze.
- **Ciche komendy** (`pytest -q --tb=short`, `npm test --silent` itp.) — mniej tekstu do czytania, mniej zużytego limitu.
- **Długie testy w tle** — w tym czasie koordynator czyta zmiany, a agent pisze raport. Nikt nie sprawdza co chwilę „czy już?” — Claude Code sam daje znać, kiedy testy się skończą.
- **Stan wyjściowy** — przy starcie koordynator zapisuje, które testy failowały już wcześniej. Taki fail nie blokuje cudzego zadania, tylko staje się osobnym zadaniem naprawczym.
- **CI (opcjonalnie)** — jeśli projekt ma GitHub Actions, GitHub sam testuje kod po każdym wysłaniu, a koordynator tylko sprawdza wynik.

## Wybór modelu (Sonnet / Opus)

Żeby nie palić limitu, nie każde zadanie musi robić najmocniejszy model. Przy każdym zadaniu koordynator podpowiada model i wysiłek **przed** komunikatem, np.:

> Przed wklejeniem ustaw w czacie agenta: model **Sonnet**, wysiłek **niski** (proste zmiany tekstów).

- **Sonnet** — zadanie jasne i ograniczone: wiadomo, które pliki, jest podobny kod do naśladowania.
- **Opus** — zawsze przy review `pełne`, a poza tym przy projektowaniu od zera, zmianach w wielu miejscach naraz, trudnych błędach i niejasnych wymaganiach.
- **Awans:** jeśli zadanie robione na Sonnecie wraca do poprawy drugi raz albo agent utknął, koordynator zaproponuje Opus.
- **Wysiłek** (niski / średni / wysoki) to tylko podpowiedź dla Ciebie.
- **Decydujesz Ty.** Jeśli wybierzesz inaczej, koordynator to przyjmuje bez dyskusji.

## Handoff i `clear` — jak nie tracić kontekstu

Każda rola ma plik `docs/handoffs/<rola>.md` — krótką notatkę „gdzie jestem” (maks. ~25 linijek): co w toku, 2 ostatnio zakończone zadania, otwarte problemy, przydatne sztuczki, co przeczytać na starcie.

**Aktualizuje się sam:**

- agent — zaraz przed wysłaniem „gotowe do review”, „pytanie” albo „ZABLOKOWANE”,
- koordynator — przed każdym commitem.

Zmienia się wtedy tylko 1–3 linijki, więc to prawie nic nie kosztuje. **Po każdym takim komunikacie możesz bezpiecznie zrobić `clear`.**

**Na słowo `handoff`** dana rola przepisuje całą notatkę (przydatne, gdy po zadaniu długo rozmawialiście i padły ustalenia, których nie ma w plikach) i wypisuje jednolinijkową wiadomość startową.

**Po `clear`** wklejasz wiadomość startową. Czat czyta swoją rolę i handoff, mówi krótko, na czym stanął, i czeka na Twoją decyzję — od razu widzisz, czy dobrze odtworzył kontekst.

Koordynator zużywa kontekst najszybciej, więc po 3–4 review sam napisze: *„Możesz zrobić clear — wszystko jest zapisane.”*

**Ważne:** zadanie ma się mieścić w jednej sesji agenta. Przerywanie w połowie i wracanie po `clear` to najczęstsze źródło błędów, dlatego koordynator dzieli duże zadania na mniejsze.

## Pomysły na później

W trakcie budowania wpadają do głowy rzeczy, które nie są na teraz. Zamiast je od razu robić (i rozwalać plan), zapisujesz je:

| Napisz do koordynatora | Co się stanie |
|---|---|
| `mamy pomysł: tryb ciemny` | zapisze pomysł jako `P-XXX` w `IDEAS.md` i da Ci szczerą ocenę: ile roboty, co musi być wcześniej, czy warto (może też odradzić i podać lepszą alternatywę) |
| `jakie mamy pomysły` | lista: numer, nazwa, jedno zdanie, ile roboty |
| `zrób pomysł P-004` | zrobi z pomysłu normalne zadanie |
| `odrzuć pomysł P-004` | przeniesie go do archiwum z powodem |

Dodatkowo:

- przed dodaniem koordynator sprawdza, czy podobny pomysł już był (i dlaczego go odrzucono),
- agenci mogą zgłaszać pomysły w raportach — koordynator przenosi je na listę,
- jeśli jakieś zadanie przy okazji zrealizuje pomysł, koordynator sam przeniesie go do archiwum,
- samo „a co jakby dodać X” (bez słowa „pomysł”) jest niejednoznaczne, więc koordynator dopyta: zapisać na później czy robimy teraz?

## Commity i wysyłanie na GitHuba

- **Commit robi tylko koordynator** i tylko z plikami danego zadania — nigdy „wszystko naraz” (`git add -A`), bo przy pracy równoległej zabrałby cudzą, niedokończoną pracę.
- Format: `T-008: Logowanie przez Google`.
- Po commicie koordynator mówi, co zostało niezacommitowane i do którego zadania to należy.
- **Wysyłanie na GitHuba (`git push`) — tylko gdy Ty o to poprosisz.** Nigdy samo z siebie (GitHub ma limity na automatyczne testy). Przed wysłaniem koordynator uruchamia zaległe testy zbiorcze.

## Porządki w dokumentacji

Pliki, do których się tylko dopisuje, w końcu puchną. Dlatego:

- każdy plik w `docs/INDEX.md` ma typ: **żywy** (ktoś go aktualizuje i wiadomo kiedy) albo **historyczny** (zdjęcie stanu z danego dnia — nikt nie traktuje go jako aktualnego),
- stare zadania znikają z handoffów, stare poprawki w raportach zwijają się do jednej linijki,
- co ~10 zatwierdzonych zadań koordynator proponuje **porządki** (albo napisz `zrób porządki`): przycina handoffy, sprawdza spis plików, przenosi stare wpisy do archiwów i mówi Ci krótko, co skrócił.

## Oszczędzanie tokenów

Każdy plik czytany przy każdym starcie kosztuje wielokrotnie, więc skill pilnuje:

| Plik | Limit |
|---|---|
| raport agenta | ~20 / ~30 / ~50 linijek (zależnie od poziomu review) |
| handoff | ~25 linijek |
| review | ~20 linijek |
| `TASK.md` | ~40 linijek |

Poza tym:

- w raportach bez wklejonego kodu i logów — tylko ścieżki i wyniki w jednej linijce,
- agent czyta tylko pliki wskazane w zadaniu, a szerzej dopiero gdy musi,
- `DECISIONS.md` i `IDEAS.md` czyta się tylko w razie potrzeby, a archiwum pomysłów tylko się przeszukuje (nigdy nie czyta w całości),
- koordynator czyta same zmiany, nie całe pliki,
- testy w trybie cichym i w tle, bez sprawdzania w pętli.

## Wszystkie komendy koordynatora

Nie musisz pisać ich dosłownie — koordynator rozpoznaje intencję.

| Co chcesz zrobić | Co napisać |
|---|---|
| wdrożyć workflow w istniejącym projekcie | `analizuj projekt` |
| zacząć nowy projekt | `nowy projekt: <opis>` |
| dodać zadanie | `nowe zadanie: <opis>` |
| sprawdzić gotowe zadanie | `review T-008` (albo wklej komunikat agenta) |
| zobaczyć stan prac | `status` |
| zapisać pomysł | `mamy pomysł: <opis>` |
| przejrzeć pomysły | `jakie mamy pomysły` |
| zrobić / odrzucić pomysł | `zrób pomysł P-004` / `odrzuć pomysł P-004` |
| odchudzić dokumentację | `zrób porządki` |
| zapisać stan przed `clear` | `handoff` |
| wysłać na GitHuba | `wypchnij na GitHuba` (push tylko na Twoją prośbę) |

## Pliki, które powstają w projekcie

```
CLAUDE.md                 ← dopisany krótki blok chroniący workflow
docs/
  INDEX.md                ← mapa dokumentacji: co jest gdzie, kto czyta, czy aktualne
  ACTIVE_TASKS.md         ← statusy zadań (tylko koordynator)
  DECISIONS.md            ← log decyzji: co, dlaczego, czego dotyczy
  IDEAS.md                ← pomysły na później
  IDEAS_ARCHIVE.md        ← pomysły zrobione i odrzucone (po jednej linijce)
  roles/
    koordynator.md        ← komendy testów, lista agentów, start sesji
    backend.md            ← zakres, obszary, konwencje + pełny protokół pracy agenta
    ...
  handoffs/
    koordynator.md        ← „gdzie jestem” każdej roli
    backend.md
    ...
  tasks/
    T-008-logowanie-google/
      TASK.md             ← opis zadania + pytania i odpowiedzi
      raport-backend.md   ← raport agenta (+ kolejne poprawki)
      review.md           ← werdykt koordynatora
```

Blok w `CLAUDE.md` sprawia, że zwykły czat bez roli (np. otwarty przypadkiem) nie ruszy plików workflow i nie zrobi commita, tylko zapyta, czy to ma być zadanie.

Wszystkie szablony tych plików są na końcu `SKILL.md`.

## Najczęstsze pytania

**Czy muszę mieć 4 agentów?**
Nie. Wystarczy 1–2. Koordynator zaproponuje tyle ról, ile ma sens dla projektu.

**Czy agenci mogą pracować jednocześnie?**
Tak, jeśli ich zadania nie zmieniają tych samych plików i nie zależą od siebie. Koordynator mówi to wprost i zapisuje w zadaniu.

**Co jeśli zrobię `clear` w złym momencie?**
Najbezpieczniej po komunikacie „gotowe do review / pytanie / ZABLOKOWANE” albo po commicie koordynatora. Jeśli zrobisz to w środku pracy, najpierw napisz w tym czacie `handoff`.

**Czy agent może zmieniać dokumentację?**
Tak, ale tylko w swojej dziedzinie i musi to zgłosić w raporcie. Koordynator to akceptuje albo cofa.

**Mam starszą wersję skilla w projekcie.**
Każdy plik roli ma linijkę `Wersja protokołu: N`. Gdy wersja jest starsza niż 10, koordynator sam zaproponuje aktualizację (nic nie zmieni bez Twojej zgody) i wyjaśni prosto, co się zmieniło. Zadania, raporty i historia zostają nietknięte.

**Czy to działa tylko dla kodu?**
Nie. Zadania mogą dotyczyć grafik, dźwięków czy tekstów — wtedy koordynator sprawdza format, wymiary, styl, nazewnictwo i to, czy kod je wczytuje.

**Dlaczego dokumentacja jest po polsku?**
Skill był pisany do pracy po polsku. Jeśli wolisz inny język, poproś koordynatora na starcie, żeby prowadził dokumentację w Twoim języku.

## Wskazówki

- **Nazywaj czaty** w Claude Code (np. „Koordynator”, „Backend”), żeby łatwo je przełączać.
- **Jeden czat = jedna rola.** Nie mieszaj ról w jednym czacie.
- **Nie dopisuj treści do komunikatów** — jeśli chcesz coś przekazać agentowi, powiedz to koordynatorowi, a on dopisze to do zadania.
- **Ustawiaj model przy każdym zadaniu** — ustawienie zostaje w czacie agenta z poprzedniego zadania.
- **Pomysły zapisuj, zamiast od razu robić** — plan zostaje czysty, a nic nie ginie.
- **Rób `clear` śmiało** — po to są handoffy.

---

## Wersja

Protokół ról: **v10**.

## Licencja

MIT — zobacz [LICENSE](LICENSE).
