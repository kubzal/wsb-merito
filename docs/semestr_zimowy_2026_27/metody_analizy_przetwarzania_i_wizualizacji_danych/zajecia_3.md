# Zajęcia 3

## Eksploracyjna analiza danych (EDA)

Dane są wczytane i posprzątane. Teraz najprzyjemniejsza część: sprawdzamy, **co
z nich wynika**. Zanim ktokolwiek zbuduje model, dashboard albo prezentację dla
zarządu, ktoś musi przejrzeć dane z bliska: jakie wartości są typowe, które są
dziwne, czym różnią się grupy i co idzie w parze z czym. Ta faza ma swoją nazwę —
**eksploracyjna analiza danych** (*exploratory data analysis*, EDA).

Statystyk John Tukey, który ją wymyślił, porównywał EDA do pracy detektywa:
najpierw zbierasz ślady, a dopiero potem stawiasz komuś zarzuty. Dziś robimy
trzeci krok naszej drogi: **pozyskanie → czyszczenie → analiza → wizualizacja**.

Po dzisiejszych zajęciach będziesz w stanie:

- rozpoznać typ zmiennej i dobrać do niego statystyki,
- opisać rozkład zmiennej: średnia, mediana, odchylenie, kwartyle, skośność —
  i powiedzieć, kiedy średnia kłamie,
- czytać histogram i wykres pudełkowy (*boxplot*),
- wyznaczyć wartości odstające metodą IQR i świadomie zdecydować, co z nimi
  zrobić,
- porównywać grupy (`groupby` + `agg`, `crosstab`),
- policzyć i zinterpretować korelację — i nie wpaść w pułapkę „korelacja
  oznacza przyczynę",
- zamienić liczby we wniosek, który zrozumie ktoś, kto nie zna pandas.

!!! tip "Przykłady z zajęć w Colabie"

    Cały materiał z tej strony jest też w gotowym notatniku — z kodem do
    uruchomienia. Otwórz go i uruchamiaj komórki po kolei, czytając materiał. Żeby zachować
    swoje zmiany, zapisz kopię: **Plik → Zapisz kopię na Dysku**.

    [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kubzal/wsb-merito/blob/main/notebooks/semestr_zimowy_2026_27/metody_analizy_przetwarzania_i_wizualizacji_danych/zajecia_3.ipynb)

!!! info "Gdzie jesteśmy"

    W demo zostajemy przy wrześniowych przejazdach wypożyczalni rowerów, które
    sprzątaliśmy miesiąc temu — tym razem dostajemy je od razu czyste i z dwiema
    nowymi kolumnami. W zadaniu wracasz do sklepu „Gadżet24": zarząd ma już czysty
    eksport zamówień z tego roku i chce wiedzieć, co z niego wynika.

---

## Plan na dziś

| Blok | Czas |
|---|---|
| Przypomnienie zajęć 2 | 5 min |
| Po co EDA i jakie mamy zmienne | 5 min |
| Statystyki opisowe — położenie i rozrzut | 10 min |
| Rozkład na wykresie i wartości odstające | 15 min |
| Porównywanie grup i korelacja | 15 min |
| Przerwa | 10 min |
| **Zadanie 3** | **60 min** |
| Omówienie — kilka osób czyta swoje wnioski | 10 min |

---

## Przypomnienie — zajęcia 2

- Diagnozę zaczynamy zawsze od `info()`, `isna().sum()`, `duplicated().sum()`
  i `value_counts()` / `unique()`.
- Tekst ujednolicamy łańcuchem `.str.strip().str.title()` i słownikiem
  w `replace`, liczby i daty zamieniamy przez `to_numeric` / `to_datetime`
  z `errors="coerce"` — i zawsze sprawdzamy, co zamieniło się na brak.
- Z brakiem można zrobić trzy rzeczy: usunąć, uzupełnić, oznaczyć.
- Nowe kolumny robimy z daty (`.dt.day_of_week`), z przedziałów (`pd.cut`),
  a zestawienia „coś × coś" — tabelą przestawną (`pivot_table`).

Dziś zakładamy, że dane są czyste, i zaczynamy zadawać im pytania.

---

## Po co EDA

EDA to rozmowa z danymi, zanim zaczniesz cokolwiek „udowadniać". Odpowiada na
cztery pytania:

1. **Jak wyglądają typowe wartości?** — średnia, mediana, rozrzut.
2. **Co jest dziwne?** — wartości odstające, podejrzane skupiska, dziury.
3. **Czym różnią się grupy?** — weekend kontra dzień roboczy, rower elektryczny
   kontra klasyczny.
4. **Co idzie w parze z czym?** — dłuższy przejazd, wyższa opłata?

Przy okazji EDA bywa ostatnią linią obrony przed błędami z czyszczenia. Jeśli
coś przeoczyłeś na zajęciach 2, tu to wyjdzie: w histogramie, w maksimum
z `describe()` albo w podejrzanie wysokiej korelacji.

### Typy zmiennych

Zanim cokolwiek policzysz, ustal, z jaką zmienną masz do czynienia. Od typu
zależy, które statystyki i wykresy mają sens — średnia numeru stacji jest tak
samo bez sensu jak średnia kodu pocztowego.

