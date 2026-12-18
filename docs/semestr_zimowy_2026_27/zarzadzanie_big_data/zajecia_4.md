# Zajęcia 4

## Data governance

FreshBox rozmawia z bankiem o kredycie na otwarcie dwóch nowych miast. Bank
przysyła audytora, który zadaje dwa proste pytania: **„Kto u Was ma dostęp do
danych klientów? I kto za te dane odpowiada?”** Dyrektor IT mówi, że „dostęp
mają ci, którzy potrzebują”. Dyrektor obsługi klienta mówi, że za dane odpowiada
IT. Marketing przyznaje, że co miesiąc dostaje pełny eksport klientów
w Excelu, „bo tak było zawsze”. Audytor notuje. Prezes czerwienieje.

Na trzech poprzednich zajęciach co chwilę wracało to samo pytanie: kto
odpowiada za definicję klienta, kto za koszty dashboardu, kto za Excel
z reklamacjami? Dziś zajmiemy się nim wprost. **Data governance** to zestaw
zasad, ról i narzędzi, dzięki któremu na pytania audytora odpowiada się jednym
zapytaniem, a nie tygodniem maili.

Po dzisiejszych zajęciach będziesz w stanie:

- wyjaśnić, czym jest data governance i czym różni się od zarządzania danymi
  (*data management*),
- przypisać role właściciela, stewarda i opiekuna technicznego i zapisać je
  w **macierzy RACI**,
- porównać scentralizowany, federacyjny i rozproszony model governance,
- odróżnić metadane techniczne, biznesowe i operacyjne i opisać zbiór
  w **katalogu danych**,
- **sklasyfikować** dane według poziomu poufności,
- nadać dostęp zgodnie z **zasadą najmniejszych uprawnień** — przez `GRANT`,
  widoki, maskowanie kolumn i filtrowanie wierszy w **Databricks Unity
  Catalog**.

!!! tip "Przykłady z zajęć w Databricksie"

    Cały kod z demo jest też w gotowym notatniku. Databricks nie ma przycisku
    „Open in…” takiego jak Colab, ale import notatnika zajmuje kilka sekund:

    1. W lewym menu **Workspace** → **Home** (Twój folder).
    2. Prawy przycisk na folderze albo menu **⋮** w prawym górnym rogu →
       **Import**.
    3. Wybierz **URL** i wklej adres:

        ```text
        https://raw.githubusercontent.com/kubzal/wsb-merito/main/notebooks/semestr_zimowy_2026_27/zarzadzanie_big_data/zajecia_4.ipynb
        ```

---

## Plan na dziś

| Blok | Czas |
|---|---|
| Co już wiemy o FreshBoxie | 5 min |
| Governance a zarządzanie danymi | 10 min |
| Role, RACI i modele governance | 10 min |
| Metadane, katalog danych i klasyfikacja | 10 min |
| Dostęp: najmniejsze uprawnienia, widoki, maski | 5 min |
| Demo: FreshBox w Unity Catalog | 15 min |
| Przerwa | 10 min |
| **Zadanie 4** | **65 min** |

---

## Co już wiemy o FreshBoxie

Każde zajęcia kończyły się problemem, którego nie dało się rozwiązać samym SQL:

| Zajęcia | Problem | Czego brakowało |
|---|---|---|
| 1 | trzy działy, trzy liczby klientów | **właściciela** definicji „aktywny klient” |
| 1 | e-mail klienta w logach aplikacji | **klasyfikacji** — nikt nie wiedział, że tam jest |
| 2 | dashboard kosztuje więcej niż przechowywanie danych | **odpowiedzialności** za koszt zapytań |
| 3 | Excel z reklamacjami: 28 wariantów nazwy miasta | **właściciela procesu**, który zatwierdzi listę rozwijaną |
| 3 | eksport do finansów zawyża przychód o 4,7% | **kontraktu** między producentem a konsumentem |

Do tego dochodzi świeże odkrycie z dzisiejszej historii: marketing dostaje pełny
eksport klientów — z telefonami, datami urodzenia i kontami usuniętymi na
prośbę klientów. Nikt tego nie zatwierdzał, ale nikt też nie zabronił.

---

## Governance a zarządzanie danymi

### Kto ustala zasady, a kto je wykonuje

Te dwa pojęcia często się myli, a różnica jest prosta:

- **Data governance** — **ustalanie zasad i pilnowanie, czy są przestrzegane**:
  kto o czym decyduje, jakie są reguły, kto odpowiada, jak sprawdzamy, że
  wszystko działa.
- **Data management** (zarządzanie danymi) — **codzienna praca z danymi
  zgodnie z tymi zasadami**: ładowanie, przechowywanie, czyszczenie,
  udostępnianie, kopie zapasowe.

Najprostsza analogia to ruch drogowy. Governance to kodeks drogowy, znaki
i policja. Management to jazda samochodem. Bez kodeksu każdy jeździ, jak chce,
i w końcu dochodzi do wypadku. Bez kierowców kodeks jest bezużyteczny.

!!! note "Governance to nie projekt IT"

    Governance da się wdrożyć bez żadnego nowego narzędzia — wystarczą
    spisane zasady i ludzie, którzy za nie odpowiadają. Odwrotnie się nie da:
    najdroższy katalog danych nie pomoże, jeśli nikt nie wie, kto ma w nim
    zatwierdzać opisy. Narzędzie tylko **egzekwuje** decyzje, które ktoś musi
    najpierw podjąć.

### DAMA-DMBOK — mapa obszarów

Najczęściej cytowanym podręcznikiem zarządzania danymi jest **DAMA-DMBOK**
(*Data Management Body of Knowledge*, wydawany przez stowarzyszenie DAMA
International). Dzieli on zarządzanie danymi na 11 obszarów i rysuje je jako
koło. **Governance jest w środku**, bo dotyka wszystkich pozostałych:

```mermaid
flowchart TB
    G(("<b>Data<br/>governance</b>"))
    G --- A["Architektura danych"]
    G --- B["Modelowanie i projektowanie"]
    G --- C["Przechowywanie i operacje"]
    G --- D["Bezpieczeństwo danych"]
    G --- E["Integracja i interoperacyjność"]
    G --- F["Dokumenty i treści"]
    G --- H["Dane referencyjne i główne"]
    G --- I["Hurtownie danych i BI"]
    G --- J["Metadane"]
    G --- K["Jakość danych"]
```

