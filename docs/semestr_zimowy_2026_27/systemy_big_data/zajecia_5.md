# Zajęcia 5

## Architektura medalionowa — od surowych plików do raportu

Na zajęciach 4 poznaliśmy Delta Lake: tabele z transakcjami, historią i `MERGE`.
Każdą tabelę tworzyliśmy jednak ręcznie, z danych, które już leżały w katalogu
`samples` — czystych, kompletnych i bez niespodzianek. W prawdziwej firmie dane
przychodzą codziennie, w plikach wrzucanych przez inne systemy, a część z nich jest
po prostu zła: brakuje klienta, kwota jest ujemna, data jest w innym formacie, a ten
sam rekord przyszedł dwa razy. Dziś zbudujemy **pipeline** — ciąg kroków, który
zamienia takie pliki w tabelę gotową do raportu. Ułożymy go tak, żeby dało się go
uruchamiać co dzień, bez liczenia wszystkiego od nowa i bez wpuszczania śmieci do
raportów.

Po dzisiejszych zajęciach będziesz w stanie:

- opisać warstwy **Bronze**, **Silver** i **Gold** i powiedzieć, co trafia do
  każdej z nich,
- wyjaśnić różnicę między przetwarzaniem pełnym a **inkrementalnym** i powiedzieć,
  dlaczego pipeline musi być **idempotentny**,
- wczytywać z wolumenu tylko nowe pliki za pomocą **Auto Loadera** (checkpoint,
  `availableNow`),
- dopisywać do tabeli tylko nowe rekordy (`MERGE`) i usuwać duplikaty,
- zapisać reguły jakości danych i odkładać złe rekordy do **kwarantanny**,
- opisać, jak to samo robią **Lakeflow Declarative Pipelines** (*expectations*)
  i jak uruchamiać pipeline według harmonogramu (**Jobs**).

