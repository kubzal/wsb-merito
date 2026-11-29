# Zajęcia 3

## Eksploracyjna analiza danych — zanim cokolwiek policzysz

Na zajęciach 1 i 2 dane były grzeczne: kompletne, bez literówek, każdy wiersz na
swoim miejscu. To był prezent. Prawdziwe dane przychodzą z kilku systemów naraz,
ktoś je wpisywał ręcznie, ktoś inny eksportował dwa razy, a połowa informacji
leży w innym pliku niż ta, której potrzebujesz.

Dlatego każda analiza zaczyna się od **eksploracyjnej analizy danych** (EDA,
*Exploratory Data Analysis*) — rozpoznania terenu: co tu właściwie jest, czego
brakuje, co jest podejrzane i czy w ogóle można temu ufać. Dziś cały czas
pracujemy w Pythonie — Excel zrobił swoje, a to, co dziś robimy, w arkuszu byłoby
drogą przez mękę.

Po dzisiejszych zajęciach będziesz w stanie:

- przeprowadzić przegląd jakości danych: duplikaty, niespójne zapisy, wartości
  niemożliwe,
- policzyć braki danych, sprawdzić, **gdzie** występują, i świadomie zdecydować,
  co z nimi zrobić,
- połączyć dwie tabele (`merge`) i sprawdzić, czy połączenie niczego nie zepsuło,
- pogrupować dane i policzyć wskaźniki, które da się porównywać,
- zamienić tabelę liczb w rekomendację biznesową — razem z jej ograniczeniami.

!!! tip "Przykłady z zajęć w Colabie"

    Cały materiał jest też w gotowym notatniku — z kodem do uruchomienia.
    Otwórz go i uruchamiaj komórki po kolei, czytając materiał. Żeby zachować
    swoje zmiany, zapisz kopię: **Plik → Zapisz kopię na Dysku**.

    [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kubzal/wsb-merito/blob/main/notebooks/semestr_zimowy_2026_27/data_science/zajecia_3.ipynb)

---

## Plan na dziś

| Blok | Czas |
|---|---|
| Po co EDA — rozpoznanie terenu | 10 min |
| Jakość danych: duplikaty, literówki, wartości niemożliwe | 25 min |
| Braki danych — ile, gdzie i co z nimi zrobić | 20 min |
| Przerwa | 10 min |
| Łączenie zbiorów — `merge` | 25 min |
| Grupowanie i wnioski biznesowe | 25 min |
| Od opisu do prognozy | 5 min |
| **Zadanie 3** | **60 min** |

---

## Po co EDA

W analizie danych obowiązuje stara zasada: **śmieci na wejściu, śmieci na
wyjściu** (*garbage in, garbage out*). Najlepsza tabela przestawna i najładniejszy
wykres nie pomogą, jeśli połowa klientów jest policzona dwa razy, a Warszawa
występuje w danych jako trzy różne miasta.

EDA to lista pytań, którą zadajesz każdemu nowemu zbiorowi danych, **zanim**
zaczniesz odpowiadać na pytanie biznesowe:

1. Ile jest wierszy i kolumn? Jakiego typu są kolumny?
2. Czy są **duplikaty**?
3. Czy kategorie są zapisane **spójnie**?
4. Czy są wartości **niemożliwe**?
5. Ile jest **braków** — i gdzie?
6. Czy po **połączeniu** tabel liczba wierszy się zgadza?
7. Dopiero teraz: **grupy, wskaźniki, wnioski**.

Zwykle zajmuje to więcej czasu niż sama analiza. Tak ma być.

### Dane, na których pracujemy

Sklep internetowy z artykułami sportowymi. Dział marketingu pozyskuje klientów
czterema kanałami i właśnie przygotowuje budżet na przyszły rok. Kierowniczka
marketingu mówi: **„Facebook daje nam najwięcej klientów i to najtaniej —
przesuńmy tam pieniądze z pozostałych kanałów"**. Sprawdzimy, czy ma rację.

Dwa pliki:

- :material-file-delimited: [**klienci_2026.csv**](dane/klienci_2026.csv) —
  klienci zarejestrowani w 2025 roku
- :material-file-delimited: [**zamowienia_2026.csv**](dane/zamowienia_2026.csv) —
  ich zamówienia do końca października 2026

| Kolumna | Co oznacza |
|---|---|
| `klient_id` | identyfikator klienta |
| `data_rejestracji` | kiedy klient założył konto |
| `wiek` | wiek podany przy rejestracji |
| `miasto` | miasto z adresu dostawy |
| `kanal` | skąd przyszedł: Facebook, Google, polecenie, influencer |

| Kolumna | Co oznacza |
|---|---|
| `zamowienie_id` | identyfikator zamówienia |
| `klient_id` | kto zamówił |
| `data` | data zamówienia |
| `wartosc` | wartość zamówienia (zł) |

Zwróć uwagę, że oba pliki mają kolumnę `klient_id`. To nie przypadek — po niej
będziemy je łączyć.

---

## Jakość danych

### Pierwsze spojrzenie