| Typ | Co to jest | Przykład z naszych danych | Co liczymy |
|---|---|---|---|
| **ilościowa ciągła** | liczba, która może mieć dowolną wartość z przedziału | `dystans_km`, `temp` | średnia, mediana, odchylenie, korelacja |
| **ilościowa dyskretna** | liczba, którą się zlicza | `czas_min` (w pełnych minutach), liczba sztuk | jak wyżej |
| **jakościowa nominalna** | kategoria bez kolejności | `stacja`, `rower` | liczebność, udział, dominanta |
| **jakościowa porządkowa** | kategoria z kolejnością | taryfa „do 20 min" < „20–60 min", ocena 1–5 | liczebność, mediana |
| **logiczna** | prawda / fałsz | `weekend` | udział (`mean()` daje procent prawd) |
| **data i czas** | punkt w czasie | `start` | zakres, części daty (miesiąc, dzień tygodnia) |

`id` to liczba tylko z wyglądu. Numer przejazdu nie ma średniej — to etykieta.

---

## Dane, na których pracujemy

Te same 600 przejazdów z września 2026 co na zajęciach 2, tylko już czyste:
z prawdziwym czasem przejazdu (bez uzupełniania medianą) i z dwiema nowymi
kolumnami, które dołożył dział IT:

- :material-file-delimited: [**przejazdy_wrzesien_2026_czyste.csv**](dane/przejazdy_wrzesien_2026_czyste.csv)

| Kolumna | Co oznacza |
|---|---|
| `id` | numer przejazdu |
| `start` | data i godzina wypożyczenia |
| `stacja` | stacja, na której wypożyczono rower |
| `rower` | klasyczny albo elektryczny |
| `czas_min` | czas przejazdu w minutach |
| `dystans_km` | przejechany dystans według GPS roweru |
| `oplata` | ile klient zapłacił (pierwsze 20 minut gratis) |
| `temp` | temperatura powietrza w chwili wypożyczenia (°C) |

Parametr `parse_dates` od razu zamienia wskazane kolumny na daty — to skrót od
`pd.to_datetime` po wczytaniu, gdy wiesz, że daty są w jednym, porządnym
formacie. Kolumnę `weekend` znasz z zajęć 2:

```python
import pandas as pd

URL = "https://kubzal.github.io/wsb-merito/semestr_zimowy_2026_27/metody_analizy_przetwarzania_i_wizualizacji_danych/dane/przejazdy_wrzesien_2026_czyste.csv"
df = pd.read_csv(URL, parse_dates=["start"])
df["weekend"] = df["start"].dt.day_of_week >= 5
df.head()
```

```text
   id               start            stacja        rower  czas_min  dystans_km  oplata  temp  weekend
0   1 2026-09-01 06:09:00  Pole Mokotowskie    klasyczny         6         1.8     0.0  19.4    False
1   2 2026-09-01 06:28:00  Pole Mokotowskie  elektryczny        35        11.5     2.0  18.2    False
2   3 2026-09-01 06:53:00     Metro Centrum    klasyczny        16         4.3     0.0  17.1    False
3   4 2026-09-01 07:25:00     Metro Centrum  elektryczny        15         4.5     0.0  18.7    False
4   5 2026-09-01 08:30:00  Pole Mokotowskie    klasyczny        30         6.0     1.0  20.2    False
```

---

## Statystyki opisowe

### `describe()` — wszystko naraz

```python
df["czas_min"].describe()
```

```text
count    600.000000
mean      20.905000
std       24.551727
min        2.000000
25%        7.000000
50%       14.000000
75%       26.000000
max      220.000000
Name: czas_min, dtype: float64
```

Osiem liczb, które warto umieć przeczytać:

| Wiersz | Co to jest | Tutaj |
|---|---|---|
| `count` | ile wartości (bez braków) | 600 przejazdów |
| `mean` | **średnia** — suma podzielona przez liczbę wartości | 20,9 min |
| `std` | **odchylenie standardowe** — jak daleko, przeciętnie, wartości leżą od średniej | 24,6 min |
| `min`, `max` | najmniejsza i największa wartość | 2 i 220 min |
| `25%` | **pierwszy kwartyl (Q1)** — ćwierć wartości jest mniejsza | 7 min |
| `50%` | **mediana** — połowa wartości jest mniejsza, połowa większa | 14 min |
| `75%` | **trzeci kwartyl (Q3)** — trzy czwarte wartości jest mniejsze | 26 min |

Pierwsze, co rzuca się w oczy: odchylenie jest **większe od średniej**,
a maksimum (220 min) jest prawie 16 razy większe od mediany. To znak, że
w danych siedzi garstka bardzo długich przejazdów.

### Średnia kontra mediana

```python
print("średnia: ", round(df["czas_min"].mean(), 1))
print("mediana: ", df["czas_min"].median())
print("dominanta:", df["czas_min"].mode()[0])
```

```text
średnia:  20.9
mediana:  14.0
dominanta: 2
```

Średnia mówi 21 minut, mediana — 14. Która jest „prawdziwa"? Obie, tylko
odpowiadają na inne pytania:

- **średnia** odpowiada na pytanie „ile minut wyjeżdżono łącznie, w przeliczeniu
  na przejazd". Każda wartość ciągnie ją w swoją stronę — sam jeden przejazd
  220-minutowy podnosi średnią o jedną trzecią minuty,
- **mediana** odpowiada na pytanie „ile trwa typowy przejazd". Jest odporna na
  wartości skrajne: gdyby najdłuższy przejazd trwał 2200 minut, mediana by się
  nie ruszyła,
- **dominanta** (`mode`) to wartość najczęstsza. Dla liczb rzadko przydatna (tu
  wyszły 2 minuty — pewnie ktoś wypożyczył i od razu oddał rower), dla kategorii
  — podstawowa.

