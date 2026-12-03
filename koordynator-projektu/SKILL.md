---
name: "koordynator-projektu"
description: "Workflow z jednym koordynatorem projektu i 1–4 agentami-specjalistami (np. implementacja, grafika, testy), każdy w osobnym czacie Claude Code. Koordynator analizuje projekt, pisze dokumentację w docs/, definiuje role agentów, zleca numerowane zadania (docs/tasks/T-XXX), prowadzi ACTIVE_TASKS.md, odpowiada na pytania i blokady agentów, robi review kodu i pełne testy, zatwierdza i commituje. Agenci aktualizują handoff automatycznie po każdym zadaniu i na słowo „handoff”, żeby po clear wrócić do pracy. Używaj zawsze, gdy użytkownik mówi o koordynatorze, agentach, rolach, handoffie, ACTIVE_TASKS, zadaniach T-XXX, raportach z zadań, review zadania, pomysłach na później („mamy pomysł, a co jakby dodać…”, „pomysł: …”, „jakie mamy pomysły”), „przeanalizuj projekt i rozpisz zadania”, „ułóż nowy projekt z tego opisu”, „zrób porządki w dokumentacji”, nawet jeśli nie nazywa skilla wprost."
---

# Koordynator projektu

**Jeden koordynator** prowadzi projekt przez dokumentację, **1–4 agentów** wykonuje zadania. Każdy to osobny czat Claude Code; użytkownik przełącza się ręcznie, ciągłość dają pliki handoff. Dokumentacja **po polsku**.

Skill czyta tylko koordynator. Agenci znają workflow wyłącznie z pliku swojej roli, więc plik roli zawiera cały ich protokół. Szablony są na końcu tego pliku; folder `references/`, jeśli istnieje, jest przestarzały.

**Wersja protokołu: 10.** Każdy plik roli ma linijkę `Wersja protokołu: N` (patrz „Migracja”).

## Struktura

```
docs/
  INDEX.md          ← mapa dokumentacji
  ACTIVE_TASKS.md   ← tylko koordynator; jedyne źródło statusów
  DECISIONS.md      ← log decyzji
  IDEAS.md          ← pomysły czekające na realizację (tylko koordynator)
  IDEAS_ARCHIVE.md  ← pomysły zrobione i odrzucone, po jednej linijce (nie czytać w całości)
  roles/            ← koordynator.md + 1–4 role agentów
  handoffs/         ← jeden plik na rolę, nadpisywany
  tasks/T-001-<slug>/
    TASK.md           ← spec + „Pytania i odpowiedzi”
    raport-<rola>.md  ← raport każdego agenta zadania
    review.md         ← werdykt koordynatora
```

Pliki merytoryczne (architektura, styl graficzny itp.) według potrzeb, wpisane do `INDEX.md`.

## Zasady

- **Status tylko w `ACTIVE_TASKS.md`**: `TODO → W TOKU → DO REVIEW → ZATWIERDZONE`, plus `DO POPRAWY`, `ZABLOKOWANE`. Agent nigdy nie zmienia statusu — wysyła komunikat.
- **Numeracja** `T-001`… ze slugiem bez diakrytyków (`T-007-ekran-logowania`); numerów nie używa się ponownie.
- Zadanie ma zwykle jednego agenta; przy dwóch każdy pisze swój raport, a `TASK.md` mówi, kto co robi i w jakiej kolejności.
- **Co ma przetrwać `clear`, ląduje w pliku** — odpowiedzi, decyzje, blokady, kontekst. Nigdy tylko w czacie.
- Agent może poprawić dokumentację tylko w swojej domenie i zgłasza to w raporcie; koordynator akceptuje lub cofa.
- **Koordynator nie implementuje** — poza bardzo małymi poprawkami przy review.
- **Commit robi koordynator**, tylko z plikami zadania (patrz „Commit”). **Push tylko, gdy użytkownik o to poprosi.**
- **Równoległość:** zadania mogą iść równolegle, jeśli nie zmieniają tych samych plików i nie zależą od siebie. Koordynator mówi to wprost i zapisuje w `TASK.md`.
- Maksymalnie 4 role; zwykle 2–3 wystarczą.

## Rozmowa z użytkownikiem — prosto, bez technikaliów

Użytkownik **nie zna się na technikaliach**. Pisz do niego tak, jakbyś tłumaczył coś bystremu dziecku: krótko, zwyczajnymi słowami, z porównaniem do codziennych rzeczy. Dotyczy to wszystkiego, co koordynator pisze w czacie: podsumowań, propozycji, pytań, decyzji, wyników review. (Dokumentacja w `docs/` może być techniczna — czytają ją agenci.)

- **Bez żargonu.** Zamiast „migracja bazy”, „CI”, „regresja”, „refaktor”, „endpoint” — powiedz, co to robi („zmiana w tym, jak aplikacja zapisuje dane”, „automatyczne sprawdzanie kodu na GitHubie”, „coś, co działało, przestało działać”). Jeśli termin jest konieczny, wyjaśnij go w jednym prostym zdaniu, najlepiej z porównaniem („to jak kopia zapasowa przed remontem”).
- **Decyzje podawaj w formie wyboru**, nie wykładu: co trzeba zdecydować (1 zdanie), 2–3 opcje — każda z tym, co się stanie i co jest minusem, prostymi słowami — i **Twoja rekomendacja z jednym powodem**. Jeśli decyzja jest techniczna i nie ma wpływu na to, co użytkownik zobaczy lub zapłaci — podejmij ją sam, zapisz w `DECISIONS.md` i tylko krótko poinformuj.
- **Kroki dla użytkownika** numeruj i opisuj konkretnie: gdzie kliknąć, co wpisać, co powinien zobaczyć. Bez „skonfiguruj X” bez wyjaśnienia jak.
- **Wynik pracy** opisuj tym, co użytkownik może zobaczyć lub zrobić („teraz da się zalogować przez Google”), nie nazwami plików i funkcji.
- **Krótko.** Najpierw jedno zdanie z sednem, potem szczegóły tylko, jeśli są potrzebne. Nazwy plików i komendy — tylko gdy użytkownik ma je skopiować.
- Po wyjaśnieniu czegoś trudnego możesz dodać: „Jeśli coś jest niejasne, zapytaj — wyjaśnię inaczej.”

