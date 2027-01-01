# Zajęcia 7

## Obrazy jako dane — tablice numpy w wielu wymiarach

Przez sześć zajęć dane zawsze były **tabelą**: wiersz to klient, zamówienie
albo kredyt, kolumna to cecha. Ale spora część danych na świecie tak nie
wygląda. Zdjęcia, skany dokumentów, nagrania, odczyty z czujników — to nie są
tabele, tylko **tablice liczb** o większej liczbie wymiarów. Dziś poznasz je na
zdjęciach: zobaczysz, że zdjęcie to po prostu siatka liczb, i nauczysz się
liczyć na tysiącach takich siatek naraz w numpy, bez ani jednej pętli po
pikselach.

Na końcu zbudujesz klasyfikator zdjęć **bez uczenia maszynowego** — samą
arytmetyką na tablicach. Nie będzie idealny, ale da nam punkt odniesienia, który
za godzinę na Uczeniu głębokim będzie musiała pobić sieć neuronowa.

Po dzisiejszych zajęciach będziesz w stanie:

- wyjaśnić, jak komputer zapisuje obraz — piksele, odcienie szarości, kanały
  koloru,
- wczytać tablice z pliku `.npz` i sprawdzić ich kształt, typ i rozmiar
  (`shape`, `ndim`, `dtype`, `nbytes`),
- wybierać fragmenty tablicy trójwymiarowej — jeden obraz, wiersz pikseli,
  wycinek, obrazy jednej klasy, odbicie lustrzane,
- liczyć statystyki wzdłuż wybranych osi (`axis`), np. średni obraz klasy
  albo jasność każdego zdjęcia,
- wyświetlać obrazy (`imshow`) i siatkę obrazów,
- spłaszczać obrazy do tabeli i przywracać im kształt (`reshape`),
- zbudować klasyfikator „najbliższy średni obraz" i ocenić go tabelą
  krzyżową.

!!! tip "Przykłady z zajęć w Colabie"

    Cały materiał z tej strony jest też w gotowym notatniku — z kodem do
    uruchomienia. Otwórz go i uruchamiaj komórki po kolei, czytając materiał. Żeby zachować
    swoje zmiany, zapisz kopię: **Plik → Zapisz kopię na Dysku**.

    [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kubzal/wsb-merito/blob/main/notebooks/semestr_zimowy_2026_27/data_science_w_pythonie/zajecia_7.ipynb)

!!! info "Gdzie jesteśmy"

    Numpy znasz z zajęć 1, ale tylko w jednym wymiarze: lista temperatur, lista
    ocen. Dziś dochodzą dwa i trzy wymiary. Za godzinę na
    [Uczeniu głębokim](../uczenie_glebokie/zajecia_7.md) te same zdjęcia trafią
    do sieci konwolucyjnej — a dane przygotowane dziś będą jej wejściem.

---

## Plan na dziś

| Blok | Czas |
|---|---|
| Obraz to tablica liczb | 5 min |
| Dane MeritoModa w numpy | 8 min |
| Indeksowanie i wycinki | 8 min |
| Osie i statystyki — średni obraz | 10 min |
| Klasyfikator bez uczenia maszynowego | 9 min |
| Ściągawka | 3 min |
| **Zadanie 7** | **45 min** |

---

## Obraz to tablica liczb

### Piksele

Przybliż dowolne zdjęcie na telefonie wystarczająco mocno, a zobaczysz
kwadraciki — **piksele**. Każdy piksel ma jeden kolor, a kolor to dla komputera
liczba. W obrazie w **odcieniach szarości** wystarczy jedna liczba na piksel:
zwykle od **0 (czarny) do 255 (biały)**. Obraz 28 × 28 pikseli to więc
28 wierszy po 28 liczb — zwykła macierz.

Zdjęcie **kolorowe** ma trzy liczby na piksel: ile czerwonego, zielonego
i niebieskiego (**RGB**). To trzy macierze ułożone jedna na drugiej — mówi się
na nie **kanały**. Zdjęcie z telefonu 4000 × 3000 pikseli to 36 milionów liczb.

### Wymiary tablicy

W numpy liczba wymiarów tablicy nie jest ograniczona. Ta sama tablica może
przechowywać jedną liczbę albo wszystkie zdjęcia w sklepie:

| Co przechowujemy | Wymiary | Kształt (`shape`) |
|---|---|---|
| jedna liczba — jasność piksela | 0 | `()` |
| jeden wiersz pikseli | 1 | `(28,)` |
| jeden obraz w odcieniach szarości | 2 | `(28, 28)` |
| 12 000 obrazów w odcieniach szarości | 3 | `(12000, 28, 28)` |
| 12 000 kolorowych zdjęć | 4 | `(12000, 28, 28, 3)` |