Gdy średnia wyraźnie odstaje od mediany, typową wartość opisuje **mediana**.
Klasyczny przykład z życia to zarobki: „przeciętne wynagrodzenie" podawane
w wiadomościach to średnia, którą podnoszą najlepiej zarabiający, więc
większość pracowników zarabia mniej niż ona. Mediana mówi, ile zarabia osoba
„w środku".

### Kształt rozkładu — skośność

Rozkład, w którym większość wartości jest mała, a nieliczne bardzo duże, ma
**długi prawy ogon**. Mówimy, że jest **prawostronnie skośny**. Tak wyglądają
czasy, kwoty zamówień, zarobki, ceny mieszkań — prawie wszystko, co ma dolną
granicę (zero), a nie ma górnej.

![Trzy kształty rozkładu: symetryczny, prawostronnie skośny i lewostronnie skośny, z zaznaczoną średnią i medianą](obrazki/zajecia_3_ksztalty.png)

Skośność mierzy się jedną liczbą:

```python
df["czas_min"].skew()
```

```text
np.float64(3.676964901204487)
```

| Skośność | Rozkład | Średnia a mediana |
|---|---|---|
| około 0 (od −0,5 do 0,5) | symetryczny | prawie równe |
| dodatnia | prawostronnie skośny (długi prawy ogon) | średnia > mediana |
| ujemna | lewostronnie skośny (długi lewy ogon) | średnia < mediana |

3,7 to bardzo silna skośność. Tę samą informację niesie porównanie średniej
z medianą — skośność po prostu zamyka ją w jednej liczbie.

### Statystyki w grupach

Statystyki dla całej kolumny to dopiero początek. Ciekawie robi się, gdy
porównujesz grupy — `agg` z listą funkcji liczy kilka statystyk naraz:

```python
df.groupby("rower")["czas_min"].agg(["mean", "median", "std"]).round(1)
```

```text
             mean  median   std
rower
elektryczny  27.1    18.0  29.2
klasyczny    17.8    12.0  21.2
```

Na elektrycznym jeździ się dłużej — i w obu grupach średnia wyraźnie przewyższa
medianę, więc skośność nie jest sprawą jednego typu roweru.

---

## Rozkład na wykresie

Liczby to streszczenie. Żeby zobaczyć cały rozkład, potrzebny jest wykres.
Wykresami zajmiemy się na serio na ostatnich zajęciach, dziś używamy dwóch
podstawowych z biblioteki **seaborn**.

### Histogram

**Histogram** dzieli zakres wartości na przedziały (*bins*) i pokazuje, ile
wartości wpadło do każdego z nich:

```python
import matplotlib.pyplot as plt
import seaborn as sns

sns.histplot(df["czas_min"], bins=40)
plt.axvline(df["czas_min"].mean(), color="red", label="średnia")
plt.axvline(df["czas_min"].median(), color="green", label="mediana")
plt.legend()
plt.title("Czas przejazdu")
plt.show()
```

![Histogram czasu przejazdu z zaznaczoną średnią i medianą](obrazki/zajecia_3_histogram.png)

`plt.axvline` rysuje pionową linię w podanym miejscu — tu średnią i medianę.
Widać długi prawy ogon: większość przejazdów trwa kilkanaście minut, a pojedyncze
ciągną się do prawie czterech godzin. Średnia leży na prawo od mediany, bo ogon
ciągnie ją w swoją stronę.

!!! tip "Ile przedziałów?"

    Za mało przedziałów (np. 5) ukrywa kształt, za dużo (np. 300) zamienia
    histogram w grzebień. Zacznij od domyślnego ustawienia seaborna i zmieniaj
    `bins`, aż kształt przestanie się zmieniać. Zawsze sprawdź dwa, trzy
    ustawienia, zanim wyciągniesz wniosek.

### Wykres pudełkowy

**Wykres pudełkowy** (*boxplot*) to `describe()` narysowany jedną kreską.

![Budowa wykresu pudełkowego: mediana, kwartyle, wąsy i wartości odstające](obrazki/zajecia_3_boxplot_budowa.png)

- **pudełko** sięga od Q1 do Q3, więc mieści środkową połowę wartości; jego
  długość to **rozstęp międzykwartylowy (IQR)**,
- **kreska w pudełku** to mediana,
- **wąsy** sięgają do najdalszej wartości, która leży nie dalej niż 1,5 × IQR od
  pudełka,
- **kropki** za wąsami to wartości odstające.

Prawdziwa siła boxplotu to porównywanie grup — kilka pudełek obok siebie mówi
więcej niż kilka histogramów:

```python
sns.boxplot(data=df, x="czas_min", y="rower", hue="weekend")
plt.title("Czas przejazdu według roweru i weekendu")
plt.show()
```

![Wykresy pudełkowe czasu przejazdu według typu roweru i weekendu](obrazki/zajecia_3_boxplot_grupy.png)

W weekend pudełka przesuwają się w prawo i są wyraźnie szersze — przejazdy są
dłuższe i bardziej zróżnicowane. Zwróć uwagę, że każde pudełko ma własne
granice: przejazd 50-minutowy na klasycznym rowerze jest odstający w dzień
roboczy, a w weekend — zupełnie typowy.

---

## Wartości odstające

### Metoda IQR

Wartość odstająca (*outlier*) to obserwacja, która wyraźnie nie pasuje do
reszty. „Wyraźnie" trzeba jakoś zdefiniować — najpopularniejsza definicja to ta
sama, której używa boxplot, czyli **reguła 1,5 × IQR**:

```text
IQR    = Q3 − Q1
dolna  = Q1 − 1,5 × IQR
górna  = Q3 + 1,5 × IQR
```

Wszystko poniżej dolnej albo powyżej górnej granicy jest odstające:

```python
q1 = df["czas_min"].quantile(0.25)
q3 = df["czas_min"].quantile(0.75)
iqr = q3 - q1
dolna = q1 - 1.5 * iqr
gorna = q3 + 1.5 * iqr
print(f"Q1 = {q1}, Q3 = {q3}, IQR = {iqr}")
print(f"granice: {dolna} – {gorna}")
```

```text
Q1 = 7.0, Q3 = 26.0, IQR = 19.0
granice: -21.5 – 54.5
```

Dolna granica wyszła ujemna, a przejazd nie trwa mniej niż zero minut — z dołu
nic nie odstaje. Typowe przy rozkładach prawostronnie skośnych. Filtrujemy więc
w praktyce tylko górę:

```python
odstajace = df[(df["czas_min"] < dolna) | (df["czas_min"] > gorna)]
print(len(odstajace), "przejazdów odstających")
odstajace.sort_values("czas_min", ascending=False).head()
```

```text
38 przejazdów odstających
      id               start            stacja        rower  czas_min  dystans_km  oplata  temp  weekend
91    92 2026-09-05 20:38:00      Plac Wilsona    klasyczny       220        29.0    16.0  23.7     True
380  381 2026-09-19 15:13:00  Stadion Narodowy  elektryczny       209        19.0    32.0  22.2     True
96    97 2026-09-06 09:49:00  Stadion Narodowy    klasyczny       167        18.7     9.0  21.0     True
239  240 2026-09-12 14:39:00      Plac Wilsona    klasyczny       156        16.7     9.0  26.0     True
407  408 2026-09-20 16:22:00      Plac Wilsona  elektryczny       141        16.4    18.0  23.6     True
```

### Zostawić, usunąć czy przyciąć?

To najważniejsze pytanie tej części — i nie ma na nie automatycznej odpowiedzi.
Reguła IQR mówi tylko, że wartość jest **nietypowa**. Nie mówi, że jest **zła**.
Najpierw sprawdź, kim są te przejazdy:

```python
print("w weekend:", odstajace["weekend"].mean().round(2), " (wszystkie przejazdy:", df["weekend"].mean().round(2), ")")
print("przychód z odstających:", odstajace["oplata"].sum(), "z", df["oplata"].sum(), "zł")
```

```text
w weekend: 0.87  (wszystkie przejazdy: 0.3 )
przychód z odstających: 294.0 z 526.0 zł
```

87% odstających przejazdów to weekend, a dystans rośnie razem z czasem — to
nie awaria systemu, tylko weekendowe wycieczki. I to one przynoszą **ponad
połowę przychodu** (294 z 526 zł). Usunięcie ich jako „błędów" byłoby
katastrofą: raport pokazałby, że wypożyczalnia prawie nie zarabia.

| Co zrobić | Kiedy | Jak |
|---|---|---|
| **usunąć** albo zamienić na brak | wartość jest **błędem**: niemożliwa (−29 min, wiek 230 lat), test systemu, pomyłka przy wpisywaniu | filtr albo `df.loc[warunek, "kol"] = np.nan` (zajęcia 2) |
| **zostawić** | wartość jest **prawdziwa**, tylko rzadka | nic nie zmieniasz, ale do opisu typowej wartości używasz mediany, a nietypowe przypadki analizujesz osobno |
| **przyciąć** (*winsoryzacja*) | wartość jest prawdziwa, ale psuje metodę wrażliwą na skrajności (np. średnią, model regresji) | `df["kol"].clip(upper=gorna)` — wszystko powyżej granicy zamienia się na granicę |

Jak bardzo każda decyzja zmienia wynik?

```python
bez = df[(df["czas_min"] >= dolna) & (df["czas_min"] <= gorna)]
print("średnia — wszystkie:        ", round(df["czas_min"].mean(), 1))
print("średnia — bez odstających:  ", round(bez["czas_min"].mean(), 1))
print("średnia — przycięte (clip): ", round(df["czas_min"].clip(upper=gorna).mean(), 1))
print("mediana — wszystkie:        ", df["czas_min"].median())
```

```text
średnia — wszystkie:         20.9
średnia — bez odstających:   16.1
średnia — przycięte (clip):  18.5
mediana — wszystkie:         14.0
```

Średnia skacze między 16 a 21 minutami zależnie od decyzji, a mediana stoi
w miejscu. W raporcie zawsze napisz, co zrobiłeś z wartościami odstającymi —
inaczej nikt nie odtworzy Twojej liczby.

!!! warning "Odstająca ≠ błędna"

    Reguła 1,5 × IQR to sygnał „przyjrzyj się", a nie wyrok. W rozkładach
    skośnych (kwoty, czasy, zarobki) zawsze oznaczy kilka procent wartości jako
    odstające, choć wszystkie są prawdziwe. Usuwaj tylko to, o czym wiesz, że jest
    błędem — i zapisz, dlaczego.

---

## Porównywanie grup

### `groupby` + `agg` z nazwami kolumn

Na zajęciach 1 i 2 grupowałeś z jedną funkcją. `agg` potrafi policzyć kilka
różnych statystyk dla różnych kolumn naraz i od razu nadać wynikom nazwy.
Zapis `nazwa=("kolumna", "funkcja")` czytamy: „kolumna wyniku `nazwa` to
`funkcja` policzona na `kolumnie`":