Kilka z tych obszarów już znasz z FreshBoxa: architekturę i przechowywanie
(zajęcia 2), jakość danych (zajęcia 3), dane referencyjne (słownik miast
i statusów). Dziś dochodzą **metadane** i **bezpieczeństwo**, a na zajęciach 5 —
ochrona danych osobowych.

### Polityka, standard, procedura

Zasady governance zapisuje się na trzech poziomach szczegółowości:

| Poziom | Odpowiada na pytanie | Przykład we FreshBoxie | Kto zatwierdza |
|---|---|---|---|
| **Polityka** | co i dlaczego? | „Dostęp do danych osobowych klientów mają tylko pracownicy, którym jest niezbędny do pracy.” | zarząd |
| **Standard** | jak dokładnie, mierzalnie? | „Każda tabela z danymi osobowymi ma tag `klasyfikacja = poufne` i właściciela biznesowego. Analitycy widzą e-mail zamaskowany.” | rada ds. danych |
| **Procedura** | krok po kroku, kto co robi? | „Wniosek o dostęp składasz w systemie zgłoszeń, właściciel zatwierdza w 2 dni robocze, administrator nadaje uprawnienie i zapisuje to w rejestrze.” | właściciel procesu |

Polityka bez standardu to pobożne życzenie („dostęp tylko dla potrzebujących” —
czyli dla kogo?). Standard bez procedury to przepis, którego nikt nie umie
zastosować.

---

## Role, RACI i modele governance

### Właściciel, steward, opiekun techniczny

Role w świecie danych poznałeś na zajęciach 1. Governance opiera się głównie na
trzech z nich i na tym, żeby **nie mylić ich ze sobą**:

| Rola | Pytanie, na które odpowiada | Decyduje o… | Dla tabeli `klienci` we FreshBoxie |
|---|---|---|---|
| **Właściciel danych** (*data owner*) | „Czy wolno?” | dostępie, definicjach, progach jakości, retencji | Dyrektor Obsługi Klienta |
| **Steward danych** (*data steward*) | „Co to znaczy i czy jest dobrze?” | opisach w katalogu, regułach jakości, odpowiedziach na pytania użytkowników | specjalista CRM w obsłudze klienta |
| **Opiekun techniczny** (*data custodian*) | „Jak to technicznie zrobić?” | niczym — **wykonuje** decyzje właściciela: nadaje uprawnienia, robi kopie, pilnuje bezpieczeństwa | zespół platformy danych (IT) |

Ponad nimi bywa **rada ds. danych** (*data governance council*): przedstawiciele
działów pod przewodnictwem CDO, którzy zatwierdzają polityki i rozstrzygają
spory („czyja jest definicja klienta?”).

!!! warning "Właściciel w katalogu to nie zawsze właściciel danych"

    W Unity Catalog każda tabela ma pole **Owner**. To właściciel
    **techniczny**: osoba albo grupa, która może tabelę zmieniać, usuwać
    i nadawać do niej uprawnienia. Zwykle jest nim zespół IT, czyli opiekun
    techniczny. Właściciela **biznesowego** zapisuje się osobno — w opisie
    albo w tagu tabeli. Dziś zrobimy jedno i drugie.

### Macierz RACI

Spis ról to za mało. Trzeba jeszcze wiedzieć, **kto co robi przy konkretnej
czynności**. Służy do tego **macierz RACI** — tabela, w której wierszami są
czynności, kolumnami role, a w komórkach jedna z czterech liter:

| Litera | Znaczenie | Ile na czynność |
|---|---|---|
| **R** (*Responsible*) | **wykonuje** pracę | co najmniej jedna |
| **A** (*Accountable*) | **odpowiada** za wynik, zatwierdza, „podpisuje się” | **dokładnie jedna** |
| **C** (*Consulted*) | trzeba ją **zapytać o zdanie** przed decyzją | dowolnie |
| **I** (*Informed*) | trzeba ją **poinformować** po decyzji | dowolnie |

Przykład dla Excela z reklamacjami — po tym, jak w końcu trafi do porządnego
systemu:

| Czynność | Kier. obsługi klienta | Ania K. | Zespół platformy danych | Finanse | Logistyka |
|---|---|---|---|---|---|
| zmiana listy przyczyn reklamacji | **A** | R | I | C | C |
| codzienne wprowadzanie reklamacji | A | **R** | | | |
| nadanie dostępu nowemu pracownikowi | **A** | C | R | | |
| kopia zapasowa i odtwarzanie | I | | **A**, R | | |
| raport kosztów zwrotów | C | C | | **A**, R | I |

Dwie reguły, które łapią większość błędów: w każdym wierszu jest **dokładnie
jedno A** (dwóch odpowiedzialnych to żaden odpowiedzialny), a **A przy
czynnościach biznesowych nie należy do IT** (patrz zajęcia 1: „dane należą do
IT”).

### Modele governance

Kto w firmie ustala zasady? Są trzy podstawowe odpowiedzi:

| Model | Jak działa | Zalety | Wady | Pasuje do |
|---|---|---|---|---|
| **Scentralizowany** | jeden zespół danych ustala zasady i sam ich pilnuje | spójność, jasna odpowiedzialność | wąskie gardło: „na dostęp czeka się trzy tygodnie” | małej firmy, branży silnie regulowanej (bank) |
| **Federacyjny** | centrum ustala wspólne standardy, działy same zarządzają swoimi danymi | spójne minimum, a działy znają swoje dane | trzeba pilnować, żeby działy faktycznie stosowały standardy | większości średnich i dużych firm |
| **Rozproszony** | każdy dział robi po swojemu | szybkość, swoboda | chaos, trzy definicje klienta | start-upu, który dopiero rośnie |

FreshBox ma dziś model rozproszony, choć nikt go tak nie nazwał — tak wygląda
każda firma, która governance jeszcze nie wdrożyła. Przy ośmiu miastach i kilku
działach naturalnym kierunkiem jest model **federacyjny**: centralny zespół
danych ustala klasyfikację, standard opisu tabel i procedurę nadawania
dostępu, a działy są właścicielami swoich danych. Do tego pomysłu (pod nazwą
*data mesh*) wrócimy na zajęciach 6.

---

## Metadane, katalog danych i klasyfikacja

### Dane o danych

**Metadane** to dane opisujące inne dane. Na zajęciach 1 zbierałeś je ręcznie do
tabeli inwentaryzacji. Dzielą się na trzy rodzaje:

| Rodzaj | Odpowiada na pytanie | Przykłady | Kto dostarcza |
|---|---|---|---|
| **Techniczne** | jak to jest zbudowane? | nazwy kolumn, typy, format pliku, rozmiar, partycje | system — sam |
| **Biznesowe** | co to znaczy? | opis tabeli i kolumn, definicja ze słownika, właściciel, klasyfikacja | ludzie — steward i właściciel |
| **Operacyjne** | co się z tym dzieje? | kiedy ostatnio załadowano, kto czytał, ile kosztowało zapytanie, wynik scorecardu jakości | system — z logów |

Metadane techniczne i operacyjne zbierają się same. Biznesowych **nikt za
Ciebie nie wpisze** — i to one są najcenniejsze, bo bez nich `zgoda_marketing =
'TAK'` może znaczyć cokolwiek: zgodę na e-mail? Na SMS? Udzieloną kiedy?

### Katalog danych

**Katalog danych** (*data catalog*) to „wyszukiwarka danych firmy”: jedno
miejsce, w którym widać, jakie zbiory istnieją, co zawierają, kto za nie
odpowiada, jak bardzo są poufne i skąd pochodzą. Analityk zamiast pytać na
czacie „czy ktoś wie, gdzie są dane o reklamacjach?”, wpisuje „reklamacje”
w wyszukiwarkę katalogu.

Przykładowe narzędzia: **Unity Catalog** (Databricks), **Dataplex** (Google),
**Purview** (Microsoft), **Collibra** i **Alation** (komercyjne, niezależne od
platformy), **DataHub** i **OpenMetadata** (open source). Wszystkie robią
w gruncie rzeczy to samo:

- zbierają metadane techniczne automatycznie,
- pozwalają ludziom dopisać metadane biznesowe: opisy, tagi, właścicieli,
- pokazują **rodowód danych** (*lineage*),
- (część z nich) **egzekwują** uprawnienia, a nie tylko je opisują — tak jest
  w Unity Catalog.

### Lineage — skąd to się wzięło

**Lineage** (rodowód danych) to graf pokazujący, z jakich źródeł powstał dany
zbiór i co z niego korzysta:

```mermaid
flowchart LR
    CSV["plik<br/>klienci.csv"] --> K["tabela<br/>klienci"]
    K --> VM["widok<br/>v_klienci_marketing"]
    K --> VK["widok<br/>v_klienci_kierownik"]
    Z["tabela<br/>zamowienia"] --> VK
    VM --> KAMP["kampania<br/>newsletter"]
    VK --> DASH["dashboard<br/>kierowników miast"]
```

Przydaje się w dwóch kierunkach:

- **wstecz — analiza przyczyn**: liczba w dashboardzie jest zła, skąd ona
  pochodzi? (pięć razy „dlaczego” z zajęć 3, tylko narysowane),
- **w przód — analiza skutków** (*impact analysis*): chcę usunąć kolumnę
  `telefon` albo zmienić definicję statusu — co się zepsuje i kogo trzeba
  uprzedzić?

Audytor też lubi lineage: pokazuje, czy dane osobowe nie „wyciekają” do miejsc,
w których nie powinno ich być.

### Klasyfikacja danych

Nie wszystkie dane wymagają takiej samej ochrony. Lista miast jest na stronie
internetowej, a data urodzenia klienta — nie. **Klasyfikacja** przypisuje
każdemu zbiorowi (albo każdej kolumnie) **poziom poufności**, a polityka mówi,
co z danymi danego poziomu wolno robić. Typowa skala ma cztery poziomy:

| Poziom | Definicja | Przykład we FreshBoxie | Wymagania |
|---|---|---|---|
| **publiczne** | mogą być opublikowane, wyciek nie szkodzi | lista miast, cennik dostawy | brak |
| **wewnętrzne** | dla pracowników; wyciek jest niewygodny, ale nie szkodzi klientom | kanał zamówienia, status, identyfikator kuriera | dostęp dla pracowników |
| **poufne** | dane osobowe klientów i dane finansowe firmy; wyciek szkodzi klientom albo firmie | e-mail, telefon, data urodzenia, wartość zamówień klienta | tylko z potrzeby (*need to know*), maskowanie dla analityków, rejestr dostępów |
| **wrażliwe** | dane, których wyciek grozi poważną szkodą: szczególne kategorie z RODO (zdrowie, poglądy…), PESEL, numery dokumentów, dane kart płatniczych | (FreshBox ich nie trzyma — i dobrze) | tylko wskazane osoby, szyfrowanie, zgoda właściciela na każdy dostęp |

Dwie praktyczne zasady:

- **Klasyfikuje się kolumny, a tabela dziedziczy najwyższy poziom.** Tabela
  `zamowienia` ma kolumny wewnętrzne (kanał, status), ale też `id_klienta`,
  który pozwala dojść do konkretnej osoby — więc jako całość jest poufna.
- **Dane osobowe oznacza się osobno** (tag `pii` — *personally identifiable
  information*), niezależnie od poziomu. Dzięki temu na żądanie klienta
  „usuńcie moje dane” jednym zapytaniem znajdziesz wszystkie kolumny, w których
  mogą być. To przyda się na zajęciach 5.

---

## Dostęp: najmniejsze uprawnienia, widoki, maski

### Zasady

- **Zasada najmniejszych uprawnień** (*least privilege*): każdy dostaje dostęp
  tylko do tego, czego potrzebuje do pracy — i tylko na tak długo, jak go
  potrzebuje. Marketing do kampanii potrzebuje adresów osób ze zgodą, a nie
  dat urodzenia wszystkich klientów.
- **Uprawnienia dla ról, nie dla osób** (*RBAC — Role-Based Access Control*):
  dostęp nadaje się **grupie** („marketing”, „kierownicy_miast”), a pracownika
  dodaje się do grupy. Gdy ktoś zmienia dział, zmienia się jedna przynależność,
  a nie dwadzieścia uprawnień.
- **Audyt**: każdy dostęp i każda zmiana uprawnień są zapisywane, a właściciel
  okresowo (np. co kwartał) przegląda, kto ma dostęp, i usuwa zbędny.

### Mechanizmy