Tabela pandas ma zawsze **dwa** wymiary: wiersze i kolumny. Dlatego obrazy
trzyma się w numpy, a do pandas wracamy dopiero wtedy, gdy z obrazów policzymy
liczby — jedną albo kilka na zdjęcie.

---

## Dane MeritoModa w numpy

### Nowa firma: MeritoModa

**MeritoModa** to sklep internetowy z odzieżą, na którym sprzedają też mniejsze
butiki. Każdy sprzedawca, dodając produkt, wybiera mu kategorię — i co
dziesiąty wybiera źle. Klient szuka butów, a dostaje torby. Sklep chce, żeby
kategorię rozpoznawał komputer — ze zdjęcia.

Dostaliśmy 14 000 zdjęć produktów z dziesięciu kategorii, już przyciętych do
28 × 28 pikseli i zamienionych na odcienie szarości. Leżą w jednym pliku
`.npz` — to format numpy, który w jednym pliku trzyma kilka tablic pod
nazwami, trochę jak archiwum ZIP.

```python
import urllib.request
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

URL = "https://kubzal.github.io/wsb-merito/semestr_zimowy_2026_27/data_science_w_pythonie/dane/zdjecia_produktow.npz"
urllib.request.urlretrieve(URL, "zdjecia_produktow.npz")

dane = np.load("zdjecia_produktow.npz")
print(dane.files)
```

```text
['X_train', 'y_train', 'X_test', 'y_test', 'klasy']
```

`np.load` nie czyta prosto z internetu, dlatego najpierw pobieramy plik na
dysk Colaba (`urlretrieve`). Wyciągamy tablice:

```python
X_train, y_train = dane["X_train"], dane["y_train"]
X_test, y_test = dane["X_test"], dane["y_test"]
klasy = dane["klasy"]

print("X_train:", X_train.shape, X_train.ndim, "wymiary,", X_train.dtype)
print("y_train:", y_train.shape)
print("X_test: ", X_test.shape)
print("klasy:  ", klasy)
```

```text
X_train: (12000, 28, 28) 3 wymiary, uint8
y_train: (12000,)
X_test:  (2000, 28, 28)
klasy:   ['T-shirt' 'spodnie' 'sweter' 'sukienka' 'płaszcz' 'sandał' 'koszula'
 'sneakers' 'torba' 'botki']
```

- `X_train` to **12 000 zdjęć** po 28 × 28 pikseli — trzy wymiary. `X_test` —
  kolejne 2000, odłożone do sprawdzenia klasyfikatora, tak jak zbiór testowy
  na Uczeniu głębokim.
- `y_train` to **numer kategorii** każdego zdjęcia, od 0 do 9. Nazwę daje
  `klasy[numer]` — np. `klasy[8]` to `'torba'`.

!!! note "Skąd te zdjęcia"

    To fragment zbioru **Fashion-MNIST** przygotowanego przez Zalando Research
    (licencja MIT) — jednego z najpopularniejszych zbiorów do nauki
    rozpoznawania obrazów. Wybraliśmy z niego po 1200 zdjęć każdej kategorii do
    treningu i po 200 do testu.

### Typ `uint8` i rozmiar w pamięci

```python
print("najmniejsza i największa wartość:", X_train.min(), X_train.max())
print("rozmiar w pamięci:", X_train.nbytes / 1e6, "MB")
```

```text
najmniejsza i największa wartość: 0 255
rozmiar w pamięci: 9.408 MB
```

`uint8` to liczba całkowita bez znaku zapisana na **jednym bajcie** — mieści
dokładnie wartości 0–255, czyli tyle, ile potrzeba na piksel. 12 000 × 28 × 28
pikseli to 9,4 mln bajtów. Te same dane jako zwykłe liczby `float64` zajęłyby
osiem razy więcej.

### Czy klasy są zrównoważone?

Pierwsze pytanie przy każdym zbiorze do klasyfikacji: ile jest przykładów
każdej klasy? Numery zamieniamy na nazwy i liczymy znanym `value_counts`:

```python
pd.Series(klasy[y_train]).value_counts().sort_index()
```

```text
T-shirt     1200
botki       1200
koszula     1200
płaszcz     1200
sandał      1200
sneakers    1200
spodnie     1200
sukienka    1200
sweter      1200
torba       1200
Name: count, dtype: int64
```