```python
df.groupby("stacja").agg(
    przejazdy=("id", "count"),
    czas_mediana=("czas_min", "median"),
    przychod=("oplata", "sum"),
).sort_values("przychod", ascending=False)
```

```text
                  przejazdy  czas_mediana  przychod
stacja
Stadion Narodowy         87          18.0     118.0
Plac Wilsona             91          14.0     102.0
Metro Centrum           150          12.0      90.0
Pole Mokotowskie         93          15.0      85.0
Dworzec Zachodni         94          11.0      78.0
Politechnika             85          13.0      53.0
```

Metro Centrum ma najwięcej przejazdów, ale dopiero trzeci przychód — to krótkie,
darmowe dojazdy. Stadion Narodowy ma o 63 przejazdy mniej, a zarabia najwięcej,
bo tam zaczynają się długie wycieczki.

### `crosstab` — ile w każdej kombinacji

`pd.crosstab` liczy, ile wierszy wpada w każdą kombinację dwóch kategorii. To
skrót od `pivot_table(..., aggfunc="count")`:

```python
pd.crosstab(df["stacja"], df["weekend"])
```

```text
weekend           False  True
stacja
Dworzec Zachodni     78     16
Metro Centrum       127     23
Plac Wilsona         59     32
Pole Mokotowskie     44     49
Politechnika         74     11
Stadion Narodowy     39     48
```

Liczebności trudno porównywać, bo stacje mają różną liczbę przejazdów.
`normalize="index"` zamienia je na udziały w każdym wierszu:

```python
pd.crosstab(df["stacja"], df["weekend"], normalize="index").round(2)
```

```text
weekend           False  True
stacja
Dworzec Zachodni   0.83   0.17
Metro Centrum      0.85   0.15
Plac Wilsona       0.65   0.35
Pole Mokotowskie   0.47   0.53
Politechnika       0.87   0.13
Stadion Narodowy   0.45   0.55
```

W całych danych na weekend przypada 30% przejazdów. Na Polu Mokotowskim
i Stadionie Narodowym — ponad połowa, na Politechnice — tylko 13%. Ten sam obraz co na mapie ciepła z zajęć 2, tylko w jednej kolumnie.

| `normalize=` | Co sumuje się do 1 | Pytanie |
|---|---|---|
| `"index"` | każdy wiersz | jaki odsetek przejazdów **tej stacji** to weekend? |
| `"columns"` | każda kolumna | jaki odsetek przejazdów **weekendowych** zaczyna się na tej stacji? |
| `"all"` | cała tabela | jaki odsetek **wszystkich** przejazdów to ta kombinacja? |

---

## Korelacja

### Wykres rozrzutu

Gdy chcesz zobaczyć, jak dwie zmienne liczbowe idą w parze, rysujesz **wykres
rozrzutu** (*scatter plot*): każdy punkt to jeden przejazd.

```python
sns.scatterplot(data=df, x="czas_min", y="dystans_km", hue="rower")
plt.title("Czas a dystans przejazdu")
plt.show()
```

![Wykres rozrzutu czasu i dystansu przejazdu z podziałem na typ roweru](obrazki/zajecia_3_rozrzut.png)

Im dłuższy przejazd, tym dłuższy dystans — punkty układają się wzdłuż linii.
Elektryki (pomarańczowe) leżą wyżej, bo jadą szybciej. A w prawym dolnym rogu
widać przejazdy długie, ale z niewielkim dystansem: weekendowe wycieczki
z postojem na lody.

### Współczynnik korelacji

**Współczynnik korelacji Pearsona** (*r*) streszcza taki wykres w jednej
liczbie od −1 do 1:

![Przykłady wykresów rozrzutu dla różnych wartości współczynnika korelacji](obrazki/zajecia_3_korelacja_przyklady.png)

| *r* | Co oznacza |
|---|---|
| 1 | idealna zależność rosnąca — punkty na jednej prostej |
| od 0,7 do 1 | silna zależność rosnąca |
| od 0,3 do 0,7 | umiarkowana |
| od −0,3 do 0,3 | słaba albo żadna **liniowa** |
| ujemne | to samo, tylko malejąco: im więcej jednego, tym mniej drugiego |

Progi są umowne — w różnych dziedzinach przyjmuje się trochę inne. Ostatni
wykres na rysunku to ostrzeżenie: zależność jest idealna, a *r* wynosi 0, bo
Pearson widzi tylko linie proste.

`corr()` na kilku kolumnach daje **macierz korelacji** — każdą parę naraz:

```python
kolumny = ["czas_min", "dystans_km", "oplata", "temp"]
macierz = df[kolumny].corr().round(2)
macierz
```

```text
            czas_min  dystans_km  oplata  temp
czas_min        1.00        0.86    0.87  0.24
dystans_km      0.86        1.00    0.66  0.25
oplata          0.87        0.66    1.00  0.19
temp            0.24        0.25    0.19  1.00
```

Macierz najłatwiej czytać jako mapę ciepła. Paleta `coolwarm` z zakresem od −1
do 1 sprawia, że zero jest białe, dodatnie — czerwone, a ujemne — niebieskie:

```python
sns.heatmap(macierz, annot=True, cmap="coolwarm", vmin=-1, vmax=1)
plt.title("Korelacje między zmiennymi")
plt.show()
```

![Mapa ciepła macierzy korelacji czasu, dystansu, opłaty i temperatury](obrazki/zajecia_3_heatmapa_korelacji.png)

