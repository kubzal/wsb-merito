# Zajęcia 6

## Przetwarzanie strumieniowe — dane, które się nie kończą

Do tej pory dane przychodziły w paczkach: plik raz dziennie, pipeline w nocy,
raport rano. Na zajęciach 5 w kodzie Auto Loadera pojawiły się jednak słowa
`readStream` i `writeStream` i obiecałem, że do nich wrócimy. Dziś zajmiemy się
danymi, które płyną bez przerwy: kliknięciami w sklepie internetowym, odczytami
czujników, płatnościami kartą. Nikt nie chce czekać do rana, żeby się dowiedzieć,
że w chłodni od godziny jest +12°C. Strumień ma też własne kłopoty: zdarzenia
przychodzą spóźnione, nie po kolei i czasem dwa razy. Dziś nauczymy się sobie
z nimi radzić.

Po dzisiejszych zajęciach będziesz w stanie:

- wyjaśnić różnicę między przetwarzaniem **wsadowym** a **strumieniowym**
  i powiedzieć, kiedy które się opłaca,
- opisać model **Apache Kafka**: topic, partycja, offset, grupa konsumentów,
- napisać zapytanie **Structured Streaming**: źródło, transformacje, ujście,
  checkpoint, trigger i tryb wyjścia,
- odróżnić **czas zdarzenia** od **czasu przetwarzania** i liczyć agregaty
  w **oknach czasowych**,
- obsłużyć spóźnione i zduplikowane zdarzenia **watermarkiem**
  i `dropDuplicates`,
- wzbogacić strumień złączeniem ze **statyczną tabelą wymiaru**.