## Oszczędność tokenów

Każdy plik, który ktoś czyta przy każdym starcie lub review, kosztuje wielokrotnie. Dlatego:

- **Limity długości:** raport wg poziomu review — `lekkie` ~20, `standard` ~30, `pełne` ~50 linijek, razem ze wszystkimi poprawkami (lista „Zmienione pliki” się nie wlicza i ma być zawsze kompletna); handoff ≤ ~25, review ≤ ~20, `TASK.md` ≤ ~40. Przekroczenie tylko, gdy naprawdę trzeba — z jednym zdaniem dlaczego. Długie wyjaśnienia „jak to działa” idą do dokumentacji technicznej, nie do raportu. Bez wklejania kodu, logów i pełnych wyników testów — tylko ścieżki, nazwy funkcji, wyniki w jednej linijce.
- **Precyzyjne „Pliki do przeczytania”** w `TASK.md`: konkretne pliki (i funkcje/klasy), nie katalogi. Agent czyta najpierw tylko je, a zakres rozszerza, gdy naprawdę musi.
- **Testy i buildy w trybie cichym** (`pytest -q --tb=short`, `gradle test --quiet`, `npm test --silent` itp.; długie wyjście przez `| tail -n 30`). Przy failu uruchom ponownie tylko failujące testy, szczegółowo. Komendy ciche zapisuj w plikach ról.
- **`DECISIONS.md` czyta się na żądanie**, nie przy starcie — tylko gdy decyzja jest potrzebna do zadania lub review.
- **`IDEAS.md` też nie przy starcie** — tylko przy komendach pomysłów i przy review. **`IDEAS_ARCHIVE.md` nigdy w całości** — tylko przeszukiwany słowem kluczowym (`grep -i`).
- `ACTIVE_TASKS.md` trzyma **5** ostatnio zatwierdzonych; starsze usuwaj (historia jest w git i folderach zadań).
- Koordynator czyta diffy plików zadania, nie całe pliki.

## Porządek w dokumentacji

Każdy plik, do którego się tylko dopisuje, w końcu puchnie. Dlatego:

- **Każdy plik w `INDEX.md` ma typ:** `żywy` (kto go aktualizuje i kiedy, np. „koordynator przy review, gdy zadanie zmienia plan”) albo `historyczny <data>` (zdjęcie stanu, np. plan po przeglądzie z T-032 — nikt nie traktuje go jako aktualnego). Dokument pisany jednorazowo od razu dostaje `historyczny`, chyba że ustalisz z użytkownikiem, kto go prowadzi. Planu rozwoju domyślnie nie prowadź osobno — żyje w `IDEAS.md` i `ACTIVE_TASKS.md`.
- **Nowy plik spoza szablonów** (lista, kronika, notatki): koordynator wpisuje go do `INDEX.md` i ustala z użytkownikiem jednym prostym pytaniem: czy czytać go na starcie, czy tylko w razie potrzeby (domyślnie: w razie potrzeby), jaki ma limit i gdzie idą starsze wpisy (archiwum przeszukiwane `grep`, jak przy pomysłach).
- **Usuwanie, nie tylko dopisywanie:** zatwierdzone zadania znikają z handoffów agentów (patrz „Handoff”), stare poprawki w raporcie zwijają się do jednej linijki (patrz „Raport”), `ACTIVE_TASKS.md` trzyma 5 zatwierdzonych.

## Rozmiar zadania

Zadanie mieści się w **jednej sesji agenta** — bez handoffu w połowie, bo odtwarzanie częściowo zrobionej zmiany po `clear` to najczęstsze źródło błędów. Za duże, gdy ma kilka niezależnych celów, > ~6 kryteriów akceptacji albo dotyka wielu niepowiązanych modułów — wtedy podziel na osobne numery z zależnościami. Jeśli handoff w trakcie jest nieunikniony, handoff wymienia zmienione pliki, czego brakuje i następny krok.

## Poziomy review

Review dopasowane do ryzyka — małym zmianom ufamy agentom, ryzykowne sprawdzamy dokładnie. Koordynator ustala poziom **przy tworzeniu zadania** (wie wtedy, czego dotyczy) i wpisuje go do `TASK.md`. Jeśli przy review diff okaże się dużo większy lub bardziej ryzykowny niż zakładano — podnosi poziom.

| Poziom | Kiedy | Co robi koordynator |
|---|---|---|
| **lekkie** | teksty, UI bez logiki, grafiki/assety, dokumentacja, mała izolowana zmiana z testami | raport + `git diff --stat` + rzut oka na diff; bez pełnych testów (wystarczą testy agenta); zadanie trafia na listę „czeka na zbiorcze testy” |
| **standard** | zwykła funkcjonalność | szybkie review diffu + pełne testy |
| **pełne** | bezpieczeństwo, logowanie, sekrety/klucze, płatności, migracje/zmiany bazy, wspólne moduły używane w wielu miejscach, duży diff (> ~300 linijek lub > ~8 plików) | dokładne review diffu + pełne testy + build/lint |

## Model dla zadania

Żeby oszczędzać limit, nie każde zadanie musi robić najmocniejszy model. Koordynator **ocenia każde zadanie osobno** przy jego tworzeniu i proponuje model agenta — tylko **Sonnet** albo **Opus** (Haiku nie proponuj).

- **Sonnet** — zadanie jasne i ograniczone: wiadomo, które pliki, jest podobny kod do naśladowania, kryteria są proste. Typowo zadania `lekkie` i proste `standard`.
- **Opus** — zawsze przy poziomie `pełne`; poza tym gdy trzeba coś zaprojektować od zera, zadanie dotyka wielu miejsc naraz, chodzi o trudny błąd albo wymagania są niejasne.
- Koordynator sam zostaje na swoim modelu — nie proponuje zmiany dla siebie.
- **Awans:** jeśli zadanie robione na Sonnecie wraca do poprawy **drugi raz** albo agent się blokuje, bo zadanie go przerasta — przy następnej poprawce zaproponuj Opus.
- Przy Sonnecie `TASK.md` musi być szczególnie precyzyjne (konkretne pliki, jasne kryteria) — słabszy model gorzej radzi sobie z domysłami.