Czas, dystans i opłata są silnie powiązane — nic dziwnego. Ciekawsza jest
temperatura: *r* = 0,24, czyli słaba, ale dodatnia zależność. Czy w cieplejsze
dni jeździ się dłużej? Za chwilę to sprawdzimy.

### Pearson czy Spearman?

Pearson ma dwie słabości: widzi tylko zależności liniowe i jest wrażliwy na
wartości odstające. **Korelacja Spearmana** liczy to samo, ale na **rangach**
(miejscach w kolejce od najmniejszej do największej wartości). Sprawdza więc
tylko, czy „im więcej jednego, tym więcej drugiego", bez względu na kształt:

```python
print("Pearson: ", round(df["czas_min"].corr(df["dystans_km"]), 2))
print("Spearman:", round(df["czas_min"].corr(df["dystans_km"], method="spearman"), 2))
```

```text
Pearson:  0.86
Spearman: 0.98
```

Kolejność się prawie idealnie zgadza (0,98): dłuższy przejazd to prawie zawsze
dłuższy dystans. Pearsona obniżają wycieczki z postojami — długie w minutach,
krótkie w kilometrach. Gdy w danych są wartości odstające albo zależność nie
jest prostą linią, policz oba współczynniki.

### Korelacja to nie przyczyna

Wróćmy do temperatury. *r* = 0,24 kusi, żeby napisać: „ciepło wydłuża
przejazdy". Zanim to zrobisz, zadaj pytanie: **czy coś trzeciego nie wpływa na
obie zmienne naraz?**

```python
df.groupby("weekend")[["temp", "czas_min"]].median()
```

```text
         temp  czas_min
weekend
False    19.0      11.0
True     23.6      25.0
```

Weekendy we wrześniu 2026 były wyraźnie cieplejsze — a w weekend jeździ się
dłużej, bo to wycieczki, a nie dojazdy. Policzmy korelację osobno w każdej
grupie:

```python
for weekend, grupa in df.groupby("weekend"):
    print("weekend" if weekend else "dzień roboczy", round(grupa["temp"].corr(grupa["czas_min"]), 2))
```

```text
dzień roboczy 0.04
weekend 0.03
```

W obu grupach korelacja praktycznie znika. Temperatura nie wydłuża przejazdów —
oba zjawiska wywołuje **weekend**. Taka trzecia zmienna nazywa się **zmienną
zakłócającą** (*confounder*).

![Temperatura a czas przejazdu: ogólna zależność znika po podziale na weekend i dni robocze](obrazki/zajecia_3_zaklocajaca.png)

Korelacja między A i B może oznaczać, że:

| Wyjaśnienie | Przykład |
|---|---|
| A powoduje B | dłuższy przejazd → wyższa opłata (tak działa cennik) |
| B powoduje A | miasta z dużą liczbą policjantów mają więcej przestępstw — ale to przestępczość „powoduje" policjantów |
| C powoduje A i B | sprzedaż lodów i liczba utonięć rosną razem, bo obie zależą od upału |
| przypadek | przy wielu parach zmiennych zawsze któraś wyjdzie skorelowana |

!!! danger "Najczęstszy błąd w raportach"

    „Klienci zapisani do newslettera kupują dwa razy częściej — zapiszmy więc
    wszystkich." Może newsletter rzeczywiście zachęca do zakupów, a może zapisują
    się do niego ci, którzy i tak lubią nasz sklep. Z samych danych historycznych
    tego nie rozstrzygniesz. Firmy sprawdzają takie rzeczy **eksperymentem**
    (testem A/B): losowa połowa klientów dostaje newsletter, losowa połowa nie,
    i porównuje się obie grupy. Dopiero losowanie wyklucza zmienne zakłócające.

---

## Od liczb do wniosków

Wynik EDA czyta zwykle ktoś, kto nie zna pandas i nie będzie analizował tabel.
Dlatego każda analiza kończy się **wnioskiem** — jednym albo dwoma zdaniami,
które dobrze jest budować według schematu:

**co + ile + w porównaniu z czym + co z tego wynika**

| Słabo | Dobrze |
|---|---|
| „Średni czas przejazdu to 20,9 min." | „Typowy przejazd trwa 14 minut (mediana), a dwie trzecie przejazdów mieści się w darmowych 20 minutach." |
| „Są outliery." | „38 przejazdów (6%) to weekendowe wycieczki powyżej 54 minut. Przynoszą 56% przychodu, więc nie usuwamy ich, tylko warto do nich kierować promocje." |
| „Temperatura koreluje z czasem (r = 0,24)." | „Dłuższe przejazdy w ciepłe dni to efekt weekendu, a nie pogody — w obrębie dni roboczych i weekendów korelacja znika (r ≈ 0,04)." |
| „Stacje się różnią." | „Pole Mokotowskie i Stadion Narodowy to stacje weekendowe (ponad 50% przejazdów w sobotę i niedzielę), więc w piątek trzeba do nich dowieźć rowery." |

Dobry wniosek ma liczbę, porównanie i podpowiada decyzję. Zły — powtarza wynik
z komórki.

---

## Ściągawka