```python
import pandas as pd
import matplotlib.pyplot as plt

URL = "https://kubzal.github.io/wsb-merito/semestr_zimowy_2026_27/data_science/dane/klienci_2026.csv"
klienci = pd.read_csv(URL, parse_dates=["data_rejestracji"])

klienci.head()
```

```text
  klient_id data_rejestracji  wiek    miasto      kanal
0     K0834       2025-06-11   NaN  Warszawa     Google
1     K0301       2025-01-28   NaN  Warszawa   Facebook
2     K1039       2025-06-27  18.0    Kraków   Facebook
3     K0840       2025-09-29   NaN    Poznań   Facebook
4     K0236       2025-07-07  61.0      inne  polecenie
```

`NaN` w kolumnie `wiek` to **brak danych** (*Not a Number*) — w pliku CSV ta
komórka była po prostu pusta. Zajmiemy się nimi za chwilę.

```python
klienci.info()
```

```text
<class 'pandas.DataFrame'>
RangeIndex: 1212 entries, 0 to 1211
Data columns (total 5 columns):
 #   Column            Non-Null Count  Dtype
---  ------            --------------  -----
 0   klient_id         1212 non-null   str
 1   data_rejestracji  1212 non-null   datetime64[us]
 2   wiek              912 non-null    float64
 3   miasto            1212 non-null   str
 4   kanal             1212 non-null   str
dtypes: datetime64[us](1), float64(1), str(3)
memory usage: 47.5 KB
```

Z `info()` od razu wiadomo trzy rzeczy:

- 1212 wierszy — tyle mamy rekordów (czy tyle mamy klientów, to inna sprawa),
- `wiek` ma tylko 912 niepustych wartości, czyli **300 braków**,
- `wiek` jest typu `float64`, a nie `int64` — choć wiek to liczby całkowite.
  Kolumna liczb całkowitych z brakami zawsze zamienia się na zmiennoprzecinkową,
  bo `NaN` jest technicznie liczbą zmiennoprzecinkową. Stąd `38.0` zamiast `38`.

### Duplikaty

```python
klienci.duplicated().sum()
```

```text
12
```

`duplicated()` zaznacza każdy wiersz, który jest **identyczną kopią** jakiegoś
wcześniejszego, a `sum()` je liczy (`True` liczy się jako 1). Zobaczmy kilka —
`keep=False` zaznacza obie kopie, a sortowanie stawia je obok siebie:

```python
klienci[klienci.duplicated(keep=False)].sort_values("klient_id").head(6)
```

```text
     klient_id data_rejestracji  wiek    miasto       kanal
106      K0270       2025-04-03   NaN      inne    Facebook
109      K0270       2025-04-03   NaN      inne    Facebook
1064     K0291       2025-10-25  38.0    Kraków      Google
454      K0291       2025-10-25  38.0    Kraków      Google
56       K0344       2025-06-21  28.0  Warszawa  influencer
504      K0344       2025-06-21  28.0  Warszawa  influencer
```

Ten sam klient, ta sama data, to samo wszystko — najpewniej import z dwóch
systemów. Usuwamy:

```python
klienci = klienci.drop_duplicates()
klienci.shape
```

```text
(1200, 5)
```

1200 klientów. Gdybyśmy tego nie zrobili, 12 osób liczyłoby się podwójnie —
a po połączeniu z zamówieniami podwoiłyby się także ich zakupy.

!!! note "Duplikat to nie zawsze identyczny wiersz"

    `duplicated()` szuka kopii **całego wiersza**. Czasem ten sam klient trafia do
    danych dwa razy z innym adresem albo inną datą — wtedy całe wiersze się
    różnią, ale identyfikator się powtarza. Dlatego sprawdź też sam klucz:
    `klienci["klient_id"].duplicated().sum()`. U nas po usunięciu kopii wychodzi
    **0** — każdy klient jest raz.

### Niespójne zapisy

```python
klienci["miasto"].value_counts()
```

```text
miasto
inne         383
Warszawa     258
Kraków       152
Wrocław      114
Poznań       105
Gdańsk        80
Łódź          78
Krakow         9
warszawa       9
Warszawa       8
WARSZAWA       4
Name: count, dtype: int64
```

Policz Warszawy. `Warszawa`, `warszawa`, `WARSZAWA` — a do tego **dwie** pozycje
`Warszawa`, które wyglądają identycznie. Jedna z nich ma na końcu spację:
`"Warszawa "`. Dla człowieka to to samo miasto, dla komputera — cztery różne
napisy. Plus `Krakow` bez ogonka.

Gdybyśmy teraz policzyli klientów według miast, Warszawa straciłaby 21 osób,
a Kraków 9. Naprawiamy:

```python
klienci["miasto"] = klienci["miasto"].str.strip().str.title()
klienci["miasto"] = klienci["miasto"].replace({"Krakow": "Kraków"})

klienci["miasto"].value_counts()
```

```text
miasto
Inne        383
Warszawa    279
Kraków      161
Wrocław     114
Poznań      105
Gdańsk       80
Łódź         78
Name: count, dtype: int64
```

- `.str` daje dostęp do operacji na tekście — tak jak `.dt` dawało dostęp do
  części daty,
- `.str.strip()` obcina spacje z początku i końca,
- `.str.title()` zamienia na „Wielka Litera Na Początku Słowa" — dlatego `inne`
  zmieniło się w `Inne`,