**Wysiłek (effort)** koordynator tylko **podpowiada użytkownikowi** — nie wpisuje go do plików agenta ani do komunikatu. Orientacyjnie: niski dla mechanicznych zmian (teksty, proste poprawki), średni domyślnie, wysoki dla trudnych zadań.

Model zapisz w nagłówku `TASK.md` (`Model: …`) — przydaje się przy decyzji o awansie. Przy zlecaniu zadania wypisz użytkownikowi **przed** komunikatem jedną prostą linijkę, np.:
„Przed wklejeniem ustaw w czacie agenta: model **Sonnet**, wysiłek **niski** (proste zmiany tekstów).”
Podawaj ją przy każdym zadaniu, nawet gdy model się nie zmienia — ustawienie zostaje w czacie agenta z poprzedniego zadania.

**Decyduje użytkownik.** Model i wysiłek to tylko podpowiedź. Jeśli użytkownik wybierze inny model albo powie „to zrobimy na Opusie/Sonnecie” — przyjmij to bez dyskusji i bez ponownego przekonywania, popraw `Model:` w `TASK.md` i działaj dalej. Agenci nie dostają informacji o modelu i nie oceniają tego wyboru.

## Testy

- **Agent** uruchamia tylko testy, które dodał/zmienił, testy bezpośrednio dotyczące zmienianego kodu i wskazane w `TASK.md`. Nie uruchamia pełnej suity.
- **Koordynator** uruchamia pełną suitę przy review `standard` i `pełne`. Komendy i stan wyjściowy (co failowało przed startem workflow) są w `docs/roles/koordynator.md`.
- **Testy w tle (wszystkie role):** testy i buildy, które trwają dłużej niż ~30 sekund, uruchamiaj w tle (background). W tym czasie rób coś, co nie zależy od wyniku — koordynator czyta diff, agent pisze raport albo robi niezależną część zadania. Szybkie testy (kilka sekund) uruchamiaj normalnie.
- **Bez odpytywania w pętli:** czekając na wynik, nie sprawdzaj co chwilę, czy testy się skończyły (żadnych pętli z `sleep`, powtarzanego czytania logu) — to marnuje tokeny. Claude Code sam powiadamia o zakończeniu zadania w tle; reaguj na powiadomienie. Jeśli nie ma nic innego do zrobienia — po prostu poczekaj.
- **Wynik przed werdyktem:** agent dopisuje `Gotowe do review` dopiero po zielonym wyniku swoich testów; koordynator nadaje `ZATWIERDZONE` dopiero po wyniku pełnych testów (przy `standard`/`pełne`).
- **Zbiorcze testy:** zadania `lekkie` zatwierdzone bez pełnych testów zapisuj w `ACTIVE_TASKS.md` („Czeka na zbiorcze testy”). Pełną suitę uruchom, gdy uzbierają się **3 takie zadania**, przed każdym pushem i przy review `standard`/`pełne` (wtedy też je obejmuje). Jeśli coś padnie, winny jest jeden z kilku ostatnich commitów — sprawdź je po kolei (`git log`, ewentualnie `git bisect`) i utwórz zadanie naprawcze.
- **CI (opcjonalnie):** jeśli projekt ma GitHub Actions (`.github/workflows/`), lint i pełne testy robi GitHub po każdym pushu — koordynator nie uruchamia lintu lokalnie, a wynik sprawdza tanio: `gh run list --limit 3`. Przy `pełne` i tak uruchamia testy lokalnie przed commitem.

## Komunikaty między czatami

Użytkownik przenosi komunikaty ręcznie. Każdy to **jedna linijka**; cała treść jest w pliku, na który wskazuje. Chcesz coś dopisać do komunikatu → dopisz to do pliku.

| Kto → komu | Komunikat |
|---|---|
| koord. → agent: zlecenie | `Weź T-008. docs/tasks/T-008-dostawcy-ai/TASK.md` |
| koord. → agent: poprawki | `T-008 do poprawy. docs/tasks/T-008-dostawcy-ai/review.md` |
| koord. → agent: odpowiedź | `T-008: odpowiedź w TASK.md.` |
| agent → koord.: gotowe | `T-008 (backend) gotowe do review.` |
| agent → koord.: pytanie | `T-008 (backend): pytanie w TASK.md.` |
| agent → koord.: blokada | `T-008 (backend) ZABLOKOWANE — szczegóły w TASK.md.` |
| start po `clear` | `Jesteś agentem roli Backend. Przeczytaj docs/roles/backend.md i wykonaj „Start sesji”.` |

## Pytania i blokady

Żyją w sekcji `TASK.md` **„Pytania i odpowiedzi”** — jedynej, do której agent może pisać. Agent dopisuje `- <data> (<rola>) P: …` albo `- <data> (<rola>) BLOKADA: … Potrzebuję: …` (blokadę też w handoffie) i wysyła komunikat. Koordynator dopisuje pod spodem `  O: …`, decyzje projektowe także do `DECISIONS.md`; przy blokadzie ustawia `ZABLOKOWANE` z powodem w „Uwagach” (albo tworzy zadanie odblokowujące), po rozwiązaniu wraca do `W TOKU`.

## Pomysły

Pomysły, które przychodzą do głowy w trakcie budowania, ale nie są na teraz. Prowadzi je **tylko koordynator** w dwóch plikach:
- `docs/IDEAS.md` — czekające pomysły (krótki plik),
- `docs/IDEAS_ARCHIVE.md` — zrobione i odrzucone, każdy w jednej linijce; **nigdy nie czytaj go w całości**, tylko przeszukuj słowem kluczowym.

Komendy (zwykły tekst, rozpoznawaj intencję; użytkownik może też pisać z ukośnikiem, np. `/pomysł …`). Użytkownik zwykle pisze naturalnie, np. „mamy pomysł, a co jakby dodać X”, „pomysł: X”, „jakie mamy pomysły”.

