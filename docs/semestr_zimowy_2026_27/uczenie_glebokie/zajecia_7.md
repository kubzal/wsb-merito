# Zajęcia 7

## Sieci konwolucyjne — rozpoznawanie obrazów

Do tej pory sieć dostawała kilka albo kilkanaście cech z tabeli: wiek, opłatę,
odległość dostawy. Dziś dostanie **zdjęcie** — 784 piksele — i ma powiedzieć,
co na nim jest. Pojawią się dwie nowości naraz. Pierwsza: odpowiedzi nie są już
dwie („odejdzie / nie odejdzie"), tylko **dziesięć** — klasyfikacja
wieloklasowa, zapowiedziana na zajęciach 6. Druga: nowy rodzaj warstwy,
**konwolucja**, która patrzy na obraz tak jak człowiek — po kawałku, zwracając
uwagę na to, co leży obok siebie. Sieci z takimi warstwami (**CNN** —
*convolutional neural networks*) od kilkunastu lat rozpoznają obrazy
w telefonach, samochodach i aparatach medycznych.

Po dzisiejszych zajęciach będziesz w stanie:

- zbudować sieć do klasyfikacji wieloklasowej — dziesięć wyjść,
  `nn.CrossEntropyLoss`, przewidywanie przez `argmax`,
- zamienić wyjścia sieci na prawdopodobieństwa funkcją **softmax**,
- wyjaśnić, dlaczego sieć gęsta na spłaszczonych pikselach źle znosi
  przesunięcie obrazu,
- opisać, jak działa **konwolucja** (filtr, mapa cech) i **pooling**,
- zbudować sieć konwolucyjną w PyTorch i śledzić kształt tensora `(N, C, H, W)`
  warstwa po warstwie,
- policzyć parametry warstwy konwolucyjnej i porównać je z siecią gęstą,
- ocenić klasyfikator obrazów: trafność, macierz pomyłek, trafność
  w klasach i próg pewności.

!!! tip "Przykłady z zajęć w Colabie"

    Cały materiał z tej strony jest też w gotowym notatniku — z kodem do
    uruchomienia. Otwórz go i uruchamiaj komórki po kolei, czytając materiał. Żeby zachować
    swoje zmiany, zapisz kopię: **Plik → Zapisz kopię na Dysku**.

    [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kubzal/wsb-merito/blob/main/notebooks/semestr_zimowy_2026_27/uczenie_glebokie/zajecia_7.ipynb)

!!! info "Godzinę temu na Data Science w Pythonie"

    Poznaliśmy 14 000 zdjęć produktów sklepu MeritoModa i zbudowaliśmy
    klasyfikator bez uczenia maszynowego: zdjęcie dostaje kategorię
    najbliższego **średniego obrazu**. Trafił w **67%** przypadków, a koszule
    rozpoznawał tylko w 17%. To nasz model bazowy — dziś sprawdzimy, o ile lepiej
    poradzi sobie sieć.

---

## Plan na dziś

| Blok | Czas |
|---|---|
| Dane i klasyfikacja wieloklasowa | 8 min |
| Sieć gęsta na pikselach | 7 min |
| Konwolucja — filtr, który przesuwa się po obrazie | 10 min |
| Pooling i sieć konwolucyjna | 10 min |
| Gdzie sieć się myli i jak bardzo jest pewna | 7 min |
| Ściągawka | 3 min |
| **Zadanie 7** | **45 min** |

---

## Przygotowanie

### Dane

Te same zdjęcia co na DS w Pythonie. Podział na trening i walidację robimy jak
zawsze, z `stratify`, żeby każda kategoria była w obu częściach po równo:

```python
import copy
import urllib.request
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import torch
from torch import nn
from torch.utils.data import TensorDataset, DataLoader
from sklearn.model_selection import train_test_split

URL = "https://kubzal.github.io/wsb-merito/semestr_zimowy_2026_27/data_science_w_pythonie/dane/zdjecia_produktow.npz"
urllib.request.urlretrieve(URL, "zdjecia_produktow.npz")
dane_npz = np.load("zdjecia_produktow.npz")
X_train, y_train = dane_npz["X_train"], dane_npz["y_train"]
X_test, y_test = dane_npz["X_test"], dane_npz["y_test"]
klasy = dane_npz["klasy"]

X_tr, X_val, y_tr, y_val = train_test_split(
    X_train, y_train, test_size=0.2, random_state=42, stratify=y_train)
print(X_tr.shape, X_val.shape, X_test.shape)
print(klasy)
```

```text
(9600, 28, 28) (2400, 28, 28) (2000, 28, 28)
['T-shirt' 'spodnie' 'sweter' 'sukienka' 'płaszcz' 'sandał' 'koszula'
 'sneakers' 'torba' 'botki']
```

### Obrazy jako tensory

Piksele dzielimy przez 255 — to skalowanie cech, tylko prostsze niż
`StandardScaler`, bo wszystkie „cechy" mają ten sam zakres 0–255. Dochodzi
jedna nowość: `unsqueeze(1)` wstawia dodatkowy wymiar o długości 1.

```python
def X_na_tensor(X):
    return torch.tensor(X / 255, dtype=torch.float32).unsqueeze(1)

dane = (X_na_tensor(X_tr), torch.tensor(y_tr), X_na_tensor(X_val), torch.tensor(y_val))
X_test_t = X_na_tensor(X_test)

print("obrazy:", dane[0].shape, dane[0].dtype)
print("etykiety:", dane[1].shape, dane[1].dtype, dane[1][:10])
```

```text
obrazy: torch.Size([9600, 1, 28, 28]) torch.float32
etykiety: torch.Size([9600]) torch.int64 tensor([1, 5, 8, 1, 2, 8, 3, 2, 0, 6])
```

Warstwy do obrazów w PyTorch oczekują tensora o kształcie **`(N, C, H, W)`**:

| Wymiar | Znaczenie | U nas |
|---|---|---|
| `N` | liczba obrazów | 9600 |
| `C` | liczba **kanałów** | 1 (odcienie szarości; kolorowe zdjęcie miałoby 3) |
| `H`, `W` | wysokość i szerokość | 28 × 28 |

Etykiety to teraz **liczby całkowite** 0–9 (`int64`) i zostają płaską listą —
bez `.view(-1, 1)` i bez zamiany na `float32`, jak przy klasyfikacji
binarnej. Za chwilę zobaczysz dlaczego.

### Funkcja `trenuj`

Bierzemy **bez zmian** funkcję z zajęć 6 — z wczesnym zatrzymaniem. Zmienią
się tylko model i funkcja straty, które podajemy z zewnątrz. Dochodzą dwie małe
funkcje pomocnicze:

```python
def trenuj(model, dane, funkcja_straty, optymalizator, epoki=100, cierpliwosc=None):
    X_tr_t, y_tr_t, X_val_t, y_val_t = dane
    paczki = DataLoader(TensorDataset(X_tr_t, y_tr_t), batch_size=32, shuffle=True)

    historia_tr, historia_val = [], []
    najlepsza_strata, najlepsze_wagi, bez_poprawy = float("inf"), None, 0
    for epoka in range(epoki):
        model.train()
        suma = 0
        for xb, yb in paczki:
            optymalizator.zero_grad()
            strata = funkcja_straty(model(xb), yb)
            strata.backward()
            optymalizator.step()
            suma += strata.item()
        historia_tr.append(suma / len(paczki))

        model.eval()
        with torch.no_grad():
            strata_val = funkcja_straty(model(X_val_t), y_val_t).item()
        historia_val.append(strata_val)

        if strata_val < najlepsza_strata:
            najlepsza_strata, bez_poprawy = strata_val, 0
            najlepsze_wagi = copy.deepcopy(model.state_dict())
        else:
            bez_poprawy += 1
            if cierpliwosc is not None and bez_poprawy >= cierpliwosc:
                break

    if cierpliwosc is not None:
        model.load_state_dict(najlepsze_wagi)
    return historia_tr, historia_val


def przewidz(model, X_t):
    model.eval()
    with torch.no_grad():
        return model(X_t).argmax(dim=1).numpy()


def liczba_parametrow(model):
    return sum(p.numel() for p in model.parameters())
```

`przewidz` i `argmax` wyjaśnimy w następnej sekcji. `liczba_parametrow` sumuje
liczbę elementów (`numel`) we wszystkich tensorach wag i biasów — to samo
liczyliśmy ręcznie na zajęciach 5.

---

## Klasyfikacja wieloklasowa

### Dziesięć wyjść zamiast jednego

W klasyfikacji binarnej sieć miała **jeden** neuron wyjściowy z sigmoidą:
prawdopodobieństwo, że klient odejdzie. Przy dziesięciu kategoriach sieć ma
**dziesięć** neuronów wyjściowych, po jednym na kategorię. Każdy zwraca
**wynik** (*logit*) — dowolną liczbę, im większa, tym bardziej sieć „głosuje"
na tę kategorię. Przewidziana kategoria to ta z największym wynikiem:
**`argmax`**.

Żeby zamienić wyniki na prawdopodobieństwa, używa się funkcji **softmax**:
podnosi `e` do potęgi każdego wyniku i dzieli przez sumę. Wychodzą liczby od 0
do 1, które sumują się do 1, a kolejność się nie zmienia — największy wynik
dostaje największe prawdopodobieństwo.

```python
wyniki = torch.tensor([[2.0, 0.5, -1.0, 3.5]])     # wyjścia sieci dla 1 obrazu i 4 klas
print("softmax:", torch.softmax(wyniki, dim=1).round(decimals=3))
print("suma:   ", round(torch.softmax(wyniki, dim=1).sum().item(), 3))
print("argmax: ", wyniki.argmax(dim=1).item())
```

```text
softmax: tensor([[0.1740, 0.0390, 0.0090, 0.7790]])
suma:    1.0
argmax:  3
```

`dim=1` znaczy „wzdłuż klas" — wiersz to obraz, kolumna to klasa, tak jak
`axis=1` w numpy.

### `CrossEntropyLoss`

Funkcja straty dla wielu klas to **`nn.CrossEntropyLoss()`**. Robi to samo co
BCE, tylko dla dziesięciu klas: kara jest tym większa, im mniejsze
prawdopodobieństwo sieć dała **prawdziwej** kategorii. Dwie rzeczy, które łatwo
pomylić:

- `CrossEntropyLoss` **sama** liczy softmax w środku. Dlatego ostatnia warstwa
  to zwykłe `nn.Linear(…, 10)` **bez** aktywacji — tak jak
  `BCEWithLogitsLoss` z zajęć 6. Dodanie `nn.Softmax` na końcu modelu to
  częsty błąd: sieć uczy się wtedy wolniej i gorzej.
- Etykiety podajesz jako **numery klas** (`int64`), a nie jako dziesięć zer
  i jedynek. Dlatego `y` zostało płaską listą liczb całkowitych.

| Zadanie | Ostatnia warstwa | Strata | Przewidywanie |
|---|---|---|---|
| klasyfikacja binarna | `Linear(…, 1)` + `Sigmoid()` | `nn.BCELoss()` | `p > 0.5` |
| regresja | `Linear(…, 1)` | `nn.MSELoss()` | wynik wprost |
| **klasyfikacja wieloklasowa** | **`Linear(…, 10)`** | **`nn.CrossEntropyLoss()`** | **`argmax(dim=1)`** |

---

## Sieć gęsta na pikselach

### 784 cechy

Najprostszy pomysł: spłaszczyć obraz do 784 liczb — jak na DS w Pythonie —
i podać je sieci gęstej z zajęć 5. Spłaszczanie robi warstwa `nn.Flatten()`:
z `(N, 1, 28, 28)` robi `(N, 784)`.

```python
def siec_gesta():
    torch.manual_seed(42)
    return nn.Sequential(
        nn.Flatten(),
        nn.Linear(784, 128), nn.ReLU(),
        nn.Linear(128, 10),
    )

mlp = siec_gesta()
historia_tr, historia_val = trenuj(mlp, dane, nn.CrossEntropyLoss(),
                                   torch.optim.Adam(mlp.parameters(), lr=0.001), epoki=30, cierpliwosc=3)

p_mlp = przewidz(mlp, X_test_t)
print("parametrów:", liczba_parametrow(mlp))
print("epok:", len(historia_val), "| najlepsza:", np.argmin(historia_val))
print("trafność na teście:", (p_mlp == y_test).mean())
```

```text
parametrów: 101770
epok: 12 | najlepsza: 8
trafność na teście: 0.838
```

Trening trwa kilka sekund, a trafność skacze z 67% (najbliższy średni obraz)
do ok. **84%**. Sieć ma jednak ponad **100 tysięcy** parametrów — prawie
wszystkie w pierwszej warstwie: 784 × 128 wag plus 128 biasów.

### Przesunięcie o dwa piksele

Sprawdźmy, jak sieć radzi sobie ze zdjęciami przesuniętymi o kilka pikseli
w prawo — jakby fotograf stanął trochę z boku. `torch.roll` przesuwa piksele
wzdłuż wybranego wymiaru (3 to szerokość):

```python
for przesuniecie in [0, 1, 2, 3]:
    X_przes = torch.roll(X_test_t, shifts=przesuniecie, dims=3)
    print(f"przesunięcie o {przesuniecie} px: trafność {(przewidz(mlp, X_przes) == y_test).mean():.3f}")
```

```text
przesunięcie o 0 px: trafność 0.838
przesunięcie o 1 px: trafność 0.738
przesunięcie o 2 px: trafność 0.436
przesunięcie o 3 px: trafność 0.251
```

Człowiek nie zauważyłby różnicy, a sieć przy przesunięciu o **2 piksele**
traci prawie połowę trafności. Dlaczego? Po spłaszczeniu piksel w wierszu 14,
kolumnie 14 to po prostu kolumna nr 406. Sieć nauczyła się, że „jasna kolumna
406 i ciemna 420 znaczą spodnie". Po przesunięciu to samo miejsce spodni
trafia do kolumn 408 i 422, o których sieć wie coś zupełnie innego. Sieć gęsta
**nie wie, że piksele leżą obok siebie** — dla niej to 784 osobne cechy, tak
jak wiek i opłata.

---

## Konwolucja — filtr, który przesuwa się po obrazie

### Jak to działa

Konwolucja robi coś, co człowiek robi odruchowo: patrzy na **mały fragment**
obrazu i sprawdza, czy jest tam jakiś wzór — krawędź, róg, pasek. Wzór opisuje
**filtr**: mała siatka wag, zwykle 3 × 3. Filtr przykłada się do każdego
fragmentu 3 × 3 obrazu po kolei, mnoży piksele przez wagi i sumuje. Każda
pozycja daje jedną liczbę, a wszystkie razem — nowy obrazek, **mapę cech**.

![Filtr 3 × 3 przesuwany po fragmencie obrazu daje mapę cech](obrazki/zajecia_7_konwolucja.png)

Filtr z rysunku ma wagi −1 po lewej i +1 po prawej, więc daje dużą liczbę tam,
gdzie **z lewej jest ciemno, a z prawej jasno** — wykrywa pionową krawędź. Na
mapie cech krawędź produktu to kolumna dużych liczb (19–25), a tło i środek
produktu dają prawie zero.

### Filtr ręcznie na prawdziwym zdjęciu

W PyTorch konwolucję liczy `torch.nn.functional.conv2d`. Przyłóżmy do zdjęcia
dwa ręcznie ustawione filtry — pionowej i poziomej krawędzi:

```python
import torch.nn.functional as F

pionowa = torch.tensor([[-1., 0., 1.]] * 3)
pozioma = pionowa.T
filtry = torch.stack([pionowa, pozioma]).unsqueeze(1)    # kształt (2, 1, 3, 3): 2 filtry, 1 kanał wejścia
print("filtry:", filtry.shape)

obraz = X_test_t[:1]                                     # jedno zdjęcie, kształt (1, 1, 28, 28)
mapy = F.conv2d(obraz, filtry, padding=1)
print("mapy cech:", mapy.shape)

fig, osie = plt.subplots(1, 3, figsize=(9, 3))
osie[0].imshow(obraz[0, 0], cmap="gray")
osie[0].set_title(klasy[y_test[0]])
for os_, m, tytul in zip(osie[1:], mapy[0], ["filtr: pionowe krawędzie", "filtr: poziome krawędzie"]):
    os_.imshow(m, cmap="bwr", vmin=-3, vmax=3)      # biały = 0
    os_.set_title(tytul)
for os_ in osie:
    os_.axis("off")
```

```text
filtry: torch.Size([2, 1, 3, 3])
mapy cech: torch.Size([1, 2, 28, 28])
```

![Zdjęcie spodni i dwie mapy cech: pionowe i poziome krawędzie](obrazki/zajecia_7_filtry_reczne.png)

Filtr pionowy podświetla boki nogawek (czerwone i niebieskie to krawędzie
z jasnym po jednej albo po drugiej stronie), filtr poziomy — pasek i dół
nogawek. `padding=1` dokleja wokół obrazu ramkę zer, żeby mapa cech miała
ten sam rozmiar 28 × 28 co obraz.

### Dlaczego to lepsze od sieci gęstej

- **Sieć sama uczy się filtrów.** Dziewięć liczb filtra to zwykłe wagi —
  spadek gradientu dobiera je tak samo jak wagi w `nn.Linear`. Nikt nie musi
  wymyślać „filtra na kołnierzyk".
- **Ten sam filtr działa w każdym miejscu obrazu.** Krawędź nogawki wykryje
  po lewej, po prawej i przesuniętą o dwa piksele. Sieć gęsta musiałaby się
  tego uczyć osobno dla każdego położenia.
- **Mało parametrów.** Filtr 3 × 3 to 9 wag i 1 bias, niezależnie od
  rozmiaru obrazu. Warstwa z 16 filtrami ma 160 parametrów. Pierwsza warstwa
  sieci gęstej miała ich 100 480.

W PyTorch warstwa konwolucyjna to `nn.Conv2d(kanały_wejścia, liczba_filtrów,
kernel_size=3, padding=1)`. Każdy filtr daje jedną mapę cech, więc 16 filtrów
zamienia obraz `(1, 28, 28)` na **16 map** `(16, 28, 28)` — 16 kanałów.
Następna warstwa konwolucyjna patrzy już na wszystkie 16 map naraz i może
łączyć proste wzory (krawędzie) w bardziej złożone (rękaw, obcas, pasek torby).

---

## Pooling i sieć konwolucyjna

### Max pooling

Po konwolucji zwykle **zmniejsza się** mapy cech. `nn.MaxPool2d(2)` dzieli mapę
na kwadraty 2 × 2 i z każdego zostawia **największą** wartość:

```python
mapa = torch.tensor([[1., 3., 0., 2.],
                     [4., 2., 1., 0.],
                     [0., 1., 5., 6.],
                     [2., 0., 7., 1.]]).view(1, 1, 4, 4)
print(nn.MaxPool2d(2)(mapa))
```

```text
tensor([[[[4., 2.],
          [2., 7.]]]])
```

Mapa 4 × 4 robi się 2 × 2. Po co? Następne warstwy mają **cztery razy mniej**
liczb do przetworzenia, a informacja „w tej okolicy jest krawędź" zostaje —
nieważne, czy krawędź była w lewym górnym, czy w prawym dolnym rogu kwadratu.
To dodatkowa odporność na małe przesunięcia.

### Cała sieć

Typowa sieć konwolucyjna to kilka bloków **konwolucja → ReLU → pooling**, a na
końcu spłaszczenie i zwykła warstwa gęsta, która z map cech robi dziesięć
wyników:

```python
def siec_konwolucyjna():
    torch.manual_seed(42)
    return nn.Sequential(
        nn.Conv2d(1, 16, kernel_size=3, padding=1), nn.ReLU(), nn.MaxPool2d(2),
        nn.Conv2d(16, 32, kernel_size=3, padding=1), nn.ReLU(), nn.MaxPool2d(2),
        nn.Flatten(),
        nn.Linear(32 * 7 * 7, 10),
    )

cnn = siec_konwolucyjna()
x = X_test_t[:5]
print(f"{'wejście':12} {tuple(x.shape)}")
for warstwa in cnn:
    x = warstwa(x)
    print(f"{warstwa.__class__.__name__:12} {tuple(x.shape)}")
```

```text
wejście      (5, 1, 28, 28)
Conv2d       (5, 16, 28, 28)
ReLU         (5, 16, 28, 28)
MaxPool2d    (5, 16, 14, 14)
Conv2d       (5, 32, 14, 14)
ReLU         (5, 32, 14, 14)
MaxPool2d    (5, 32, 7, 7)
Flatten      (5, 1568)
Linear       (5, 10)
```

Przepuszczenie pięciu zdjęć warstwa po warstwie to najlepszy sposób, żeby
zrozumieć sieć — i żeby znaleźć błąd, gdy kształty się nie zgadzają. Obraz
28 × 28 z 1 kanałem staje się 16 mapami 28 × 28, po poolingu 14 × 14, potem 32
mapami 14 × 14 i 7 × 7. Spłaszczone dają 32 · 7 · 7 = **1568** liczb — stąd
`nn.Linear(32 * 7 * 7, 10)`.

Parametry warstwa po warstwie:

| Warstwa | Wzór | Parametry |
|---|---|---|
| `Conv2d(1, 16, 3)` | 16 filtrów × (3 · 3 · 1 wag + 1 bias) | 160 |
| `Conv2d(16, 32, 3)` | 32 filtry × (3 · 3 · 16 wag + 1 bias) | 4 640 |
| `Linear(1568, 10)` | 1568 · 10 wag + 10 biasów | 15 690 |
| **razem** | | **20 490** |

Filtr drugiej warstwy ma 3 · 3 · **16** wag, bo patrzy na wszystkie 16 map
z pierwszej warstwy naraz. Pooling, ReLU i Flatten nie mają parametrów.

### Trening

```python
cnn = siec_konwolucyjna()
historia_tr, historia_val = trenuj(cnn, dane, nn.CrossEntropyLoss(),
                                   torch.optim.Adam(cnn.parameters(), lr=0.001), epoki=30, cierpliwosc=3)

p_cnn = przewidz(cnn, X_test_t)
print("parametrów:", liczba_parametrow(cnn))
print("epok:", len(historia_val), "| najlepsza:", np.argmin(historia_val))
print("trafność na teście:", (p_cnn == y_test).mean())

plt.plot(historia_tr, label="trening")
plt.plot(historia_val, label="walidacja")
plt.legend()
plt.title("Sieć konwolucyjna — krzywe uczenia")
plt.xlabel("epoka")
plt.ylabel("strata (entropia krzyżowa)")
```

```text
parametrów: 20490
epok: 15 | najlepsza: 11
trafność na teście: 0.883
```

![Krzywe uczenia sieci konwolucyjnej](obrazki/zajecia_7_krzywe_cnn.png)

Strata walidacyjna przestała spadać ok. 11. epoki i po trzech kolejnych
epokach bez poprawy wczesne zatrzymanie przerwało trening. Sieć konwolucyjna
ma **pięć razy mniej parametrów** niż sieć gęsta, a trafia częściej: ok.
**88%**. Trening trwa dłużej — w Colabie na zwykłym procesorze
około minuty — bo konwolucja to dużo mnożenia, nawet przy małej liczbie wag.

!!! tip "GPU w Colabie"

    Przy większych sieciach i obrazach warto przełączyć Colab na kartę
    graficzną: **Środowisko wykonawcze → Zmień typ środowiska wykonawczego →
    GPU**. Wtedy model i dane trzeba przenieść na kartę (`model.to("cuda")`,
    `X.to("cuda")`). Na naszych małych zdjęciach zwykły procesor wystarczy.

A przesunięcie?

```python
for przesuniecie in [0, 1, 2, 3]:
    X_przes = torch.roll(X_test_t, shifts=przesuniecie, dims=3)
    print(f"przesunięcie o {przesuniecie} px:  sieć gęsta {(przewidz(mlp, X_przes) == y_test).mean():.3f}"
          f"   konwolucyjna {(przewidz(cnn, X_przes) == y_test).mean():.3f}")
```

```text
przesunięcie o 0 px:  sieć gęsta 0.838   konwolucyjna 0.883
przesunięcie o 1 px:  sieć gęsta 0.738   konwolucyjna 0.849
przesunięcie o 2 px:  sieć gęsta 0.436   konwolucyjna 0.683
przesunięcie o 3 px:  sieć gęsta 0.251   konwolucyjna 0.341
```

Przy przesunięciu o 2 piksele sieć konwolucyjna wciąż trafia w ponad dwóch
przypadkach na trzy, a gęsta — w mniej niż połowie. Przy 3 pikselach obie się
sypią: pooling daje odporność tylko na **małe** przesunięcia. W praktyce
dokłada się do treningu przesunięte i odbite kopie zdjęć (*augmentacja
danych*), żeby sieć zobaczyła takie przypadki.

---

## Gdzie sieć się myli i jak bardzo jest pewna

### Co widzi pierwsza warstwa

Mapy cech wytrenowanej sieci można obejrzeć tak samo jak te z ręcznych
filtrów. Przepuśćmy jeden botek przez pierwszą warstwę konwolucyjną i ReLU:

```python
with torch.no_grad():
    mapy = cnn[1](cnn[0](X_test_t[y_test == 9][:1]))      # Conv2d, potem ReLU
print(mapy.shape)

fig, osie = plt.subplots(2, 8, figsize=(11, 3))
for i, os_ in enumerate(osie.ravel()):
    os_.imshow(mapy[0, i], cmap="gray")
    os_.set_title(f"filtr {i}", fontsize=8)
    os_.axis("off")
```

```text
torch.Size([1, 16, 28, 28])
```

![Szesnaście map cech pierwszej warstwy dla zdjęcia botka](obrazki/zajecia_7_mapy_cech.png)

Każdy filtr nauczył się czegoś innego: jedne podświetlają cały jasny obszar
buta, inne tylko krawędzie i faktury (sznurówki, podeszwę), jeszcze inne —
ciemne tło wokół. Filtr 11 na tym zdjęciu nie wykrył niczego: ReLU wyzerowało
wszystkie jego wyniki, bo szuka wzoru, którego w botku nie ma. Nikt tych
filtrów nie projektował — wystarczyła funkcja straty i spadek gradientu.

### Trafność w kategoriach

Ogólna trafność ukrywa różnice między kategoriami. Zestawmy wszystkie trzy
podejścia — model bazowy z DS w Pythonie policzymy tu jeszcze raz w kilku
linijkach:

```python
srednie = np.array([X_train[y_train == k].mean(axis=0) / 255 for k in range(10)])
odleglosci = np.stack([((X_test / 255 - srednie[k]) ** 2).sum(axis=(1, 2)) for k in range(10)], axis=1)
p_bazowy = odleglosci.argmin(axis=1)

porownanie = pd.DataFrame({
    "średni obraz": pd.Series(p_bazowy == y_test).groupby(klasy[y_test]).mean(),
    "sieć gęsta": pd.Series(p_mlp == y_test).groupby(klasy[y_test]).mean(),
    "konwolucyjna": pd.Series(p_cnn == y_test).groupby(klasy[y_test]).mean(),
}).sort_values("konwolucyjna")
porownanie.loc["RAZEM"] = [(p == y_test).mean() for p in [p_bazowy, p_mlp, p_cnn]]
porownanie.round(3)
```

```text
          średni obraz  sieć gęsta  konwolucyjna
koszula          0.165       0.730         0.615
sweter           0.430       0.730         0.800
płaszcz          0.545       0.630         0.830
T-shirt          0.705       0.765         0.875
sukienka         0.840       0.890         0.925
sandał           0.730       0.935         0.945
spodnie          0.855       0.940         0.950
botki            0.890       0.910         0.960
sneakers         0.795       0.895         0.960
torba            0.745       0.955         0.970
RAZEM            0.670       0.838         0.883
```

Obie sieci poprawiły każdą kategorię, najbardziej te najtrudniejsze: koszulę,
sweter i płaszcz. Zwróć uwagę na koszulę — lepiej rozpoznaje ją **sieć
gęsta** (73%) niż konwolucyjna (62%). Model lepszy ogólnie nie musi być lepszy
w każdej kategorii, dlatego zawsze warto zajrzeć do tabeli po kategoriach.
Koszula wciąż jest najsłabsza w sieci konwolucyjnej — ale i człowiek miałby
kłopot odróżnić w 28 × 28 pikselach koszulę od T-shirtu. Z kim ją myli sieć?
Wiersz macierzy pomyłek:

```python
pomylki = pd.crosstab(pd.Series(klasy[y_test], name="prawdziwa"),
                      pd.Series(klasy[p_cnn], name="przewidziana"))
pomylki.loc["koszula"].sort_values(ascending=False)
```

```text
przewidziana
koszula     123
T-shirt      34
płaszcz      18
sweter       14
sukienka      7
torba         4
botki         0
sandał        0
sneakers      0
spodnie       0
Name: koszula, dtype: int64
```

### Pewność sieci

Softmax daje dla każdego zdjęcia dziesięć prawdopodobieństw. Największe z nich
to **pewność** sieci. Czy pewne odpowiedzi są częściej trafne?

```python
cnn.eval()
with torch.no_grad():
    prawd = torch.softmax(cnn(X_test_t), dim=1).numpy()
pewnosc = prawd.max(axis=1)

print("pierwsze zdjęcie:", prawd[0].round(3), "→", klasy[prawd[0].argmax()])

for prog in [0.5, 0.8, 0.9, 0.95]:
    pewne = pewnosc >= prog
    print(f"próg {prog}: automatycznie {pewne.mean():.1%} zdjęć, "
          f"trafność wśród nich {(p_cnn[pewne] == y_test[pewne]).mean():.1%}")
```

```text
pierwsze zdjęcie: [0. 1. 0. 0. 0. 0. 0. 0. 0. 0.] → spodnie
próg 0.5: automatycznie 96.1% zdjęć, trafność wśród nich 90.5%
próg 0.8: automatycznie 78.1% zdjęć, trafność wśród nich 96.4%
próg 0.9: automatycznie 68.5% zdjęć, trafność wśród nich 98.1%
próg 0.95: automatycznie 59.5% zdjęć, trafność wśród nich 98.8%
```

To bardzo praktyczna informacja. Sklep nie musi wybierać między „sieć
decyduje o wszystkim" a „ludzie sprawdzają wszystko". Przy progu 0.9 sieć sama
kategoryzuje ok. dwóch trzecich zdjęć i myli się tylko w 2 przypadkach na 100.
Resztę — zdjęcia, przy których sieć się waha — ogląda człowiek.

!!! warning "Pewność to nie gwarancja"

    Sieć bywa **pewna i w błędzie** — przy progu 0.9 myli się wciąż co
    pięćdziesiąte zdjęcie. A na zdjęciu, jakiego nigdy nie widziała (np.
    kapelusz), i tak wskaże jedną z dziesięciu kategorii, czasem z dużą
    pewnością. Próg trzeba dobrać na danych i sprawdzać, a nie ustawić raz na
    zawsze.

---

## Ściągawka

| Chcę… | Kod |
|---|---|
| obrazy jako tensor `(N, 1, 28, 28)` | `torch.tensor(X / 255, dtype=torch.float32).unsqueeze(1)` |
| etykiety wieloklasowe | `torch.tensor(y)` (`int64`, bez `.view(-1, 1)`) |
| ostatnia warstwa i strata | `nn.Linear(…, 10)`, `nn.CrossEntropyLoss()` |
| przewidziana klasa | `model(X).argmax(dim=1)` |
| prawdopodobieństwa | `torch.softmax(model(X), dim=1)` |
| spłaszczenie w modelu | `nn.Flatten()` |
| warstwa konwolucyjna | `nn.Conv2d(kanały_wej, filtry, kernel_size=3, padding=1)` |
| pooling | `nn.MaxPool2d(2)` |
| kształt warstwa po warstwie | `x = X[:5]`, `for w in model: x = w(x); print(x.shape)` |
| liczba parametrów | `sum(p.numel() for p in model.parameters())` |
| parametry konwolucji | filtry × (k · k · kanały_wej + 1) |
| przesunięcie obrazów | `torch.roll(X, shifts=2, dims=3)` |
| trafność w kategoriach | `pd.Series(p == y).groupby(klasy[y]).mean()` |
| zdjęcia pewne | `pewnosc = prawd.max(axis=1)`, `pewnosc >= 0.9` |

---

## Zadanie 7 — Sieć, która zgaduje rysunki (6 pkt)

**Czas:** maks. 45 minut
**Środowisko:** Google Colab
**Oddanie:** notatnik `.ipynb` na Moodle

Wracamy do gry MeritoKids z DS w Pythonie: dziecko rysuje zwierzę, a aplikacja
zgaduje, co to jest (rysunki z gry [„Quick, Draw!"
Google](https://quickdraw.withgoogle.com/data), licencja CC BY 4.0).
Najbliższy średni obraz trafia tylko w co drugi rysunek — za mało. Ty
budujesz sieć konwolucyjną w swoim wariancie i odpowiadasz na pytanie: przy
ilu rysunkach **Twojego zwierzęcia** aplikacja może od razu powiedzieć „To
kot!", a kiedy powinna dopytać dziecko „Czy to kot?"?

Na początku notatnika wpisz swój numer albumu — od niego zależy liczba filtrów
Twojej sieci i zwierzę (to samo co na DS w Pythonie). Ta komórka zastępuje
sekcję „Dane" z notatek — wczytuje rysunki zamiast zdjęć ubrań:

```python
NR_ALBUMU = 123456   # ← wpisz swój numer albumu

import copy
import urllib.request
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import torch
from torch import nn
from torch.utils.data import TensorDataset, DataLoader
from sklearn.model_selection import train_test_split

URL = "https://kubzal.github.io/wsb-merito/semestr_zimowy_2026_27/data_science_w_pythonie/dane/rysunki_zwierzat.npz"
urllib.request.urlretrieve(URL, "rysunki_zwierzat.npz")
dane_npz = np.load("rysunki_zwierzat.npz")
X_train, y_train = dane_npz["X_train"], dane_npz["y_train"]
X_test, y_test = dane_npz["X_test"], dane_npz["y_test"]
klasy = dane_npz["klasy"]

X_tr, X_val, y_tr, y_val = train_test_split(
    X_train, y_train, test_size=0.2, random_state=42, stratify=y_train)

MOJE_FILTRY = [8, 16, 32][NR_ALBUMU % 3]
MOJA_KLASA = NR_ALBUMU % 10
print("Filtry w pierwszej warstwie:", MOJE_FILTRY, "| moje zwierzę:", klasy[MOJA_KLASA])
```

Potem skopiuj z notatek **bez zmian** kod z sekcji „Obrazy jako tensory"
i „Funkcja `trenuj`" (razem z `przewidz` i `liczba_parametrow`).

Rób części po kolei i **pokaż mi wynik każdej części, gdy będzie gotowa**.

### Część 1 — Twoja sieć konwolucyjna (ok. 20 min)

1. Zbuduj sieć konwolucyjną jak w notatkach, ale z `MOJE_FILTRY` filtrami
   w pierwszej warstwie konwolucyjnej i `2 * MOJE_FILTRY` w drugiej (popraw
   też warstwę `nn.Linear`). Przepuść przez nią 5 rysunków warstwa po
   warstwie i wypisz kształty. Policz parametry funkcją i sprawdź je ręcznie
   ze wzoru.
2. Wytrenuj ją (Adam, `lr=0.001`, `epoki=30`, `cierpliwosc=3`). Narysuj krzywe
   uczenia, podaj liczbę epok i trafność na teście.
3. Wytrenuj też sieć gęstą z notatek (784 → 128 → 10). Zestaw w tabeli trzy
   modele — najbliższy średni obraz (52,9% — wynik z zadania na DS
   w Pythonie), sieć gęstą i swoją sieć konwolucyjną — z liczbą parametrów
   i trafnością. W komórce tekstowej odpowiedz w 1–2 zdaniach: czy więcej
   parametrów znaczy lepszy model? Czy przewaga sieci konwolucyjnej jest
   tu większa czy mniejsza niż na zdjęciach ubrań z notatek?

### Część 2 — Twoje zwierzę (ok. 25 min)

1. Policz trafność dla Twojego zwierzęcia dla sieci gęstej i swojej sieci
   konwolucyjnej i porównaj z wynikiem klasyfikatora z DS w Pythonie. Z którym
   zwierzęciem sieć konwolucyjna najczęściej myli Twoje? Pokaż 8 pomylonych
   rysunków Twojego zwierzęcia z przewidzianym zwierzęciem i pewnością
   w tytule.
2. Policz pewność sieci konwolucyjnej dla każdego rysunku testowego. Dla
   progów 0.5, 0.8, 0.9 i 0.95 zrób tabelę: jaki odsetek rysunków sieć
   rozpoznaje sama i z jaką trafnością — dla wszystkich rysunków i **tylko
   dla rysunków Twojego zwierzęcia**.
3. W komórce tekstowej napisz 2–3 zdania do zespołu MeritoKids: jaki próg
   proponujesz dla Twojego zwierzęcia, przy ilu jego rysunkach (na 100)
   aplikacja będzie musiała dopytać dziecko i ile razy (na 100) powie pewnym
   głosem coś nieprawdziwego.

### Wskazówki

- Przy `MOJE_FILTRY = 8` druga warstwa ma 16 filtrów, a do `nn.Linear`
  trafia 16 · 7 · 7 liczb. Ogólnie: `nn.Linear(2 * MOJE_FILTRY * 7 * 7, 10)`.
  Pooling zmniejsza 28 → 14 → 7 niezależnie od liczby filtrów.
- Wzór na parametry jest w tabeli w sekcji „Cała sieć" — podstaw
  `MOJE_FILTRY` zamiast 16.
- Przed budową każdej sieci `torch.manual_seed(42)` — funkcje z notatek robią
  to same, jeśli je skopiujesz i zmienisz tylko liczby filtrów.
- Trafność dla Twojego zwierzęcia: `(p_cnn[y_test == MOJA_KLASA] ==
  MOJA_KLASA).mean()`. Wynik z DS w Pythonie masz w swoim notatniku z zadania
  7 z DS — albo policz go jeszcze raz kodem z sekcji „Trafność w kategoriach".
- Pomylone rysunki: `zle = np.flatnonzero((y_test == MOJA_KLASA) & (p_cnn !=
  MOJA_KLASA))`, tytuł np. `f"{klasy[p_cnn[i]]} {pewnosc[i]:.2f}"`.
- Tabela progów: w pętli po progach zbieraj słowniki do listy, potem
  `pd.DataFrame(lista)`. Dla Twojego zwierzęcia użyj maski `moja = y_test ==
  MOJA_KLASA` i licz na `pewnosc[moja]`, `p_cnn[moja]`, `y_test[moja]`.
- Trafności będą niższe niż na ubraniach z notatek — rysunki są trudniejsze.
  To nie błąd w kodzie.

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