- `.replace({...})` zamienia konkretne wartości na inne — na literówki, których
  nie da się poprawić automatycznie.

!!! tip "To samo w Excelu"

    `=USUŃ.ZBĘDNE.ODSTĘPY(D2)` obcina spacje, `=Z.WIELKIEJ.LITERY(D2)` robi to
    samo co `title()`, a *Narzędzia główne → Znajdź i zamień* to `replace`.
    Tylko że w Pythonie zostaje ślad, co dokładnie poprawiłeś.

### Wartości niemożliwe

```python
klienci["wiek"].describe()
```

```text
count    901.000000
mean      34.896781
std       10.980761
min        0.000000
25%       28.000000
50%       34.000000
75%       41.000000
max      150.000000
Name: wiek, dtype: float64
```

Najmłodszy klient ma **0 lat**, najstarszy **150**. Żadne z nich nie kupuje
butów do biegania. Kto jeszcze odstaje?

```python
niemozliwy = (klienci["wiek"] < 18) | (klienci["wiek"] > 100)

klienci[niemozliwy]
```

```text
    klient_id data_rejestracji   wiek  miasto      kanal
13      K0525       2025-12-12    0.0    Inne     Google
150     K0353       2025-12-22  150.0  Kraków     Google
175     K0617       2025-03-19    0.0  Poznań     Google
299     K0345       2025-03-08    3.0    Inne  polecenie
```

Cztery osoby: dwa zera, trzylatek i stupięćdziesięciolatek. To typowe literówki
w formularzu (albo żarty). Prawdziwego wieku tych osób nie znamy — więc uczciwie
będzie zapisać go jako **brak**, a nie zgadywać:

```python
klienci.loc[niemozliwy, "wiek"] = None

klienci["wiek"].describe()
```

```text
count    897.000000
mean      34.881828
std       10.122987
min       18.000000
25%       28.000000
50%       34.000000
75%       41.000000
max       69.000000
Name: wiek, dtype: float64
```

`klienci.loc[wiersze, kolumna] = wartość` czytaj jak zdanie: *w tych wierszach,
w tej kolumnie, wpisz to*. `None` w kolumnie liczbowej zamienia się w `NaN`.
Teraz wiek mieści się między 18 a 69 lat. Średnia prawie się nie zmieniła (zera
i 150 akurat się zniosły), ale odchylenie standardowe spadło z 11 do 10 lat —
cztery błędne wartości sztucznie rozciągały rozkład w obie strony.

!!! warning "Niemożliwe to nie to samo co odstające"

    Na zajęciach 2 gospodarstwo z dochodem 68 000 zł było **odstające, ale
    prawdziwe** — zostawiliśmy je. Wiek 150 lat jest **niemożliwy** — to błąd.
    Granicę wyznacza wiedza o świecie, nie statystyka: musisz wiedzieć, jakie
    wartości są w ogóle możliwe dla danej kolumny.

---

## Braki danych

### Ile ich jest

```python
klienci.isna().sum()
```

```text
klient_id             0
data_rejestracji      0
wiek                303
miasto                0
kanal                 0
dtype: int64
```

`isna()` zamienia każdą komórkę na `True` (brak) albo `False` (jest wartość),
a `sum()` liczy braki w każdej kolumnie. Brakuje wieku u 303 klientów — to
puste komórki z pliku plus 4 niemożliwe wartości, które sami przed chwilą
wyczyściliśmy. Procentowo:

```python
(klienci.isna().mean() * 100).round(1)
```

```text
klient_id            0.0
data_rejestracji     0.0
wiek                25.2
miasto               0.0
kanal                0.0
dtype: float64
```

Średnia z `True`/`False` to **odsetek** wartości `True` — tu: odsetek braków.
Ten trik przyda się jeszcze nie raz.

### Gdzie są braki — najważniejsze pytanie

Ćwierć klientów bez wieku to dużo. Ale ważniejsze od tego, **ile** jest braków,
jest to, **gdzie** są. Sprawdźmy, czy braki rozkładają się równo między kanały:

```python
klienci["brak_wieku"] = klienci["wiek"].isna()

klienci.groupby("kanal")["brak_wieku"].mean().round(2)
```

```text
kanal
Facebook      0.55
Google        0.03
influencer    0.05
polecenie     0.05
Name: brak_wieku, dtype: float64
```

Wcale nie równo. U klientów z Google, poleceń i influencerów brakuje wieku
u 2–5%. U klientów z **Facebooka — u ponad połowy**. Wyjaśnienie jest proste:
kto zakłada konto przez „Zaloguj się z Facebookiem", nie wypełnia formularza,
a Facebook nie przekazuje sklepowi wieku.

To znaczy, że braki **nie są przypadkowe** — wiążą się z kanałem, który właśnie
chcemy oceniać. I tu czai się pułapka.

### Co zrobić z brakami

Najprostsza metoda, polecana w co drugim poradniku — wyrzucić wiersze z brakami:

```python
print(klienci["kanal"].value_counts())
print(klienci.dropna()["kanal"].value_counts())
```