| Chcę… | Kod |
|---|---|
| wczytać CSV z kolumną daty | `pd.read_csv(URL, parse_dates=["data"])` |
| statystyki opisowe | `df["kol"].describe()` |
| średnia, mediana, dominanta | `.mean()`, `.median()`, `.mode()[0]` |
| odchylenie standardowe | `.std()` |
| kwantyl (np. Q1) | `df["kol"].quantile(0.25)` |
| skośność | `df["kol"].skew()` |
| kilka statystyk w grupach | `df.groupby("grupa")["kol"].agg(["mean", "median", "std"])` |
| różne statystyki z nazwami | `df.groupby("grupa").agg(ile=("id", "count"), suma=("kol", "sum"))` |
| liczebności dwóch kategorii | `pd.crosstab(df["a"], df["b"])` |
| udziały w wierszach | `pd.crosstab(df["a"], df["b"], normalize="index")` |
| histogram | `sns.histplot(df["kol"], bins=30)` |
| pionowa linia na wykresie | `plt.axvline(wartosc, color="red", label="opis")` |
| boxplot w grupach | `sns.boxplot(data=df, x="kol", y="grupa")` |
| dwa wykresy obok siebie | `fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(12, 4))`, potem `ax=ax1` |
| granice IQR | `iqr = q3 - q1`, `q1 - 1.5 * iqr`, `q3 + 1.5 * iqr` |
| wartości odstające | `df[~df["kol"].between(dolna, gorna)]` (`~` to „nie") |
| przyciąć wartości | `df["kol"].clip(upper=gorna)` |
| wykres rozrzutu | `sns.scatterplot(data=df, x="a", y="b", hue="grupa")` |
| korelacja dwóch kolumn | `df["a"].corr(df["b"])`, `method="spearman"` |
| macierz korelacji | `df[["a", "b", "c"]].corr()` |
| mapa ciepła korelacji | `sns.heatmap(macierz, annot=True, cmap="coolwarm", vmin=-1, vmax=1)` |
| odsetek prawd w kolumnie logicznej | `df["weekend"].mean()` |

---

## Zadanie 3 — Co mówią dane? (12 pkt)

- **Czas:** ok. 60 minut
- **Środowisko:** Google Colab
- **Oddanie:** notatnik `.ipynb` na Moodle

Zarząd „Gadżet24" zamówił na styczeń dashboard sprzedaży. Zanim go zbudujemy,
chce wiedzieć, co w ogóle warto na nim pokazać. Dostajesz czysty eksport
wszystkich zamówień z tego roku (do końca listopada) — tym razem nikt po drodze
niczego nie „poprawiał", więc możesz od razu przejść do analizy.

- :material-file-delimited: [**zamowienia_2026.csv**](dane/zamowienia_2026.csv) —
  8000 zamówień

| Kolumna | Co oznacza |
|---|---|
| `zamowienie_id` | numer zamówienia |
| `data` | data i godzina złożenia zamówienia |
| `klient_id` | identyfikator klienta |
| `miasto` | miasto klienta (Warszawa, Kraków, Gdańsk, Wrocław, Poznań, Łódź) |
| `kanal` | gdzie złożono zamówienie: `www` albo `aplikacja` |
| `produkt`, `kategoria` | co kupiono |
| `sztuki` | ile sztuk |
| `cena` | cena jednej sztuki w złotych |
| `rabat_proc` | rabat z kodu rabatowego w procentach (0 = bez kodu) |
| `wartosc` | wartość zamówienia po rabacie (sztuki × cena × (1 − rabat)) |
| `dostawa_dni` | ile dni szła przesyłka |
| `ocena` | ocena zamówienia wystawiona przez klienta (1–5); puste, jeśli klient nie ocenił |

Rób części po kolei i **pokaż mi wynik każdej z nich, gdy będzie gotowa** —
punktacja zależy od tego, ile zdążysz na zajęciach.

Każdy liczy na **swojej kategorii i swoim mieście** — wariant losujemy tak samo
jak w Zadaniu 2:

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

NR_ALBUMU = 123456   # ← wpisz swój numer albumu

KATEGORIE = ["Elektronika", "AGD", "Dom", "Akcesoria"]
MIASTA = ["Warszawa", "Kraków", "Gdańsk", "Wrocław", "Poznań", "Łódź"]
KATEGORIA = KATEGORIE[NR_ALBUMU % 4]
MIASTO = MIASTA[NR_ALBUMU // 4 % 6]

URL = "https://kubzal.github.io/wsb-merito/semestr_zimowy_2026_27/metody_analizy_przetwarzania_i_wizualizacji_danych/dane/zamowienia_2026.csv"
print(KATEGORIA, MIASTO)
```

```text
Elektronika Warszawa
```

### Część 1 — Rozkład wartości zamówienia (ok. 25 min)

1. **Statystyki.** Wczytaj dane do `df` (kolumna `data` jako data). Wybierz do
   `moje` zamówienia ze swojej kategorii **i** swojego miasta. Dla kolumny
   `wartosc` policz statystyki opisowe, medianę i skośność. W komórce tekstowej
   odpowiedz: czy średnia dobrze opisuje typowe zamówienie w Twoim wariancie?
   Dlaczego?
2. **Wykresy.** Narysuj obok siebie histogram i boxplot `wartosc` dla `moje`,
   z tytułami. Na histogramie zaznacz średnią i medianę.
3. **Wartości odstające.** Wyznacz granice metodą 1,5 × IQR, policz zamówienia
   odstające (`odstajace`) i pokaż pięć największych razem z produktem, liczbą
   sztuk i rabatem. W komórce tekstowej napisz: czy to błędy, czy prawdziwe
   zamówienia, co z nimi robisz (zostawiasz, usuwasz, przycinasz) i dlaczego.
   Pokaż, jak zmienia się średnia po Twojej decyzji.

Komórka sprawdzająca — skopiuj i uruchom:

```python
print(f"wariant:      {KATEGORIA}, {MIASTO}")
print(f"zamówienia:   {df.shape}   (powinno być (8000, 13))")
print(f"data:         {df['data'].dtype}   (powinno być datetime64)")
print(f"przychód:     {df['wartosc'].sum():,.2f}   (powinno być 4,022,548.31)")
print(f"moje:         {len(moje)} zamówień, mediana {moje['wartosc'].median():.2f}")
print(f"granice IQR:  {dolna:.2f} – {gorna:.2f}, odstających: {len(odstajace)}")
```

### Część 2 — Trzy pytania zarządu (ok. 35 min)

Teraz bierzesz **wszystkie** zamówienia ze swojego miasta, ze wszystkich
kategorii (`miasto = df[df["miasto"] == MIASTO]`). Odpowiedź na każde pytanie
to **tabela albo wykres + wniosek w jednym, dwóch zdaniach** — z liczbą
i porównaniem, tak jak w sekcji „Od liczb do wniosków".

1. **Kiedy kupujemy?** Który dzień tygodnia przynosi w Twoim mieście największy
   przychód? Czy to zasługa większej liczby zamówień, czy wyższej wartości
   zamówienia? (Dla każdego dnia: liczba zamówień, przychód, mediana wartości.)
2. **Rabaty.** Czy zamówienia z kodem rabatowym są większe? Porównaj zamówienia
   z rabatem i bez: liczbę zamówień, średnią i medianę liczby sztuk oraz
   wartości. Dołóż `crosstab` liczby sztuk z informacją o rabacie (udziały).
   We wniosku odpowiedz też: czy na tej podstawie można powiedzieć, że rabat
   **powoduje** większe zakupy?
3. **Dostawa a ocena.** Czy klienci, którzy dłużej czekają na przesyłkę,
   wystawiają gorsze oceny? Policz korelację między `dostawa_dni` a `ocena`,
   średnią ocenę dla każdego czasu dostawy i narysuj ją na wykresie. Napisz, na
   ilu zamówieniach to policzyłeś.

Komórka sprawdzająca:

```python
print(f"miasto:          {MIASTO}, {len(miasto)} zamówień")
print(f"z rabatem:       {(miasto['rabat_proc'] > 0).sum()}")
print(f"ocenionych:      {miasto['ocena'].notna().sum()}")
print(f"r dostawa–ocena: {miasto['dostawa_dni'].corr(miasto['ocena']):.3f}")
```

### Wskazówki

- Dwa wykresy obok siebie: `fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(12, 4))`,
  potem `sns.histplot(..., ax=ax1)`, `ax1.axvline(...)`, `ax1.set_title(...)`
  i tak samo dla `ax2`. Na końcu `plt.show()`.
- Część 1, punkt 3: zanim zdecydujesz, zobacz, **co** kupiono w odstających
  zamówieniach i ile sztuk. Dziesiątki sztuk jednego produktu to raczej firma niż
  błąd — a drogi produkt w jednej sztuce to po prostu drogi produkt.
- Część 2, punkt 1: dzień tygodnia to `df["data"].dt.day_of_week` (0 =
  poniedziałek). Grupuj po liczbach i dopiero na końcu nadaj polskie nazwy,
  jak w tabeli przestawnej z zajęć 2.
- Część 2, punkt 2: kolumnę logiczną zrobisz warunkiem
  `miasto["rabat_proc"] > 0` — możesz grupować bezpośrednio po nim. Do porównania
  rozkładu sztuk w obu grupach pasuje `normalize="columns"`. Zamówienia firmowe
  mają po kilkadziesiąt sztuk — żeby tabela nie miała 20 wierszy, przytnij
  liczbę sztuk: `miasto["sztuki"].clip(upper=5)` (5 = „5 i więcej").
- Część 2, punkt 3: `ocena` ma braki. `corr()`, `mean()` i `groupby` pomijają je
  same, ale we wniosku podaj, ilu zamówień dotyczy wynik. Do wykresu wystarczy
  `.plot(marker="o")` na wyniku `groupby` albo `sns.barplot`. Zastanów się, czy
  wnioski z rzadkich czasów dostawy (kilka zamówień) są wiarygodne.
- Wniosek to nie opis komórki. „Niedziela: 312 zamówień" to wynik. „Niedziela
  daje 21% tygodniowego przychodu, o połowę więcej niż sobota — tego dnia warto
  wysyłać newsletter" to wniosek.
- Wynik się nie zgadza? **Runtime → Restart and run all** — bardzo często winna
  jest komórka uruchomiona dwa razy albo wcale.

### Punktacja (12 pkt)

| Punkty | Za co |
|---|---|
| **12 pkt** | obie części zrobione **na zajęciach** i pokazane prowadzącemu |
| **8 pkt** | jedna z dwóch części zrobiona **na zajęciach** i pokazana prowadzącemu |
| **4 pkt** | zadanie dokończone po zajęciach i wysłane na Moodle **w terminie** |
| **0 pkt** | brak rozwiązania albo wysłane po terminie |

Termin przesłania na Moodle: **2027-01-23** (dzień przed kolejnymi zajęciami).

!!! danger "Serio, róbcie to na zajęciach"

    Ta sama godzina pracy jest warta 12 pkt tu i teraz albo 4 pkt w domu. Mamy
    tylko cztery zadania w całym semestrze, więc każde z nich to 12% oceny
    końcowej. Jestem na sali po to, żeby Wam pomagać — korzystajcie z tego,
    zamiast walczyć z tym samym problemem wieczorem w domu.