| Mechanizm | Co ogranicza | Przykład |
|---|---|---|
| **`GRANT` na tabelę** | czy w ogóle widzisz tabelę | finanse czytają `zamowienia`, marketing nie |
| **widok** (*view*) | które kolumny i wiersze | marketing czyta widok bez daty urodzenia, tylko ze zgodą |
| **maska kolumny** | jak wygląda wartość | analityk widzi `a***@wp.pl`, obsługa klienta — pełny adres |
| **filtr wierszy** | które wiersze | kierownik Gdańska widzi tylko Gdańsk |
| **audyt** | — (nie ogranicza, tylko zapisuje) | kto, kiedy i co czytał |

!!! info "Maskowanie to nie anonimizacja"

    Maska w widoku chroni dane **przed pracownikiem**, który nie powinien ich
    oglądać. W tabeli pełny e-mail wciąż jest, a osoba z większymi
    uprawnieniami go zobaczy. To kontrola dostępu, nie zmiana samych danych.
    Czym jest pseudonimizacja i anonimizacja w rozumieniu RODO — na zajęciach 5.

### Jak to wygląda w Unity Catalog

Uprawnienia w Unity Catalog nadaje się poleceniem `GRANT` i dziedziczą się
w dół: kto ma `SELECT` na schemacie, czyta wszystkie jego tabele. Żeby
przeczytać tabelę, potrzebujesz **trzech** uprawnień — do katalogu, schematu
i samej tabeli:

```sql
GRANT USE CATALOG ON CATALOG workspace           TO `marketing`;
GRANT USE SCHEMA  ON SCHEMA  workspace.freshbox  TO `marketing`;
GRANT SELECT      ON TABLE   workspace.freshbox.v_klienci_marketing TO `marketing`;
```

Widoki są najprostszym sposobem na maski i filtry. Zwykły widok pokazuje
wszystkim to samo. **Widok dynamiczny** zmienia wynik w zależności od tego, **kto
pyta**. Służą do tego dwie funkcje:

| Funkcja | Zwraca |
|---|---|
| `current_user()` | adres e-mail osoby, która wykonuje zapytanie |
| `is_account_group_member('grupa')` | `true`, jeśli ta osoba należy do grupy |

Najważniejsza właściwość widoku z punktu widzenia governance: żeby czytać
widok, wystarczy uprawnienie do **widoku**. Do tabeli, z której widok
powstał, użytkownik dostępu nie potrzebuje i nie dostaje. Marketing dostaje
widok, tabela `klienci` zostaje zamknięta.

!!! note "Maski i filtry na samej tabeli"

    Unity Catalog umie też przypiąć maskę i filtr **do tabeli**, bez
    tworzenia widoku: `ALTER TABLE ... ALTER COLUMN email SET MASK funkcja`
    i `ALTER TABLE ... SET ROW FILTER funkcja ON (miasto)`, gdzie funkcja to
    zwykła funkcja SQL z `CASE WHEN is_account_group_member(...)`. Wtedy każdy,
    kto czyta tabelę, widzi ją przefiltrowaną. Na zajęciach używamy widoków, bo
    łatwiej je obejrzeć i działają tak samo w każdej bazie danych.

---

## Demo: FreshBox w Unity Catalog

Przeniesiemy klientów i zamówienia FreshBoxa do Unity Catalog, opiszemy
zamówienia w katalogu, sklasyfikujemy ich kolumny i przygotujemy dwa widoki:
dla analityków (maski) i dla kierowników miast (filtr wierszy). Pracujemy
w notatniku Databricksa z compute **Serverless** (**Connect → Serverless**
w prawym górnym rogu). Komórki zaczynające się od `%sql` są wykonywane jako SQL.

### Dane

Najpierw schemat (czyli folder w katalogu) i wolumen na surowe pliki:

```sql
%sql
CREATE SCHEMA IF NOT EXISTS workspace.freshbox
COMMENT 'Dane firmy FreshBox — zajęcia z Zarządzania Big Data';

CREATE VOLUME IF NOT EXISTS workspace.freshbox.surowe
COMMENT 'Surowe pliki przed załadowaniem do tabel';
```

Teraz pliki. Pobierz je na swój komputer:
[:material-file-delimited: klienci.csv](dane/klienci.csv) i
[:material-file: zamowienia.parquet](dane/zamowienia.parquet). Potem w lewym
menu **Catalog** → **workspace** → **freshbox** → **surowe** i przycisk
**Upload to this volume** w prawym górnym rogu. Przeciągnij oba pliki.

!!! tip "Albo prosto z internetu"

    Darmowy Databricks ma ograniczony dostęp do internetu, więc pobieranie
    plików prosto z adresu URL nie u każdego zadziała. Możesz spróbować — komórka
    niżej powie Ci, czy się udało. Jeśli nie, wgraj pliki ręcznie, jak wyżej.

```python
import urllib.request

URL = "https://kubzal.github.io/wsb-merito/semestr_zimowy_2026_27/zarzadzanie_big_data/dane/"
WOLUMEN = "/Volumes/workspace/freshbox/surowe"

for plik in ["klienci.csv", "zamowienia.parquet"]:
    try:
        urllib.request.urlretrieve(URL + plik, f"{WOLUMEN}/{plik}")
        print(f"{plik}: pobrany")
    except Exception as blad:
        print(f"{plik}: brak dostępu do internetu — wgraj plik ręcznie ({blad.__class__.__name__})")
```

Z plików robimy tabele. Spark czyta plik i zapisuje go jako tabelę w Unity
Catalog:

```python
import pyarrow.parquet as pq

WOLUMEN = "/Volumes/workspace/freshbox/surowe"

klienci = spark.read.csv(f"{WOLUMEN}/klienci.csv", header=True, inferSchema=True)
klienci.write.mode("overwrite").saveAsTable("workspace.freshbox.klienci")

# Parquet z FreshBoxa zapisano z czasem w nanosekundach, a Spark zna tylko
# mikrosekundy — przepisujemy plik z mikrosekundami i dopiero wtedy czytamy
pq.write_table(pq.read_table(f"{WOLUMEN}/zamowienia.parquet"),
               f"{WOLUMEN}/zamowienia_us.parquet", coerce_timestamps="us")
zamowienia = spark.read.parquet(f"{WOLUMEN}/zamowienia_us.parquet")
zamowienia.write.mode("overwrite").saveAsTable("workspace.freshbox.zamowienia")

print(spark.table("workspace.freshbox.klienci").count(), "klientów")
print(spark.table("workspace.freshbox.zamowienia").count(), "zamówień")
```

```text
49494 klientów
407189 zamówień
```

### Co katalog wie sam