!!! tip "Przykłady z zajęć w Databricksie"

    Cały kod z demo jest też w gotowym notatniku. Databricks nie ma przycisku
    „Open in…” takiego jak Colab, ale import notatnika zajmuje kilka sekund:

    1. W lewym menu **Workspace** → **Home** (Twój folder).
    2. Prawy przycisk na folderze albo menu **⋮** w prawym górnym rogu →
       **Import**.
    3. Wybierz **URL** i wklej adres:

        ```text
        https://raw.githubusercontent.com/kubzal/wsb-merito/main/notebooks/semestr_zimowy_2026_27/systemy_big_data/zajecia_5.ipynb
        ```

    4. **Import**, otwórz notatnik i **Connect → Serverless**.

    Notatnik możesz też
    [obejrzeć na GitHubie](https://github.com/kubzal/wsb-merito/blob/main/notebooks/semestr_zimowy_2026_27/systemy_big_data/zajecia_5.ipynb),
    pobrać (*Download raw file*) i przeciągnąć do okna importu (opcja **File**).

---

## Plan na dziś

| Blok | Czas |
|---|---|
| Architektura medalionowa | 8 min |
| Przetwarzanie inkrementalne i Auto Loader | 8 min |
| Jakość danych i kwarantanna | 6 min |
| Pipeline deklaratywny i orkiestracja | 6 min |
| Demo: paragony w trzech warstwach | 12 min |
| **Zadanie 5** | **45 min** |

---

## Architektura medalionowa

### ETL czy ELT

Na zajęciach 4 przy hurtowni danych padł skrót **ETL** — *extract, transform,
load*. Dane wyciąga się ze źródła, przekształca **po drodze** i ładuje do hurtowni
od razu w docelowej postaci. Surowe dane nigdzie nie zostają. Jeśli
w transformacji był błąd, a źródło już ich nie ma (system kasowy trzyma pliki
tydzień), to po prostu przepadły.

W jeziorze danych i w lakehousie kolejność jest odwrócona: **ELT**. Najpierw
ładujesz surowe dane tak, jak przyszły — tanio, bo to magazyn obiektowy —
a przekształcasz je dopiero na miejscu, Sparkiem albo SQL-em. Surowa kopia zostaje
i z niej można przeliczyć wszystko od nowa.

Skoro jednak przekształcamy na miejscu, w jednym lakehousie leżą obok siebie dane
surowe, wyczyszczone i gotowe raporty. Trzeba je jakoś rozdzielić, inaczej szybko
wrócimy do bagna danych z zajęć 4.

### Trzy warstwy

**Architektura medalionowa** (*medallion architecture*) to konwencja
spopularyzowana przez Databricks. Dane przechodzą przez trzy warstwy, nazwane jak
medale — od brązu do złota. Im wyżej, tym są czystsze i bliższe pytaniom
biznesowym.

```mermaid
flowchart LR
    SRC["Źródła<br/>pliki JSON, CSV,<br/>bazy, API"] --> B[("<b>Bronze</b><br/>surowe,<br/>jak przyszły")]
    B --> S[("<b>Silver</b><br/>z typami,<br/>bez duplikatów,<br/>po kontroli jakości")]
    B -.-> Q[("<b>Kwarantanna</b><br/>złe rekordy")]
    S --> G[("<b>Gold</b><br/>agregaty<br/>pod raporty")]
    G --> BI["Raporty BI"]
    S --> ML["Data science, ML"]
```

| | Bronze | Silver | Gold |
|---|---|---|---|
| Co zawiera | dane dokładnie tak, jak przyszły, + metadane (plik, czas załadowania) | te same fakty, ale wyczyszczone | agregaty i tabele pod konkretne pytania |
| Typy kolumn | często same teksty | właściwe: `DATE`, `DECIMAL`, `BIGINT` | właściwe |
| Duplikaty i błędy | są — i mają być | usunięte albo odłożone do kwarantanny | nie ma |
| Jak się zapisuje | tylko dopisywanie (*append*) | `MERGE` | zwykle przeliczana od nowa |
| Kto korzysta | inżynierowie danych | analitycy, data scientists | raporty, dashboardy, zarząd |
| Przykład z demo | `brz_paragony` | `slv_paragony` | `gld_sprzedaz_dzienna` |

### Dlaczego bronze trzyma wszystko

Najważniejsza zasada brzmi: **w bronze niczego nie poprawiasz i niczego nie
usuwasz**, nawet duplikatów i ewidentnych śmieci. Wygląda to na marnotrawstwo, ale:

- **błąd w logice silver da się naprawić** — poprawiasz kod i przeliczasz silver
  od nowa z bronze. Gdyby bronze był już „czyszczony”, rekordy wyrzucone przez błąd
  przepadłyby razem z nim,
- **źródło zapomina** — system kasowy trzyma pliki tydzień, a API zwraca tylko
  ostatnie 30 dni. Bronze bywa jedynym miejscem, gdzie te dane jeszcze są,
- **audyt** — na pytanie „skąd w raporcie ta liczba?” odpowiadasz, schodząc
  warstwa po warstwie aż do konkretnego pliku.

Składowanie w magazynie obiektowym jest tanie, a pomyłki w transformacjach
zdarzają się zawsze. Ten rachunek wychodzi na korzyść bronze.

!!! note "Medalion to konwencja, nie technologia"

    Nie ma polecenia `CREATE BRONZE TABLE`. Wszystkie trzy warstwy to zwykłe tabele
    Delta, a podział istnieje w nazwach i w głowach zespołu. Często każda warstwa ma
    osobny schemat (`bronze.paragony`, `silver.paragony`, `gold.sprzedaz_dzienna`)
    i osobne uprawnienia — analityk widzi tylko silver i gold. My pracujemy w jednym
    schemacie, więc warstwy rozróżniamy przedrostkami `brz_`, `slv_` i `gld_`. Bywa
    też więcej warstw, na przykład osobna pod modele ML. Liczba medali nie jest
    święta — ważna jest kolejność.

---

## Przetwarzanie inkrementalne

### Pełne czy przyrostowe

Dane przychodzą codziennie. Pipeline można uruchamiać na dwa sposoby:

- **pełne przetwarzanie** (*full refresh*) — co dzień przeliczasz wszystko od
  początku: wszystkie pliki z pięciu lat, żeby dołożyć jeden dzień,
- **przetwarzanie inkrementalne** (*incremental*) — przetwarzasz tylko to, co
  przyszło od ostatniego uruchomienia.

| | Pełne | Inkrementalne |
|---|---|---|
| Co czyta przy każdym uruchomieniu | wszystko | tylko nowe dane |
| Czas i koszt | rosną z każdym dniem | mniej więcej stałe |
| Trudność | proste | trzeba pamiętać, co już przetworzone |
| Kiedy | małe tabele, gold, naprawa po błędzie | duże i rosnące tabele: bronze, silver |

Po roku pełne przetwarzanie czyta 365 razy więcej danych niż inkrementalne.
A w chmurze płaci się za każdy przeczytany bajt i każdą minutę pracy klastra —
do kosztów wrócimy na zajęciach 7, przy BigQuery.

### Idempotentność

Joby padają: kończy się limit, zrywa się sieć, ktoś restartuje klaster.
Standardowa reakcja to **uruchomić jeszcze raz**. Dlatego pipeline musi być
**idempotentny** — uruchomiony dwa razy na tych samych danych daje ten sam wynik
co uruchomiony raz.

| Operacja | Idempotentna? | Dlaczego |
|---|---|---|
| `df.write.mode("append")` | **nie** | drugie uruchomienie dopisze te same wiersze drugi raz |
| `df.write.mode("overwrite")` | tak | drugie uruchomienie nadpisze tabelę tym samym |
| `MERGE … WHEN NOT MATCHED THEN INSERT` | tak | wiersze, które już są, zostaną dopasowane i pominięte |
| Auto Loader z checkpointem | tak | pliki już przeczytane są pomijane |

Zwykłe `append` to najczęstsze źródło podwójnych przychodów w raportach.

### Skąd wiadomo, co jest nowe

Są dwa popularne sposoby:

1. **Znacznik w danych** (*high-water mark*) — zapamiętujesz największą datę albo
   największe `id`, które już przetworzyłeś, i następnym razem bierzesz
   `WHERE data > ostatnia`. To proste, ale gubi rekordy, które przyszły
   z opóźnieniem i mają datę „z przeszłości”.
2. **Lista przetworzonych plików** — zapamiętujesz, które pliki już przeczytałeś,
   i następnym razem czytasz tylko te, których na liście nie ma. Działa niezależnie
   od tego, co jest w środku plików.

Drugi sposób to dokładnie to, co robi Auto Loader.

### Auto Loader

**Auto Loader** to źródło danych Databricksa (`cloudFiles`), które pilnuje katalogu
w chmurze albo w wolumenie i wczytuje tylko pliki, których jeszcze nie widziało.
Listę przeczytanych plików trzyma w **checkpoincie** — katalogu, który sam
wskazujesz.

```python
(spark.readStream.format("cloudFiles")                    # Auto Loader
    .option("cloudFiles.format", "json")                  # format plików
    .option("cloudFiles.schemaLocation", CHECKPOINT)      # gdzie zapamiętać wykryty schemat
    .load("/Volumes/workspace/zajecia5/demo/paragony")    # pilnowany katalog
    .writeStream
    .option("checkpointLocation", CHECKPOINT)             # gdzie zapamiętać przeczytane pliki
    .trigger(availableNow=True)                           # przeczytaj, co nowe, i zakończ
    .toTable("workspace.zajecia5.brz_paragony"))
```

Słowa `readStream` i `writeStream` zdradzają, że pod spodem jest **strumień**
(Structured Streaming — temat zajęć 6). Opcja `trigger(availableNow=True)`
zamienia go jednak w zwykłe zadanie wsadowe: przeczytaj wszystkie nowe pliki,
dopisz je do tabeli i **zakończ**. Uruchomione jutro przeczyta tylko pliki, które
przyszły w nocy. Na Free Edition (compute serverless) to zresztą jedyny dostępny
tryb strumienia.

Co jeszcze Auto Loader robi za Ciebie:

- **wykrywa schemat** z pierwszych plików i zapisuje go w `schemaLocation`. Dla JSON
  i CSV domyślnie wczytuje wszystkie kolumny jako **tekst** (`STRING`). I dobrze —
  bronze ma przyjąć wszystko, a typy nadasz w silver,
- dokłada kolumnę **`_rescued_data`**. Trafiają do niej wartości, które nie pasują
  do schematu (np. nowe pole w JSON-ie). Nic nie ginie po cichu,
- udostępnia ukrytą kolumnę **`_metadata`** z informacjami o pliku źródłowym
  (`_metadata.file_name`, `_metadata.file_modification_time`). Warto zapisać ją
  w bronze, żeby wiedzieć, skąd przyszedł każdy wiersz.

!!! danger "Checkpoint i tabela idą w parze"

    Checkpoint pamięta, które pliki **są już w tabeli**. Jeśli usuniesz tabelę,
    a zostawisz checkpoint, Auto Loader uzna, że wszystko już wczytał, i tabela
    zostanie pusta. Jeśli usuniesz checkpoint, a zostawisz tabelę, wczyta wszystko
    jeszcze raz i masz duplikaty. Zaczynasz od nowa? Usuń **oba**. Każda tabela
    zasilana strumieniem ma też **własny** checkpoint — nie podpinaj dwóch tabel
    pod ten sam katalog.

!!! info "A bez strumienia? `COPY INTO`"

    To samo w czystym SQL-u robi polecenie `COPY INTO`. Ono też pamięta wczytane
    pliki i też jest idempotentne. Tabela musi istnieć, ale może być pusta, nawet
    bez kolumn:

    ```sql
    CREATE TABLE IF NOT EXISTS workspace.zajecia5.brz_paragony;

    COPY INTO workspace.zajecia5.brz_paragony
    FROM '/Volumes/workspace/zajecia5/demo/paragony'
    FILEFORMAT = JSON
    FORMAT_OPTIONS ('mergeSchema' = 'true')
    COPY_OPTIONS ('mergeSchema' = 'true')
    ```

    Databricks zaleca jednak Auto Loader, bo lepiej radzi sobie z milionami plików
    i ze zmianami schematu.

---

## Jakość danych i kwarantanna

### Co może być nie tak

Dane z systemów źródłowych psują się na kilka typowych sposobów:

| Problem | Przykład |
|---|---|
| brakująca wartość | paragon bez nazwy produktu |
| wartość spoza zakresu | ilość `-1`, ujemna kwota, data z 2099 roku |
| zły format | data `03.12.2026` zamiast `2026-12-03`, kwota `"12,50 zł"` |
| duplikat | kasa nie dostała potwierdzenia i wysłała paragon drugi raz |
| osierocony klucz | zamówienie klienta, którego nie ma w kartotece |
| zmiana schematu | system dostał aktualizację i pole `cena` nazywa się teraz `cena_brutto` |

Duplikaty usuwa się w silver przy okazji (`dropDuplicates` + `MERGE`). Na zmianę
schematu są `_rescued_data` i ewolucja schematu z zajęć 4. Na całą resztę
potrzebne są **reguły jakości**.

### Reguły

Reguła (*expectation*, *data quality check*) to warunek, który spełnia **każdy
poprawny rekord**. Zapisuje się ją zwykłym wyrażeniem SQL:

```python
REGULY = {
    "produkt_podany": "produkt IS NOT NULL",
    "ilosc_dodatnia": "ilosc > 0",
    "czas_poprawny":  "czas IS NOT NULL",
}
```

Zostaje decyzja, co zrobić z rekordem, który łamie regułę:

| Reakcja | Co się dzieje | Kiedy |
|---|---|---|
| **ostrzeż** (*warn*) | rekord przechodzi, naruszenie jest liczone | reguła „miękka”, np. brak e-maila |
| **odrzuć** (*drop*) | rekord nie trafia do tabeli | rekord jest bezużyteczny i nikt nie będzie go poprawiał |
| **zatrzymaj** (*fail*) | cały pipeline staje z błędem | coś zepsuło się systemowo, np. wszystkie kwoty są `NULL` |
| **kwarantanna** | rekord trafia do osobnej tabeli, z powodem odrzucenia | rekord da się poprawić albo trzeba go wyjaśnić |

### Kwarantanna

Odrzucanie jest wygodne, ale niebezpieczne: z raportu po cichu znika sprzedaż
i nikt się o tym nie dowie. **Kwarantanna** to kompromis. Zły rekord nie psuje
silver ani gold, ale też nie znika — ląduje w osobnej tabeli z kolumną `powod`.
Ktoś może go przejrzeć, wyjaśnić z działem, który go wysłał, a po poprawce wpuścić
do silver. Kwarantanna jest też **miernikiem**: jeśli wczoraj trafiło do niej
5 rekordów, a dziś 5000, to w źródle coś się zepsuło.

Podstawowa kontrola po każdym uruchomieniu:

```text
unikalne rekordy w bronze  =  silver  +  kwarantanna
```

Jeśli to się nie zgadza, rekordy giną gdzieś po drodze.

!!! warning "Pułapka: `NULL` w regule"

    Reguła `ilosc > 0` dla rekordu bez ilości (`NULL`) daje **`NULL`**, a nie
    `false`. Taki rekord nie przejdzie ani przez `filter("ilosc > 0")`, ani przez
    `filter("NOT (ilosc > 0)")` — **zniknie z obu tabel**, a kontrola z ramki wyżej
    się nie zgodzi. Bezpieczny zapis to `coalesce(ilosc > 0, false)`: brak wartości
    liczy się jak złamanie reguły.

---

## Pipeline deklaratywny i orkiestracja

### Lakeflow Declarative Pipelines

Wszystko, co dziś zrobimy w notatniku ręcznie — checkpointy, `MERGE`, kolejność
kroków, liczniki złych rekordów — Databricks potrafi zrobić sam. W **Lakeflow
Declarative Pipelines** (dawniej *Delta Live Tables*, DLT) **deklarujesz**, jakie
tabele mają istnieć i z jakiego zapytania powstają. Platforma sama ustala kolejność
kroków, pamięta, co już przetworzyła, i liczy naruszenia reguł. Ten sam pipeline co
w demo wygląda tak:

```sql
-- Bronze: Auto Loader w wersji SQL (STREAM + read_files)
CREATE OR REFRESH STREAMING TABLE brz_paragony
AS SELECT *, _metadata.file_name AS _plik
FROM STREAM read_files('/Volumes/workspace/zajecia5/demo/paragony', format => 'json');

-- Silver: reguły jakości jako CONSTRAINT … EXPECT
CREATE OR REFRESH STREAMING TABLE slv_paragony (
  CONSTRAINT produkt_podany EXPECT (produkt IS NOT NULL) ON VIOLATION DROP ROW,
  CONSTRAINT ilosc_dodatnia EXPECT (ilosc > 0)           ON VIOLATION DROP ROW,
  CONSTRAINT czas_poprawny  EXPECT (czas IS NOT NULL)    -- bez ON VIOLATION: tylko licz
)
AS SELECT CAST(id AS INT) AS id, try_cast(czas AS TIMESTAMP) AS czas, produkt,
          CAST(ilosc AS INT) AS ilosc, CAST(cena AS DECIMAL(8, 2)) AS cena
FROM STREAM brz_paragony;

-- Gold: widok zmaterializowany, platforma sama decyduje, jak go odświeżyć
CREATE OR REFRESH MATERIALIZED VIEW gld_sprzedaz_dzienna
AS SELECT DATE(czas) AS dzien, COUNT(*) AS pozycji, SUM(ilosc * cena) AS przychod
FROM slv_paragony
GROUP BY DATE(czas);
```

- **`STREAMING TABLE`** — tabela zasilana przyrostowo, jak nasz bronze z Auto
  Loaderem. Każde odświeżenie przetwarza tylko nowe dane.
- **`MATERIALIZED VIEW`** — wynik zapytania zapisany jak tabela i odświeżany przez
  platformę, jak nasz gold.
- **`EXPECT`** — reguła jakości. `ON VIOLATION DROP ROW` odrzuca rekord,
  `ON VIOLATION FAIL UPDATE` zatrzymuje pipeline, a bez tej klauzuli rekord
  przechodzi i jest tylko liczony. Wbudowanej kwarantanny nie ma — robi się ją
  drugą tabelą z odwróconymi warunkami.

Ten sam silver w Pythonie (moduł `pyspark.pipelines`, w starszych przykładach
`import dlt`):

```python
from pyspark import pipelines as dp

@dp.table
@dp.expect_or_drop("produkt_podany", "produkt IS NOT NULL")
@dp.expect_or_drop("ilosc_dodatnia", "ilosc > 0")
@dp.expect("czas_poprawny", "czas IS NOT NULL")
def slv_paragony():
    return spark.readStream.table("brz_paragony").selectExpr(
        "CAST(id AS INT) AS id", "try_cast(czas AS TIMESTAMP) AS czas", "produkt",
        "CAST(ilosc AS INT) AS ilosc", "CAST(cena AS DECIMAL(8, 2)) AS cena")
```

Takiego kodu nie uruchamia się w zwykłym notatniku. Tworzysz pipeline: **Jobs &
Pipelines** → **Create** → **ETL pipeline**, wklejasz kod i klikasz **Run
pipeline**. Databricks narysuje graf tabel i przy każdej regule pokaże, ile
rekordów ją spełniło, a ile nie. Na Free Edition pipeline'y są dostępne, z limitem
jednocześnie działających. W zadaniu ich nie ma — spróbuj w domu.

!!! info "Deklaratywnie, czyli jak?"

    Mówisz, **co** ma powstać, a nie **jak** to policzyć — tak jak w SQL-u. To ten
    sam pomysł co lazy evaluation i DAG w Sparku z zajęć 2, tylko na poziomie
    całych tabel. W 2025 roku Databricks przekazał ten mechanizm do projektu Apache
    Spark (*Spark Declarative Pipelines*), stąd moduł `pyspark.pipelines`.
    Zwróć uwagę, że w przykładzie nie ma deduplikacji. Usuwanie duplikatów ze
    strumienia wymaga watermarków, a to temat zajęć 6.

### Orkiestracja: Jobs

Pipeline trzeba jeszcze **uruchamiać** — co noc, co godzinę albo wtedy, gdy
przyjdzie nowy plik. Od tego jest **orkiestrator**. W Databricksie są to **Jobs**
(*Lakeflow Jobs*). Job składa się z **zadań** (*tasks*) — notatnika, pipeline'u,
zapytania SQL, skryptu — połączonych zależnościami:

```mermaid
flowchart LR
    T["Wyzwalacz<br/>codziennie o 2:00<br/>albo nowy plik"] --> B["Zadanie 1<br/>bronze"]
    B --> S["Zadanie 2<br/>silver + kwarantanna"]
    S --> G1["Zadanie 3a<br/>gold: sprzedaż dzienna"]
    S --> G2["Zadanie 3b<br/>gold: produkty"]
    G1 --> R["Zadanie 4<br/>odśwież dashboard"]
    G2 --> R
```

| Co ustawiasz | Przykład |
|---|---|
| **Wyzwalacz** (*trigger*) | harmonogram („codziennie o 2:00”), **pojawienie się pliku** w wolumenie (*file arrival*), ręcznie |
| **Zależności** | zadanie 2 startuje, gdy zadanie 1 skończy się sukcesem — znowu DAG |
| **Ponowienia** (*retries*) | po błędzie spróbuj jeszcze raz, np. 3 razy co 5 minut. Tu przydaje się idempotentność |
| **Powiadomienia** | e-mail, gdy job się wysypie |
| **Parametry** | ten sam notatnik dla różnych dat albo krajów |

Job tworzysz tak: **Jobs & Pipelines** → **Create** → **Job**, dodajesz zadanie
typu *Notebook* i wybierasz swój notatnik, a w panelu **Schedules & Triggers**
ustawiasz wyzwalacz.

Poza Databricksem standardem jest **Apache Airflow** — orkiestrator open source,
w którym DAG zadań pisze się w Pythonie. Pojęcia są te same: zadania, zależności,
harmonogram, ponowienia. Airflow potrafi uruchamiać joby Databricksa, zapytania
BigQuery i wszystko, co ma API, więc często stoi „nad” kilkoma platformami naraz.

!!! warning "Free Edition i harmonogramy"

    Job uruchamiany co 5 minut szybko wyczerpie dzienny limit obliczeń Free Edition
    — a wtedy workspace staje do końca dnia. Jeśli testujesz harmonogram, po teście
    go wstrzymaj (**Pause**) albo usuń.

---

## Demo: paragony w trzech warstwach

Sklep z cennikiem z zajęć 4 dorobił się kas. Każda kasa wieczorem wrzuca do
wolumenu plik JSON z paragonami z całego dnia. Zbudujemy pipeline bronze → silver
(z kwarantanną) → gold, a potem przyjdzie kolejny dzień i sprawdzimy, czy pipeline
przetworzy tylko nowe dane. Pracujemy w schemacie `workspace.zajecia5`, a pliki
trafiają do wolumenu `workspace.zajecia5.demo`.

### Przygotowanie

```python
import json, os
from pyspark.sql import functions as F
from delta.tables import DeltaTable

spark.sql("CREATE SCHEMA IF NOT EXISTS workspace.zajecia5")
spark.sql("CREATE VOLUME IF NOT EXISTS workspace.zajecia5.demo")

WEJSCIE     = "/Volumes/workspace/zajecia5/demo/paragony"       # tu kasy wrzucają pliki
CHECKPOINTY = "/Volumes/workspace/zajecia5/demo/_checkpointy"   # tu Auto Loader notuje, co już przeczytał
```

Żeby demo dało się powtórzyć od zera, usuwamy tabele, pliki i checkpointy
z poprzedniego uruchomienia:

```python
for t in ["brz_paragony", "slv_paragony", "kwarantanna_paragony", "gld_sprzedaz_dzienna"]:
    spark.sql(f"DROP TABLE IF EXISTS workspace.zajecia5.{t}")
dbutils.fs.rm(WEJSCIE, True)
dbutils.fs.rm(CHECKPOINTY, True)
```

### Kasy wysyłają pliki

Wolumen to zwykły katalog, więc pliki zapisujemy w nim zwykłym `open()`
z Pythona:

```python
def kasa_wysyla(dzien, paragony):
    """Udaje system kasowy: zapisuje do wolumenu plik JSON z paragonami z jednego dnia."""
    os.makedirs(WEJSCIE, exist_ok=True)
    with open(f"{WEJSCIE}/paragony_{dzien}.json", "w") as f:
        f.write("\n".join(json.dumps(p, ensure_ascii=False) for p in paragony))

kasa_wysyla("2026-12-01", [
    {"id": 1, "czas": "2026-12-01 08:05:12", "produkt": "Kawa ziarnista 1 kg", "ilosc": 1, "cena": 87.99},
    {"id": 2, "czas": "2026-12-01 09:41:57", "produkt": "Herbata zielona",     "ilosc": 2, "cena": 19.90},
    {"id": 3, "czas": "2026-12-01 11:20:03", "produkt": "Kakao",               "ilosc": 1, "cena": 15.49},
    {"id": 4, "czas": "2026-12-01 16:47:30", "produkt": "Yerba mate",          "ilosc": 3, "cena": 29.90},
])
kasa_wysyla("2026-12-02", [
    {"id": 5, "czas": "2026-12-02 08:30:00", "produkt": "Kawa ziarnista 1 kg", "ilosc": 2,  "cena": 87.99},
    {"id": 6, "czas": "2026-12-02 10:02:44", "produkt": "Czekolada gorzka",    "ilosc": -1, "cena": 7.99},
    {"id": 7, "czas": "2026-12-02 12:15:09", "produkt": None,                  "ilosc": 1,  "cena": 49.00},
    {"id": 8, "czas": "2026-12-02 17:59:59", "produkt": "Matcha",              "ilosc": 1,  "cena": 49.00},
])
```

Tak wygląda plik z drugiego dnia — jeden paragon w wierszu (format *JSON Lines*):

```python
print(open(f"{WEJSCIE}/paragony_2026-12-02.json").read())
```

```text
{"id": 5, "czas": "2026-12-02 08:30:00", "produkt": "Kawa ziarnista 1 kg", "ilosc": 2, "cena": 87.99}
{"id": 6, "czas": "2026-12-02 10:02:44", "produkt": "Czekolada gorzka", "ilosc": -1, "cena": 7.99}
{"id": 7, "czas": "2026-12-02 12:15:09", "produkt": null, "ilosc": 1, "cena": 49.0}
{"id": 8, "czas": "2026-12-02 17:59:59", "produkt": "Matcha", "ilosc": 1, "cena": 49.0}
```

Widzisz już problemy? Paragon 6 ma ujemną ilość, a paragon 7 nie ma produktu.

### Bronze — Auto Loader

Wczytywanie zamykamy w funkcji, bo będziemy je powtarzać. Oprócz danych zapisujemy
nazwę pliku i czas załadowania:

```python
def laduj_bronze():
    (spark.readStream.format("cloudFiles")                          # Auto Loader
        .option("cloudFiles.format", "json")
        .option("cloudFiles.schemaLocation", f"{CHECKPOINTY}/brz_paragony")
        .load(WEJSCIE)
        .select("*",
                F.col("_metadata.file_name").alias("_plik"),          # z którego pliku
                F.current_timestamp().alias("_zaladowano"))           # kiedy wczytany
        .writeStream
        .option("checkpointLocation", f"{CHECKPOINTY}/brz_paragony")
        .trigger(availableNow=True)                                   # przeczytaj nowe i zakończ
        .toTable("workspace.zajecia5.brz_paragony")
        .awaitTermination())                                          # poczekaj, aż skończy

laduj_bronze()
display(spark.table("workspace.zajecia5.brz_paragony"))
```

```text
+-----+-------------------+---+-----+-------------------+-------------+------------------------+-------------------+
| cena|               czas| id|ilosc|            produkt|_rescued_data|                   _plik|        _zaladowano|
+-----+-------------------+---+-----+-------------------+-------------+------------------------+-------------------+
|87.99|2026-12-01 08:05:12|  1|    1|Kawa ziarnista 1 kg|         NULL|paragony_2026-12-01.json|2026-12-05 15:52:07|
| 19.9|2026-12-01 09:41:57|  2|    2|    Herbata zielona|         NULL|paragony_2026-12-01.json|2026-12-05 15:52:07|
|15.49|2026-12-01 11:20:03|  3|    1|              Kakao|         NULL|paragony_2026-12-01.json|2026-12-05 15:52:07|
| 29.9|2026-12-01 16:47:30|  4|    3|         Yerba mate|         NULL|paragony_2026-12-01.json|2026-12-05 15:52:07|
|87.99|2026-12-02 08:30:00|  5|    2|Kawa ziarnista 1 kg|         NULL|paragony_2026-12-02.json|2026-12-05 15:52:07|
| 7.99|2026-12-02 10:02:44|  6|   -1|   Czekolada gorzka|         NULL|paragony_2026-12-02.json|2026-12-05 15:52:07|
| 49.0|2026-12-02 12:15:09|  7|    1|               NULL|         NULL|paragony_2026-12-02.json|2026-12-05 15:52:07|
| 49.0|2026-12-02 17:59:59|  8|    1|             Matcha|         NULL|paragony_2026-12-02.json|2026-12-05 15:52:07|
+-----+-------------------+---+-----+-------------------+-------------+------------------------+-------------------+
```

```python
spark.table("workspace.zajecia5.brz_paragony").printSchema()
```

```text
root
 |-- cena: string (nullable = true)
 |-- czas: string (nullable = true)
 |-- id: string (nullable = true)
 |-- ilosc: string (nullable = true)
 |-- produkt: string (nullable = true)
 |-- _rescued_data: string (nullable = true)
 |-- _plik: string (nullable = true)
 |-- _zaladowano: timestamp (nullable = true)
```

Wszystkie kolumny z danymi są tekstowe i ułożone alfabetycznie — tak Auto Loader
wykrywa schemat JSON-a. Bronze przyjął wszystko, łącznie z ujemną ilością
i brakującym produktem. Tak ma być.

### Drugie uruchomienie — nic nowego

Co się stanie, jeśli uruchomimy wczytywanie jeszcze raz, choć nie przyszedł żaden
nowy plik?

```python
laduj_bronze()

display(spark.sql("""
    SELECT _plik, COUNT(*) AS wierszy
    FROM workspace.zajecia5.brz_paragony
    GROUP BY _plik ORDER BY _plik
"""))
```

```text
+------------------------+-------+
|                   _plik|wierszy|
+------------------------+-------+
|paragony_2026-12-01.json|      4|
|paragony_2026-12-02.json|      4|
+------------------------+-------+
```

Wciąż 8 wierszy, a nie 16. W `DESCRIBE HISTORY` bronze nie przybyła też żadna
wersja — nie było nowych plików, więc nie było czego zapisywać. Tak wygląda
idempotentność w praktyce: wczytywanie możesz uruchamiać bez obaw.

### Silver — typy, duplikaty i reguły

Najpierw reguły. Ze słownika budujemy jedno wyrażenie `CASE`, które dla każdego
rekordu zwraca nazwę **pierwszej** złamanej reguły albo `NULL`, gdy rekord jest
poprawny. `coalesce(…, false)` chroni przed pułapką z `NULL`:

```python
REGULY = {                              # nazwa reguły → warunek, który spełnia poprawny rekord
    "produkt_podany": "produkt IS NOT NULL",
    "ilosc_dodatnia": "ilosc > 0",
    "czas_poprawny":  "czas IS NOT NULL",
}
POWOD = "CASE " + " ".join(f"WHEN NOT coalesce({w}, false) THEN '{n}'"
                           for n, w in REGULY.items()) + " END"
print(POWOD)
```

```text
CASE WHEN NOT coalesce(produkt IS NOT NULL, false) THEN 'produkt_podany' WHEN NOT coalesce(ilosc > 0, false) THEN 'ilosc_dodatnia' WHEN NOT coalesce(czas IS NOT NULL, false) THEN 'czas_poprawny' END
```

Do silver i do kwarantanny dopisujemy przez `MERGE`, tylko rekordy, których
jeszcze nie ma. Przy pierwszym uruchomieniu tabeli nie ma, więc najpierw tworzymy
pustą tabelę o tym samym schemacie:

```python
def dopisz_nowe(df, tabela):
    """MERGE: dopisuje do tabeli tylko rekordy, których id jeszcze w niej nie ma."""
    if not spark.catalog.tableExists(tabela):
        df.limit(0).write.saveAsTable(tabela)             # pusta tabela o właściwym schemacie
    (DeltaTable.forName(spark, tabela).alias("t")
        .merge(df.alias("s"), "t.id = s.id")
        .whenNotMatchedInsertAll()
        .execute())
```

Teraz sam krok silver: typy, usunięcie duplikatów, reguły i podział na dwie
tabele:

```python
def przetworz_silver():
    rekordy = (spark.table("workspace.zajecia5.brz_paragony")
        .select(F.col("id").cast("int").alias("id"),
                F.expr("try_cast(czas AS TIMESTAMP)").alias("czas"),
                "produkt",
                F.col("ilosc").cast("int").alias("ilosc"),
                F.col("cena").cast("decimal(8,2)").alias("cena"),
                "_plik")
        .dropDuplicates(["id"])
        .withColumn("powod", F.expr(POWOD)))
    dopisz_nowe(rekordy.filter("powod IS NULL").drop("powod"), "workspace.zajecia5.slv_paragony")
    dopisz_nowe(rekordy.filter("powod IS NOT NULL"), "workspace.zajecia5.kwarantanna_paragony")

przetworz_silver()
display(spark.table("workspace.zajecia5.slv_paragony").orderBy("id"))
display(spark.table("workspace.zajecia5.kwarantanna_paragony").orderBy("id"))
```

```text
+---+-------------------+-------------------+-----+-----+------------------------+
| id|               czas|            produkt|ilosc| cena|                   _plik|
+---+-------------------+-------------------+-----+-----+------------------------+
|  1|2026-12-01 08:05:12|Kawa ziarnista 1 kg|    1|87.99|paragony_2026-12-01.json|
|  2|2026-12-01 09:41:57|    Herbata zielona|    2|19.90|paragony_2026-12-01.json|
|  3|2026-12-01 11:20:03|              Kakao|    1|15.49|paragony_2026-12-01.json|
|  4|2026-12-01 16:47:30|         Yerba mate|    3|29.90|paragony_2026-12-01.json|
|  5|2026-12-02 08:30:00|Kawa ziarnista 1 kg|    2|87.99|paragony_2026-12-02.json|
|  8|2026-12-02 17:59:59|             Matcha|    1|49.00|paragony_2026-12-02.json|
+---+-------------------+-------------------+-----+-----+------------------------+

+---+-------------------+----------------+-----+-----+------------------------+--------------+
| id|               czas|         produkt|ilosc| cena|                   _plik|         powod|
+---+-------------------+----------------+-----+-----+------------------------+--------------+
|  6|2026-12-02 10:02:44|Czekolada gorzka|   -1| 7.99|paragony_2026-12-02.json|ilosc_dodatnia|
|  7|2026-12-02 12:15:09|            NULL|    1|49.00|paragony_2026-12-02.json|produkt_podany|
+---+-------------------+----------------+-----+-----+------------------------+--------------+
```

Dlaczego `try_cast`, a nie zwykłe `cast`? Na compute serverless działa **tryb
ANSI**: `CAST('03.12.2026 09:10' AS TIMESTAMP)` nie zwraca `NULL`, tylko przerywa
całe zapytanie błędem `[CAST_INVALID_INPUT]`. Jeden zły rekord zatrzymałby cały
pipeline. `try_cast` zwraca `NULL`, a ten wyłapie reguła `czas_poprawny`.

!!! note "Który duplikat zostaje?"

    `dropDuplicates(["id"])` zostawia **dowolny** z powtórzonych wierszy. U nas
    duplikaty są identyczne, więc to bez znaczenia. Gdyby drugi wiersz był
    **poprawką** (np. zmienioną ceną), trzeba by zostawić najnowszy — funkcją
    okienkową `row_number()` po `_zaladowano` z zajęć 3 — i w `MERGE` dodać
    `WHEN MATCHED THEN UPDATE`.

### Gold — sprzedaż dzienna

Gold jest mały, więc przeliczamy go za każdym razem od nowa. `CREATE OR REPLACE`
to jedna transakcja — raport nigdy nie zobaczy tabeli „w połowie”:

```python
def przelicz_gold():
    spark.sql("""
        CREATE OR REPLACE TABLE workspace.zajecia5.gld_sprzedaz_dzienna AS
        SELECT DATE(czas) AS dzien, COUNT(*) AS pozycji, SUM(ilosc * cena) AS przychod
        FROM workspace.zajecia5.slv_paragony
        GROUP BY DATE(czas)
    """)

przelicz_gold()
display(spark.table("workspace.zajecia5.gld_sprzedaz_dzienna").orderBy("dzien"))
```

```text
+----------+-------+--------+
|     dzien|pozycji|przychod|
+----------+-------+--------+
|2026-12-01|      4|  232.98|
|2026-12-02|      2|  224.98|
+----------+-------+--------+
```

### Dzień trzeci

Cały pipeline to trzy kroki po kolei. Właśnie taką funkcję (albo taki notatnik)
uruchamiałby co noc job:

```python
def uruchom_pipeline():
    laduj_bronze()
    przetworz_silver()
    przelicz_gold()
```

Przychodzi plik z trzeciego dnia. Kasa nie dostała potwierdzenia za paragon 8
i wysłała go jeszcze raz, a w paragonie 9 ktoś przestawił format daty:

```python
kasa_wysyla("2026-12-03", [
    {"id": 8,  "czas": "2026-12-02 17:59:59", "produkt": "Matcha",              "ilosc": 1, "cena": 49.00},
    {"id": 9,  "czas": "03.12.2026 09:10",    "produkt": "Herbata zielona",     "ilosc": 1, "cena": 19.90},
    {"id": 10, "czas": "2026-12-03 13:37:00", "produkt": "Kawa ziarnista 1 kg", "ilosc": 1, "cena": 87.99},
    {"id": 11, "czas": "2026-12-03 15:05:21", "produkt": "Kakao",               "ilosc": 4, "cena": 15.49},
])

uruchom_pipeline()

display(spark.sql("""
    SELECT _plik, COUNT(*) AS wierszy
    FROM workspace.zajecia5.brz_paragony
    GROUP BY _plik ORDER BY _plik
"""))
```

```text
+------------------------+-------+
|                   _plik|wierszy|
+------------------------+-------+
|paragony_2026-12-01.json|      4|
|paragony_2026-12-02.json|      4|
|paragony_2026-12-03.json|      4|
+------------------------+-------+
```

Do bronze doszedł tylko nowy plik — razem z powtórzonym paragonem 8. Ile dopisał
silver? Zajrzyjmy do historii, jak na zajęciach 4:

```python
display(spark.sql("DESCRIBE HISTORY workspace.zajecia5.slv_paragony")
    .filter("operation = 'MERGE'")
    .select("version",
            F.col("operationMetrics")["numSourceRows"].alias("w_zrodle"),
            F.col("operationMetrics")["numTargetRowsInserted"].alias("dopisane")))
```

```text
+-------+--------+--------+
|version|w_zrodle|dopisane|
+-------+--------+--------+
|      2|       8|       2|
|      1|       6|       6|
+-------+--------+--------+
```

Drugi `MERGE` dostał 8 poprawnych rekordów, ale dopisał tylko 2 — paragony 10
i 11. Pozostałe sześć (w tym powtórzony paragon 8) już były w tabeli. Paragon 9
trafił do kwarantanny:

```python
display(spark.table("workspace.zajecia5.kwarantanna_paragony").orderBy("id"))
```

```text
+---+-------------------+----------------+-----+-----+------------------------+--------------+
| id|               czas|         produkt|ilosc| cena|                   _plik|         powod|
+---+-------------------+----------------+-----+-----+------------------------+--------------+
|  6|2026-12-02 10:02:44|Czekolada gorzka|   -1| 7.99|paragony_2026-12-02.json|ilosc_dodatnia|
|  7|2026-12-02 12:15:09|            NULL|    1|49.00|paragony_2026-12-02.json|produkt_podany|
|  9|               NULL| Herbata zielona|    1|19.90|paragony_2026-12-03.json| czas_poprawny|
+---+-------------------+----------------+-----+-----+------------------------+--------------+
```

Czas paragonu 9 jest tu `NULL`. Oryginalny tekst `03.12.2026 09:10` nie zginął —
jest w bronze, a `_plik` mówi, w którym pliku go szukać. Gold dostał nowy dzień:

```python
display(spark.table("workspace.zajecia5.gld_sprzedaz_dzienna").orderBy("dzien"))
```

```text
+----------+-------+--------+
|     dzien|pozycji|przychod|
+----------+-------+--------+
|2026-12-01|      4|  232.98|
|2026-12-02|      2|  224.98|
|2026-12-03|      2|  149.95|
+----------+-------+--------+
```

### Kontrola: nic nie zginęło

```sql
%sql
SELECT (SELECT COUNT(DISTINCT id) FROM workspace.zajecia5.brz_paragony)  AS bronze_unikalne,
       (SELECT COUNT(*) FROM workspace.zajecia5.slv_paragony)            AS silver,
       (SELECT COUNT(*) FROM workspace.zajecia5.kwarantanna_paragony)    AS kwarantanna
```

```text
+---------------+------+-----------+
|bronze_unikalne|silver|kwarantanna|
+---------------+------+-----------+
|             11|     8|          3|
+---------------+------+-----------+
```

11 = 8 + 3. Każdy paragon jest albo w silver, albo w kwarantannie, a bronze ma
wszystko, łącznie z duplikatem. Na koniec raport jakości, który mógłby iść co rano
mailem do zespołu:

```sql
%sql
SELECT powod, COUNT(*) AS rekordow
FROM workspace.zajecia5.kwarantanna_paragony
GROUP BY powod
ORDER BY rekordow DESC
```

```text
+--------------+--------+
|         powod|rekordow|
+--------------+--------+
|produkt_podany|       1|
|ilosc_dodatnia|       1|
| czas_poprawny|       1|
+--------------+--------+
```

---

## Ściągawka

| Chcę… | Kod |
|---|---|
| utworzyć wolumen | `CREATE VOLUME IF NOT EXISTS workspace.zajecia5.surowe` |
| zapisać plik do wolumenu z Pythona | `with open("/Volumes/workspace/zajecia5/surowe/plik.json", "w") as f: f.write(tekst)` |
| usunąć katalog z wolumenu (np. checkpoint) | `dbutils.fs.rm(sciezka, True)` |
| wczytać nowe pliki Auto Loaderem | `spark.readStream.format("cloudFiles").option("cloudFiles.format", "json").option("cloudFiles.schemaLocation", chk).load(katalog)` |
| … i dopisać je do tabeli | `.writeStream.option("checkpointLocation", chk).trigger(availableNow=True).toTable("t").awaitTermination()` |
| nazwa pliku źródłowego | `F.col("_metadata.file_name")` |
| czas załadowania | `F.current_timestamp()` |
| zmienić typ kolumny | `F.col("x").cast("bigint")`, `F.col("x").cast("decimal(12,2)")` |
| zmienić typ, a przy złej wartości dostać `NULL` | `F.expr("try_cast(x AS DATE)")` |
| usunąć duplikaty | `df.dropDuplicates(["id"])` |
| sprawdzić, czy tabela istnieje | `spark.catalog.tableExists("workspace.zajecia5.t")` |
| dopisać tylko nowe wiersze | `DeltaTable.forName(spark, "t").alias("t").merge(df.alias("s"), "t.id = s.id").whenNotMatchedInsertAll().execute()` |
| to samo w SQL | `MERGE INTO t USING s ON t.id = s.id WHEN NOT MATCHED THEN INSERT *` |
| nazwa pierwszej złamanej reguły | `CASE WHEN NOT coalesce(warunek1, false) THEN 'regula1' WHEN … END` |
| przeliczyć tabelę od nowa | `CREATE OR REPLACE TABLE t AS SELECT …` |
| ile wierszy dopisał `MERGE` | `F.col("operationMetrics")["numTargetRowsInserted"]` z `DESCRIBE HISTORY` |
| liczyć warunkowo | `COUNT_IF(warunek)` / `F.count_if(warunek)` |

---

## Zadanie 5 — Zamówienia w trzech warstwach (6 pkt)

- **Czas:** maks. 45 minut
- **Środowisko:** Databricks Free Edition (notatnik, compute serverless)
- **Oddanie:** notatnik wyeksportowany jako `.ipynb` na Moodle (*File → Export →
IPython Notebook*)

Zadanie ma dwie części. Rób je po kolei i **pokaż mi wynik każdej części, gdy
będzie gotowa** — punktacja zależy od tego, ile zrobisz na zajęciach.

Pracujesz w zespole danych firmy z TPC-H. System zamówień co wieczór wrzuca do
wolumenu plik JSON z zamówieniami z danego dnia. Przyjdą trzy dostawy, każda
z mniej więcej dziesięciu dni. Zbudujesz pipeline bronze → silver → gold, a potem
dołożysz kontrolę jakości — bo system zamówień, jak każdy system, czasem przysyła
bzdury.

### Twoje dane

Każdy pracuje na zamówieniach klientów z innego kraju — tego samego co w zadaniach
3 i 4 — i z innego miesiąca 1996 roku. Pierwsza komórka notatnika (skopiuj ją
w całości):

```python
import json, os
from datetime import timedelta
from pyspark.sql import functions as F
from delta.tables import DeltaTable

NR_ALBUMU = 123456                 # ← wpisz swój numer albumu
MOJ_KRAJ  = NR_ALBUMU % 25         # n_nationkey Twojego kraju
MIESIAC   = NR_ALBUMU % 12 + 1     # miesiąc 1996 roku, z którego są Twoje zamówienia

spark.sql("CREATE SCHEMA IF NOT EXISTS workspace.zajecia5")
spark.sql("CREATE VOLUME IF NOT EXISTS workspace.zajecia5.surowe")
WEJSCIE     = "/Volumes/workspace/zajecia5/surowe/zamowienia"     # tu system zamówień wrzuca pliki
CHECKPOINTY = "/Volumes/workspace/zajecia5/surowe/_checkpointy"   # tu trzymaj checkpointy

_zamowienia = (spark.table("samples.tpch.orders")
    .join(spark.table("samples.tpch.customer"), F.col("o_custkey") == F.col("c_custkey"))
    .filter((F.col("c_nationkey") == MOJ_KRAJ) & (F.year("o_orderdate") == 1996)
            & (F.month("o_orderdate") == MIESIAC))
    .orderBy("o_orderkey")
    .collect())

def dostawa(n):
    """System zamówień wrzuca do WEJSCIE dostawę n (1, 2 albo 3): jeden plik JSON na dzień."""
    os.makedirs(WEJSCIE, exist_ok=True)
    od, do = {1: (1, 10), 2: (11, 20), 3: (21, 31)}[n]
    pliki = {}
    for z in _zamowienia:
        k, d = z["o_orderkey"], z["o_orderdate"]
        rekord = {"id_zamowienia": k,
                  "id_klienta": None if k % 100 == 13 else z["o_custkey"],
                  "data_zamowienia": d.strftime("%d.%m.%Y") if k % 100 == 47 else d.isoformat(),
                  "status": z["o_orderstatus"],
                  "priorytet": z["o_orderpriority"],
                  "kwota": float(-z["o_totalprice"] if k % 100 == 81 else z["o_totalprice"])}
        dni = [d]
        if k % 40 == 0:    # system nie dostał potwierdzenia i wysłał zamówienie jeszcze raz
            jutro = d + timedelta(days=1)
            dni.append(jutro if jutro.month == MIESIAC else d)
        for dzien in dni:
            if od <= dzien.day <= do:
                pliki.setdefault(dzien, []).append(rekord)
    for dzien, rekordy in sorted(pliki.items()):
        with open(f"{WEJSCIE}/zamowienia_{dzien}.json", "w") as f:
            f.write("\n".join(json.dumps(r) for r in rekordy))
    print(f"Dostawa {n}: {len(pliki)} plików, {sum(len(r) for r in pliki.values())} rekordów")

KRAJ = (spark.table("samples.tpch.nation")
        .filter(F.col("n_nationkey") == MOJ_KRAJ).first()["n_name"])
print(f"Mój kraj: {KRAJ}, miesiąc: 1996-{MIESIAC:02d}, zamówień w miesiącu: {len(_zamowienia)}")
```

Funkcja `dostawa(n)` udaje system zamówień: wrzuca do wolumenu pliki
`zamowienia_RRRR-MM-DD.json` z kolumnami `id_zamowienia`, `id_klienta`,
`data_zamowienia`, `status`, `priorytet` i `kwota`. Jej kod nie jest do
rozumienia — w pracy też nie widzisz kodu systemu, który przysyła Ci pliki.
Wywołuj ją dopiero wtedy, gdy każe Ci treść zadania, i każdą dostawę **tylko raz**.

Tabele zapisujesz w schemacie `workspace.zajecia5`: `brz_zamowienia`,
`slv_zamowienia`, `kwarantanna_zamowienia` i `gld_przychody_dzienne`. Rozwiązania
z cudzym krajem albo miesiącem nie zaliczam.

### Część 1 — trzy warstwy i druga dostawa (ok. 20 min)

1. **Bronze.** Uruchom `dostawa(1)`. Auto Loaderem wczytaj pliki z `WEJSCIE` do
   tabeli `brz_zamowienia`, dokładając kolumny `_plik` (nazwa pliku) i `_zaladowano`
   (czas załadowania). Pokaż, ile wierszy przyszło w każdym pliku.
2. **Silver i gold.** Zbuduj `slv_zamowienia`: kolumny z właściwymi typami
   (`id_zamowienia` i `id_klienta` jako `BIGINT`, `data_zamowienia` jako `DATE`,
   `kwota` jako `DECIMAL(12,2)`, `status` i `priorytet` bez zmian), bez duplikatów
   `id_zamowienia`. Rekordy dopisuj przez `MERGE` — tylko te, których w tabeli
   jeszcze nie ma. Potem przelicz `gld_przychody_dzienne`: dla każdej daty
   zamówienia liczba zamówień i suma `kwota` jako `przychod`.
3. **Druga dostawa.** Uruchom `dostawa(2)` i jeszcze raz kod z punktów 1 i 2, bez
   zmian. Pokaż, że do bronze doszły tylko nowe pliki, a stare nie zostały
   wczytane drugi raz. Z `DESCRIBE HISTORY` tabeli `slv_zamowienia` odczytaj, ile
   rekordów dopisał drugi `MERGE`. W komórce Markdown wyjaśnij, dlaczego jest ich
   mniej niż rekordów w dostawie 2.

### Część 2 — jakość danych i kwarantanna (ok. 25 min)

Zajrzyj do gold z części 1 — coś jest nie tak już na pierwszy rzut oka.
Obowiązują trzy reguły:

| Reguła | Warunek poprawnego rekordu |
|---|---|
| `klient_podany` | `id_klienta IS NOT NULL` |
| `kwota_dodatnia` | `kwota > 0` |
| `data_poprawna` | `data_zamowienia IS NOT NULL` (po `try_cast`) |

1. Policz, ile rekordów w obecnej `slv_zamowienia` łamie każdą z trzech reguł.
2. Przebuduj silver z kwarantanną. Usuń tabelę `slv_zamowienia` (`DROP TABLE`)
   i zbuduj ją od nowa z bronze, tym razem tylko z rekordów spełniających wszystkie
   reguły. Pozostałe dopisz do `kwarantanna_zamowienia` z kolumną `powod` (nazwa
   złamanej reguły). Przelicz gold. Sprawdź w kodzie, że liczba unikalnych
   `id_zamowienia` w bronze = silver + kwarantanna.
3. Uruchom `dostawa(3)` i cały pipeline jeszcze raz. Pokaż raport: liczba wierszy
   w bronze, w silver i w kwarantannie, z podziałem kwarantanny na `powod`.
   W komórce Markdown odpowiedz na dwa pytania: dlaczego złych rekordów nie
   usuwamy po prostu w silver, tylko odkładamy je do kwarantanny? I dlaczego
   w punkcie 2 mogliśmy bez obaw usunąć całą tabelę silver?

### Wskazówki

- Ściągawka i demo są kilka sekcji wyżej. Kod z demo przeniesiesz prawie 1:1 —
  zmieniają się nazwy tabel, ścieżki i kolumny.
- Część 1, punkt 1: checkpoint trzymaj w podkatalogu, np.
  `f"{CHECKPOINTY}/brz_zamowienia"`. Liczbę wierszy w pliku policzysz
  `GROUP BY _plik`.
- **Coś poszło nie tak w bronze?** Usuń **i** tabelę, **i** jej checkpoint:
  `DROP TABLE IF EXISTS workspace.zajecia5.brz_zamowienia` oraz
  `dbutils.fs.rm(f"{CHECKPOINTY}/brz_zamowienia", True)`. Pliki w `WEJSCIE`
  zostają, więc Auto Loader wczyta je od nowa.
- Część 1, punkt 2: datę zamieniaj przez `try_cast` — zwykłe `cast` na serverless
  przerwie zapytanie błędem `[CAST_INVALID_INPUT]`. Dlaczego, przekonasz się
  w części 2. W `MERGE` łącz po `t.id_zamowienia = s.id_zamowienia`.
- Część 1, punkt 3: liczbę rekordów w dostawie wypisuje sama funkcja `dostawa`.
  Zastanów się, skąd w dostawie biorą się duplikaty i gdzie mogą leżeć ich
  „oryginały”.
- Część 2, punkt 1: `COUNT_IF(id_klienta IS NULL)` i podobnie dla pozostałych
  reguł.
- Część 2, punkt 2: kolumnę `powod` zbudujesz wyrażeniem `CASE WHEN … THEN
  'klient_podany' WHEN … END` jak w demo. W tych danych każdy zły rekord łamie
  tylko jedną regułę. Do kwarantanny też dopisuj przez `MERGE` — inaczej
  w punkcie 3 jej zawartość się zdubluje. Bronze i jego checkpointu **nie ruszaj**.
- `display()` pokazuje do 10 000 wierszy. Do liczenia używaj `count()`
  i `COUNT(*)`, a nie oglądania tabeli.

!!! tip "Na co patrzę przy ocenie"

    Na liczby — wszystkie są deterministyczne i mam je dla każdego kraju
    i miesiąca — oraz na odpowiedzi w komórkach Markdown. Chcę zobaczyć, że
    rozumiesz, po co jest checkpoint, dlaczego `MERGE` nie dopisuje duplikatów
    i dlaczego bronze trzyma wszystko, jak przyszło.

### Punktacja (6 pkt)

| Punkty | Za co |
|---|---|
| **6 pkt** | obie części zrobione **na zajęciach** i pokazane prowadzącemu |
| **4 pkt** | jedna z dwóch części zrobiona na zajęciach |
| **2 pkt** | zadanie dokończone po zajęciach i wysłane na Moodle **w terminie** |
| **0 pkt** | brak rozwiązania albo wysłane po terminie |

Termin przesłania na Moodle: **2026-12-18** (dzień przed kolejnymi zajęciami).

!!! danger "Zajęcia nie są idempotentne"

    Te same 45 minut pracy jest warte 6 pkt dziś i 2 pkt w domu. Drugie
    uruchomienie już nie da tego samego wyniku.