```text
kanal
Facebook      499
Google        383
influencer    170
polecenie     148
Name: count, dtype: int64
kanal
Google        371
Facebook      224
influencer    162
polecenie     140
Name: count, dtype: int64
```

`dropna()` usuwa każdy wiersz, w którym brakuje czegokolwiek. Z 1200 klientów
zostaje 897 — ale nie po równo: Facebook traci **ponad połowę** klientów, a inne
kanały prawie nic. Każde porównanie kanałów na takich danych byłoby fałszywe,
zanim w ogóle zaczęlibyśmy liczyć. A przecież tym klientom nie brakuje niczego,
co jest potrzebne do oceny kanału — nie znamy tylko ich wieku.

Masz trzy możliwości:

| Co robimy | Jak | Kiedy ma sens |
|---|---|---|
| **usuwamy wiersze** | `df.dropna(subset=["wiek"])` | braków jest mało i są przypadkowe |
| **uzupełniamy** | `df["wiek"].fillna(df["wiek"].median())` | brakuje niewiele, a dalsza metoda nie znosi braków (np. niektóre modele ML) |
| **zostawiamy** | nic nie robimy | gdy brakująca kolumna nie jest potrzebna albo pandas sam sobie z nią radzi |

My **zostawiamy**. Wiek nie jest potrzebny do oceny kanałów, a tam, gdzie będzie
potrzebny, pandas sam pominie braki — `mean()`, `median()` czy `describe()`
liczą tylko z dostępnych wartości.

!!! warning "Uzupełnianie też zniekształca"

    Gdybyśmy uzupełnili braki medianą, 303 klientów miałoby nagle dokładnie
    34 lata. Histogram wieku dostałby gigantyczny słupek przy 34, a różnice
    między kanałami by się rozmyły. Uzupełniona wartość to **zgadywanie** —
    zawsze napisz, że to zrobiłeś.