Wejdź w **Catalog** → **workspace** → **freshbox** → **zamowienia**. Na
zakładkach widać kolumny i typy (**Overview**), przykładowe wiersze (**Sample
Data**), właściciela i datę utworzenia (**Details**), historię zmian
(**History**). To wszystko **metadane techniczne i operacyjne** — nikt ich nie
wpisywał. To samo zwraca SQL:

```sql
%sql
DESCRIBE TABLE EXTENDED workspace.freshbox.zamowienia
```

Na dole wyniku jest wiersz **Owner** — to Ty, bo Ty tabelę utworzyłeś. Pole
**Comment** jest puste i kolumna `comment` przy każdej kolumnie też. Tego katalog
sam nie wie.

### Metadane biznesowe: opisy

Opis tabeli i kolumn dodaje się poleceniem `COMMENT`. Ten sam tekst zobaczy
każdy, kto znajdzie tabelę w katalogu:

```sql
%sql
COMMENT ON TABLE workspace.freshbox.zamowienia IS
'Zamówienia z systemu sprzedażowego (sklep www, aplikacja, telefon), 2025-11 – 2026-10.
Jeden wiersz = jedno zamówienie. Źródło prawdy dla przychodu (zob. słownik: „Przychód”).
Właściciel biznesowy: Dyrektor Sprzedaży. Steward: analityk sprzedaży (A. Nowak).';
```

Opisy kolumn najwygodniej wpisać pętlą w Pythonie — słownik jest czytelny, a
pętla wykona za nas dziewięć poleceń `ALTER TABLE`:

```python
OPISY = {
    "id_zamowienia":  "numer zamówienia z systemu sprzedażowego, unikalny",
    "ts_zamowienia":  "data i godzina złożenia zamówienia (UTC)",
    "id_klienta":     "identyfikator klienta z CRM; pusty dla zamówień bez konta (gość)",
    "miasto":         "miasto dostawy — wartość ze słownika miast",
    "kanal":          "kanał zamówienia: www, aplikacja, telefon",
    "wartosc_brutto": "wartość koszyka brutto w zł, bez kosztu dostawy",
    "koszt_dostawy":  "opłata za dostawę pobrana od klienta, w zł",
    "status":         "status zamówienia; anulowane bywa zapisane jako cancelled lub ANUL (zob. zajęcia 3)",
    "id_kuriera":     "identyfikator kuriera, który doręczył zamówienie",
}
for kolumna, opis in OPISY.items():
    spark.sql(f"ALTER TABLE workspace.freshbox.zamowienia ALTER COLUMN {kolumna} COMMENT '{opis}'")
```

Odśwież stronę tabeli w **Catalog** — opisy są przy kolumnach. Możesz je też
edytować tam ręcznie (ikona ołówka), a przycisk **AI generate** zaproponuje opis
sam. Propozycję AI zawsze czytaj krytycznie: model zgadnie, że `kanal` to kanał
sprzedaży, ale nie wie, że `cancelled` i `ANUL` znaczą to samo.

### Klasyfikacja: tagi

**Tag** to para *klucz = wartość* przypięta do tabeli albo kolumny. Tagi są
w katalogu przeszukiwalne i można o nie pytać SQL-em. Zapiszemy w nich
właściciela biznesowego i klasyfikację:

```sql
%sql
ALTER TABLE workspace.freshbox.zamowienia
SET TAGS ('wlasciciel' = 'dyrektor_sprzedazy', 'steward' = 'analityk_sprzedazy',
          'klasyfikacja' = 'poufne', 'domena' = 'sprzedaz');

ALTER TABLE workspace.freshbox.zamowienia ALTER COLUMN id_klienta     SET TAGS ('klasyfikacja' = 'poufne', 'pii' = 'tak');
ALTER TABLE workspace.freshbox.zamowienia ALTER COLUMN wartosc_brutto SET TAGS ('klasyfikacja' = 'poufne');
ALTER TABLE workspace.freshbox.zamowienia ALTER COLUMN kanal          SET TAGS ('klasyfikacja' = 'wewnetrzne');
ALTER TABLE workspace.freshbox.zamowienia ALTER COLUMN status         SET TAGS ('klasyfikacja' = 'wewnetrzne');
```

Dlaczego `id_klienta` ma tag `pii`, skoro to tylko liczba? Bo wystarczy
złączenie z tabelą `klienci`, żeby wiedzieć, kto to jest. Dane, które pozwalają
**pośrednio** zidentyfikować osobę, to w rozumieniu RODO też dane osobowe.

!!! warning "Wartości tagów bez kropek i dwukropków"

    Klucze i wartości tagów w Unity Catalog nie mogą zawierać niektórych znaków
    specjalnych (m.in. `.`, `,`, `-`, `=`, `/`, `:`). Dlatego piszemy
    `dyrektor_sprzedazy`, a nie „Dyrektor Sprzedaży”. Pełny opis zostaw
    w komentarzu.

### Katalog jako tabela

Wszystko, co wpisaliśmy, jest dostępne w **`information_schema`** — zestawie
widoków systemowych, w których katalog opisuje sam siebie. Na pytanie audytora
„które kolumny zawierają dane osobowe?” odpowiada się jednym zapytaniem:

```sql
%sql
SELECT table_name, column_name, tag_name, tag_value
FROM workspace.information_schema.column_tags
WHERE schema_name = 'freshbox'
ORDER BY table_name, column_name, tag_name
```

```text
table_name  column_name     tag_name      tag_value
zamowienia  id_klienta      klasyfikacja  poufne
zamowienia  id_klienta      pii           tak
zamowienia  kanal           klasyfikacja  wewnetrzne
zamowienia  status          klasyfikacja  wewnetrzne
zamowienia  wartosc_brutto  klasyfikacja  poufne
```

Podobnie `information_schema.columns` (kolumna `comment` — opisy kolumn),
`information_schema.table_tags` (tagi tabel) i `information_schema.table_privileges`
(kto ma jakie uprawnienia). Katalog nie jest więc tylko ładną stroną
w przeglądarce — to dane, na których można zbudować raport.

### Widok dla analityków: maski

Analitycy sprzedaży chcą badać klientów: wiek, płeć, miasto, staż. Nie
potrzebują imienia, nazwiska ani telefonu, a e-mail wystarczy im w postaci,
z której widać domenę. Pełny e-mail powinna widzieć tylko obsługa klienta:

```sql
%sql
CREATE OR REPLACE VIEW workspace.freshbox.v_klienci_analityka
COMMENT 'Klienci dla analityków: bez imienia, nazwiska i telefonu, rok urodzenia zamiast daty, e-mail zamaskowany poza obsługą klienta'
AS
SELECT
  id_klienta,
  CASE WHEN is_account_group_member('obsluga_klienta') THEN email
       ELSE CONCAT(LEFT(email, 1), '***@', SPLIT_PART(email, '@', 2))
  END                     AS email,
  YEAR(data_urodzenia)    AS rok_urodzenia,
  plec,
  miasto,
  data_rejestracji,
  status_konta
FROM workspace.freshbox.klienci
```

```sql
%sql
SELECT * FROM workspace.freshbox.v_klienci_analityka ORDER BY id_klienta LIMIT 3
```

```text
id_klienta  email           rok_urodzenia  plec  miasto    data_rejestracji     status_konta
100001      a***@wp.pl      1977           K     Warszawa  2026-02-13 14:25:19  aktywne
100002      m***@gazeta.pl  1998           K     Poznań    2026-01-21 14:53:10  aktywne
100003      p***@onet.pl    2008           K     Wrocław   2026-03-11 13:31:23  aktywne
```

W Twoim workspace'ie nie ma grupy `obsluga_klienta`, więc widzisz wersję
zamaskowaną — taką samą, jaką zobaczy każdy spoza obsługi klienta. Gdyby
administrator dodał Cię do tej grupy, ten sam widok pokazałby Ci pełne adresy.
Jeden widok, dwie wersje danych, żadnej kopii.

### Widok dla kierowników: filtr wierszy

Kierownik Gdańska ma widzieć zamówienia z Gdańska, kierownik Krakowa — z Krakowa.
Osiem widoków, po jednym na miasto? Lepiej jeden widok i **tabela uprawnień**:
kto jest kierownikiem którego miasta. Zmiana kierownika to wtedy zmiana jednego
wiersza, a nie przepisywanie widoków.

```sql
%sql
CREATE OR REPLACE TABLE workspace.freshbox.kierownicy_miast (uzytkownik STRING, miasto STRING)
COMMENT 'Kto jest kierownikiem którego miasta — źródło filtra wierszy w widokach dla kierowników';

INSERT INTO workspace.freshbox.kierownicy_miast VALUES
  ('anna.wojcik@freshbox.pl', 'Warszawa'),
  ('piotr.zielinski@freshbox.pl', 'Kraków');

-- na potrzeby demo: Ty jesteś kierownikiem Gdańska
INSERT INTO workspace.freshbox.kierownicy_miast SELECT current_user(), 'Gdańsk';

SELECT * FROM workspace.freshbox.kierownicy_miast
```

```sql
%sql
CREATE OR REPLACE VIEW workspace.freshbox.v_zamowienia_kierownik
COMMENT 'Zamówienia widoczne dla kierownika — tylko z miast przypisanych mu w kierownicy_miast'
AS
SELECT z.*
FROM workspace.freshbox.zamowienia AS z
WHERE z.miasto IN (SELECT miasto
                   FROM workspace.freshbox.kierownicy_miast
                   WHERE uzytkownik = current_user())
```

```sql
%sql
SELECT miasto, COUNT(*) AS zamowienia
FROM workspace.freshbox.v_zamowienia_kierownik
GROUP BY miasto
```

```text
miasto  zamowienia
Gdańsk  40743
```

Widzisz tylko Gdańsk, choć w tabeli jest osiem miast. Anna Wójcik, pytając
o ten sam widok, zobaczyłaby tylko Warszawę.

### Uprawnienia

W firmie widok dostałaby grupa kierowników, a tabela `zamowienia` zostałaby dla
nich zamknięta. W darmowym workspace'ie jesteś jedynym użytkownikiem i nie
masz grup, ale jedna grupa istnieje zawsze: `account users`, czyli wszyscy
użytkownicy konta. Na niej sprawdzimy, jak działa `GRANT`:

```sql
%sql
GRANT USE SCHEMA ON SCHEMA workspace.freshbox TO `account users`;
GRANT SELECT ON TABLE workspace.freshbox.v_zamowienia_kierownik TO `account users`;

SHOW GRANTS ON TABLE workspace.freshbox.v_zamowienia_kierownik
```

`SHOW GRANTS` pokazuje, kto ma jakie uprawnienie. Te same informacje są na
zakładce **Permissions** widoku w **Catalog**. Uprawnienie odbiera się
poleceniem `REVOKE`:

```sql
%sql
REVOKE SELECT ON TABLE workspace.freshbox.v_zamowienia_kierownik FROM `account users`
```

### Lineage

Otwórz w **Catalog** widok `v_zamowienia_kierownik` i zakładkę **Lineage**,
a w niej **See lineage graph**. Zobaczysz, że widok powstał z dwóch tabel:
`zamowienia` i `kierownicy_miast`. Kliknij `zamowienia` — po prawej stronie
pojawią się wszystkie obiekty, które z niej korzystają. Lineage zbiera się
automatycznie z każdego zapytania wykonanego w Databricksie, nikt go nie
rysuje.

!!! note "Lineage z opóźnieniem"

    Nowe połączenia pojawiają się w grafie zwykle po kilku minutach. Jeśli graf
    jest pusty, uruchom jeszcze raz zapytanie do widoku i odśwież stronę za
    chwilę.

---

## Ściągawka