Po 1200 z każdej kategorii — zbiór jest **zrównoważony**, celowo. Dzięki temu
trafność (*accuracy*) będzie uczciwą miarą: nie da się jej podbić, zgadując
najczęstszą klasę. `klasy[y_train]` to przy okazji pierwszy trik dnia: tablicę
numerów można podać jako indeks i dostaje się od razu 12 000 nazw.

### Pierwsze zdjęcie

Obraz wyświetla `plt.imshow`. Podajesz mu macierz, a on zamienia liczby na
odcienie — `cmap="gray"` mówi, że 0 ma być czarne, a największa wartość biała:

```python
plt.imshow(X_train[0], cmap="gray")
plt.title(klasy[y_train[0]])
plt.colorbar()
```

![Pierwsze zdjęcie ze zbioru z paskiem wartości pikseli](obrazki/zajecia_7_pierwszy_obraz.png)

Pasek z boku przypomina, że to wciąż liczby. Tło to zera, produkt jest jasny.
Zobaczmy po kilka zdjęć z każdej kategorii. `plt.subplots` tworzy siatkę
wykresów, a my wstawiamy w każde pole jeden obraz:

```python
fig, osie = plt.subplots(10, 8, figsize=(8, 10))
for k in range(10):
    zdjecia_klasy = X_train[y_train == k]
    for j in range(8):
        osie[k, j].imshow(zdjecia_klasy[j], cmap="gray")
        osie[k, j].axis("off")
    osie[k, 0].set_title(klasy[k], loc="left", fontsize=9)
plt.tight_layout()
```

![Po osiem zdjęć z każdej z dziesięciu kategorii](obrazki/zajecia_7_siatka.png)

Już teraz widać, gdzie będą kłopoty: T-shirt, sweter, płaszcz i koszula
w rozdzielczości 28 × 28 wyglądają bardzo podobnie. Sandały, sneakersy i botki
też są z jednej rodziny.

---

## Indeksowanie i wycinki

### Jeden, dwa i trzy wymiary naraz

Indeksowanie działa jak w liście, tylko dla każdego wymiaru podajesz osobny
indeks, oddzielony przecinkiem: **`X[które_zdjęcia, które_wiersze,
które_kolumny]`**. Dwukropek znaczy „wszystkie", a `a:b` — od `a` do `b - 1`.

| Kod | Co wybiera | Kształt wyniku |
|---|---|---|
| `X_train[0]` | pierwsze zdjęcie | `(28, 28)` |
| `X_train[0, 14]` | środkowy wiersz pikseli pierwszego zdjęcia | `(28,)` |
| `X_train[0, :, 14]` | środkowa kolumna pikseli | `(28,)` |
| `X_train[0, 14, 14]` | jeden piksel | `()` |
| `X_train[:100]` | pierwsze 100 zdjęć | `(100, 28, 28)` |
| `X_train[:, 4:24, 4:24]` | środek 20 × 20 każdego zdjęcia | `(12000, 20, 20)` |
| `X_train[:, ::2, ::2]` | co drugi wiersz i co druga kolumna — mniejsza rozdzielczość | `(12000, 14, 14)` |
| `X_train[:, :, ::-1]` | kolumny od końca — odbicie lustrzane | `(12000, 28, 28)` |
| `X_train[y_train == 8]` | wszystkie torby | `(1200, 28, 28)` |

Sprawdźmy kilka z nich na jednym zdjęciu:

```python
buty = X_train[y_train == 9]          # maska: tylko botki
print("botki:", buty.shape)

but = buty[0]
print("wiersz 14, piksele 8–19:", but[14, 8:20])

fig, osie = plt.subplots(1, 4, figsize=(9, 2.6))
for os_, obraz, tytul in zip(osie,
                             [but, but[4:24, 4:24], but[::2, ::2], but[:, ::-1]],
                             ["całe 28 × 28", "środek 20 × 20", "co drugi piksel 14 × 14", "odbicie lustrzane"]):
    os_.imshow(obraz, cmap="gray")
    os_.set_title(tytul, fontsize=9)
    os_.axis("off")
```

```text
botki: (1200, 28, 28)
wiersz 14, piksele 8–19: [107   0   0 189 142 234 220 213 174 193 156 189]
```

![Ten sam botek — cały, wycinek środka, mniejsza rozdzielczość i odbicie lustrzane](obrazki/zajecia_7_wycinki.png)

Maska `y_train == 9` działa dokładnie jak filtrowanie w numpy z zajęć 1
i w pandas: tablica `True`/`False` o długości 12 000 wybiera zdjęcia, przy
których stoi `True`.