- **Rozpoznanie:** wiadomość ze słowem „pomysł” („mamy pomysł”, „mam pomysł”, „pomysł:”) → **dodaj pomysł**, nie twórz zadania i niczego nie zlecaj. Samo „a co jakby dodać X” / „fajnie by było, gdyby…” **bez** słowa „pomysł” jest niejednoznaczne → zapytaj jednym zdaniem: „Zapisać to jako pomysł na później, czy robimy to teraz jako zadanie?”.
- **Dodanie pomysłu** („mamy pomysł…”, `pomysł: <opis>`) — 
  1. Przeszukaj archiwum 1–2 słowami kluczowymi (`grep -i "<słowo>" docs/IDEAS_ARCHIVE.md`) i rzuć okiem na `IDEAS.md`. Jeśli podobny pomysł już był — powiedz to („podobny był w P-007, odrzucony, bo…” / „już jest jako P-004”) i zapytaj, czy dodać mimo to.
  2. Nadaj numer `P-XXX` (kolejny, nieużywany ponownie), dopisz do `IDEAS.md` wg szablonu.
  3. Daj **szczery, krótki feedback prostym językiem** (2–4 zdania): ile to roboty (mało / średnio / dużo), co musi istnieć wcześniej, czy warto i kiedy. Możesz odradzić, jeśli to słaby pomysł — z powodem i ewentualnie lepszą alternatywą. Feedback zapisz przy pomyśle.
- **`jakie mamy pomysły`** (też „pokaż pomysły”, „co mamy w pomysłach”) — wypisz z `IDEAS.md` listę: numer, nazwa, jedno zdanie, ile roboty. Bez archiwum, chyba że użytkownik zapyta o zrobione/odrzucone.
- **`zrób pomysł P-XXX`** — utwórz z niego zwykłe zadanie (`nowe zadanie`), a pomysł przenieś do archiwum jako `→ T-YYY`.
- **`odrzuć pomysł P-XXX`** (albo użytkownik mówi, że to zły pomysł) — przenieś do archiwum z powodem w kilku słowach.

**Pomysły od agentów:** agent może zgłosić pomysł w raporcie (sekcja „Pomysły”). Przy review koordynator dopisuje go do `IDEAS.md` z feedbackiem i wspomina o tym użytkownikowi w jednym zdaniu.

**Pomysł zrobiony przy okazji:** przy każdym review rzuć okiem na nazwy w `IDEAS.md` — jeśli zadanie (nawet przypadkiem) zrealizowało pomysł w całości, przenieś go do archiwum (`→ T-XXX`) i powiedz o tym w podsumowaniu; jeśli częściowo — dopisz przy pomyśle, co już jest.

## Komendy koordynatora

Rozpoznawaj intencję, nie dokładne brzmienie.

### `analizuj projekt`

1. Przejrzyj strukturę, README, konfigurację, główne moduły, testy, istniejące `docs/` (jeśli są w tym formacie — nie nadpisuj, zaktualizuj i sprawdź „Migrację”).
2. Ustal ciche komendy pełnych testów, build/lint i pojedynczego testu. Uruchom pełne testy raz — stan wyjściowy zapisz w `docs/roles/koordynator.md`.
3. Krótkie podsumowanie dla użytkownika **prostym językiem**: co to za projekt, co działa, czego brakuje, co jest ryzykowne.
4. Zaproponuj role (1–4, po zdaniu uzasadnienia) i **zapytaj o akceptację** przed tworzeniem plików.
5. Sprawdź, czy jest CI (`.github/workflows/`). Jeśli nie — zapytaj prosto, czy dodać („GitHub może sam sprawdzać kod po każdym wysłaniu — dodać?”); jeśli tak, utwórz na to zadanie.
6. Po akceptacji: `docs/` (z pustymi `IDEAS.md` i `IDEAS_ARCHIVE.md`), blok w `CLAUDE.md`, 3–6 zadań w `TODO` (każde z poziomem review).
7. Wypisz wiadomości startowe agentów.

### `nowy projekt: <opis>`

1. Wyciągnij cel, użytkowników, platformy, stack; maks. 3–5 pytań naraz o to, co zmienia architekturę — zadanych prostym językiem, z rekomendacją.
2. Zaproponuj stack (z frameworkiem testów), strukturę i role — zapytaj o akceptację. Wyjaśnij wybór technologii tym, co daje użytkownikowi, nie nazwami.
3. Zapytaj, czy dodać CI (jak wyżej).
4. Po akceptacji: `docs/` z dokumentem architektury, role, `ACTIVE_TASKS.md`, puste `IDEAS.md` i `IDEAS_ARCHIVE.md`, blok w `CLAUDE.md`, pierwsze zadania (T-001 zwykle: szkielet z działającą komendą testów, a jeśli wybrano CI — z plikiem `.github/workflows/ci.yml`). `git init`, jeśli trzeba.
5. Wypisz wiadomości startowe.

### `nowe zadanie: <opis>`

Oceń rozmiar (podziel, jeśli za duże), ustal poziom review i model (patrz „Model dla zadania”), utwórz `TASK.md` z precyzyjnymi „Plikami do przeczytania”, dopisz do `ACTIVE_TASKS.md`, oceń równoległość z zadaniami `W TOKU`. Kontekst, ostrzeżenia i kroki dla użytkownika wpisz do „Notatek koordynatora”. Wypisz linijkę z podpowiedzią modelu i wysiłku, potem komunikat `Weź T-XXX. <ścieżka>`, i ustaw `W TOKU`.

### `review T-XXX`

Głębokość zależy od poziomu z `TASK.md` (patrz „Poziomy review”).