| Chcę… | Kod |
|---|---|
| schemat (folder na tabele) | `CREATE SCHEMA IF NOT EXISTS workspace.freshbox` |
| wolumen na pliki | `CREATE VOLUME IF NOT EXISTS workspace.freshbox.surowe` |
| tabela z pliku CSV | `spark.read.csv(sciezka, header=True, inferSchema=True).write.mode("overwrite").saveAsTable("workspace.freshbox.t")` |
| wszystko o tabeli (z właścicielem) | `DESCRIBE TABLE EXTENDED workspace.freshbox.t` |
| opis tabeli | `COMMENT ON TABLE workspace.freshbox.t IS 'opis'` |
| opis kolumny | `ALTER TABLE workspace.freshbox.t ALTER COLUMN kol COMMENT 'opis'` |
| tagi tabeli | `ALTER TABLE workspace.freshbox.t SET TAGS ('klucz' = 'wartosc', ...)` |
| tagi kolumny | `ALTER TABLE workspace.freshbox.t ALTER COLUMN kol SET TAGS ('klucz' = 'wartosc')` |
| usunąć tag | `ALTER TABLE workspace.freshbox.t UNSET TAGS ('klucz')` |
| zmienić właściciela technicznego | ``ALTER TABLE workspace.freshbox.t OWNER TO `grupa` `` |
| opisy kolumn | `SELECT column_name, comment FROM workspace.information_schema.columns WHERE table_schema = 'freshbox' AND table_name = 't'` |
| tagi kolumn | `SELECT * FROM workspace.information_schema.column_tags WHERE schema_name = 'freshbox'` |
| tagi tabel | `SELECT * FROM workspace.information_schema.table_tags WHERE schema_name = 'freshbox'` |
| kto ma jakie uprawnienia | `SHOW GRANTS ON TABLE workspace.freshbox.t` albo `workspace.information_schema.table_privileges` |
| nadać / odebrać uprawnienie | ``GRANT SELECT ON TABLE t TO `grupa` ``, ``REVOKE SELECT ON TABLE t FROM `grupa` `` |
| widok | `CREATE OR REPLACE VIEW workspace.freshbox.v AS SELECT ...` |
| kto pyta | `current_user()` |
| czy pytający jest w grupie | `is_account_group_member('grupa')` |
| maska e-maila `a***@wp.pl` | `CONCAT(LEFT(email, 1), '***@', SPLIT_PART(email, '@', 2))` |
| ostatnie 3 cyfry telefonu | `CONCAT('*** *** ', RIGHT(CAST(telefon AS STRING), 3))` |
| rok z daty | `YEAR(data_urodzenia)` |
| filtr wierszy z tabeli uprawnień | `WHERE miasto IN (SELECT miasto FROM kierownicy_miast WHERE uzytkownik = current_user())` |
| zmiana wiersza w tabeli | `UPDATE t SET kol = 'x' WHERE warunek` |
| zmienna Pythona w SQL | `spark.sql(f"... WHERE miasto = '{MIASTO}'")` |
| wynik SQL w Pythonie | `display(spark.sql("SELECT ..."))` |

---

## Zadanie 4 — Kto odpowiada i kto widzi dane klientów? (9 pkt)

**Czas:** ok. 65 minut
**Środowisko:** Databricks Free Edition (notatnik, compute serverless)
**Oddanie:** notatnik wyeksportowany jako `.ipynb` na Moodle (*File → Export →
IPython Notebook*)

Zadanie ma dwie części. Rób je po kolei i **pokaż mi wynik każdej części, gdy
będzie gotowa** — punktacja zależy od tego, ile zrobisz na zajęciach.

Prezes obiecał audytorowi, że do końca tygodnia dział danych opisze tabelę
klientów w katalogu, odetnie marketing od pełnego eksportu i przygotuje dostęp
dla kierowników miast. Ty zostajesz kierownikiem jednego z miast — na potrzeby
zadania — i sprawdzasz na sobie, czy filtr działa.

### Twoje miasto i dane

Zadanie korzysta z tabel `workspace.freshbox.klienci`, `zamowienia`
i `kierownicy_miast` z demo. Jeśli ich nie masz, wykonaj najpierw sekcje
**Dane** i **Widok dla kierowników: filtr wierszy** z demo (albo cały notatnik
z demo). Pierwsza komórka Twojego notatnika:

```python
NR_ALBUMU = 123456                 # ← wpisz swój numer albumu

MIASTA = ["Warszawa", "Kraków", "Wrocław", "Poznań", "Gdańsk", "Łódź", "Katowice", "Lublin"]
MIASTO = MIASTA[NR_ALBUMU % 8]
print(f"Moje miasto: {MIASTO}")

SCHEMAT = "workspace.freshbox"
display(spark.sql(f"DESCRIBE TABLE {SCHEMAT}.klienci"))
```

Rozwiązania z cudzym miastem nie zaliczam.

### Część 1 — katalog i klasyfikacja (ok. 30 min)