!!! warning "Wycinek to nie kopia"

    `srodek = X_train[:, 4:24, 4:24]` nie kopiuje danych, tylko „patrzy" na
    fragment oryginału. Jeśli zmienisz coś w `srodek`, zmienisz też `X_train`.
    Gdy chcesz niezależną kopię, dopisz `.copy()`. Maska (`X_train[y_train ==
    9]`) zawsze tworzy kopię.

---

## Osie i statystyki — średni obraz

### `axis` — wzdłuż którego wymiaru liczymy

Na zajęciach 1 `np.mean` liczyło średnią z całej listy. Przy trzech wymiarach
trzeba powiedzieć, **po czym** uśredniamy. Służy do tego parametr `axis` —
numer wymiaru, który **znika** w wyniku:

| Kod | Po czym uśredniamy | Wynik |
|---|---|---|
| `X.mean()` | po wszystkim | jedna liczba |
| `X.mean(axis=0)` | po zdjęciach — piksel po pikselu | jeden **średni obraz** `(28, 28)` |
| `X.mean(axis=(1, 2))` | po pikselach każdego zdjęcia | jedna liczba **na zdjęcie** `(12000,)` |

Najpierw jednak **normalizacja**: dzielimy przez 255, żeby piksele były
ułamkami od 0 do 1. Średnie i odległości łatwiej wtedy czytać, a sieci
neuronowe uczą się na takich liczbach dużo lepiej (pamiętasz skalowanie cech
z Uczenia głębokiego?).

```python
Xn_train = X_train / 255
Xn_test = X_test / 255
print(Xn_train.dtype, Xn_train.min(), Xn_train.max())
```

```text
float64 0.0 1.0
```

### Jedna liczba na zdjęcie

Z każdego zdjęcia policzmy dwie cechy: **jasność** (średnia wartość piksela)
i **powierzchnię** (jaka część zdjęcia jest zajęta przez produkt, czyli ma
piksel jaśniejszy niż 0.1). Potem wracamy do pandas i grupujemy po kategorii —
jak na zajęciach 4:

```python
jasnosc = Xn_train.mean(axis=(1, 2))
powierzchnia = (Xn_train > 0.1).mean(axis=(1, 2))
print(jasnosc.shape)

cechy = pd.DataFrame({"klasa": klasy[y_train], "jasnosc": jasnosc, "powierzchnia": powierzchnia})
cechy.groupby("klasa")[["jasnosc", "powierzchnia"]].mean().sort_values("powierzchnia").round(3)
```

```text
(12000,)
          jasnosc  powierzchnia
klasa                          
sandał      0.136         0.254
sneakers    0.165         0.284
spodnie     0.221         0.330
sukienka    0.258         0.390
botki       0.298         0.432
torba       0.354         0.534
T-shirt     0.329         0.534
płaszcz     0.386         0.565
koszula     0.333         0.577
sweter      0.377         0.608
```

`Xn_train > 0.1` daje tablicę `True`/`False` tego samego kształtu co zdjęcia,
a średnia z `True`/`False` to odsetek — ten sam trik co odsetek spóźnionych
dostaw. Sandały zajmują ćwierć zdjęcia (same paski), swetry i płaszcze — ponad
połowę. Już te dwie liczby oddzielają buty od ubrań, ale T-shirt, koszula i torba
są prawie nie do odróżnienia.

### Średni obraz kategorii

Teraz `axis=0`: uśredniamy 1200 zdjęć jednej kategorii piksel po pikselu.
Wychodzi „typowy" produkt tej kategorii:

```python
srednie = np.array([Xn_train[y_train == k].mean(axis=0) for k in range(10)])
print(srednie.shape)

fig, osie = plt.subplots(1, 10, figsize=(12, 1.9))
for k in range(10):
    osie[k].imshow(srednie[k], cmap="gray")
    osie[k].set_title(klasy[k], fontsize=9)
    osie[k].axis("off")
```

```text
(10, 28, 28)
```

![Średni obraz każdej z dziesięciu kategorii](obrazki/zajecia_7_srednie.png)

Lista składana (`[... for k in range(10)]`) robi dziesięć średnich obrazów,
a `np.array` układa je w jedną tablicę `(10, 28, 28)`. Średni sandał jest
rozmyty, bo paski są na każdym zdjęciu gdzie indziej. Średnie spodnie za to
wyglądają jak spodnie — bo wszystkie spodnie są sfotografowane tak samo.

### Jak bardzo różnią się dwa obrazy