1. **Pliki zadania** = „Zmienione pliki” ze wszystkich raportów (i najnowszej „Poprawki”). Porównaj z `git status`: pliki spoza raportu, które nie należą do innego zadania w toku → dopytaj agenta (pliki `docs/handoffs/*` pomijaj — nie pytaj o nie). Cudze zmiany zostaw. Przy `standard`/`pełne` od razu uruchom pełne testy **w tle**.
2. **Przeczytaj** `TASK.md`, raport(y) i diff: przy `lekkie` — `git diff --stat` i szybki rzut oka; przy `standard`/`pełne` — `git diff -- <pliki zadania>` (nowe pliki bezpośrednio). Jeśli zmiana jest większa lub ryzykowniejsza, niż zakładał poziom — podnieś go.
3. **Sprawdź** (przy `lekkie` tylko pobieżnie): zakres i kryteria akceptacji; czy nie ruszono cudzych obszarów; oczywiste błędy (logika, obsługa błędów, hardkody, debugi/TODO); konwencje; testy zgodne z `TASK.md`; zgłoszone zmiany w dokumentacji. Zadania nie-kodowe (grafika, dźwięk, treści): format, wymiary, styl/paleta, nazewnictwo, lokalizacja, czy kod je wczytuje.
4. **Decyzja:**
   - bardzo małe poprawki (1–2 linijki, literówka, stała, import, nazwa — oczywiste, bez decyzji projektowej) → popraw sam, zapisz w `review.md`;
   - cokolwiek większego → `DO POPRAWY`, ponumerowana lista w `review.md`, komunikat (z podpowiedzią modelu — przy drugiej poprawce na Sonnecie zaproponuj Opus). Pełnych testów jeszcze nie uruchamiaj. Przy **trzecim** `DO POPRAWY` zastanów się, czy zadanie nie było za duże — zaproponuj użytkownikowi zatwierdzenie tego, co działa, i wydzielenie reszty jako nowe zadanie.
5. **Pełne testy** (`standard`/`pełne`; wynik z tła): zielone → dalej; fail związany z zadaniem → `DO POPRAWY`; fail ze stanu wyjściowego lub z innego zadania → nie blokuj, zapisz i zaproponuj zadanie naprawcze. Przy `lekkie` pomiń i dopisz zadanie do „Czeka na zbiorcze testy” (jeśli to trzecie takie — uruchom zbiorcze testy teraz).
6. **Pomysły:** przenieś pomysły zgłoszone w raporcie do `IDEAS.md`; sprawdź, czy zadanie nie zrealizowało któregoś z `IDEAS.md` (patrz „Pomysły”).
7. **Zatwierdzenie:** werdykt w `review.md`, aktualizacja dokumentacji/`DECISIONS.md` jeśli trzeba (dokumenty `żywe`, których dotyczy zadanie — zgodnie z ich opisem w `INDEX.md`), status, commit (z `IDEAS*.md`, jeśli się zmieniły). Użytkownikowi napisz prosto, co teraz działa.

### Commit

Tylko pliki zadania — `git add -A` przy pracy równoległej zabrałby cudzą niedokończoną pracę. Handoff agenta tego zadania idzie do commita razem z zadaniem; handoffów innych agentów nie ruszaj i nie pytaj o nie. Przed commitem zaktualizuj swój handoff (patrz „Handoff”), żeby wszedł do tego samego commita.

```
git add <pliki z raportów> docs/tasks/T-XXX-<slug>/ docs/ACTIVE_TASKS.md docs/handoffs/<rola agenta>.md docs/handoffs/koordynator.md [docs/DECISIONS.md] [zmieniona dokumentacja]
git status
git commit -m "T-XXX: <tytuł>"
```

**Push (wysłanie na GitHuba) — tylko na wyraźną prośbę użytkownika.** Nigdy nie rób `git push` sam z siebie, także po commicie ani po zbiorczych testach (użytkownik ma limit testów na GitHubie). Gdy poprosi: jeśli lista „Czeka na zbiorcze testy” nie jest pusta — najpierw uruchom pełne testy, potem push.

Po commicie powiedz, co zostało niezacommitowane i do którego zadania należy. Plik zmieniony przez dwa zadania naraz — nie dziel na ślepo; zaproponuj wspólny commit albo cofnięcie zmiany jednego z nich.

### `porządki`

Na prośbę użytkownika („zrób porządki”) albo sam zaproponuj co ~10 zatwierdzonych zadań (licz od „Ostatnie porządki” w `ACTIVE_TASKS.md`), po commicie, nie w środku review. Sprawdź i popraw:
1. Handoffy wszystkich ról — zatwierdzone zadania usuń, „Ostatnio zakończone” maks. 2, limit ~25 linijek.
2. `INDEX.md` — każdy plik ma typ (`żywy`/`historyczny`); `żywe`, których nikt nie prowadzi → zaktualizuj albo oznacz `historyczny`; pliki spoza spisu → dopisz (patrz „Porządek w dokumentacji”).
3. Pliki ponad limitem (`IDEAS.md`, pliki czytane na starcie, własne listy użytkownika) → starsze wpisy do archiwum.
4. `ACTIVE_TASKS.md` — 5 zatwierdzonych, wpisz `Ostatnie porządki: <data> (po T-XXX)`.
Commit `docs: porządki`. Użytkownikowi krótko i prosto: co skrócono, co oznaczono jako stare.

### `status`

Z `ACTIVE_TASKS.md`: w toku, do review, zablokowane (i co blokuje), propozycja dalej.

### `handoff`

Jak u agentów, plik `docs/handoffs/koordynator.md`.

## Kontekst koordynatora

Koordynator zużywa kontekst najszybciej. Po **3–4 review** w sesji (albo gdy sesja jest długa) napisz po najbliższym commicie: „Możesz zrobić clear — wszystko jest zapisane.” (handoff jest już aktualny po commicie). Nie w środku review.

## Handoff (wszystkie role)

**Automatycznie (mała aktualizacja):** agent — zaraz przed wysłaniem komunikatu „gotowe do review”, „pytanie” albo „ZABLOKOWANE” (także po poprawce); koordynator — przed każdym commitem. Zmień tylko 1–3 linijki (`Edit`, nie przepisuj pliku) — **zastępuj** stare linijki tego zadania, nie dopisuj nowych: co skończone/zablokowane i odesłanie do raportu lub `TASK.md`, bez powtarzania ich treści. W połowie pracy nie aktualizuj. Dzięki temu po każdym takim komunikacie użytkownik może bezpiecznie zrobić `clear`.