!!! quote "Brak danych to też informacja"

    Zanim cokolwiek zrobisz z brakami, zapytaj: **dlaczego ich brakuje?** Tu
    odpowiedź („logowanie przez Facebook") powiedziała nam więcej o kanałach niż
    sam wiek. Jeśli usuwasz albo uzupełniasz braki — napisz **co**, **ile**
    i **dlaczego**, tak samo jak przy wartościach odstających.

---

## Przerwa — 10 minut

---

## Łączenie zbiorów

Mamy klientów, ale nie wiemy, ile kupili — to jest w drugim pliku:

```python
URL = "https://kubzal.github.io/wsb-merito/semestr_zimowy_2026_27/data_science/dane/zamowienia_2026.csv"
zamowienia = pd.read_csv(URL, parse_dates=["data"])

print(zamowienia.shape)
zamowienia.head()
```

```text
(2339, 4)
  zamowienie_id klient_id       data  wartosc
0        Z00001     K0942 2025-01-09   105.35
1        Z00002     K1174 2025-01-11   290.77
2        Z00003     K1036 2025-01-13   159.64
3        Z00004     K0170 2025-01-17   182.81
4        Z00005     K0745 2025-01-21   254.84
```

2339 zamówień. Każde ma `klient_id` — jeden klient może mieć wiele zamówień,
a może nie mieć żadnego.

### Krok 1: jeden wiersz na klienta

Chcemy dopisać każdemu klientowi, ile razy kupił i za ile. Najpierw streszczamy
zamówienia do **jednego wiersza na klienta**:

```python
na_klienta = zamowienia.groupby("klient_id").agg(
    liczba_zamowien=("zamowienie_id", "count"),
    przychod=("wartosc", "sum"),
).reset_index()

na_klienta.head()
```

```text
  klient_id  liczba_zamowien  przychod
0     K0001                6   1251.71
1     K0002                6    796.14
2     K0003                4    544.88
3     K0004                2    197.85
4     K0005                4    647.08
```

Dwie nowe rzeczy:

- `agg(nowa_nazwa=("kolumna", "funkcja"))` — `agg` z **nazwami**. Każda linijka to
  jedna kolumna wyniku: jak ma się nazywać, z której kolumny ją policzyć i jaką
  funkcją. Czytelniej niż `agg(["count", "sum"])` i można liczyć różne rzeczy
  z różnych kolumn.
- `reset_index()` — po `groupby` identyfikator klienta ląduje w indeksie;
  `reset_index()` robi z niego z powrotem zwykłą kolumnę, po której da się łączyć.

```python
len(na_klienta)
```

```text
918
```

Zamówienia złożyło 918 klientów z 1200. Pozostałych 282 założyło konto i nigdy
nic nie kupiło — w tabeli `na_klienta` ich nie ma.

### Krok 2: `merge`

```python
df = klienci.merge(na_klienta, on="klient_id", how="left")

print(df.shape)
df.head()
```

```text
(1200, 8)
  klient_id data_rejestracji  wiek    miasto      kanal  brak_wieku  \
0     K0834       2025-06-11   NaN  Warszawa     Google        True
1     K0301       2025-01-28   NaN  Warszawa   Facebook        True
2     K1039       2025-06-27  18.0    Kraków   Facebook       False
3     K0840       2025-09-29   NaN    Poznań   Facebook        True
4     K0236       2025-07-07  61.0      Inne  polecenie       False

   liczba_zamowien  przychod
0              2.0    695.63
1              NaN       NaN
2              NaN       NaN
3              1.0    214.78
4              5.0   1049.42
```

`merge` to odpowiednik `WYSZUKAJ.PIONOWO` (albo `X.WYSZUKAJ`) z Excela: do każdego
klienta z lewej tabeli dociąga pasujący wiersz z prawej, po wspólnej kolumnie
`on="klient_id"`. Tylko że robi to dla wszystkich kolumn naraz i bez przeciągania
formuły.

**Sprawdzenie numer jeden po każdym łączeniu: liczba wierszy.** Było 1200
klientów, jest 1200 wierszy — dobrze. Gdyby wyszło więcej, znaczyłoby to, że
jakiś klient pasuje do kilku wierszy z prawej tabeli (np. przez duplikaty)
i jego dane się powieliły.

Argument `how` decyduje, co z wierszami bez pary:

| `how=` | Co zostaje | U nas |
|---|---|---|
| `"left"` | **wszystkie** wiersze z lewej tabeli, brakujące dane z prawej jako `NaN` | 1200 klientów, w tym 282 bez zamówień |
| `"inner"` (domyślnie) | tylko wiersze, które mają parę w obu tabelach | 918 — znikają klienci, którzy nic nie kupili |

Gdybyśmy zapomnieli o `how="left"`, zgubilibyśmy 282 klientów, którzy nic nie
kupili — a to akurat **najważniejsza** informacja o jakości kanału.

### `NaN` po łączeniu znaczy co innego

Klienci bez zamówień mają teraz `NaN` w `liczba_zamowien` i `przychod`. Ale to
nie jest „nie wiemy" jak przy wieku — **wiemy** dokładnie: nie kupili nic. Tu
brak oznacza zero:

```python
df[["liczba_zamowien", "przychod"]] = df[["liczba_zamowien", "przychod"]].fillna(0)

df[["liczba_zamowien", "przychod"]].describe().round(2)
```

```text
       liczba_zamowien  przychod
count          1200.00   1200.00
mean              1.95    340.02
std               1.83    342.99
min               0.00      0.00
25%               1.00     61.06
50%               2.00    253.80
75%               3.00    523.64
max              11.00   2276.72
```

!!! danger "Zanim uzupełnisz zerem, zapytaj, co znaczy brak"

    Brak wieku = **nie wiemy**, ile klient ma lat → zostawiamy `NaN`.
    Brak zamówień po łączeniu = **wiemy**, że klient nic nie kupił → wpisujemy 0.
    Brak przychodu, bo kasa się zepsuła = **nie wiemy**, ile sklep sprzedał →
    zero byłoby kłamstwem. Ta sama komórka `NaN`, trzy różne historie.

### Trzecia tabela: koszty kanałów

Od działu marketingu dostajemy jeszcze średni koszt pozyskania jednego klienta
w każdym kanale (reklamy, prowizje dla influencerów, bon dla polecającego).
To tylko cztery liczby — wpisujemy je ręcznie, jak fundusze na zajęciach 2:

```python
koszty = pd.DataFrame({
    "kanal": ["Facebook", "Google", "polecenie", "influencer"],
    "koszt_pozyskania": [30, 65, 40, 90],
})

df = df.merge(koszty, on="kanal", how="left")
df.shape
```

```text
(1200, 9)
```

Nadal 1200 wierszy. Każdy klient ma teraz dopisany koszt swojego kanału.

---

## Grupowanie i wnioski biznesowe

### Wskaźniki zamiast sum

Wracamy do pytania kierowniczki marketingu. Dla każdego kanału liczymy, ilu
przyniósł klientów, jaki odsetek z nich cokolwiek kupił i ile średnio wydali:

```python
df["kupil"] = df["liczba_zamowien"] > 0

kanaly = df.groupby("kanal").agg(
    klienci=("klient_id", "count"),
    odsetek_kupujacych=("kupil", "mean"),
    przychod_na_klienta=("przychod", "mean"),
    koszt_pozyskania=("koszt_pozyskania", "first"),
)
kanaly["przychod_na_1_zl"] = kanaly["przychod_na_klienta"] / kanaly["koszt_pozyskania"]

kanaly.sort_values("przychod_na_1_zl", ascending=False).round(2)
```

```text
            klienci  odsetek_kupujacych  przychod_na_klienta  \
kanal
polecenie       148                0.99               728.30
Google          383                0.94               464.09
Facebook        499                0.57               154.87
influencer      170                0.77               265.94

            koszt_pozyskania  przychod_na_1_zl
kanal
polecenie                 40             18.21
Google                    65              7.14
Facebook                  30              5.16
influencer                90              2.95
```

- `("kupil", "mean")` — znowu średnia z `True`/`False`, czyli **odsetek**
  klientów, którzy coś kupili,
- `("koszt_pozyskania", "first")` — koszt jest taki sam dla całego kanału,
  więc bierzemy pierwszą wartość z grupy,
- `przychod_na_1_zl` — ile złotych przychodu przyniósł każdy złoty wydany na
  pozyskanie klienta.

Czytamy wiersz po wierszu:

- **Facebook** rzeczywiście daje najwięcej klientów (499) i najtaniej (30 zł). Ale
  **43% z nich nie kupiło nic**, a przeciętny klient wydał niecałe 155 zł.
  Każda złotówka wydana na Facebooka wraca jako ok. 5 zł przychodu.
- **Polecenia** dają najmniej klientów, ale prawie każdy kupuje i wydaje średnio
  ponad 700 zł. Złotówka wraca jako **18 zł** — ponad trzy razy lepiej niż
  Facebook.
- **Influencerzy** są najdrożsi, a ich klienci kupują przeciętnie — najgorszy
  zwrot ze wszystkich.

```python
kanaly["przychod_na_1_zl"].sort_values().plot.barh(
    figsize=(9, 4), title="Polecenia zarabiają najwięcej na każdej złotówce kosztu"
)
plt.xlabel("przychód na 1 zł kosztu pozyskania [zł]")
plt.ylabel("")
```

![Przychód na 1 zł kosztu pozyskania w czterech kanałach](obrazki/zajecia_3_kanaly.png)

`barh` to wykres słupkowy poziomy — wygodny, gdy etykiety są dłuższe niż jedno
słowo. Zwróć uwagę na tytuł: mówi wniosek, a nie „Wykres 1".

!!! warning "Porównuj wskaźniki, nie sumy"

    Kierowniczka marketingu patrzyła na **liczbę** klientów — i według tej miary
    Facebook wygrywa. Ale sumy (klientów, przychodu, czegokolwiek) rosną po
    prostu z wielkością grupy: wygrałby każdy kanał, do którego wrzucono
    najwięcej pieniędzy. Przy grupach różnej wielkości porównuj **średnie,
    odsetki i wskaźniki na jednostkę**: na klienta, na złotówkę, na metr
    kwadratowy.

### Grupy z liczb — `pd.cut`

A kim są ci klienci? Wiek to liczba, ale do porównań wygodniej mieć **grupy
wiekowe**:

```python
df["grupa_wiekowa"] = pd.cut(
    df["wiek"],
    bins=[17, 25, 35, 50, 100],
    labels=["18–25", "26–35", "36–50", "51+"],
)

pd.crosstab(df["kanal"], df["grupa_wiekowa"], normalize="index").round(2)
```

```text
grupa_wiekowa  18–25  26–35  36–50   51+
kanal
Facebook        0.19   0.30   0.42  0.09
Google          0.14   0.33   0.46  0.08
influencer      0.29   0.64   0.07  0.00
polecenie       0.15   0.29   0.43  0.13
```

- `pd.cut` tnie liczby na przedziały: `bins=[17, 25, …]` znaczy „od 18 do 25",
  „od 26 do 35" itd. (lewy koniec nie wchodzi, prawy wchodzi).
- `pd.crosstab` to tabela przestawna, która **liczy wystąpienia** — kanał
  w wierszach, grupa wiekowa w kolumnach. `normalize="index"` zamienia liczby na
  udziały w wierszu, żeby kanały różnej wielkości dało się porównać.

Od razu widać, że influencerzy docierają do najmłodszych — ponad 90% ich
klientów ma najwyżej 35 lat, podczas gdy w pozostałych kanałach mniej niż
połowa. Jeśli sklep chce dotrzeć do tej grupy, influencerzy mogą
mieć sens mimo słabego zwrotu. To już decyzja biznesowa, nie statystyczna.

!!! note "Wiersz Facebooka opiera się na połowie klientów"

    `pd.cut` zostawia `NaN` tam, gdzie brakowało wieku, a `crosstab` je pomija.
    Struktura wieku Facebooka jest więc policzona na niecałej połowie jego
    klientów — tych, którzy podali wiek przy rejestracji. Przy raportowaniu
    trzeba to zaznaczyć.

### Wniosek dla marketingu

!!! success "Rekomendacja"

    Facebook rzeczywiście daje najwięcej klientów najniższym kosztem — ale
    43% z nich nigdy nic nie kupuje, a każda złotówka wydana na ten kanał wraca
    jako ok. 5 zł przychodu. Polecenia dają ponad trzy razy więcej (18 zł na
    złotówkę), bo polecony klient prawie zawsze kupuje i robi to regularnie.
    **Nie przesuwamy budżetu na Facebooka** — warto raczej rozbudować program
    poleceń. Kampanie z influencerami mają najgorszy zwrot i ograniczylibyśmy je
    do działań skierowanych do najmłodszych klientów.

Dobra rekomendacja mówi też, **czego nie wiemy**:

- liczyliśmy **przychód**, a nie zysk — jeśli klienci z różnych kanałów kupują
  produkty o różnej marży, ranking może się zmienić,
- koszt pozyskania to średnia od działu marketingu — nie sprawdzaliśmy, jak go
  policzono,
- dane obejmują klientów z jednego roku; nie wiemy, czy w kolejnym roku polecenia
  dałyby się „skalować" bez utraty jakości klientów.

---

## Od opisu do prognozy

Wszystko, co robiliśmy przez trzy zajęcia, odpowiada na pytanie **„co się
wydarzyło?"**. Ten rodzaj analizy nazywa się **analityką opisową** (*descriptive
analytics*). Ale biznes zwykle chce wiedzieć coś innego:

| Analityka opisowa | Analityka predykcyjna |
|---|---|
| Co się wydarzyło? | Co się prawdopodobnie wydarzy? |
| Który kanał przyniósł najlepszych klientów? | Czy **ten nowy** klient coś kupi? |
| Ilu klientów przestało kupować? | **Który** klient przestanie kupować w przyszłym miesiącu? |
| średnie, grupy, wykresy | modele uczenia maszynowego |

Żeby przewidywać, potrzebujemy dokładnie tego, co dziś zbudowaliśmy: czystej
tabeli, w której jeden wiersz to jeden klient, a w kolumnach są informacje o nim
i to, co chcemy przewidzieć. Tym zajmiemy się na ostatnich zajęciach.

---

## Ściągawka

| Chcę… | Python (pandas) | Excel |
|---|---|---|
| ile duplikatów | `df.duplicated().sum()` | *Formatowanie warunkowe → Duplikaty* |
| usunąć duplikaty | `df = df.drop_duplicates()` | *Dane → Usuń duplikaty* |
| czy klucz się powtarza | `df["id"].duplicated().sum()` | — |
| obciąć spacje | `df["k"].str.strip()` | `=USUŃ.ZBĘDNE.ODSTĘPY(A2)` |
| ujednolicić wielkość liter | `.str.title()`, `.str.upper()`, `.str.lower()` | `=Z.WIELKIEJ.LITERY(A2)`, `=LITERY.WIELKIE(A2)` |
| zamienić wartości | `df["k"].replace({"stara": "nowa"})` | *Znajdź i zamień* |
| wpisać wartość w wybrane wiersze | `df.loc[maska, "k"] = wartosc` | filtr + wpisanie |
| ile braków w kolumnach | `df.isna().sum()` | `=LICZ.PUSTE(A2:A1201)` |
| odsetek braków | `df.isna().mean() * 100` | — |
| odsetek `True` w grupach | `df.groupby("g")["czy_x"].mean()` | — |
| usunąć wiersze z brakami | `df.dropna(subset=["k"])` | filtr „(Puste)" + usunięcie |
| uzupełnić braki | `df["k"].fillna(0)` | *Znajdź i zamień* |
| `groupby` z nazwanymi kolumnami | `df.groupby("g").agg(nowa=("k", "sum"))` | tabela przestawna |
| indeks z powrotem jako kolumna | `.reset_index()` | — |
| połączyć dwie tabele | `a.merge(b, on="id", how="left")` | `=X.WYSZUKAJ(…)`, `=WYSZUKAJ.PIONOWO(…)` |
| liczby na przedziały | `pd.cut(df["k"], bins=[…], labels=[…])` | `=JEŻELI(…)` zagnieżdżone |
| tabela krzyżowa z udziałami | `pd.crosstab(df["a"], df["b"], normalize="index")` | tabela przestawna → *% sumy wiersza* |
| wykres słupkowy poziomy | `s.plot.barh()` | *Wstawianie → Słupkowy* |