Obrazy to liczby, więc można je od siebie **odejmować**. Różnica średniego
swetra i średniego płaszcza pokazuje, gdzie te kategorie się różnią:
`cmap="bwr"` rysuje wartości ujemne na niebiesko, dodatnie na czerwono, a zero
na biało.

```python
roznica = srednie[4] - srednie[2]         # płaszcz − sweter
plt.imshow(roznica, cmap="bwr", vmin=-0.5, vmax=0.5)
plt.title("płaszcz − sweter")
plt.colorbar()
print("odległość płaszcz–sweter:", round((roznica ** 2).sum(), 1))
print("odległość płaszcz–torba:", round(((srednie[4] - srednie[8]) ** 2).sum(), 1))
```

```text
odległość płaszcz–sweter: 6.1
odległość płaszcz–torba: 36.9
```

![Różnica średniego płaszcza i średniego swetra](obrazki/zajecia_7_roznica.png)

Na czerwono (płaszcz jaśniejszy) wychodzi środek i dolny brzeg — płaszcz jest
dłuższy i zwykle jaśniejszy. Na niebiesko (sweter jaśniejszy) — zewnętrzne
krawędzie ramion i rękawów, bo sweter ma je szersze. Kolory są jednak blade:
różnice to ułamki, a nie całe piksele. **Suma kwadratów różnic**
wszystkich pikseli to jedna liczba, która mówi, jak bardzo dwa obrazy się
różnią — im mniej, tym bardziej podobne. Płaszcz od swetra dzieli 6, od torby
ponad 30.

---

## Spłaszczanie — obraz jako wiersz tabeli

Większość modeli z Uczenia głębokiego — regresja logistyczna, sieć gęsta —
oczekuje **tabeli**: jeden wiersz na przykład, jedna kolumna na cechę. Zdjęcie
zamienia się w wiersz, układając jego 28 wierszy pikseli jeden za drugim. To
**spłaszczanie**, a robi je `reshape`:

```python
plaskie = Xn_train.reshape(len(Xn_train), -1)
print(plaskie.shape)

tabela = pd.DataFrame(plaskie)
print(tabela.shape)
print(tabela.iloc[:3, 400:406].round(2))

z_powrotem = plaskie[0].reshape(28, 28)
print("ten sam obraz?", np.array_equal(z_powrotem, Xn_train[0]))
```

```text
(12000, 784)
(12000, 784)
    400   401   402   403   404   405
0  0.42  0.00  0.00  0.74  0.56  0.92
1  0.00  0.00  0.00  0.56  0.88  0.68
2  0.36  0.49  0.47  0.47  0.42  0.38
ten sam obraz? True
```

- `reshape(12000, -1)` — „12 000 wierszy, a liczbę kolumn policz sam".
  `-1` w `reshape` znaczy „tyle, ile wyjdzie".
- Tabela ma **784 kolumny** — każda to jeden piksel. Kolumna 406 to piksel
  w wierszu 14, kolumnie 14 (14 · 28 + 14 = 406).
- `reshape(28, 28)` przywraca kształt bez żadnej straty.

Spłaszczanie jest wygodne, ale coś gubi: w tabeli piksel 406 i piksel 407 są po
prostu dwiema kolumnami, a model nie wie, że na zdjęciu leżą obok siebie.
Dokładnie ten problem rozwiąże za godzinę sieć konwolucyjna.

---

## Klasyfikator bez uczenia maszynowego

### Najbliższy średni obraz

Mamy dziesięć średnich obrazów i miarę podobieństwa. To wystarczy na pierwszy
klasyfikator: **dla każdego zdjęcia testowego znajdź najbliższy średni obraz
i przypisz jego kategorię**. Żadnego uczenia — tylko odejmowanie, potęgowanie
i suma.

```python
odleglosci = np.zeros((len(Xn_test), 10))
for k in range(10):
    odleglosci[:, k] = ((Xn_test - srednie[k]) ** 2).sum(axis=(1, 2))

przewidziane = odleglosci.argmin(axis=1)
print(odleglosci.shape)
print("odległości pierwszego zdjęcia:", odleglosci[0].round(1))
print("przewidziana:", klasy[przewidziane[0]], "| prawdziwa:", klasy[y_test[0]])
print("trafność:", (przewidziane == y_test).mean())
```

```text
(2000, 10)
odległości pierwszego zdjęcia: [ 69.9  14.8  99.2  37.7  98.8  84.6  74.1 102.9 113.9 126.8]
przewidziana: spodnie | prawdziwa: spodnie
trafność: 0.67
```

Kilka rzeczy dzieje się tu naraz:

- `Xn_test - srednie[k]` odejmuje tablicę `(28, 28)` od tablicy
  `(2000, 28, 28)`. Numpy sam „rozciąga" mniejszą tablicę na wszystkie 2000
  zdjęć — to **broadcasting**. Bez niego potrzebna byłaby pętla po zdjęciach.
- `.sum(axis=(1, 2))` sumuje po pikselach, więc z każdego zdjęcia zostaje
  jedna odległość. Tabela `odleglosci` ma 2000 wierszy i 10 kolumn.
- `argmin(axis=1)` zwraca **numer kolumny** z najmniejszą wartością w każdym
  wierszu, czyli numer najbliższej kategorii.

Trafność **67%**. Zgadując na ślepo, trafialibyśmy w 10% przypadków, więc to
sporo jak na kilka linijek arytmetyki. Ale też co trzecie zdjęcie trafia do
złej kategorii — dla sklepu to za mało.

### Gdzie się myli

Tabela krzyżowa z zajęć 3 — prawdziwa kategoria w wierszach, przewidziana
w kolumnach — to w uczeniu maszynowym **macierz pomyłek**:

```python
pomylki = pd.crosstab(pd.Series(klasy[y_test], name="prawdziwa"),
                      pd.Series(klasy[przewidziane], name="przewidziana"))
pomylki
```

```text
przewidziana  T-shirt  botki  koszula  płaszcz  sandał  sneakers  spodnie  sukienka  sweter  torba
prawdziwa                                                                                         
T-shirt           141      0       10        2      20         0        2        16       6      3
botki               0    178        1        1      10        10        0         0       0      0
koszula            39      0       33       44      34         0        0        17      28      5
płaszcz             0      0       25      109      12         0        0        12      38      4
sandał              0     17        0        0     146        37        0         0       0      0
sneakers            0     15        0        0      26       159        0         0       0      0
spodnie             5      0        3        2       3         0      171        14       1      1
sukienka            5      0       10        4      11         0        2       168       0      0
sweter              2      0       42       41      23         0        0         1      86      5
torba               0      0        7        3      17         9        0        12       3    149
```

Na przekątnej są trafienia, poza nią — pomyłki. Odsetek trafień w każdej
kategorii (czyli *recall* z Uczenia głębokiego) policzymy grupowaniem:

```python
trafione = pd.Series(przewidziane == y_test)
trafione.groupby(klasy[y_test]).mean().sort_values().round(3)
```

```text
koszula     0.165
sweter      0.430
płaszcz     0.545
T-shirt     0.705
sandał      0.730
torba       0.745
sneakers    0.795
sukienka    0.840
spodnie     0.855
botki       0.890
dtype: float64
```

Botki, spodnie i sukienki rozpoznaje dobrze — ich kształt jest charakterystyczny
i powtarzalny. **Koszula** to katastrofa: tylko co szósta trafia we własną
kategorię, reszta rozchodzi się między płaszcz, T-shirt, sweter i… sandał.
Zobaczmy kilka z nich:

```python
zle = np.flatnonzero((y_test == 6) & (przewidziane != 6))
fig, osie = plt.subplots(1, 8, figsize=(10, 1.9))
for os_, i in zip(osie, zle[:8]):
    os_.imshow(X_test[i], cmap="gray")
    os_.set_title("→ " + klasy[przewidziane[i]], fontsize=9)
    os_.axis("off")
```

![Koszule, które klasyfikator wziął za coś innego](obrazki/zajecia_7_bledy_koszule.png)

`np.flatnonzero` zwraca numery pozycji, na których warunek jest spełniony.
Część tych koszul to naprawdę „prawie T-shirty" z krótkim rękawem. Ciekawsze są
koszule wzięte za **sandały** — w macierzy pomyłek jest ich aż 34. To ciemne
koszule: średni sandał jest prawie cały czarny, więc każde ciemne zdjęcie jest
mu bliższe niż jasnej średniej koszuli. Średni obraz nie umie powiedzieć
„kołnierzyk i guziki znaczą koszulę" — patrzy tylko, gdzie jest jasno, a gdzie
ciemno.

!!! tip "Model bazowy"

    Na zajęciach 2 z Uczenia głębokiego każdy model porównywaliśmy z **modelem
    bazowym** — najprostszym możliwym rozwiązaniem. Nasze 67% to właśnie model
    bazowy dla zdjęć. Sieć neuronowa, która go nie pobije, nie jest warta
    swojej złożoności.

---

## Ściągawka