!!! tip "Przykłady z zajęć w Databricksie"

    Cały kod z demo jest też w gotowym notatniku. Databricks nie ma przycisku
    „Open in…” takiego jak Colab, ale import notatnika zajmuje kilka sekund:

    1. W lewym menu **Workspace** → **Home** (Twój folder).
    2. Prawy przycisk na folderze albo menu **⋮** w prawym górnym rogu →
       **Import**.
    3. Wybierz **URL** i wklej adres:

        ```text
        https://raw.githubusercontent.com/kubzal/wsb-merito/main/notebooks/semestr_zimowy_2026_27/systemy_big_data/zajecia_6.ipynb
        ```

    4. **Import**, otwórz notatnik i **Connect → Serverless**.

    Notatnik możesz też
    [obejrzeć na GitHubie](https://github.com/kubzal/wsb-merito/blob/main/notebooks/semestr_zimowy_2026_27/systemy_big_data/zajecia_6.ipynb),
    pobrać (*Download raw file*) i przeciągnąć do okna importu (opcja **File**).

---

## Plan na dziś

| Blok | Czas |
|---|---|
| Batch a strumień | 5 min |
| Skąd biorą się strumienie: Kafka | 7 min |
| Structured Streaming | 8 min |
| Czas zdarzenia, okna i watermarki | 10 min |
| Demo: czujniki w chłodni | 12 min |
| **Zadanie 6** | **45 min** |

---

## Batch a strumień

### Dwa sposoby patrzenia na dane

**Przetwarzanie wsadowe** (*batch*) znasz z poprzednich zajęć: masz skończony
zbiór danych — plik, tabelę, partycję z wczoraj — uruchamiasz obliczenia,
dostajesz wynik i koniec. **Przetwarzanie strumieniowe** (*stream processing*)
zakłada, że danych przybywa cały czas i nigdy nie będzie „wszystkich”. Wynik nie
jest liczony raz, tylko aktualizowany w miarę, jak przychodzą nowe zdarzenia.

| | Wsadowe | Strumieniowe |
|---|---|---|
| Dane | skończone | nieograniczone (*unbounded*), płyną bez końca |
| Kiedy liczysz | według harmonogramu, np. co noc | na bieżąco, co kilka sekund lub minut |
| Opóźnienie wyniku (*latency*) | godziny | sekundy, minuty |
| Wynik | ostateczny | ciągle aktualizowany |
| Typowe użycie | raporty, rozliczenia, trenowanie modeli | wykrywanie oszustw, monitoring, alarmy, rekomendacje „na żywo” |

Strumień opłaca się wtedy, gdy wartość informacji szybko spada. Podejrzaną
płatność kartą trzeba zablokować w sekundę, a nie jutro rano. Alarm z chłodni
po dobie jest wart tyle, co zepsuty jogurt. Rekomendację „klienci, którzy
oglądali ten produkt, kupili też…” trzeba pokazać, zanim klient zamknie kartę.
Za to dzienny raport sprzedaży spokojnie policzysz w nocy. Strumień byłby tu
droższy (coś musi działać cały czas) i trudniejszy w utrzymaniu.

!!! note "Granica jest płynna"

    Auto Loader z zajęć 5 to strumień uruchamiany raz dziennie, a strumień, który
    co minutę przetwarza porcję danych, to w praktyce bardzo częsty batch.
    Dawniej firmy budowały dwie osobne ścieżki: wsadową (dokładną) i strumieniową
    (szybką), z tą samą logiką napisaną dwa razy — to tak zwana **architektura
    Lambda**. Dziś częściej wybiera się **architekturę Kappa**: wszystko jest
    strumieniem, a żeby przeliczyć historię, odtwarza się strumień od początku.
    Structured Streaming, który dziś poznasz, idzie w tę stronę — ten sam kod
    działa na danych wsadowych i na strumieniu.

---

## Skąd biorą się strumienie: Kafka

### Broker wiadomości

Zdarzenia z tysięcy telefonów, kas i czujników trzeba gdzieś zebrać, zanim
ktokolwiek je przetworzy. Prosto do bazy danych? Baza nie wytrzyma szczytu
w Black Friday, a gdy padnie, zdarzenia przepadną. Dlatego pomiędzy tymi, którzy
zdarzenia wysyłają, a tymi, którzy je czytają, stawia się **broker wiadomości** —
wielki, odporny na awarie bufor. Standardem jest **Apache Kafka**, stworzona
w 2011 roku w LinkedInie do zbierania kliknięć użytkowników.

```mermaid
flowchart LR
    P1["Aplikacja mobilna"] --> T
    P2["Sklep WWW"] --> T
    subgraph T["Topic: klikniecia"]
        direction TB
        T0["Partycja 0: 0 | 1 | 2 | 3 | 4 | …"]
        T1["Partycja 1: 0 | 1 | 2 | …"]
        T2["Partycja 2: 0 | 1 | 2 | 3 | …"]
    end
    T --> G1["Grupa konsumentów<br/>spark-raporty"]
    T --> G2["Grupa konsumentów<br/>wykrywanie-oszustw"]
```

| Pojęcie | Co to jest |
|---|---|
| **producent** (*producer*) | system, który wysyła zdarzenia, np. aplikacja sklepu |
| **topic** | nazwany strumień zdarzeń jednego rodzaju, np. `klikniecia` — coś jak tabela |
| **partycja** | topic jest podzielony na partycje: niezależne logi, do których tylko się dopisuje. Kolejność zdarzeń jest gwarantowana **tylko w obrębie partycji**. Zdarzenia z tym samym kluczem (np. id użytkownika) trafiają zawsze do tej samej partycji |
| **offset** | numer kolejny wiadomości w partycji. Konsument pamięta, do którego offsetu już doczytał |
| **konsument** i **grupa konsumentów** (*consumer group*) | konsumenci z jednej grupy dzielą się partycjami — każdą partycję czyta jeden członek grupy. Tak skaluje się czytanie. Różne grupy czytają ten sam topic niezależnie, każda ze swoimi offsetami |
| **retencja** | Kafka nie kasuje wiadomości po przeczytaniu, tylko po czasie (np. po 7 dniach). Można więc „przewinąć” i przeczytać wszystko jeszcze raz |

Partycje w Kafce to ten sam pomysł co partycje w Sparku z zajęć 2: równoległość.
Topic z 12 partycjami może czytać naraz 12 konsumentów. Spark czyta Kafkę tak:

```python
klikniecia = (spark.readStream.format("kafka")
    .option("kafka.bootstrap.servers", "broker1:9092")    # adres brokera
    .option("subscribe", "klikniecia")                    # topic
    .option("startingOffsets", "earliest")                # od najstarszej zachowanej wiadomości
    .load()                                               # kolumny: key, value, topic, partition, offset, timestamp
    .select(F.from_json(F.col("value").cast("string"), SCHEMAT).alias("z"))
    .select("z.*"))                                       # treść wiadomości (JSON) → kolumny
```

Offsety, do których Spark doczytał, lądują w checkpoincie. To ta sama idea co
lista przeczytanych plików w Auto Loaderze. Kafkę można też kupić jako usługę:
Confluent Cloud, Amazon MSK, a jej odpowiedniki w chmurach to Amazon Kinesis,
Google Pub/Sub i Azure Event Hubs. **Redpanda** to zgodna z Kafką, lżejsza
implementacja.

!!! info "U nas zamiast Kafki — pliki w wolumenie"

    Free Edition nie ma Kafki, a strumień na compute serverless działa tylko
    w trybie `availableNow`. Dlatego Kafkę udajemy: „producent” zapisuje
    zdarzenia do plików JSON w wolumenie, a Spark czyta katalog jako strumień.
    Plik odpowiada porcji wiadomości, katalog — topicowi, a lista przeczytanych
    plików w checkpoincie — offsetom. Reszta kodu, czyli okna, watermarki
    i joiny, wygląda tak samo bez względu na źródło. Jeśli masz Dockera, w domu
    postawisz Redpandę jednym poleceniem i podłączysz do niej lokalnego Sparka.

---

## Structured Streaming

### Strumień jako tabela bez końca

Pomysł **Structured Streaming** jest prosty: strumień to tabela, do której ciągle
dopisywane są nowe wiersze. Zapytanie piszesz tak samo jak na zwykłym DataFrame —
`filter`, `groupBy`, `join` — a Spark sam zamienia je na obliczenia
**przyrostowe**: gdy przychodzi nowa porcja danych, aktualizuje wynik, zamiast
liczyć wszystko od początku.

```mermaid
flowchart LR
    Z["Źródło<br/>pliki, Kafka,<br/>tabela Delta"] --> Q["Zapytanie<br/>filter, groupBy,<br/>window, join"]
    Q --> U["Ujście (sink)<br/>tabela Delta,<br/>Kafka"]
    Q <--> C[("Checkpoint<br/>offsety i stan")]
```

Szkielet każdego zapytania strumieniowego:

```python
(spark.readStream                             # 1. źródło: jak spark.read, tylko strumieniowo
    .schema(SCHEMAT)                          #    schemat podajesz z góry
    .json("/Volumes/workspace/zajecia6/demo/zdarzenia")
    .filter(F.col("akcja") == "zakup")        # 2. transformacje: zwykłe DataFrame API
    .writeStream                              # 3. ujście
    .outputMode("append")                     #    co wysyłać do ujścia
    .option("checkpointLocation", CHECKPOINT) #    gdzie zapamiętać postęp
    .trigger(availableNow=True)               #    kiedy liczyć
    .toTable("workspace.zajecia6.zakupy"))
```

Dlaczego schemat z góry? Zwykłe `spark.read.json` przegląda dane i zgaduje typy
kolumn. Strumień nie ma czego przeglądać — danych jeszcze nie ma. Auto Loader
radzi sobie z tym, zapisując schemat wykryty z pierwszych plików
w `schemaLocation`. Zwykłe źródło plikowe wymaga schematu podanego wprost.

Ze strumieniowym DataFrame nie zrobisz też `count()` ani `show()` — Spark
odpowie błędem, że zapytanie ze źródłem strumieniowym trzeba uruchomić przez
`writeStream`. Tabela bez końca nie ma przecież liczby wierszy.

### Mikropartie i triggery

Spark przetwarza strumień w **mikropartiach** (*micro-batches*): sprawdza, co
nowego przyszło do źródła, przetwarza tę porcję jak mały batch i zapisuje wynik.
O tym, kiedy to robi, decyduje **trigger**:

| Trigger | Co robi |
|---|---|
| brak (domyślny) | kolejna mikropartia zaraz po zakończeniu poprzedniej; strumień działa bez końca |
| `.trigger(processingTime="1 minute")` | mikropartia co minutę; strumień działa bez końca |
| `.trigger(availableNow=True)` | przetwarza wszystko, co jest w źródle, w jednej lub kilku mikropartiach — i kończy |
| `.trigger(continuous="1 second")` | tryb ciągły bez mikropartii, opóźnienia rzędu milisekund; eksperymentalny, obsługuje mało operacji |

Strumień działający bez końca to klaster włączony całą dobę, a za to się płaci.
`availableNow` w jobie uruchamianym np. co 15 minut daje wynik „prawie na
bieżąco” za ułamek ceny. Na Free Edition to jedyny dostępny tryb. Checkpoint
sprawia, że kolejne uruchomienie zaczyna dokładnie tam, gdzie skończyło
poprzednie.

!!! info "Dokładnie raz"

    Co, jeśli job padnie w połowie mikropartii? Po restarcie Spark sprawdzi
    w checkpoincie, której mikropartii nie dokończył, i przetworzy ją jeszcze raz.
    Tabela Delta zapisuje każdą mikropartię jako jedną transakcję i pamięta, które
    już zapisała. Dzięki temu każde zdarzenie trafi do wyniku **dokładnie raz**
    (*exactly-once*), nawet po awarii. Pod warunkiem że źródło umie oddać dane
    jeszcze raz — pliki i Kafka umieją.

### Bez stanu i ze stanem

| | Bezstanowe (*stateless*) | Stanowe (*stateful*) |
|---|---|---|
| Przykłady | `select`, `filter`, `withColumn`, join ze statyczną tabelą | `groupBy` z agregacją, `dropDuplicates`, join dwóch strumieni |
| Co pamięta między mikropartiami | nic — każdy wiersz przetwarza niezależnie | **stan**: bieżące sumy w oknach, widziane już identyfikatory |
| Gdzie jest stan | — | w checkpoincie, w katalogu `state/` |

Stan to sedno przetwarzania przyrostowego. `groupBy(…).count()` po stu
mikropartiach nie czyta jeszcze raz wszystkich danych, tylko pamięta bieżące
liczniki i dolicza do nich nowe wiersze. Kłopot w tym, że stan rośnie. Wrócimy do
tego przy watermarkach.

### Tryby wyjścia

Agregacja w strumieniu ciągle się zmienia. Co w takim razie zapisać do ujścia po
każdej mikropartii? Decyduje o tym **tryb wyjścia** (*output mode*):

| Tryb | Co trafia do ujścia po każdej mikropartii | Kiedy |
|---|---|---|
| `append` | tylko nowe wiersze, które już się nie zmienią | bez agregacji; agregacja w oknach z watermarkiem |
| `complete` | cały wynik od nowa | agregacje z małym wynikiem, np. kilkaset okien |
| `update` | tylko wiersze zmienione w tej mikropartii | agregacje, gdy ujście umie aktualizować wiersze — w Delcie przez `foreachBatch` i `MERGE` |

Tabela Delta jako ujście przyjmuje wprost `append` i `complete`.

!!! danger "Checkpoint jest jeszcze ważniejszy niż przy Auto Loaderze"

    Zasady z zajęć 5 obowiązują dalej: jedna tabela — jeden checkpoint, a gdy
    zaczynasz od nowa, usuwasz **oba**. Dochodzi jedna nowa: w checkpoincie
    siedzi teraz **stan**, czyli liczniki w oknach. Jeśli zmienisz agregację
    (inne okno, inna kolumna w `groupBy`) i uruchomisz ją ze starym
    checkpointem, dostaniesz błąd albo bzdury. Zmieniasz logikę — zaczynasz od
    nowego checkpointu i pustej tabeli.

---

## Czas zdarzenia, okna i watermarki

### Czas zdarzenia a czas przetwarzania

Każde zdarzenie ma dwa czasy:

- **czas zdarzenia** (*event time*) — kiedy coś naprawdę się stało; jest zapisany
  w danych, u nas w kolumnie `czas`,
- **czas przetwarzania** (*processing time*) — kiedy zdarzenie dotarło do Sparka.

Zwykle dzieli je kilka sekund. Ale klient przegląda sklep w metrze: telefon traci
zasięg, a kliknięcia z 10:03 docierają o 10:21, gdy wyjedzie na powierzchnię.
Czujnik w mroźni gubi Wi-Fi. Kafka ma przestój, a potem wysyła wszystko naraz.

| Zdarzenie | Czas zdarzenia | Dotarło | Opóźnienie |
|---|---|---|---|
| kliknięcie A | 10:01:12 | 10:01:13 | 1 s |
| kliknięcie B | 10:03:40 | 10:21:05 | ponad 17 minut (metro) |
| kliknięcie C | 10:04:55 | 10:05:01 | 6 s |

Kliknięcie C dotarło przed B, choć B zdarzyło się wcześniej. Kolejność dotarcia
to nie kolejność zdarzeń. Wnioski liczymy zawsze według **czasu zdarzenia**:
sprzedaż z 10:03 to sprzedaż z 10:03, nawet jeśli wiemy o niej dopiero od 10:21.

### Okna czasowe

Agregacje w strumieniu liczy się w **oknach** (*windows*) według czasu zdarzenia,
na przykład „ile kliknięć w każdych 5 minutach”. Spark ma trzy rodzaje okien:

| Okno | Kod | Jak działa |
|---|---|---|
| stałe (*tumbling*) | `F.window("czas", "5 minutes")` | 10:00–10:05, 10:05–10:10, … Każde zdarzenie trafia do jednego okna |
| przesuwne (*sliding*) | `F.window("czas", "10 minutes", "5 minutes")` | okna 10-minutowe co 5 minut: 10:00–10:10, 10:05–10:15, … Zdarzenie trafia do dwóch okien |
| sesyjne (*session*) | `F.session_window("czas", "15 minutes")` | okno trwa, dopóki przerwy między zdarzeniami są krótsze niż 15 minut — „wizyta” użytkownika |

`F.window` zwraca strukturę z polami `start` i `end` (początek należy do okna,
koniec już nie). Grupujesz po niej jak po zwykłej kolumnie:

```python
zdarzenia.groupBy(F.window("czas", "5 minutes")).count()
```

Okna działają też na zwykłym, wsadowym DataFrame. To wygodny sposób, żeby szybko
sprawdzić wynik strumienia.

### Spóźnione zdarzenia i stan bez końca

Okna rodzą dwa problemy:

1. **Kiedy okno jest gotowe?** Okno 10:00–10:05 może dostać zdarzenie jeszcze
   o 10:21 (metro). Jeśli zawsze czekamy na spóźnialskich, okna nigdy nie da się
   zamknąć i uznać wyniku za ostateczny.
2. **Stan rośnie bez końca.** Skoro każde okno może jeszcze coś dostać, Spark musi
   trzymać w stanie liczniki **wszystkich** okien od początku świata. Po miesiącu
   to dziesiątki tysięcy okien, a po roku — setki tysięcy. To samo
   z `dropDuplicates(["id"])` na strumieniu: żeby odrzucić duplikat, trzeba
   pamiętać **każde** id, jakie kiedykolwiek przyszło.

### Watermark

**Watermark** to umowa: „zdarzenia spóźnione o więcej niż X nas nie
interesują”.

```python
zdarzenia.withWatermark("czas", "10 minutes")
```

Spark śledzi największy czas zdarzenia, jaki do tej pory widział. Watermark to ten
czas minus 10 minut. Po każdej mikropartii:

- zdarzenie z czasem nie późniejszym niż watermark jest **za późne** i zostaje
  odrzucone,
- okno, które kończy się przed watermarkiem, jest **zamknięte**: już nic do niego
  nie dojdzie. W trybie `append` trafia wtedy do ujścia, a jego stan jest
  usuwany,
- `dropDuplicates` zapomina identyfikatory z czasem sprzed watermarku.

| Po mikropartii | Największy widziany czas | Watermark | Zamknięte okna |
|---|---|---|---|
| 1 | 10:08 | 09:58 | żadne |
| 2 | 10:18 | 10:08 | 10:00–10:05 |
| 3 | 10:28 | 10:18 | 10:05–10:10, 10:10–10:15 |

Watermark przesuwa się **między** mikropartiami: w bieżącej mikropartii obowiązuje
watermark wyliczony po poprzedniej. Spark gwarantuje, że nie odrzuci zdarzenia
spóźnionego o mniej niż X. Bardziej spóźnione zdarzenie może się jeszcze
„załapać”, jeśli trafi do tej samej mikropartii co nowsze dane, ale nie ma co na
to liczyć.

Jak dobrać X? To zawsze kompromis:

| Mały watermark (np. 1 min) | Duży watermark (np. 2 h) |
|---|---|
| wynik szybko i mały stan | prawie wszystkie spóźnione zdarzenia wliczone |
| więcej spóźnionych zdarzeń odrzuconych | wynik dopiero po dwóch godzinach, duży stan |

Dobiera się go do danych: jeśli 99% zdarzeń dociera w ciągu 5 minut, watermark
10 minut odrzuci mniej niż 1% z nich.

!!! warning "Watermark nie działa w trybie `complete`"

    W trybie `complete` Spark za każdym razem wypisuje cały wynik, więc musi
    pamiętać wszystkie okna. Watermark niczego wtedy nie zamyka ani nie usuwa
    ze stanu — działa tylko w trybach `append` i `update`.

### Duplikaty w strumieniu

Producent, który nie dostał potwierdzenia, wysyła zdarzenie jeszcze raz. Lepiej
dwa razy niż wcale — taka gwarancja nazywa się *at-least-once*. Duplikaty usuwa
się więc w strumieniu:

```python
(zdarzenia
    .withWatermark("czas", "10 minutes")
    .dropDuplicates(["id", "czas"]))          # czas w kluczu → Spark może zapominać stare id
```

Kolumna z watermarkiem w kluczu deduplikacji pozwala Sparkowi usuwać ze stanu
identyfikatory sprzed watermarku. Bez niej stan rośnie w nieskończoność. Jeśli
kopie mogą mieć różny czas (np. czas wysłania zamiast czasu zdarzenia), od Sparka
3.5 jest `dropDuplicatesWithinWatermark(["id"])`.

### Strumień i tabela wymiaru

Zdarzenia zwykle niosą same identyfikatory: id produktu, id czujnika. Nazwy,
kategorie, ceny i progi leżą w tabelach wymiarów, jak w modelu gwiazdy
z zajęć 3. Join strumienia ze statyczną tabelą wygląda jak zwykły join:

```python
produkty = spark.table("workspace.zajecia6.produkty")
zdarzenia.join(produkty, "id_produktu")
```

Taki join jest bezstanowy: każda mikropartia jest łączona z tabelą wymiaru
osobno. Jeśli wymiar jest tabelą Delta, każda mikropartia widzi jego **najnowszą
wersję**. Zmiana ceny działa więc od następnej mikropartii, bez restartu
strumienia. Okien już zapisanych to jednak nie przelicza.

Można też łączyć dwa strumienie, na przykład wyświetlenia reklamy z kliknięciami
w nią. Taki join jest stanowy, wymaga watermarków po obu stronach i warunku na
czas, więc dziś go pominiemy.

---

## Demo: czujniki w chłodni

Sklep z zajęć 4 i 5 ma magazyn z chłodnią (nabiał) i mroźnią (lody). Dwa czujniki,
`C1` i `M1`, co 2 minuty mierzą temperaturę. Odczyty zbiera bramka IoT, która co
10 minut wrzuca do wolumenu plik z tym, co do niej dotarło. Zbudujemy alarm:
średnia temperatura w każdym 5-minutowym oknie, porównana z normą. Najpierw
naiwnie, potem porządnie. Pracujemy w schemacie `workspace.zajecia6`.

### Przygotowanie

```python
import json, os
from pyspark.sql import functions as F

spark.sql("CREATE SCHEMA IF NOT EXISTS workspace.zajecia6")
spark.sql("CREATE VOLUME IF NOT EXISTS workspace.zajecia6.demo")

WEJSCIE     = "/Volumes/workspace/zajecia6/demo/odczyty"        # tu bramka wrzuca pliki
CHECKPOINTY = "/Volumes/workspace/zajecia6/demo/_checkpointy"   # tu strumienie notują postęp i stan
```

Żeby demo dało się powtórzyć od zera, usuwamy tabele, pliki i checkpointy
z poprzedniego uruchomienia:

```python
for t in ["czujniki", "okna_naiwne", "okna_czujnikow"]:
    spark.sql(f"DROP TABLE IF EXISTS workspace.zajecia6.{t}")
dbutils.fs.rm(WEJSCIE, True)
dbutils.fs.rm(CHECKPOINTY, True)
```

Tabela wymiaru z normami — zwykła, statyczna tabela Delta:

```python
spark.createDataFrame([
    ("C1", "chłodnia — nabiał",  6.0),
    ("M1", "mroźnia — lody",   -15.0),
], "czujnik STRING, miejsce STRING, temp_max DOUBLE").write.saveAsTable("workspace.zajecia6.czujniki")
```

### Bramka wysyła odczyty

Każdy odczyt to `(id, czujnik, godzina, temperatura)`. Funkcja zapisuje jedną
„falę” odczytów jako plik JSON Lines:

```python
def bramka_wysyla(fala, odczyty):
    """Udaje bramkę IoT: zapisuje do wolumenu plik z odczytami, które dotarły w tej fali."""
    os.makedirs(WEJSCIE, exist_ok=True)
    with open(f"{WEJSCIE}/fala_{fala}.json", "w") as f:
        for id_, czujnik, godzina, temp in odczyty:
            f.write(json.dumps({"id": id_, "czujnik": czujnik,
                                "czas": f"2026-12-19 {godzina}:00", "temp": temp}) + "\n")
```

Pierwsza fala przychodzi o 10:10. Czujnik w mroźni ma słabe Wi-Fi: jego odczyty
z 10:02 (id 4) i 10:06 (id 8) nie dotarły.

```python
bramka_wysyla(1, [
    (1, "C1", "10:00", 4.1), (2,  "M1", "10:00", -18.2),
    (3, "C1", "10:02", 4.3),
    (5, "C1", "10:04", 4.2), (6,  "M1", "10:04", -18.1),
    (7, "C1", "10:06", 4.4),
    (9, "C1", "10:08", 4.3), (10, "M1", "10:08", -18.3),
])
print(open(f"{WEJSCIE}/fala_1.json").readline())
```

```text
{"id": 1, "czujnik": "C1", "czas": "2026-12-19 10:00:00", "temp": 4.1}
```

### Strumień ze źródła plikowego

Katalog czytamy jako strumień. Schemat podajemy z góry, a kolumna `czas` od razu
dostaje typ `TIMESTAMP`:

```python
SCHEMAT = "id BIGINT, czujnik STRING, czas TIMESTAMP, temp DOUBLE"

odczyty = spark.readStream.schema(SCHEMAT).json(WEJSCIE)
print(odczyty.isStreaming)
```

```text
True
```

Przyda się funkcja, która po każdym przebiegu powie, ile było mikropartii, ile
wierszy przeczytano i ile odrzucił watermark. `recentProgress` to lista raportów
z ostatnich mikropartii:

```python
def podsumuj(q):
    """Raport z przebiegu strumienia: mikropartie, przeczytane wiersze, odrzucone przez watermark."""
    przeczytane = sum(p["numInputRows"] for p in q.recentProgress)
    odrzucone = sum(s["numRowsDroppedByWatermark"]
                    for p in q.recentProgress for s in p["stateOperators"])
    print(f"mikropartii: {len(q.recentProgress)}, przeczytane wiersze: {przeczytane}, "
          f"odrzucone przez watermark: {odrzucone}")
```

### Wersja naiwna: okna w trybie `complete`

Średnia i liczba odczytów w 5-minutowych oknach, dla każdego czujnika. Tryb
`complete` za każdym razem zapisuje do tabeli cały wynik:

```python
def licz_naiwnie():
    q = (spark.readStream.schema(SCHEMAT).json(WEJSCIE)
        .groupBy(F.window("czas", "5 minutes"), "czujnik")
        .agg(F.count("*").alias("odczytow"),
             F.round(F.avg("temp"), 2).alias("srednia"))
        .select(F.col("window.start").alias("od"), F.col("window.end").alias("do"),
                "czujnik", "odczytow", "srednia")
        .writeStream
        .outputMode("complete")                                   # cały wynik za każdym razem
        .option("checkpointLocation", f"{CHECKPOINTY}/okna_naiwne")
        .trigger(availableNow=True)                               # przetwórz, co jest, i zakończ
        .toTable("workspace.zajecia6.okna_naiwne"))
    q.awaitTermination()                                          # poczekaj na koniec przebiegu
    return q

q = licz_naiwnie()
podsumuj(q)
display(spark.table("workspace.zajecia6.okna_naiwne").orderBy("od", "czujnik"))
```

```text
mikropartii: 1, przeczytane wiersze: 8, odrzucone przez watermark: 0
+-------------------+-------------------+-------+--------+-------+
|                 od|                 do|czujnik|odczytow|srednia|
+-------------------+-------------------+-------+--------+-------+
|2026-12-19 10:00:00|2026-12-19 10:05:00|     C1|       3|    4.2|
|2026-12-19 10:00:00|2026-12-19 10:05:00|     M1|       2| -18.15|
|2026-12-19 10:05:00|2026-12-19 10:10:00|     C1|       2|   4.35|
|2026-12-19 10:05:00|2026-12-19 10:10:00|     M1|       1|  -18.3|
+-------------------+-------------------+-------+--------+-------+
```

### Druga fala: spóźnialski i duplikat

O 10:20 przychodzi druga fala. Ktoś zostawił otwarte drzwi chłodni, więc o 10:10
temperatura skacze. Mroźnia odzyskała Wi-Fi i dosłała zaległy odczyt z 10:06
(id 8). Bramka nie dostała potwierdzenia za odczyt 9 i wysłała go drugi raz.

```python
bramka_wysyla(2, [
    (11, "C1", "10:10", 6.8), (12, "M1", "10:10", -18.0),
    (13, "C1", "10:12", 7.9), (14, "M1", "10:12", -18.2),
    (15, "C1", "10:14", 7.1), (16, "M1", "10:14", -18.1),
    (17, "C1", "10:16", 5.2), (18, "M1", "10:16", -18.4),
    (19, "C1", "10:18", 4.6), (20, "M1", "10:18", -18.2),
    (8,  "M1", "10:06", -17.9),     # spóźniony o kilkanaście minut
    (9,  "C1", "10:08", 4.3),       # duplikat z fali 1
])

q = licz_naiwnie()
podsumuj(q)
display(spark.table("workspace.zajecia6.okna_naiwne").orderBy("od", "czujnik"))
```

```text
mikropartii: 1, przeczytane wiersze: 12, odrzucone przez watermark: 0
+-------------------+-------------------+-------+--------+-------+
|                 od|                 do|czujnik|odczytow|srednia|
+-------------------+-------------------+-------+--------+-------+
|2026-12-19 10:00:00|2026-12-19 10:05:00|     C1|       3|    4.2|
|2026-12-19 10:00:00|2026-12-19 10:05:00|     M1|       2| -18.15|
|2026-12-19 10:05:00|2026-12-19 10:10:00|     C1|       3|   4.33|
|2026-12-19 10:05:00|2026-12-19 10:10:00|     M1|       2|  -18.1|
|2026-12-19 10:10:00|2026-12-19 10:15:00|     C1|       3|   7.27|
|2026-12-19 10:10:00|2026-12-19 10:15:00|     M1|       3|  -18.1|
|2026-12-19 10:15:00|2026-12-19 10:20:00|     C1|       2|    4.9|
|2026-12-19 10:15:00|2026-12-19 10:20:00|     M1|       2|  -18.3|
+-------------------+-------------------+-------+--------+-------+
```

Trzy rzeczy warte uwagi:

- strumień przeczytał **tylko 12 nowych wierszy**, a tabela ma sumy z obu fal.
  Liczniki z fali 1 Spark trzymał w stanie, w checkpoincie,
- okno M1 10:05–10:10 zmieniło się z 1 na 2 odczyty, choć dotyczy przeszłości.
  Spóźniony odczyt trafił do okna według **czasu zdarzenia**,
- okno C1 10:05–10:10 ma 3 odczyty zamiast 2 — **duplikat** został policzony,
  a średnia przesunęła się z 4.35 na 4.33.

Dodatkowo nie wiadomo, kiedy któreś okno jest ostateczne, a stan rośnie z każdym
nowym oknem.

### Wersja porządna: watermark, deduplikacja, wymiar

Teraz to samo porządnie: watermark 10 minut, usunięcie duplikatów, join z tabelą
`czujniki` i alarm, gdy średnia przekroczy normę. Tryb `append` zapisuje tylko
okna zamknięte:

```python
czujniki = spark.table("workspace.zajecia6.czujniki")

def licz_okna():
    q = (spark.readStream.schema(SCHEMAT).json(WEJSCIE)
        .withWatermark("czas", "10 minutes")                      # spóźnione o > 10 min nas nie interesują
        .dropDuplicates(["id", "czas"])                           # duplikaty out, stan ograniczony watermarkiem
        .join(czujniki, "czujnik")                                # join ze statyczną tabelą wymiaru
        .groupBy(F.window("czas", "5 minutes"), "czujnik", "miejsce", "temp_max")
        .agg(F.count("*").alias("odczytow"),
             F.round(F.avg("temp"), 2).alias("srednia"))
        .select(F.col("window.start").alias("od"), F.col("window.end").alias("do"),
                "miejsce", "odczytow", "srednia",
                (F.col("srednia") > F.col("temp_max")).alias("alarm"))
        .writeStream
        .outputMode("append")                                     # tylko okna zamknięte
        .option("checkpointLocation", f"{CHECKPOINTY}/okna_czujnikow")
        .trigger(availableNow=True)
        .toTable("workspace.zajecia6.okna_czujnikow"))
    q.awaitTermination()
    return q

q = licz_okna()
podsumuj(q)
print("watermark:", q.lastProgress["eventTime"]["watermark"])
display(spark.table("workspace.zajecia6.okna_czujnikow").orderBy("od", "miejsce"))
```

```text
mikropartii: 2, przeczytane wiersze: 20, odrzucone przez watermark: 0
watermark: 2026-12-19T10:08:00.000Z
+-------------------+-------------------+-----------------+--------+-------+-----+
|                 od|                 do|          miejsce|odczytow|srednia|alarm|
+-------------------+-------------------+-----------------+--------+-------+-----+
|2026-12-19 10:00:00|2026-12-19 10:05:00|chłodnia — nabiał|       3|    4.2|false|
|2026-12-19 10:00:00|2026-12-19 10:05:00|   mroźnia — lody|       2| -18.15|false|
+-------------------+-------------------+-----------------+--------+-------+-----+
```

Nowy strumień ma własny checkpoint, więc przeczytał oba pliki naraz: 20 wierszy.
Największy czas zdarzenia to 10:18, więc watermark wynosi 10:08. Zamknięte jest
tylko okno 10:00–10:05 i tylko ono trafiło do tabeli. Okno 10:05–10:10 kończy się
po watermarku — może jeszcze coś dostać.

Skąd dwie mikropartie? Druga jest **pusta** (0 wierszy). Spark uruchomił ją po to,
żeby przesunąć watermark i wypisać okna, które się zamknęły. Bez niej okno
10:00–10:05 czekałoby na następny przebieg.

### Trzecia fala: bardzo spóźniony odczyt

O 10:30 przychodzi trzecia fala, a w niej odczyt z mroźni z 10:02 (id 4) —
spóźniony o prawie pół godziny. Uruchamiamy oba strumienie:

```python
bramka_wysyla(3, [
    (21, "C1", "10:20", 4.3), (22, "M1", "10:20", -18.1),
    (23, "C1", "10:22", 4.2), (24, "M1", "10:22", -18.3),
    (25, "C1", "10:24", 4.1), (26, "M1", "10:24", -18.2),
    (27, "C1", "10:26", 4.2), (28, "M1", "10:26", -18.0),
    (29, "C1", "10:28", 4.3), (30, "M1", "10:28", -18.1),
    (4,  "M1", "10:02", -18.0),     # spóźniony o prawie pół godziny
])

q = licz_naiwnie()
podsumuj(q)
q = licz_okna()
podsumuj(q)
```

```text
mikropartii: 1, przeczytane wiersze: 11, odrzucone przez watermark: 0
mikropartii: 2, przeczytane wiersze: 11, odrzucone przez watermark: 1
```

Wersja porządna odrzuciła odczyt z 10:02 — w tej mikropartii obowiązywał
watermark 10:08. Wersja naiwna przyjęła go i dopisała do okna sprzed pół godziny:

```python
display(spark.table("workspace.zajecia6.okna_naiwne")
        .filter("od < '2026-12-19 10:15:00'").orderBy("od", "czujnik"))
```

```text
+-------------------+-------------------+-------+--------+-------+
|                 od|                 do|czujnik|odczytow|srednia|
+-------------------+-------------------+-------+--------+-------+
|2026-12-19 10:00:00|2026-12-19 10:05:00|     C1|       3|    4.2|
|2026-12-19 10:00:00|2026-12-19 10:05:00|     M1|       3|  -18.1|
|2026-12-19 10:05:00|2026-12-19 10:10:00|     C1|       3|   4.33|
|2026-12-19 10:05:00|2026-12-19 10:10:00|     M1|       2|  -18.1|
|2026-12-19 10:10:00|2026-12-19 10:15:00|     C1|       3|   7.27|
|2026-12-19 10:10:00|2026-12-19 10:15:00|     M1|       3|  -18.1|
+-------------------+-------------------+-------+--------+-------+
```

```python
display(spark.table("workspace.zajecia6.okna_czujnikow").orderBy("od", "miejsce"))
```

```text
+-------------------+-------------------+-----------------+--------+-------+-----+
|                 od|                 do|          miejsce|odczytow|srednia|alarm|
+-------------------+-------------------+-----------------+--------+-------+-----+
|2026-12-19 10:00:00|2026-12-19 10:05:00|chłodnia — nabiał|       3|    4.2|false|
|2026-12-19 10:00:00|2026-12-19 10:05:00|   mroźnia — lody|       2| -18.15|false|
|2026-12-19 10:05:00|2026-12-19 10:10:00|chłodnia — nabiał|       2|   4.35|false|
|2026-12-19 10:05:00|2026-12-19 10:10:00|   mroźnia — lody|       2|  -18.1|false|
|2026-12-19 10:10:00|2026-12-19 10:15:00|chłodnia — nabiał|       3|   7.27| true|
|2026-12-19 10:10:00|2026-12-19 10:15:00|   mroźnia — lody|       3|  -18.1|false|
+-------------------+-------------------+-----------------+--------+-------+-----+
```

Watermark przesunął się na 10:18 i zamknęły się dwa kolejne okna. Chłodnia
10:05–10:10 ma 2 odczyty, a nie 3 — duplikat odpadł. Mroźnia 10:05–10:10 ma
spóźniony odczyt z fali 2, bo przyszedł w granicach watermarku. Jest też
**alarm**: drzwi chłodni otwarte o 10:10. Zwróć uwagę na cenę: alarm za okno
10:10–10:15 pojawił się dopiero po fali, która przyszła o 10:30. Na tym polega
kompromis watermarku — w zamian za pewność, że okno jest kompletne, płacimy
opóźnieniem.

### Co jest w checkpoincie

```python
print([p for p in sorted(os.listdir(f"{CHECKPOINTY}/okna_czujnikow")) if not p.startswith(".")])
```

```text
['commits', 'metadata', 'offsets', 'sources', 'state']
```

`sources` i `offsets` to odpowiednik offsetów Kafki: które pliki należały do
której mikropartii. `commits` to mikropartie zakończone. `state` to stan:
liczniki otwartych okien i identyfikatory do deduplikacji. Właśnie dlatego
checkpointu nie wolno kopiować między zapytaniami ani usuwać bez usunięcia
tabeli.

---

## Ściągawka

| Chcę… | Kod |
|---|---|
| wczytać katalog plików jako strumień | `spark.readStream.schema("id BIGINT, czas TIMESTAMP, …").json(katalog)` |
| sprawdzić, czy DataFrame to strumień | `df.isStreaming` |
| okno stałe 5-minutowe | `df.groupBy(F.window("czas", "5 minutes"))` |
| okno przesuwne | `F.window("czas", "10 minutes", "5 minutes")` |
| początek i koniec okna | `F.col("window.start")`, `F.col("window.end")` |
| ustawić watermark | `df.withWatermark("czas", "10 minutes")` |
| usunąć duplikaty w strumieniu | `df.withWatermark("czas", "10 minutes").dropDuplicates(["id", "czas"])` |
| join ze statyczną tabelą | `df.join(spark.table("workspace.zajecia6.t"), "klucz")` |
| liczyć warunkowo | `F.count_if(warunek)`, `F.sum(F.when(warunek, F.col("x")).otherwise(0))` |
| zapisać strumień do tabeli | `.writeStream.outputMode("append").option("checkpointLocation", chk).trigger(availableNow=True).toTable("t")` |
| zapisywać cały wynik za każdym razem | `.outputMode("complete")` |
| poczekać na koniec przebiegu | `q = ….toTable("t")`, potem `q.awaitTermination()` |
| ile wierszy przeczytał przebieg | `sum(p["numInputRows"] for p in q.recentProgress)` |
| ile wierszy odrzucił watermark | `sum(s["numRowsDroppedByWatermark"] for p in q.recentProgress for s in p["stateOperators"])` |
| watermark po przebiegu | `q.lastProgress["eventTime"]["watermark"]` |
| tabela w poprzedniej wersji | `SELECT * FROM t VERSION AS OF 1` (numery wersji: `DESCRIBE HISTORY t`) |
| zacząć strumień od nowa | `DROP TABLE IF EXISTS t` **i** `dbutils.fs.rm(checkpoint, True)` |

---

## Zadanie 6 — Kliknięcia w sklepie internetowym (6 pkt)

- **Czas:** maks. 45 minut
- **Środowisko:** Databricks Free Edition (notatnik, compute serverless)
- **Oddanie:** notatnik wyeksportowany jako `.ipynb` na Moodle (*File → Export →
IPython Notebook*)

Zadanie ma dwie części. Rób je po kolei i **pokaż mi wynik każdej części, gdy
będzie gotowa** — punktacja zależy od tego, ile zrobisz na zajęciach.

Sklep z kawą i herbatą z poprzednich zajęć ma sklep internetowy. Aplikacja
wysyła zdarzenia: wyświetlenie produktu, dodanie do koszyka, zakup. Zdarzenia
trafiają do wolumenu w plikach, po jednym pliku na każdą minutę. Zbudujesz
„dashboard na żywo”: ruch i sprzedaż w 5-minutowych oknach. Najpierw naiwnie,
potem porządnie — bo telefony klientów, jak czujnik w mroźni, gubią zasięg,
a aplikacja czasem wysyła to samo zdarzenie dwa razy.

### Twoje dane

Każdy ma inną godzinę i inny strumień zdarzeń — generator startuje od Twojego
numeru albumu. Pierwsza komórka notatnika (skopiuj ją w całości):

```python
import json, os, random
from datetime import datetime, timedelta
from pyspark.sql import functions as F

NR_ALBUMU = 123456                  # ← wpisz swój numer albumu
GODZINA   = 8 + NR_ALBUMU % 12      # godzina, z której są Twoje kliknięcia (8–19)

spark.sql("CREATE SCHEMA IF NOT EXISTS workspace.zajecia6")
spark.sql("CREATE VOLUME IF NOT EXISTS workspace.zajecia6.surowe")
WEJSCIE     = "/Volumes/workspace/zajecia6/surowe/klikniecia"     # tu sklep wrzuca pliki ze zdarzeniami
CHECKPOINTY = "/Volumes/workspace/zajecia6/surowe/_checkpointy"   # tu trzymaj checkpointy

spark.createDataFrame([
    (1, "Kawa ziarnista 1 kg", "kawa", 87.99),   (2, "Kawa mielona 250 g", "kawa", 24.99),
    (3, "Espresso w kapsułkach", "kawa", 32.50), (4, "Herbata zielona", "herbata", 19.90),
    (5, "Yerba mate", "herbata", 29.90),         (6, "Matcha", "herbata", 49.00),
    (7, "Czekolada gorzka", "słodycze", 7.99),   (8, "Kakao", "słodycze", 15.49),
    (9, "Pierniki", "słodycze", 12.99),          (10, "Młynek ręczny", "akcesoria", 129.00),
    (11, "Kubek termiczny", "akcesoria", 59.90), (12, "Zaparzacz", "akcesoria", 34.90),
], "id_produktu INT, nazwa STRING, kategoria STRING, cena DOUBLE"
).write.mode("overwrite").saveAsTable("workspace.zajecia6.produkty")

def _zdarzenia():
    los, start = random.Random(NR_ALBUMU), datetime(2026, 12, 19, GODZINA)
    wynik = []
    for i in range(1, 1501):
        czas = start + timedelta(seconds=los.randrange(3600))
        r = los.random()
        opoznienie = (los.randrange(60) if r < 0.90 else
                      los.randrange(120, 480) if r < 0.97 else los.randrange(900, 2400))
        zd = {"id_zdarzenia": NR_ALBUMU * 10000 + i, "czas": czas.isoformat(" "),
              "id_uzytkownika": los.randrange(1, 301), "id_produktu": los.randrange(1, 13),
              "akcja": los.choices(["wyswietlenie", "koszyk", "zakup"], [80, 14, 6])[0]}
        wynik.append((czas + timedelta(seconds=opoznienie), zd))
        if los.random() < 0.04:     # aplikacja nie dostała potwierdzenia i wysłała zdarzenie jeszcze raz
            wynik.append((czas + timedelta(seconds=opoznienie + los.randrange(60, 360)), zd))
    return sorted(wynik, key=lambda x: (x[0], x[1]["id_zdarzenia"]))

def paczka(n):
    """Sklep wrzuca do WEJSCIE paczkę n (1, 2 albo 3): jeden plik na każdą minutę, w której dotarły zdarzenia."""
    os.makedirs(WEJSCIE, exist_ok=True)
    od, do = {1: (0, 25), 2: (25, 45), 3: (45, 999)}[n]
    pliki = {}
    for dotarlo, zd in _zdarzenia():
        minuta = int((dotarlo - datetime(2026, 12, 19, GODZINA)).total_seconds() // 60)
        if od <= minuta < do:
            pliki.setdefault(dotarlo.strftime("%H-%M"), []).append(zd)
    for nazwa, zd in pliki.items():
        with open(f"{WEJSCIE}/klikniecia_{nazwa}.json", "w") as f:
            f.write("\n".join(json.dumps(z, ensure_ascii=False) for z in zd))
    print(f"Paczka {n}: {len(pliki)} plików, {sum(len(z) for z in pliki.values())} zdarzeń")

print(f"Twoje kliknięcia: 2026-12-19, godz. {GODZINA}:00–{GODZINA + 1}:00")
```

Funkcja `paczka(n)` udaje aplikację sklepu: wrzuca do wolumenu pliki
`klikniecia_GG-MM.json` z polami `id_zdarzenia`, `czas` (czas zdarzenia),
`id_uzytkownika`, `id_produktu` i `akcja` (`wyswietlenie`, `koszyk` albo
`zakup`). Paczka 1 to zdarzenia, które dotarły w pierwszych 25 minutach Twojej
godziny, paczka 2 — w kolejnych 20 minutach, a paczka 3 — cała reszta. Kodu
generatora nie musisz rozumieć. Wywołuj paczki dopiero wtedy, gdy każe Ci treść
zadania, każdą **tylko raz** i **po kolei**.

Komórka tworzy też tabelę wymiaru `workspace.zajecia6.produkty`. Swoje tabele
zapisujesz w tym samym schemacie: `okna_naiwne` i `okna_kategorie`. Rozwiązania
z cudzym numerem albumu nie zaliczam.

### Część 1 — okna i checkpoint (ok. 20 min)

1. **Pierwsza paczka.** Uruchom `paczka(1)`. Wczytaj katalog `WEJSCIE` jako
   strumień ze schematem podanym z góry. Dla każdego 5-minutowego okna czasu
   zdarzenia policz liczbę zdarzeń (`zdarzen`) i liczbę zakupów (`zakupow`).
   Zapisz wynik w trybie `complete` do tabeli `okna_naiwne` (kolumny `od`, `do`,
   `zdarzen`, `zakupow`), z checkpointem i `trigger(availableNow=True)`. Pokaż
   tabelę posortowaną według `od`.
2. **Druga paczka.** Uruchom `paczka(2)` i ten sam strumień jeszcze raz, bez zmian
   w kodzie. Pokaż, ile wierszy przeczytał ten przebieg, i porównaj z liczbą
   zdarzeń w paczce 2. Pokaż tabelę jeszcze raz.
3. **Co się zmieniło?** Zestaw tabelę po pierwszym i po drugim przebiegu (time
   travel z zajęć 4) i pokaż okna, w których zmieniła się liczba zdarzeń.
   W komórce Markdown odpowiedz na dwa pytania: dlaczego zmieniły się też okna
   z pierwszych 25 minut, skoro paczka 2 to zdarzenia, które dotarły później?
   I skąd strumień zna liczby z paczki 1, skoro w drugim przebiegu jej nie
   czytał?

### Część 2 — watermark, duplikaty i wymiar (ok. 25 min)

Tabela naiwna liczy duplikaty, a jej okna mogą się zmienić w każdej chwili —
nie wiadomo, kiedy wynik jest ostateczny. Do tego stan rośnie bez końca.

1. **Czysty strumień.** Zbuduj drugi strumień z tego samego katalogu, z **nowym**
   checkpointem: watermark 10 minut na kolumnie `czas`, usunięcie duplikatów
   (`id_zdarzenia` i `czas`), join z tabelą `produkty`. Dla każdego 5-minutowego
   okna i kategorii policz `zdarzen`, `zakupow` i `przychod` (suma `cena` dla
   zakupów). Zapisz wynik w trybie `append` do `okna_kategorie` (kolumny `od`,
   `do`, `kategoria`, `zdarzen`, `zakupow`, `przychod`) i uruchom. Pokaż tabelę
   i watermark po przebiegu. W komórce Markdown wyjaśnij, dlaczego brakuje
   w niej okien, które już są w `okna_naiwne`.
2. **Trzecia paczka.** Uruchom `paczka(3)`, a potem oba strumienie, naiwny
   i czysty, bez zmian w kodzie. Pokaż, ile wierszy przeczytał czysty strumień
   i ile z nich odrzucił watermark. Pokaż, które okna doszły do `okna_kategorie`.
3. **Naiwnie kontra czysto.** Dla okien, które są już w `okna_kategorie`, zestaw
   w jednej tabeli: `zdarzen` z `okna_naiwne`, sumę `zdarzen` ze wszystkich
   kategorii w `okna_kategorie` i różnicę. W komórce Markdown odpowiedz: skąd
   biorą się różnice? Co by się zmieniło, gdyby watermark wynosił 1 minutę,
   a co, gdyby wynosił 2 godziny?

### Wskazówki

- Ściągawka i demo są kilka sekcji wyżej. Kod z demo przeniesiesz prawie 1:1 —
  zmieniają się nazwy tabel, kolumny i agregacje.
- Schemat zdarzeń:
  `"id_zdarzenia BIGINT, czas TIMESTAMP, id_uzytkownika INT, id_produktu INT, akcja STRING"`.
- Strumień zamknij w funkcji, która po `awaitTermination()` zwraca obiekt
  zapytania — jak `licz_naiwnie()` w demo. Funkcję `podsumuj(q)` z demo możesz
  skopiować. Ostatnia mikropartia przebiegu bywa pusta (0 wierszy) — to ta,
  w której Spark tylko przesuwa watermark i zamyka okna.
- Liczba zakupów: `F.count_if(F.col("akcja") == "zakup")`. Przychód:
  `F.sum(F.when(F.col("akcja") == "zakup", F.col("cena")).otherwise(0))`,
  najlepiej zaokrąglony `F.round(…, 2)`.
- Część 1, punkt 3: numery wersji tabeli znajdziesz w
  `DESCRIBE HISTORY workspace.zajecia6.okna_naiwne`. Potem złącz
  `okna_naiwne VERSION AS OF …` z nowszą wersją po kolumnie `od`.
- Część 2, punkt 1: watermark po przebiegu jest w czasie UTC, tak samo jak
  kolumna `czas`. Porównaj go z końcami okien.
- Część 2, punkt 3: najpierw zsumuj `okna_kategorie` po `od`
  (`groupBy("od").agg(F.sum("zdarzen"))`), potem złącz z `okna_naiwne` po `od`.
  Złączenie wewnętrzne samo zostawi tylko okna zamknięte.
- **Coś poszło nie tak?** Usuń **i** tabelę, **i** jej checkpoint
  (`DROP TABLE` oraz `dbutils.fs.rm(f"{CHECKPOINTY}/okna_kategorie", True)`)
  i uruchom strumień od nowa. Pliki w `WEJSCIE` zostają. Uwaga na kolejność:
  czysty strumień ma pierwszy raz ruszyć po paczce 2, a przed paczką 3. Jeśli
  musisz go zacząć od nowa już po paczce 3, przeczyta wszystko w jednej
  mikropartii i watermark niczego nie odrzuci — napisz wtedy o tym w Markdownie.

!!! tip "Na co patrzę przy ocenie"

    Na liczby — są deterministyczne i mam funkcję, która liczy je dla każdego
    numeru albumu — oraz na odpowiedzi w komórkach Markdown. Chcę zobaczyć, że
    rozumiesz różnicę między czasem zdarzenia a czasem przetwarzania, wiesz, co
    jest w checkpoincie, i wiesz, co daje i ile kosztuje watermark.

### Punktacja (6 pkt)

| Punkty | Za co |
|---|---|
| **6 pkt** | obie części zrobione **na zajęciach** i pokazane prowadzącemu |
| **4 pkt** | jedna z dwóch części zrobiona na zajęciach |
| **2 pkt** | zadanie dokończone po zajęciach i wysłane na Moodle **w terminie** |
| **0 pkt** | brak rozwiązania albo wysłane po terminie |

Termin przesłania na Moodle: **2027-01-08** (dzień przed kolejnymi zajęciami).

!!! danger "Watermark dla rozwiązań"

    Termin działa jak watermark: rozwiązanie, które dotrze po 2027-01-08, jest
    za późne i zostaje odrzucone. Bez względu na to, jak słaby był zasięg
    w metrze.