!!! tip "Lista kontrolna EDA"

    Za każdym razem, gdy dostajesz nowe dane:
    `info()` → `duplicated()` → `value_counts()` na kolumnach tekstowych →
    `describe()` na liczbowych → `isna().sum()` i **gdzie** są braki →
    po `merge` sprawdź `shape` → dopiero wtedy grupy i wnioski.

---

## Zadanie 3 — Który sklep zamknąć? (12 pkt)

**Czas:** ok. 60 minut (25 min porządki + 35 min analiza)
**Oddanie:** notatnik `.ipynb` na Moodle

Właściciel sieci sześciu sklepów osiedlowych w Warszawie chce zamknąć jeden
z nich, żeby obniżyć koszty. Z raportu z systemu kasowego — suma przychodu za
pierwsze półrocze 2026 — wynika, że najsłabszy jest sklep na **Woli**. Zanim
właściciel wypowie umowę najmu, prosi Cię o sprawdzenie, czy to dobra decyzja.

Dane:

- :material-file-delimited: [**sprzedaz_sklepy_2026.csv**](dane/sprzedaz_sklepy_2026.csv) —
  dzienna sprzedaż każdego sklepu (styczeń–czerwiec 2026, bez niedziel i świąt)
- :material-file-delimited: [**sklepy_2026.csv**](dane/sklepy_2026.csv) —
  informacje o sklepach

| Kolumna | Co oznacza |
|---|---|
| `data` | dzień sprzedaży |
| `sklep_id` | identyfikator sklepu (S1–S6) |
| `przychod` | przychód sklepu w danym dniu (zł) |
| `liczba_paragonow` | ile paragonów wystawiono w danym dniu |

| Kolumna | Co oznacza |
|---|---|
| `sklep_id` | identyfikator sklepu |
| `osiedle` | gdzie jest sklep |
| `powierzchnia_m2` | powierzchnia sali sprzedaży (m²) |
| `czynsz` | miesięczny czynsz za lokal (zł) |

Rób części po kolei i **pokaż mi wynik każdej z nich, gdy będzie gotowa**.

### Część 1 — porządki w danych (ok. 25 min)