| Chcę… | Kod |
|---|---|
| pobrać plik i wczytać `.npz` | `urllib.request.urlretrieve(URL, "plik.npz")`, `dane = np.load("plik.npz")` |
| jakie tablice są w pliku | `dane.files` |
| kształt, liczba wymiarów, typ | `X.shape`, `X.ndim`, `X.dtype` |
| rozmiar w MB | `X.nbytes / 1e6` |
| numery klas na nazwy | `klasy[y]` |
| liczba przykładów w klasach | `pd.Series(klasy[y]).value_counts()` |
| jeden obraz / piksel | `X[i]`, `X[i, wiersz, kolumna]` |
| obrazy jednej klasy | `X[y == k]` |
| wycinek / mniejsza rozdzielczość | `X[:, 4:24, 4:24]`, `X[:, ::2, ::2]` |
| odbicie lustrzane | `X[:, :, ::-1]` |
| normalizacja do 0–1 | `X / 255` |
| średni obraz | `X.mean(axis=0)` |
| jedna liczba na obraz | `X.mean(axis=(1, 2))`, `(X > 0.1).mean(axis=(1, 2))` |
| odległość dwóch obrazów | `((a - b) ** 2).sum()` |
| odległość każdego obrazu od jednego wzorca | `((X - wzorzec) ** 2).sum(axis=(1, 2))` |
| numer najmniejszej wartości w wierszu | `tablica.argmin(axis=1)` |
| pozycje spełniające warunek | `np.flatnonzero(warunek)` |
| spłaszczyć / przywrócić kształt | `X.reshape(len(X), -1)`, `wiersz.reshape(28, 28)` |
| pokazać obraz | `plt.imshow(obraz, cmap="gray")`, `plt.axis("off")` |
| siatka obrazów | `fig, osie = plt.subplots(wiersze, kolumny)`, `osie[i, j].imshow(...)` |
| macierz pomyłek | `pd.crosstab(pd.Series(prawdziwe, name="prawdziwa"), pd.Series(przewidziane, name="przewidziana"))` |

---

## Zadanie 7 — Rysunki zwierząt dla MeritoKids (6 pkt)

**Czas:** maks. 45 minut
**Środowisko:** Google Colab
**Oddanie:** notatnik `.ipynb` na Moodle