Polityka klasyfikacji FreshBoxa ma cztery poziomy: `publiczne`, `wewnetrzne`,
`poufne`, `wrazliwe` (definicje w tabeli
[Klasyfikacja danych](#klasyfikacja-danych) wyżej).

1. **Opis tabeli `klienci`.** Dodaj komentarz do tabeli (co zawiera, jeden
   wiersz = co, źródło, właściciel biznesowy i steward) i do **każdej z 13
   kolumn** (słownik i pętla jak w demo). Pokaż zapytaniem do
   `information_schema.columns`, że żadna kolumna nie ma pustego `comment`.
2. **Klasyfikacja.** Nadaj **każdej** kolumnie tag `klasyfikacja` z jednym
   z czterech poziomów, a kolumnom z danymi osobowymi dodatkowo tag `pii =
   'tak'`. Tabeli nadaj tagi `wlasciciel`, `steward`, `klasyfikacja`
   i `domena`. Pokaż zapytaniem do `information_schema.column_tags`, ile
   kolumn ma każdy poziom klasyfikacji i ile kolumn ma tag `pii`.
3. **RACI.** W komórce Markdown narysuj macierz RACI dla tabeli `klienci`.
   Kolumny (role): Dyrektor Obsługi Klienta, specjalista CRM (steward), zespół
   platformy danych, Inspektor Ochrony Danych, marketing, kierownicy miast.
   Wiersze (czynności):

    - zmiana definicji kolumny albo dodanie nowej kolumny,
    - zatwierdzenie dostępu dla nowej grupy użytkowników,
    - techniczne nadanie uprawnień w Unity Catalog,
    - codzienna kontrola jakości danych klientów,
    - kopia zapasowa i odtwarzanie tabeli,
    - wysyłka newslettera do klientów ze zgodą.

    W każdym wierszu dokładnie jedno **A**. Pod macierzą jedno zdanie: która
    czynność była najtrudniejsza do przypisania i dlaczego?

### Część 2 — dostęp (ok. 35 min)

1. **Widok dla marketingu.** Utwórz widok `v_klienci_marketing` (z komentarzem)
   z kolumnami `id_klienta`, `imie`, `email`, `plec`, `miasto`,
   `data_rejestracji`. Mają się w nim znaleźć **tylko klienci, do których wolno
   dziś wysłać newsletter**. E-mail ma być zamaskowany (`a***@wp.pl`) dla
   wszystkich poza grupą `marketing_wysylka` — to zespół, który obsługuje system
   do wysyłki. Policz, ilu klientów z Twojego miasta jest w widoku.
2. **Widok dla kierowników.** Zmień wpis w `kierownicy_miast` tak, żebyś był
   kierownikiem **swojego** miasta (`UPDATE`). Utwórz widok
   `v_klienci_kierownik`: klienci z miast przypisanych pytającemu (filtr jak
   w demo) z kolumnami `id_klienta`, `imie`, `nazwisko`, `miasto`,
   `status_konta`, `data_rejestracji` oraz policzonymi z tabeli `zamowienia`: `liczba_zamowien`
   i `ostatnie_zamowienie` (data ostatniego zamówienia). Bez e-maila, telefonu
   i daty urodzenia. Pokaż jednym zapytaniem do widoku: miasto, liczbę klientów
   i sumę `liczba_zamowien`.
3. **Odpowiedź dla audytora.** Nadaj uprawnienia: `SELECT` na
   `v_klienci_marketing` dla grupy `marketing`, na `v_klienci_kierownik` dla
   grupy `kierownicy_miast` (razem z `USE CATALOG` i `USE SCHEMA`). Potem otwórz
   zakładkę **Lineage** widoku `v_klienci_kierownik`. W komórce Markdown
   odpowiedz audytorowi w 3–4 zdaniach: kto widzi **pełne** dane klientów, kto
   tylko ich **część** (jaką), kto za te dane odpowiada i skąd to wiesz.

### Wskazówki

- Demo jest kilka sekcji wyżej — opisy, tagi, `information_schema`, widok
  z maską, tabela uprawnień i widok z filtrem są tam w całości. Zmieniają się
  tabela, kolumny i warunki.
- Część 1, punkt 1: w komentarzu nie może być apostrofu `'`, bo kończy on tekst
  w SQL. Pisz bez niego albo podwój go (`''`).
- Część 1, punkt 1: kolumny bez opisu znajdziesz przez `WHERE table_schema =
  'freshbox' AND table_name = 'klienci' AND comment IS NULL`. Wynik ma być pusty.
- Część 1, punkt 2: klasyfikacja to decyzja, nie rachunek — nie ma jednej
  dobrej odpowiedzi. Zastanów się przy każdej kolumnie: czy pozwala (sama albo
  z innymi) ustalić, kto to jest? Czy jej wyciek zaszkodzi klientowi? Tagi
  kolumn też możesz nadać pętlą po słowniku `{kolumna: poziom}`.
- Część 1, punkt 2: liczba kolumn na poziom — `GROUP BY tag_value` z filtrem
  `tag_name = 'klasyfikacja'`. Suma ma wyjść 13.
- Część 2, punkt 1: „wolno wysłać newsletter” to nie tylko zgoda marketingowa.
  Zajrzyj, jakie wartości ma `status_konta`, i zastanów się, do kogo FreshBox
  **nie może** pisać, nawet jeśli kiedyś wyraził zgodę.
- Część 2, punkt 2: `UPDATE workspace.freshbox.kierownicy_miast SET miasto =
  '...' WHERE uzytkownik = current_user()`. Miasto wstawisz z Pythona przez
  `spark.sql(f"...")`.
- Część 2, punkt 2: liczbę i datę ostatniego zamówienia policz w podzapytaniu
  (`SELECT id_klienta, COUNT(*) AS liczba_zamowien, MAX(CAST(ts_zamowienia AS
  DATE)) AS ostatnie_zamowienie FROM ... GROUP BY id_klienta`) i dołącz je przez
  `LEFT JOIN` — klient bez zamówień też ma być w widoku. Liczba zamówień takiego
  klienta to `COALESCE(liczba_zamowien, 0)`.
- Część 2, punkt 3: w darmowym workspace'ie nie ma grup `marketing`
  i `kierownicy_miast`, więc `GRANT` skończy się błędem w rodzaju
  `PRINCIPAL_DOES_NOT_EXIST`. To w porządku — zostaw polecenia w komórce (np.
  jako komentarze `--` albo w Markdownie) i napisz jednym zdaniem, co musiałby
  zrobić administrator, żeby zadziałały. W odpowiedzi dla audytora możesz
  korzystać z `SHOW GRANTS`, tagów i opisów, które zrobiłeś w części 1.

!!! warning "Plan B: bez Databricksa"

    Jeśli Databricks na zajęciach nie działa (konto nie przyszło, logowanie
    zawodzi), zrób zadanie w Colabie z DuckDB: tabele z plików jak na zajęciach
    1–3, opisy przez `COMMENT ON TABLE` / `COMMENT ON COLUMN`, klasyfikacja jako
    osobna tabela `metadane(tabela, kolumna, klasyfikacja, pii)`, widoki
    z maską jak wyżej, a zamiast `current_user()` zmienna `MIASTO`. W części 2,
    punkt 3 opisz w Markdownie, jak to samo wyglądałoby w Unity Catalog.

!!! tip "Na co patrzę przy ocenie"

    W części 1 — czy każda kolumna ma opis i klasyfikację (sprawdzam
    zapytaniami do `information_schema`), czy klasyfikacja jest
    **uzasadniona** (np. czy `id_klienta` i `data_urodzenia` nie są
    „publiczne”) i czy w RACI w każdym wierszu jest jedno A, a za dane
    klientów nie odpowiada IT. W części 2 — na liczby klientów w obu widokach
    (są deterministyczne, mam je dla każdego miasta) i na to, czy odpowiedź dla
    audytora jest konkretna: grupy, kolumny, wiersze, nazwiska ról, a nie
    „dostęp mają ci, którzy potrzebują”.

### Punktacja (9 pkt)

| Punkty | Za co |
|---|---|
| **9 pkt** | obie części zrobione **na zajęciach** i pokazane prowadzącemu |
| **6 pkt** | jedna z dwóch części zrobiona na zajęciach |
| **3 pkt** | zadanie dokończone po zajęciach i wysłane na Moodle **w terminie** |
| **0 pkt** | brak rozwiązania albo wysłane po terminie |

Termin przesłania na Moodle: **2027-01-09** (dzień przed kolejnymi zajęciami).

!!! danger "Zasada najmniejszych uprawnień dotyczy też punktów"

    Kto zrobi zadanie na zajęciach, dostaje pełny dostęp do 9 punktów. Kto
    w domu — tylko do widoku z 3 punktami. Kto po terminie — `REVOKE ALL`.