Nowy notatnik w Colabie:

```python
import pandas as pd
import matplotlib.pyplot as plt

URL = "https://kubzal.github.io/wsb-merito/semestr_zimowy_2026_27/data_science/dane/sprzedaz_sklepy_2026.csv"
sprzedaz = pd.read_csv(URL, parse_dates=["data"])
```

1. **Odtwórz raport właściciela:** suma przychodu w podziale na `sklep_id`,
   posortowana rosnąco — na surowych, jeszcze niepoprawionych danych.
2. **Przegląd jakości:** sprawdź `info()`, liczbę braków w każdej kolumnie,
   liczbę zdublowanych wierszy i `value_counts()` kolumny `sklep_id`. Usuń
   duplikaty i popraw to, co jest nie tak z identyfikatorami sklepów. Ile
   wierszy zostało?
3. **Gdzie są braki?** Sprawdź, w którym sklepie brakuje przychodu i w jakim
   okresie (pierwsza i ostatnia data z brakiem). W komórce tekstowej napisz
   2–3 zdania: czy suma przychodu to uczciwa miara do porównania sklepów —
   i dlaczego?

### Część 2 — łączenie, grupowanie, wniosek (ok. 35 min)

1. Na poprawionych danych policz dla każdego sklepu (`groupby` + `agg`
   z nazwami): **średni dzienny przychód**, **liczbę dni z danymi**, **sumę
   przychodu** i **sumę paragonów**. Dopisz kolumnę **średnia wartość paragonu**
   (suma przychodu ÷ suma paragonów).
2. Wczytaj `sklepy_2026.csv` i dołącz do wyniku (`merge`). Policz **przychód
   z m² dziennie** (średni dzienny przychód ÷ powierzchnia) oraz **czynsz jako %
   przychodu** — przyjmij 25 dni handlowych w miesiącu:
   `czynsz / (średni dzienny przychód × 25) × 100`.
3. Zbuduj tabelę przestawną: miesiąc w wierszach, sklep w kolumnach, **średni**
   dzienny przychód w wartościach — i narysuj z niej **wykres liniowy** z tytułem
   i podpisanymi osiami.
4. Na koniec dodaj **komórkę tekstową** z notatką dla właściciela (4–5 zdań):
   czy zamknąć sklep na Woli, który sklep naprawdę ma problem i od kiedy, po
   czym to widać — i czego dane nie mówią.

### Wskazówki

- Lista kontrolna EDA i ściągawka są kilka sekcji wyżej — korzystaj z nich.
- Część 1, punkt 2: jeśli `value_counts()` pokazuje siedem sklepów zamiast sześciu,
  coś jest zapisane na dwa sposoby. `.str.upper()` pomoże.
- Część 1, punkt 3: najpierw zostaw tylko wiersze z brakiem —
  `sprzedaz[sprzedaz["przychod"].isna()]` — a potem pogrupuj je po `sklep_id`
  i policz `agg(["min", "max", "count"])` na kolumnie `data`.
- **Nie uzupełniaj braków przychodu zerami.** Sklep był otwarty — nie wiemy tylko,
  ile sprzedał. `mean()` pomija braki, dlatego średnia dzienna jest tu uczciwsza
  niż suma.
- Po `groupby(...).agg(...)` dopisz `.reset_index()`, inaczej `merge` nie znajdzie
  kolumny `sklep_id`. Po `merge` sprawdź, czy nadal masz 6 wierszy.
- Miesiąc: `sprzedaz["miesiac"] = sprzedaz["data"].dt.month`. W tabeli
  przestawnej `aggfunc="mean"`. Przerwa w jednej z linii na wykresie to nie
  błąd — to braki.

!!! tip "Na co patrzę przy ocenie"

    Czy **wyczyściłeś dane, zanim zacząłeś liczyć**, i czy wniosek wynika z tego,
    co policzyłeś. Odpowiedź „zamknąć Wolę, bo ma najniższą sumę" jest zła —
    to dokładnie ten błąd, przed którym masz uchronić właściciela. Dobra notatka
    wskazuje, który sklep naprawdę słabnie, pokazuje to liczbami i uczciwie mówi,
    czego z tych danych nie da się ustalić.

### Punktacja (12 pkt)

| Punkty | Za co |
|---|---|
| **12 pkt** | obie części zrobione **na zajęciach** i pokazane prowadzącemu |
| **8 pkt** | jedna z dwóch części zrobiona **na zajęciach** i pokazana prowadzącemu |
| **4 pkt** | zadanie dokończone po zajęciach i wysłane na Moodle **w terminie** |
| **0 pkt** | brak rozwiązania albo wysłane po terminie |

Termin przesłania na Moodle: **2027-01-02** (dzień przed kolejnymi zajęciami).

!!! danger "Serio, róbcie to na zajęciach"

    Ta sama godzina pracy jest warta 12 pkt tu i teraz albo 4 pkt w domu. Mamy
    tylko cztery zadania w całym semestrze, więc każde z nich to 12% oceny
    końcowej. Jestem na sali po to, żeby Wam pomagać — korzystajcie z tego,
    zamiast walczyć z tym samym problemem wieczorem w domu.