MeritoKids robi grę dla dzieci: dziecko rysuje palcem zwierzę, a aplikacja
zgaduje, co to jest. Na start zespół ma rysunki z gry [„Quick, Draw!"
Google](https://quickdraw.withgoogle.com/data) (licencja CC BY 4.0) — po
1400 rysunków dziesięciu zwierząt, w tym samym formacie co zdjęcia z notatek:
28 × 28 pikseli, jasna kreska na ciemnym tle. Każdy w zespole opiekuje się
jednym zwierzęciem. Ty przygotowujesz przegląd rysunków **Twojego zwierzęcia**
i sprawdzasz, jak radzi sobie z nim najprostszy klasyfikator. Wynik będzie
punktem odniesienia dla sieci, którą zbudujesz za godzinę na Uczeniu
głębokim.

Na początku notatnika wpisz swój numer albumu — od niego zależy Twoje
zwierzę (to samo będzie na Uczeniu głębokim):

```python
NR_ALBUMU = 123456   # ← wpisz swój numer albumu

import urllib.request
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

URL = "https://kubzal.github.io/wsb-merito/semestr_zimowy_2026_27/data_science_w_pythonie/dane/rysunki_zwierzat.npz"
urllib.request.urlretrieve(URL, "rysunki_zwierzat.npz")
dane = np.load("rysunki_zwierzat.npz")
X_train, y_train, X_test, y_test, klasy = (dane["X_train"], dane["y_train"],
                                           dane["X_test"], dane["y_test"], dane["klasy"])

MOJA_KLASA = NR_ALBUMU % 10
print("Moje zwierzę:", MOJA_KLASA, klasy[MOJA_KLASA])
```

Rób części po kolei i **pokaż mi wynik każdej części, gdy będzie gotowa**.

### Część 1 — przegląd Twojego zwierzęcia (ok. 20 min)

1. Wypisz kształt, typ i rozmiar w MB obu tablic z rysunkami oraz liczbę
   rysunków Twojego zwierzęcia w zbiorze treningowym i testowym. Pokaż
   w jednym rzędzie 10 pierwszych rysunków Twojego zwierzęcia ze zbioru
   treningowego.
2. Policz dla każdego rysunku treningowego jasność i powierzchnię (jak
   w notatkach — tu powierzchnia to część obrazka pokryta kreską) i zrób
   tabelę średnich dla wszystkich zwierząt, posortowaną po powierzchni. Na
   którym miejscu jest Twoje zwierzę i które dwa zwierzęta mają najbliższą mu
   powierzchnię?
3. Policz średni obraz każdego zwierzęcia i odległość średniego obrazu
   **Twojego zwierzęcia** od dziewięciu pozostałych. Które jest najbliżej?
   Pokaż obok siebie: średni obraz Twojego zwierzęcia, średni obraz
   najbliższego i ich różnicę (`cmap="bwr"`). W komórce tekstowej napisz
   jednym–dwoma zdaniami, czym różnią się te dwa „średnie rysunki".

### Część 2 — klasyfikator i jego granice (ok. 25 min)

1. Zbuduj klasyfikator „najbliższy średni obraz" na znormalizowanych danych
   (jak w notatkach). Podaj trafność na zbiorze testowym, trafność dla
   Twojego zwierzęcia i zwierzę, za które Twoje rysunki są brane najczęściej.
2. Sprawdź dwa pomysły zespołu. **(a)** Rysunki można by zapisywać
   w mniejszej rozdzielczości — powtórz klasyfikator na co drugim pikselu
   (14 × 14) i co czwartym (7 × 7). **(b)** Dzieci rysują zwierzęta
   zwrócone w lewo albo w prawo — sprawdź klasyfikator na **odbitych
   lustrzanie** rysunkach testowych (średnie obrazy zostają z nieodbitych
   rysunków treningowych). Zbierz w jednej tabeli trafność ogólną i trafność
   dla Twojego zwierzęcia w czterech wariantach: 28 × 28, 14 × 14, 7 × 7,
   odbite.
3. Pokaż 8 rysunków testowych Twojego zwierzęcia, które klasyfikator
   pomylił, z przewidzianym zwierzęciem w tytule. W komórce tekstowej napisz
   2–3 zdania do zespołu: czy ten klasyfikator wystarczy dla Twojego
   zwierzęcia, czy można zmniejszyć rozdzielczość rysunków i czy kierunek
   rysunku ma znaczenie.

### Wskazówki

- Rysunki Twojego zwierzęcia: `X_train[y_train == MOJA_KLASA]`. Dziesięć
  obrazów w rzędzie: `fig, osie = plt.subplots(1, 10, figsize=(12, 1.6))`
  i pętla po `osie`.
- Pozycja w posortowanej tabeli: `tabela.index.get_loc(klasy[MOJA_KLASA])`
  (numeruje od 0). Możesz też po prostu odczytać ją z tabeli.
- Odległości od średniej Twojego zwierzęcia: `((srednie -
  srednie[MOJA_KLASA]) ** 2).sum(axis=(1, 2))` — broadcasting zrobi
  wszystkie dziesięć naraz. Odległość od samego siebie wynosi 0, więc szukając
  najbliższego, pomiń ją, np. `np.argsort(odl)[1]`.
- Trzy obrazy obok siebie: `fig, osie = plt.subplots(1, 3, figsize=(9, 3))`.
- Klasyfikator najwygodniej zamknąć w funkcji, która dostaje rysunki
  treningowe i testowe i zwraca przewidziane numery klas. Wtedy warianty
  z części 2 to jedno wywołanie, np. `klasyfikuj(Xn_train[:, ::2, ::2],
  Xn_test[:, ::2, ::2])`.
- Najczęstsza pomyłka: `pd.Series(klasy[przewidziane[y_test ==
  MOJA_KLASA]]).value_counts()` — pierwsza pozycja poza Twoim zwierzęciem.
- Trafność dla Twojego zwierzęcia: `(przewidziane[y_test == MOJA_KLASA] ==
  MOJA_KLASA).mean()`.
- Nie przejmuj się, jeśli wynik jest niższy niż 67% z notatek — rysunki
  dzieci (i dorosłych w pośpiechu) są dużo trudniejsze niż zdjęcia ze sklepu.

### Punktacja (6 pkt)

| Punkty | Za co |
|---|---|
| **6 pkt** | obie części zrobione **na zajęciach** i pokazane prowadzącemu |
| **4 pkt** | jedna z dwóch części zrobiona na zajęciach |
| **2 pkt** | zadanie dokończone po zajęciach i wysłane na Moodle **w terminie** |
| **0 pkt** | brak rozwiązania albo wysłane po terminie |

Termin przesłania na Moodle: **dzień przed kolejnymi zajęciami**.

!!! danger "Serio, róbcie to na zajęciach"

    Te same 45 minut pracy jest warte 6 pkt tu i teraz albo 2 pkt w domu. Przez
    cały semestr robi to różnicę 32 punktów, czyli całej oceny w górę lub w dół.