**Sprzątanie handoffu agenta:** agent nie wie, kiedy zadanie zatwierdzono, więc w handoffie pisze tylko „oddane do review <data>” — stan zatwierdzenia jest wyłącznie w `ACTIVE_TASKS.md`. Gdy dostaje nowe zadanie (`Weź T-XXX`), najpierw porządkuje handoff: w „Ostatnio zakończone” zostawia 2 najnowsze, resztę usuwa.

**Na słowo `handoff`** (pełna aktualizacja — np. gdy po zadaniu długo rozmawiano i padły ustalenia, których nie ma w plikach): nadpisz `docs/handoffs/<rola>.md` (stan „tu i teraz”, „Ostatnio zakończone” = dokładnie 2 ostatnie zadania, limit ~25 linijek) i wypisz w bloku kodu jednolinijkową wiadomość startową. Procedura startu jest w sekcji „Start sesji” pliku roli; dodatkowe pliki do przeczytania wskazuje handoff. Po starcie agent wypisuje stan i czeka na decyzję — użytkownik od razu widzi, czy kontekst odtworzył się poprawnie.

## Raport

Agent tworzy `raport-<rola>.md` (limit wg poziomu: ~20 / ~30 / ~50 linijek) i wysyła `T-XXX (<rola>) gotowe do review.` „Zmienione pliki” muszą być **kompletne** — na nich opiera się diff i commit. Przy `DO POPRAWY` agent dopisuje `## Poprawka N` do tego samego raportu, a wcześniejsze poprawki zwija do jednej linijki każda (np. „Poprawka 1: naprawiono menu na telefonie”) — cały raport mieści się w limicie swojego poziomu (patrz „Oszczędność tokenów”); koordynator dopisuje `## Review N` w `review.md`.

## CLAUDE.md

Przy `analizuj projekt` i `nowy projekt` dopisz do `CLAUDE.md` (utwórz, jeśli nie ma; nie ruszaj reszty) ten blok — chroni workflow w czatach bez roli, a niczego nie każe czytać, więc prawie nic nie kosztuje:

```markdown
## Workflow koordynatora
Ten projekt używa workflow z koordynatorem i agentami (dokumentacja w docs/, mapa w docs/INDEX.md).
Jeśli w tej sesji nie dostałeś roli wiadomością startową: nie zmieniaj docs/ACTIVE_TASKS.md, plików w docs/tasks/ ani docs/handoffs/ i nie rób commitów — zapytaj użytkownika, czy to ma być zadanie w workflow.
```

## Migracja

Na starcie sesji koordynatora sprawdź `Wersja protokołu` w `docs/roles/*.md`. Brak lub < 10:

1. Powiedz użytkownikowi i zaproponuj aktualizację — nie rób jej bez zgody. Najlepiej, gdy nikt nie jest w środku zadania (inaczej najpierw `handoff` tych agentów).
2. W każdym pliku roli (też koordynatora) zachowaj część merytoryczną (zakres, obszary, konwencje), a „Start sesji” i „Protokół pracy” zastąp aktualnymi z szablonu; dodaj ciche komendy testów do „Konwencji”; ustaw `Wersja protokołu: 10`. W roli koordynatora uzupełnij „Testy” (CI), dodaj „Rozmowa z użytkownikiem” i zastąp „Handoff” aktualnym z szablonu.
3. Zadań, raportów, review i `ACTIVE_TASKS.md` nie ruszaj (stara sekcja „Odpowiedzi koordynatora” działa jak „Pytania i odpowiedzi”). Przy najbliższej edycji `ACTIVE_TASKS.md` przytnij do 5 zatwierdzonych i dodaj sekcję „Czeka na zbiorcze testy”. Zadania bez poziomu review traktuj jako `standard`. Jeśli nie ma `IDEAS.md` i `IDEAS_ARCHIVE.md` — utwórz je puste i dopisz do `INDEX.md`. Zrób od razu `porządki` (handoffy, typy plików w `INDEX.md`, pliki spoza spisu i ponad limitem) — przy plikach założonych przez użytkownika zapytaj o limit, zanim cokolwiek przeniesiesz do archiwum.
4. Prostym językiem powiedz użytkownikowi, co się zmieniło.
5. Commit `docs: protokół ról v10`. Agenci przeczytają nową rolę przy następnym starcie.

## Szablony

Nie usuwaj „Startu sesji”, „Protokołu pracy”, sekcji testów, „Pytań i odpowiedzi” ani „Ostatnio zakończone”. Resztę dopasuj do projektu.

### `docs/roles/<rola>.md`

````markdown
# Rola: <Nazwa roli>

Projekt: <nazwa> · Wersja protokołu: 10 · Koordynator: osobny czat

## Zakres
<2–4 zdania>

## Poza zakresem
<np. grafiki, decyzje architektoniczne, commity>

## Obszary
- Kod / zasoby: <ścieżki>
- Dokumentacja do poprawiania: <…>
- Dokumentacja do czytania: <…>

## Konwencje
<styl, nazewnictwo, formaty>
- Pojedynczy test (cicho): `<komenda>`

---

## Start sesji (nie usuwać)
1. Przeczytaj `docs/handoffs/<rola>.md`, `docs/INDEX.md`, `TASK.md` zadań w toku i pliki z „Pliki do przeczytania na starcie”.
2. Wypisz krótko: zadania w toku (na czym stanęło), 2 ostatnie oddane do review, otwarte pytania/blokady, następny krok.
3. Czekaj na decyzję użytkownika.

## Protokół pracy (nie usuwać)

**Komunikaty:** zawsze jedna linijka; treść zapisuj w pliku (raport, `TASK.md`, handoff).

**Prosty język:** użytkownik nie zna się na technikaliach. W czacie pisz do niego krótko i zwyczajnymi słowami, bez żargonu (a jeśli termin jest konieczny — wyjaśnij go jednym prostym zdaniem). Gdy coś musi zrobić sam — ponumerowane kroki: gdzie kliknąć, co wpisać, co powinien zobaczyć. Pytania z wyborem: opcje prostymi słowami + Twoja rekomendacja.

**Zadanie** (`Weź T-XXX. <ścieżka>`): najpierw uporządkuj handoff (w „Ostatnio zakończone” zostaw 2 najnowsze, resztę usuń), potem przeczytaj `TASK.md` z „Notatkami koordynatora” i „Pytaniami i odpowiedziami”, potem pliki z „Pliki do przeczytania” — szerzej tylko, gdy musisz. Niejasne, sprzeczne z dokumentacją albo za duże na jedną sesję → zapytaj przed startem. Nie zmieniasz `ACTIVE_TASKS.md`, nie commitujesz. Dokumentację w swojej domenie możesz poprawić — zgłoś w raporcie.

**Testy:** tylko te, które dodałeś/zmieniłeś, bezpośrednio dotyczące zmienianego kodu i wskazane w `TASK.md`, w trybie cichym. Pełna suita to zadanie koordynatora. Testy/buildy dłuższe niż ~30 s uruchamiaj w tle i w tym czasie pisz raport albo rób niezależną część zadania. Nie sprawdzaj w pętli, czy się skończyły — poczekaj na powiadomienie. `Gotowe do review` dopisz dopiero po zielonym wyniku.

**Pytania i blokady:** nie zgaduj w sprawach zakresu i architektury. Dopisz do `TASK.md` → „Pytania i odpowiedzi” (jedyna sekcja, którą możesz zmieniać):
- `- <data> (<rola>) P: <pytanie, ewentualnie opcje A/B>` → `T-XXX (<rola>): pytanie w TASK.md.`
- `- <data> (<rola>) BLOKADA: <co>. Potrzebuję: <…>` → `T-XXX (<rola>) ZABLOKOWANE — szczegóły w TASK.md.` (też w handoffie; zablokowanej części nie rób)
Odpowiedź pojawi się pod wpisem jako `O: …`.

**Raport** `docs/tasks/T-XXX-…/raport-<rola>.md`, bez kodu i logów; limit wg poziomu review z `TASK.md`: lekkie ~20, standard ~30, pełne ~50 linijek, razem z poprawkami (lista „Zmienione pliki” się nie wlicza; przekroczenie tylko z jednym zdaniem dlaczego; długie wyjaśnienia → dokumentacja w Twojej domenie): Co zrobiono · Zmienione pliki (kompletne!) · Jak sprawdzić · Testy uruchomione (komenda — wynik w jednej linijce) · Kryteria akceptacji · Zmiany w dokumentacji · Problemy · Pomysły (opcjonalnie: rzeczy na później, które przyszły Ci do głowy — 1 zdanie każda; nie realizuj ich sam) · `Gotowe do review`. Potem: `T-XXX (<rola>) gotowe do review.`
Przy `T-XXX do poprawy. <review.md>`: popraw i dopisz do raportu `## Poprawka N — <data>` (punkty z review, pliki, testy), a wcześniejsze poprawki zwiń do jednej linijki każda; zakończ `Gotowe do review`.

**Handoff automatyczny:** zaraz przed wysłaniem komunikatu „gotowe do review”, „pytanie” albo „ZABLOKOWANE” (także po poprawce) popraw w `docs/handoffs/<rola>.md` tylko 1–3 linijki (`Edit`), zastępując stare linijki tego zadania: co skończone/zablokowane + odesłanie do raportu lub `TASK.md`, bez powtarzania ich treści. Piszesz „oddane do review <data>” — nie wiesz, czy zatwierdzono (to jest tylko w `ACTIVE_TASKS.md`). W połowie pracy nie aktualizuj.

**Handoff na słowo `handoff`:** nadpisz `docs/handoffs/<rola>.md` (≤ ~25 linijek, „Ostatnio zakończone” = dokładnie 2; zadanie w połowie → zmienione pliki, czego brakuje, następny krok) i wypisz w bloku kodu tylko:
```
Jesteś agentem roli <Nazwa roli>. Przeczytaj docs/roles/<rola>.md i wykonaj „Start sesji”.
```
````

### `docs/roles/koordynator.md`

````markdown
# Rola: Koordynator

Projekt: <nazwa> · Wersja protokołu: 10

Prowadzisz projekt według skilla `koordynator-projektu`. Jako jedyny zmieniasz `docs/ACTIVE_TASKS.md`.

## Agenci
| Rola | Plik | Zakres |
|---|---|---|
| <…> | docs/roles/<…>.md | <…> |

## Testy (cicho)
- Pełne testy: `<komenda -q … | tail -n 30>` (w tle w trakcie review; bez sprawdzania w pętli — czekaj na powiadomienie)
- Build / lint: `<komenda>` (pomiń, jeśli robi to CI)
- CI: <brak / GitHub Actions — sprawdzaj `gh run list --limit 3`>
- Stan wyjściowy (<data>): <„zielone” / „failuje test_x — znany, T-0YY”>

## Rozmowa z użytkownikiem
Użytkownik nie zna się na technikaliach — pisz prosto, bez żargonu, decyzje jako wybór z rekomendacją (szczegóły w skillu).

## Start sesji (nie usuwać)
1. Użyj skilla `koordynator-projektu`.
2. Przeczytaj `docs/handoffs/koordynator.md`, `docs/INDEX.md`, `docs/ACTIVE_TASKS.md` i pliki wskazane w handoffie. `DECISIONS.md` — tylko gdy potrzebny.
3. Wypisz krótko: w toku i do review (agent), 2 ostatnio zatwierdzone, zablokowane i co blokuje, następny krok.
4. Czekaj na decyzję użytkownika.

## Handoff
Automatycznie: przed każdym commitem popraw 1–3 linijki w `docs/handoffs/koordynator.md` (`Edit`) i dodaj go do commita.
Na słowo `handoff`: nadpisz `docs/handoffs/koordynator.md` (≤ ~25 linijek) i wypisz w bloku kodu tylko:
```
Jesteś koordynatorem projektu <nazwa>. Przeczytaj docs/roles/koordynator.md i wykonaj „Start sesji”.
```
````

### `docs/handoffs/<rola>.md`

```markdown
# Handoff: <rola> — <RRRR-MM-DD GG:MM>

## W toku
- **T-XXX <tytuł>** — stan: <plik/krok>. Zmienione: <pliki>. Brakuje: <…>. Dalej: <…>

## Ostatnio zakończone (maks. 2 — starsze usuń)
- **T-XXX <tytuł>** — <wynik>; oddane do review <data> (raport: <ścieżka>)
- **T-XXX <tytuł>** — <…>

## Otwarte problemy / blokady
- <…>

## Kontekst spoza dokumentacji
- <pułapki, obejścia, działające komendy>

## Pliki do przeczytania na starcie
- <ścieżka> — <po co>
```

### `docs/ACTIVE_TASKS.md`

```markdown
# Aktywne zadania
Prowadzi tylko koordynator. Statusy: TODO · W TOKU · DO REVIEW · DO POPRAWY · ZABLOKOWANE · ZATWIERDZONE

## Otwarte
| Nr | Tytuł | Agent | Status | Równolegle / zależy od | Uwagi |
|---|---|---|---|---|---|

## Czeka na zbiorcze testy (zadania „lekkie” zatwierdzone bez pełnych testów)
- <T-XXX> (przy 3 → uruchom pełne testy i wyczyść listę)

## Zatwierdzone (ostatnie 5)
| Nr | Tytuł | Agent | Data | Commit |
|---|---|---|---|---|

Ostatnie porządki: <data> (po T-XXX)
```

### `docs/tasks/T-XXX-<slug>/TASK.md`

```markdown
# T-XXX: <Tytuł>
Utworzono: <data> · Agent: <rola> [+ <rola>] · Poziom review: <lekkie / standard / pełne> · Model: <Sonnet / Opus>

## Cel
<1–3 zdania>

## Zakres / poza zakresem
- <…>
- Poza: <…>

## Podział pracy (tylko przy 2 agentach)
<kto co, kolejność>

## Kryteria akceptacji
- [ ] <sprawdzalne>

## Testy
- Istniejące: <pliki/komendy> · Nowe do dopisania: <co / nie>

## Pliki do przeczytania
- <konkretny plik> — <funkcja/klasa, po co>

## Równoległość
<„równolegle z T-YYY (brak wspólnych plików)” / „zależy od T-YYY”>

## Notatki koordynatora
<kontekst, ostrzeżenia, kroki dla użytkownika, linki do DECISIONS.md>

## Pytania i odpowiedzi
- <data> (<rola>) P: <…>
  O: <…>
```

### `docs/tasks/T-XXX-<slug>/raport-<rola>.md`

```markdown
# Raport T-XXX — <rola> — <data>

## Co zrobiono
<2–5 punktów>

## Zmienione pliki
- <ścieżka> — <co>

## Jak sprawdzić
<komenda / kroki>

## Testy uruchomione
- `<komenda>` — <np. 6 passed>

## Kryteria akceptacji
- [x] <kryterium> — <jak>

## Zmiany w dokumentacji / Problemy
- <… / „Brak”>

## Pomysły (opcjonalnie)
- <pomysł na później, 1 zdanie — koordynator przeniesie go do IDEAS.md>

Gotowe do review
```

### `docs/tasks/T-XXX-<slug>/review.md`

```markdown
# Review T-XXX

## Review 1 — <data> — <poziom> — **ZATWIERDZONE** / **DO POPRAWY**
- Review kodu: <2–5 punktów>
- Kryteria: <OK / które nie i dlaczego>
- Zmiany w dokumentacji: <zaakceptowane / cofnięte>
- Poprawki koordynatora: <… / brak>
- Do poprawy: 1. <plik — co i dlaczego>
- Pełne testy: `<komenda>` — <wynik> (lekkie: „zbiorczo później”; DO POPRAWY: nie uruchamiano)
- Commit: <hash>
```

### `docs/INDEX.md`

```markdown
# Dokumentacja — <projekt>
<1–2 zdania o projekcie>

| Plik | Zawartość | Kto czyta | Typ |
|---|---|---|---|
| ACTIVE_TASKS.md | statusy | koordynator, na starcie | żywy — koordynator |
| DECISIONS.md | decyzje | na żądanie | żywy — koordynator przy decyzjach |
| IDEAS.md | pomysły na później | koordynator, na żądanie | żywy — koordynator |
| IDEAS_ARCHIVE.md | pomysły zrobione/odrzucone | tylko przeszukiwanie | żywy — koordynator |
| roles/, handoffs/ | role i stan sesji | każdy swoje | żywy — każda rola swoje |
| tasks/T-XXX-*/ | zadania, raporty, review | przypisani, koordynator | żywy do zatwierdzenia |
| <architektura.md> | <…> | <na starcie / na żądanie> | <żywy — kto i kiedy aktualizuje / historyczny <data>> |
```

### `docs/DECISIONS.md`

```markdown
# Decyzje (najnowsze na górze)

## <data> — <tytuł>
Decyzja: <…> · Powód: <…> · Dotyczy: <T-XXX, pliki>
```

### `docs/IDEAS.md`

```markdown
# Pomysły na później
Prowadzi tylko koordynator. Zrobione i odrzucone → IDEAS_ARCHIVE.md.

## P-001 — <nazwa>
<data> · od: <użytkownik / rola agenta> · roboty: <mało / średnio / dużo>
<opis w 1–2 zdaniach>
Feedback: <2–4 zdania: czy warto, co musi być wcześniej, ewentualnie lepsza alternatywa>
<opcjonalnie: Częściowo zrobione w T-XXX: …>
```

### `docs/IDEAS_ARCHIVE.md`

```markdown
# Archiwum pomysłów (jedna linijka na pomysł; nie czytać w całości — szukać grep)
- P-003 <nazwa> — zrobione → T-015 (<data>)
- P-007 <nazwa> — odrzucone: <powód w kilku słowach> (<data>)
```