# Zajęcia 4

## Pierwszy model uczenia maszynowego — prognoza zamiast opisu

Przez trzy zajęcia pytaliśmy dane, **co się wydarzyło**: gdzie spadła sprzedaż, ile
zarabia typowy pracownik, który kanał przyprowadza najlepszych klientów. Dziś
pierwszy raz zapytamy, **co się wydarzy** — i odpowiedzi nie wymyślimy sami, tylko
każemy ją znaleźć komputerowi.

To jest uczenie maszynowe. Brzmi groźnie, ale model, który dziś zbudujemy —
**drzewo decyzyjne** — to po prostu kilka pytań typu „tak/nie", które komputer
sam wybrał, oglądając przykłady z przeszłości. Da się je przeczytać jak zagnieżdżone
`JEŻELI` z Excela. A najważniejsza lekcja dnia jest ekonomiczna, nie informatyczna:
**model z 90% skuteczności może być wart dokładnie zero złotych**.

Po dzisiejszych zajęciach będziesz w stanie:

- wyjaśnić, czym model predykcyjny różni się od analizy opisowej i czym są
  **cechy** i **zmienna celu**,
- podzielić dane na uczące i testowe — i wyjaśnić, po co,
- wytrenować drzewo decyzyjne w scikit-learn i odczytać z niego reguły,
- porównać model z **modelem bazowym** i przeczytać **macierz pomyłek**,
- rozpoznać **przeuczenie** i ocenić model w złotówkach, a nie tylko w procentach.

!!! tip "Przykłady z zajęć w Colabie"

    Cały materiał jest też w gotowym notatniku — z kodem do uruchomienia.
    Otwórz go i uruchamiaj komórki po kolei, czytając materiał. Żeby zachować
    swoje zmiany, zapisz kopię: **Plik → Zapisz kopię na Dysku**.

    [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kubzal/wsb-merito/blob/main/notebooks/semestr_zimowy_2026_27/data_science/zajecia_4.ipynb)

---

## Plan na dziś

| Blok | Czas |
|---|---|
| Od opisu do prognozy | 5 min |
| Pierwszy model: dane, podział, drzewo | 20 min |
| Przerwa | 10 min |
| Jak czyta się drzewo | 10 min |
| Skuteczność, która kłamie | 15 min |
| **Zadanie 4** | **60 min** |
| **Test końcowy na Moodle** (zajęcia 1–3) | **60 min** |

---

## Od opisu do prognozy

Na koniec zajęć 3 była ta tabela:

| Analityka opisowa | Analityka predykcyjna |
|---|---|
| Co się wydarzyło? | Co się prawdopodobnie wydarzy? |
| Ilu klientów przestało kupować? | **Który** klient przestanie kupować w przyszłym miesiącu? |
| średnie, grupy, wykresy | modele uczenia maszynowego |

Jak komputer ma przewidzieć, kto odejdzie? Można napisać reguły samemu: „jeśli
klient przychodzi rzadko, to pewnie odejdzie". Tylko co znaczy „rzadko" — dwa
razy w miesiącu? Pięć? I czy ważniejsze jest to, czy rodzaj karnetu?

**Uczenie maszynowe** odwraca kolejność: dajesz komputerowi **przykłady
z przeszłości, w których znasz już odpowiedź**, a on sam szuka reguł, które
najlepiej je rozdzielają. Potem stosuje te reguły do nowych przypadków, w których
odpowiedzi jeszcze nie znasz.

| Pojęcie | Co to jest | U nas dziś |
|---|---|---|
| **cechy** (*features*, `X`) | informacje, które znasz w chwili podejmowania decyzji | wiek, staż, karnet, liczba wizyt |
| **zmienna celu** (*target*, `y`) | to, co chcesz przewidzieć | czy klient zrezygnował |
| **klasyfikacja** | cel to kategoria | odejdzie / zostanie, spłaci / nie spłaci |
| **regresja** | cel to liczba | ile klient wyda w przyszłym roku |

Dziś robimy klasyfikację — i to najprostszą: dwie kategorie, „tak" albo „nie".

### Dane, na których pracujemy

**MeritoFit** to sieć klubów fitness. Klienci kupują karnet miesięczny albo
roczny. Każdej jesieni część z nich rezygnuje — a dział obsługi klienta ma czas
zadzwonić co miesiąc do ok. 100 osób z ofertą (darmowy trening z trenerem,
rabat na kolejny miesiąc). Pytanie brzmi: **do kogo dzwonić?**

Mamy dane o 2000 członków ze stanu na koniec sierpnia 2026 r. i wiemy, kto
z nich zrezygnował do końca listopada:

- :material-file-delimited: [**czlonkowie_fitness_2026.csv**](dane/czlonkowie_fitness_2026.csv)

| Kolumna | Co oznacza |
|---|---|
| `klient_id` | identyfikator członka klubu |
| `wiek` | wiek (lata) |
| `staz_mies` | od ilu miesięcy jest członkiem klubu |
| `karnet` | `miesięczny` albo `roczny` |
| `wizyty_mies` | ile razy był w klubie w sierpniu |
| `zajecia_grupowe` | czy chodzi na zajęcia grupowe: `tak` / `nie` |
| `zrezygnowal` | **1** — zrezygnował do końca listopada, **0** — nadal jest członkiem |

Ostatnia kolumna to **zmienna celu**. Pozostałe — poza identyfikatorem — to
kandydaci na **cechy**.

---

## Pierwszy model

### Rozpoznanie terenu

Lista kontrolna EDA z zajęć 3 obowiązuje zawsze — także przed modelem. Tu dane
są czyste, więc ograniczymy się do najważniejszego: jak wygląda zmienna celu
i czym różnią się obie grupy.

```python
import pandas as pd
import matplotlib.pyplot as plt

URL = "https://kubzal.github.io/wsb-merito/semestr_zimowy_2026_27/data_science/dane/czlonkowie_fitness_2026.csv"
df = pd.read_csv(URL)

df.head()
```

```text
  klient_id  wiek  staz_mies      karnet  wizyty_mies zajecia_grupowe  \
0     M0001    22         18  miesięczny            5             tak
1     M0002    18         11  miesięczny            1             tak
2     M0003    38          5      roczny            7             tak
3     M0004    20         10      roczny           10             nie
4     M0005    33         12  miesięczny           11             nie

   zrezygnowal
0            0
1            1
2            0
3            0
4            0
```

```python
df["zrezygnowal"].value_counts(normalize=True)
```

```text
zrezygnowal
0    0.7835
1    0.2165
Name: proportion, dtype: float64
```

`normalize=True` zamienia liczby na udziały. **78% klientów zostaje, 22%
odchodzi.** Zapamiętaj te 78% — wrócą po przerwie i zepsują nam humor.

Czym różnią się ci, którzy odeszli? Średnie w obu grupach — `groupby` z zajęć 1:

```python
df.groupby("zrezygnowal")[["wiek", "staz_mies", "wizyty_mies"]].mean().round(1)
```

```text
             wiek  staz_mies  wizyty_mies
zrezygnowal
0            33.0       14.5         10.5
1            33.1       13.8          3.8
```

Wiek i staż prawie takie same. Za to liczba wizyt — **10,5 kontra 3,8**. Ci,
którzy odchodzą, przestali przychodzić już w sierpniu. A kolumny tekstowe?
Średnia z zer i jedynek to odsetek (trik z zajęć 3):

```python
print(df.groupby("karnet")["zrezygnowal"].mean().round(2))
print(df.groupby("zajecia_grupowe")["zrezygnowal"].mean().round(2))
```

```text
karnet
miesięczny    0.29
roczny        0.08
Name: zrezygnowal, dtype: float64
zajecia_grupowe
nie    0.26
tak    0.14
Name: zrezygnowal, dtype: float64
```

Z karnetem miesięcznym rezygnuje 29%, z rocznym — 8% (roczny trudniej po prostu
porzucić). Na zajęciach grupowych — 14% wobec 26%. Pytanie, które chcemy zadać
modelowi: **jak to wszystko połączyć w jedną decyzję o konkretnym kliencie?**

### Przygotowanie: model rozumie tylko liczby

Drzewo w scikit-learn nie wie, co znaczy „roczny" albo „tak". Zamieniamy tekst na
zera i jedynki — maską, którą znasz od zajęć 1:

```python
df["karnet_roczny"] = (df["karnet"] == "roczny").astype(int)
df["grupowe"] = (df["zajecia_grupowe"] == "tak").astype(int)

cechy = ["wiek", "staz_mies", "wizyty_mies", "karnet_roczny", "grupowe"]
X = df[cechy]
y = df["zrezygnowal"]

X.head()
```

```text
   wiek  staz_mies  wizyty_mies  karnet_roczny  grupowe
0    22         18            5              0        1
1    18         11            1              0        1
2    38          5            7              1        1
3    20         10           10              1        0
4    33         12           11              0        0
```

- `(df["karnet"] == "roczny")` daje `True`/`False`, a `.astype(int)` zamienia to
  na `1`/`0`.
- `X` (wielka litera) to tabela z cechami, `y` (mała) — kolumna z odpowiedziami.
  Tak się to nazywa w każdym poradniku na świecie, więc trzymamy się konwencji.
- `klient_id` nie jest cechą — numer klienta nic nie mówi o tym, czy odejdzie.

### Podział na dane uczące i testowe

Wyobraź sobie egzamin, na którym prowadzący daje **dokładnie te same pytania**, co
w zestawie do ćwiczeń. Student, który wykuł odpowiedzi na pamięć, dostanie 100%,
choć nic nie rozumie. Żeby sprawdzić, czy ktoś naprawdę umie, trzeba dać mu
pytania, **których wcześniej nie widział**.

Z modelem jest tak samo. Dlatego chowamy przed nim część klientów — model uczy się
na 75% danych (**dane uczące**), a oceniamy go na pozostałych 25% (**dane
testowe**), których nie widział:

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, random_state=42, stratify=y
)

print(X_train.shape, X_test.shape)
print(y_train.mean().round(3), y_test.mean().round(3))
```

```text
(1500, 5) (500, 5)
0.217 0.216
```

- `sklearn` to biblioteka **scikit-learn** — standard uczenia maszynowego
  w Pythonie, tak jak pandas jest standardem tabel. W Colabie jest już
  zainstalowana.
- Funkcja zwraca **cztery** rzeczy naraz: cechy uczące, cechy testowe, odpowiedzi
  uczące, odpowiedzi testowe. Kolejność jest zawsze ta sama.
- `test_size=0.25` — 25% na test: 1500 klientów do nauki, 500 do sprawdzenia.
- `random_state=42` — podział jest losowy, ale ta liczba sprawia, że za każdym
  razem (i u każdego z Was) wylosuje się **ten sam** podział. Dzięki temu Twoje
  wyniki będą takie same jak moje.
- `stratify=y` — pilnuje, żeby w obu częściach był ten sam odsetek odchodzących
  (widać: 21,7% i 21,6%).

### Drzewo decyzyjne

```python
from sklearn.tree import DecisionTreeClassifier

model = DecisionTreeClassifier(max_depth=3, random_state=42)
model.fit(X_train, y_train)
```

Dwie linijki, dwa kroki:

- **tworzymy** pusty model: drzewo, które może zadać najwyżej **3 pytania** pod
  rząd (`max_depth=3`),
- **uczymy** go: `fit` to moment, w którym drzewo ogląda 1500 klientów
  i szuka pytań, które najlepiej oddzielają odchodzących od zostających.

Teraz prognoza dla klientów testowych — których model nie widział:

```python
prognozy = model.predict(X_test)

pd.DataFrame({"prawda": y_test.values[:10], "prognoza": prognozy[:10]})
```

```text
   prawda  prognoza
0       0         0
1       0         0
2       0         0
3       1         1
4       0         0
5       1         1
6       0         1
7       0         0
8       0         0
9       1         1
```

Dziesięciu pierwszych klientów testowych: w kolumnie `prawda` to, co się
naprawdę stało, w `prognoza` — co przewidział model. Prawie wszędzie się
zgadza. Ile to jest w procentach na wszystkich 500?

```python
skutecznosc = (prognozy == y_test).mean()
print(skutecznosc)
```

```text
0.894
```

Porównanie daje `True` tam, gdzie model trafił, a średnia z `True`/`False` to
odsetek trafień — ten sam trik co przy odsetku braków na zajęciach 3. **Model
trafia w 89% przypadków.** Brzmi świetnie. Czy na pewno? Wrócimy do tego po
przerwie.

!!! note "Skuteczność — jedno słowo, kilka nazw"

    Odsetek trafnych prognoz to po angielsku *accuracy*. Po polsku spotkasz
    „skuteczność", „dokładność" i „trafność" — to ta sama miara. Scikit-learn
    liczy ją też sam: `model.score(X_test, y_test)` daje dokładnie to samo.

### Prognoza dla nowych klientów

Po to w ogóle budujemy model. Dwóch nowych klientów z września:

```python
nowi = pd.DataFrame({
    "wiek": [24, 45],
    "staz_mies": [2, 30],
    "wizyty_mies": [3, 12],
    "karnet_roczny": [0, 1],
    "grupowe": [0, 1],
})

print(model.predict(nowi))
print(model.predict_proba(nowi).round(2))
```

```text
[1 0]
[[0.41 0.59]
 [0.97 0.03]]
```

- `predict` daje gotową odpowiedź: pierwszy klient **odejdzie** (1), drugi
  **zostanie** (0).
- `predict_proba` daje **pewność** modelu: dwie kolumny — szansa na „zostanie"
  i szansa na „odejdzie". Pierwszy klient: 59% na odejście, drugi: 3%.

Dla działu obsługi `predict_proba` jest cenniejsze niż samo „tak/nie": wystarczy
posortować wszystkich klientów po szansie odejścia i dzwonić od góry, aż
skończy się czas.

---

## Przerwa — 10 minut

---

## Jak czyta się drzewo

Drzewo decyzyjne ma ogromną zaletę: można je **narysować i przeczytać**.

```python
from sklearn.tree import plot_tree

plt.figure(figsize=(20, 8))
plot_tree(model, feature_names=cechy, class_names=["zostaje", "odchodzi"],
          filled=True, impurity=False, proportion=True, rounded=True, fontsize=10)
plt.show()
```

![Drzewo decyzyjne o głębokości 3 dla klientów MeritoFit](obrazki/zajecia_4_drzewo.png)

Każdy prostokąt to jedno pytanie (albo — na samym dole — odpowiedź):

- **pierwsza linijka** — pytanie, np. `wizyty_mies <= 5.5`. Jeśli odpowiedź
  brzmi **tak**, idziesz w **lewo**, jeśli **nie** — w **prawo**,
- `samples` — jaki procent klientów uczących trafia do tego prostokąta,
- `value` — jaki odsetek z nich został, a jaki odszedł,
- `class` — co model przewiduje dla tej grupy (to, czego jest więcej),
- kolor — pomarańczowy to „zostaje", niebieski to „odchodzi"; im mocniejszy,
  tym model pewniejszy.

Czytamy od góry. W korzeniu (najwyższy prostokąt) jest 100% klientów, z czego
22% odeszło — to nasz znany odsetek. Pierwsze pytanie, które drzewo wybrało
**samo**, spośród wszystkich cech i wszystkich możliwych progów, to: **czy klient
był w sierpniu najwyżej 5 razy?** Potem: **czy ma karnet miesięczny?**
(`karnet_roczny <= 0.5` to po prostu „karnet_roczny to 0"). I to w zasadzie
wszystko — model przewiduje „odchodzi" tylko w dwóch niebieskich liściach na
dole po lewej, a oba znaczą to samo:

!!! success "Reguła, którą znalazł model"

    **Najwyżej 5 wizyt w miesiącu i karnet miesięczny → odejdzie.**
    Wszyscy pozostali → zostaną.

Skoro dwa liście z lewej mówią to samo („odchodzi"), po co drzewo w ogóle je
rozdzieliło? Bo różnią się **pewnością**: wśród tych, którzy byli najwyżej 2 razy,
odchodzi ponad 80%, a wśród tych z 3–5 wizytami — niecałe 60%. Prognoza ta sama,
ale `predict_proba` już nie.

To samo da się zapisać w Excelu zagnieżdżonym `JEŻELI` (kolumna `E` to wizyty,
`D` to karnet):

```text
=JEŻELI(ORAZ(E2<=5; D2="miesięczny"); "odejdzie"; "zostanie")
```

Różnica jest taka, że tę regułę — łącznie z progiem 5 wizyt — **znalazł model**,
oglądając 1500 przykładów. Nikt mu jej nie podpowiedział.

### Które cechy były ważne

```python
pd.Series(model.feature_importances_, index=cechy).sort_values(ascending=False).round(2)
```

```text
wizyty_mies      0.74
karnet_roczny    0.25
staz_mies        0.01
wiek             0.00
grupowe          0.00
dtype: float64
```

**Ważność cech** mówi, jaki udział w rozdzielaniu klientów miała każda cecha
(razem 100%). Wizyty — trzy czwarte, karnet — jedna czwarta, reszta prawie nic.

Ciekawe jest to, co dostało **zero**: zajęcia grupowe. Przed przerwą widzieliśmy,
że na zajęciach grupowych rezygnuje 14%, a bez nich 26%. Czemu drzewo je
zignorowało? Bo ci, którzy chodzą na zajęcia grupowe, **częściej przychodzą do
klubu** — a to drzewo już wie z liczby wizyt. Zajęcia grupowe nie wnoszą nowej
informacji.

!!! danger "Model to nie przyczynowość"

    Drzewo mówi: rzadko przychodzący klienci z karnetem miesięcznym odchodzą.
    Nie mówi, że rzadkie wizyty **powodują** odejście — raczej oba są objawem
    tego, że komuś „przeszło". Wniosek „zmuśmy ludzi do częstszych wizyt, to nie
    odejdą" byłby tym samym błędem co „lody powodują utonięcia" z zajęć 2. Model
    mówi, **do kogo** dzwonić, a nie **dlaczego** ludzie odchodzą.

---

## Skuteczność, która kłamie

### Model bazowy

Nasz model ma 89% skuteczności. A teraz „model", który w ogóle nie patrzy na dane
i zawsze mówi „zostanie":

```python
print((y_test == 0).mean())
```

```text
0.784
```

**78%.** Bez drzewa, bez uczenia, bez jednej linijki sklearn. Po prostu dlatego,
że 78% klientów i tak zostaje — ten odsetek widzieliśmy przed przerwą.

To się nazywa **model bazowy** (*baseline*): najgłupsza możliwa prognoza, z którą
porównujemy każdy model. Nasze drzewo nie ma „89% skuteczności". Ma **11 punktów
procentowych więcej niż zgadywanie** — i dopiero ta liczba coś mówi.

!!! warning "Im rzadsze zdarzenie, tym bardziej skuteczność kłamie"

    Jeśli 95% klientów banku spłaca kredyt, model „wszyscy spłacą" ma 95%
    skuteczności. Jeśli oszustem jest 1 transakcja na 1000, model „nikt nie
    oszukuje" ma 99,9%. Oba są **bezużyteczne** — pierwszy nie wskaże ani
    jednego niespłacającego, drugi ani jednego oszusta, a właśnie po to je
    budowaliśmy.
    Zanim ktoś pochwali się skutecznością modelu, zapytaj: **a ile ma model
    bazowy?**

### Macierz pomyłek

Skuteczność wrzuca wszystkie pomyłki do jednego worka. A pomyłki bywają
różne — i różnie kosztują. Rozpiszmy je tabelą krzyżową z zajęć 3:

```python
pd.crosstab(y_test, prognozy, rownames=["prawda"], colnames=["prognoza"])
```

```text
prognoza    0   1
prawda
0         364  28
1          25  83
```

To jest **macierz pomyłek**. Cztery pola, cztery historie:

| | model: **zostaje** (0) | model: **odchodzi** (1) |
|---|---|---|
| naprawdę **został** (0) | ✔ 364 — trafnie, nie dzwonimy | ✘ 28 — **fałszywy alarm**: dzwonimy niepotrzebnie |
| naprawdę **odszedł** (1) | ✘ 25 — **przeoczony**: straciliśmy klienta | ✔ 83 — **wykryty**: dzwonimy i może go zatrzymamy |

Z macierzy liczymy dwie miary, które mówią więcej niż skuteczność:

```python
wykryci = ((prognozy == 1) & (y_test == 1)).sum()

print("czułość: ", (wykryci / (y_test == 1).sum()).round(3))
print("precyzja:", (wykryci / (prognozy == 1).sum()).round(3))
```

```text
czułość:  0.769
precyzja: 0.748
```

- **Czułość** (*recall*) — jaką część odchodzących model **wykrył**: 83 ze 108,
  czyli 77%.
- **Precyzja** (*precision*) — jaka część alarmów była **trafna**: 83 ze 111
  telefonów, czyli 75%. Co czwarty telefon jest do kogoś, kto i tak by został.

A model bazowy „zawsze zostaje"? Ma **czułość 0%**. Nie wskazuje nikogo. Przy
78% skuteczności jest dokładnie tak użyteczny jak brak modelu.

### Ile to jest warte w złotówkach

Ostatecznie liczy się nie procent, tylko pieniądze. Dział obsługi szacuje, że:

- telefon z ofertą kosztuje **50 zł** (czas konsultanta + darmowy trening),
- oferta zatrzymuje **co drugiego** odchodzącego klienta, do którego zadzwonimy,
- zatrzymany klient to **600 zł** przychodu (cztery kolejne miesiące karnetu).

Porównajmy trzy strategie na 500 klientach testowych:

```python
telefon = 50
zatrzymanie = 0.5 * 600

print("nie dzwonimy do nikogo:", 0)
print("dzwonimy do wszystkich:", (y_test == 1).sum() * zatrzymanie - len(y_test) * telefon)
print("dzwonimy według modelu:", wykryci * zatrzymanie - (prognozy == 1).sum() * telefon)
```

```text
nie dzwonimy do nikogo: 0
dzwonimy do wszystkich: 7400.0
dzwonimy według modelu: 19350.0
```

Dzwonienie do wszystkich też się opłaca (7 400 zł), ale model robi to **ponad
dwa i pół raza lepiej** (19 350 zł) — bo zamiast 500 telefonów wykonujemy 111,
i to do właściwych ludzi. To jest zdanie, które trafia do zarządu. „Skuteczność
89%" nie trafia nigdzie.

!!! tip "Różne pomyłki, różne koszty"

    Tu przeoczony klient kosztuje nas 300 zł (połowa z 600 zł), a fałszywy
    alarm — 50 zł. Przeoczenie jest **sześć razy** droższe. W banku, w medycynie,
    w wykrywaniu oszustw ta proporcja bywa jeszcze bardziej skrajna. Dlatego model
    wybiera się, licząc koszt pomyłek, a nie patrząc na samą skuteczność.

### Przeuczenie — drzewo, które wykuło odpowiedzi na pamięć

Skoro drzewo z 3 pytaniami jest dobre, to drzewo bez żadnego limitu będzie
chyba jeszcze lepsze?

```python
duze = DecisionTreeClassifier(random_state=42)
duze.fit(X_train, y_train)

print("uczące: ", round(duze.score(X_train, y_train), 3))
print("testowe:", round(duze.score(X_test, y_test), 3))
```

```text
uczące:  0.998
testowe: 0.794
```

Na danych uczących — **99,8%**. Prawie idealnie. Na testowych — **79,4%**, czyli
praktycznie tyle, co model bazowy „wszyscy zostają" (78,4%).

To jest **przeuczenie** (*overfitting*) — student, który wykuł na pamięć odpowiedzi
z zestawu do ćwiczeń. Drzewo bez limitu zadaje tyle pytań, że w końcu każdy
klient uczący ląduje w osobnym liściu (jest ich 284). Zapamiętało nie tylko
regułę, ale i **przypadki** — np. że ktoś z 14 miesiącami stażu i 7 wizytami
akurat odszedł. Na nowych klientach takie „reguły" nie działają.

Jak zachowują się drzewa różnej głębokości? Tu przyda się jedna nowa
konstrukcja — pętla `for`, która powtarza wcięty kod dla każdej wartości z listy:

```python
wyniki = []
for glebokosc in [1, 2, 3, 4, 5, 6, 8, 10, 15, None]:
    m = DecisionTreeClassifier(max_depth=glebokosc, random_state=42)
    m.fit(X_train, y_train)
    wyniki.append({"max_depth": str(glebokosc),
                   "uczące": m.score(X_train, y_train),
                   "testowe": m.score(X_test, y_test)})

wyniki = pd.DataFrame(wyniki).set_index("max_depth")
wyniki.round(3)
```

```text
           uczące  testowe
max_depth
1           0.803    0.844
2           0.867    0.894
3           0.867    0.894
4           0.876    0.880
5           0.882    0.880
6           0.885    0.880
8           0.911    0.856
10          0.945    0.844
15          0.997    0.806
None        0.998    0.794
```

Nie musisz umieć pisać pętli — w zadaniu możesz ten kawałek po prostu skopiować.
`None` znaczy „bez limitu". Na wykresie widać to jeszcze lepiej:

```python
wyniki.plot(marker="o", figsize=(9, 4),
            title="Im głębsze drzewo, tym lepiej na uczących — i gorzej na testowych")
plt.axhline((y_test == 0).mean(), color="gray", linestyle="--", label="model bazowy")
plt.xticks(range(len(wyniki)), wyniki.index)
plt.ylim(0.75, 1.02)
plt.xlabel("maksymalna głębokość drzewa")
plt.ylabel("skuteczność")
plt.legend()
plt.show()
```

![Skuteczność drzewa na danych uczących i testowych w zależności od głębokości](obrazki/zajecia_4_przeuczenie.png)

- Linia **uczących** rośnie aż do prawie 100% — drzewo coraz lepiej „pamięta".
- Linia **testowych** najpierw rośnie, osiąga szczyt przy 2–3 pytaniach, a potem
  **spada** w stronę modelu bazowego.
- Najlepsze drzewo to to, które najlepiej radzi sobie na **testowych**. Tu:
  głębokość 2–3. Przy remisie wybieramy prostsze — łatwiej je wytłumaczyć.

Przy małych drzewach testowe wychodzą nawet trochę lepiej od uczących — to
przypadek (akurat taki podział), nie reguła. Alarmujące jest tylko odwrotne:
duża przewaga uczących nad testowymi.

!!! warning "Wyciek danych — 100% skuteczności i zero pożytku"

    Cechy muszą być znane **w chwili podejmowania decyzji**. Gdyby w danych była
    kolumna `data_wypowiedzenia_umowy`, model nauczyłby się, że „kto ma datę
    wypowiedzenia, ten odchodzi" — i miałby prawie 100% skuteczności. Tylko że
    we wrześniu, kiedy dzwonimy, tej daty jeszcze nie ma. Jeśli model wychodzi
    podejrzanie dobry, najpierw sprawdź, czy któraś cecha nie „zdradza"
    odpowiedzi.

### Kiedy model jest dobry

!!! success "Lista kontrolna oceny modelu"

    1. Porównaj z **modelem bazowym** — liczy się przewaga, nie sama skuteczność.
    2. Oceniaj na danych **testowych**. Wynik na uczących mówi tylko, jak dobrze
       model zapamiętał.
    3. Obejrzyj **macierz pomyłek** — ile przypadków model wykrywa (czułość)
       i ile razy podnosi fałszywy alarm (precyzja).
    4. Policz **w złotówkach** — różne pomyłki kosztują różnie.
    5. Sprawdź, czy cechy są znane **w chwili decyzji**.
    6. Przeczytaj model — czy reguła ma sens biznesowy?

Dla MeritoFit wniosek jest krótki: **co miesiąc dzwonimy do klientów z karnetem
miesięcznym, którzy byli w klubie najwyżej 5 razy**. Do tego nie trzeba nawet
Pythona — to filtr w Excelu. Ale żeby wiedzieć, że właśnie ten filtr, a nie
inny, potrzebny był model.

To był nasz ostatni temat. Przez cztery zajęcia przeszliśmy całą drogę:
**pytanie → dane → czyszczenie → analiza → wykres → model → wniosek w złotówkach**.
Większość prawdziwej pracy analityka to pierwsze pięć kroków — i te już umiesz.

---

## Ściągawka

| Chcę… | Python |
|---|---|
| udziały kategorii | `df["k"].value_counts(normalize=True)` |
| tekst na 0/1 | `(df["k"] == "wartość").astype(int)` |
| cechy i cel | `X = df[["a", "b", "c"]]`, `y = df["cel"]` |
| podział uczące/testowe | `train_test_split(X, y, test_size=0.25, random_state=42, stratify=y)` |
| drzewo decyzyjne | `model = DecisionTreeClassifier(max_depth=3, random_state=42)` |
| uczenie | `model.fit(X_train, y_train)` |
| prognoza 0/1 | `prognozy = model.predict(X_test)` |
| pewność prognozy | `model.predict_proba(X_test)` — druga kolumna to szansa na 1 |
| skuteczność | `(prognozy == y_test).mean()` albo `model.score(X_test, y_test)` |
| model bazowy | `(y_test == 0).mean()` — odsetek częstszej klasy |
| macierz pomyłek | `pd.crosstab(y_test, prognozy, rownames=["prawda"], colnames=["prognoza"])` |
| czułość | `((prognozy == 1) & (y_test == 1)).sum() / (y_test == 1).sum()` |
| precyzja | `((prognozy == 1) & (y_test == 1)).sum() / (prognozy == 1).sum()` |
| rysunek drzewa | `plot_tree(model, feature_names=cechy, class_names=[…], filled=True)` |
| ważność cech | `pd.Series(model.feature_importances_, index=cechy)` |

Importy, które będą potrzebne:

```text
from sklearn.model_selection import train_test_split
from sklearn.tree import DecisionTreeClassifier, plot_tree
```

| Pojęcie | W jednym zdaniu |
|---|---|
| cechy | informacje, na podstawie których model przewiduje |
| zmienna celu | to, co model przewiduje |
| dane uczące / testowe | na pierwszych model się uczy, na drugich go sprawdzamy |
| model bazowy | prognoza „zawsze częstsza klasa" — punkt odniesienia |
| fałszywy alarm | model mówi „tak", a prawda to „nie" |
| przeoczenie | model mówi „nie", a prawda to „tak" |
| przeuczenie | świetny wynik na uczących, słaby na testowych |
| wyciek danych | cecha, która zdradza odpowiedź, a w chwili decyzji nie jest znana |

---

## Zadanie 4 — Komu bank powinien dać kredyt? (12 pkt)

**Czas:** ok. 60 minut (25 min dane i model bazowy + 35 min drzewo i ocena)
**Oddanie:** notatnik `.ipynb` na Moodle

Dział ryzyka **MeritoBanku** chce zastąpić ręczną ocenę części wniosków
o kredyt gotówkowy prostym modelem. Poprzedni analityk przyniósł model ze
skutecznością **90%** — i dopiero po wdrożeniu okazało się, że ten model każdemu
klientowi przewiduje „spłaci". Zarząd jest nieufny. Twoim zadaniem jest
zbudować model, który naprawdę pomaga — i pokazać to w złotówkach.

Dane to **3000 kredytów** udzielonych w 2024 roku wraz z informacją, czy klient
przestał spłacać (ponad 90 dni opóźnienia) w ciągu roku:

- :material-file-delimited: [**kredyty_2026.csv**](dane/kredyty_2026.csv)

| Kolumna | Co oznacza |
|---|---|
| `klient_id` | identyfikator klienta |
| `wiek` | wiek w chwili złożenia wniosku (lata) |
| `dochod` | miesięczny dochód netto (zł) |
| `rata` | miesięczna rata kredytu (zł) |
| `staz_pracy_lat` | staż u obecnego pracodawcy albo w działalności (lata) |
| `umowa` | `umowa o pracę`, `umowa zlecenie`, `działalność` |
| `opoznienia_12m` | ile razy w ciągu 12 miesięcy przed wnioskiem klient spóźnił się ze spłatą innego zobowiązania (dane z BIK) |
| `nie_splacil` | **1** — przestał spłacać, **0** — spłaca |

Dział ryzyka podał dwa koszty pomyłek:

- udzielony kredyt, który **nie zostanie spłacony** → strata średnio
  **12 000 zł**,
- odrzucony klient, który **by spłacił** → utracony zysk (odsetki i prowizja)
  **1 500 zł**.

Rób części po kolei i **pokaż mi wynik każdej z nich, gdy będzie gotowa**.

### Część 1 — dane i model bazowy (ok. 25 min)

Nowy notatnik w Colabie:

```python
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.model_selection import train_test_split
from sklearn.tree import DecisionTreeClassifier, plot_tree

URL = "https://kubzal.github.io/wsb-merito/semestr_zimowy_2026_27/data_science/dane/kredyty_2026.csv"
df = pd.read_csv(URL)
```

1. **Rozpoznanie:** `info()`, odsetek niespłaconych kredytów
   (`value_counts(normalize=True)`), średnie cech liczbowych w grupach
   `nie_splacil` (`groupby`) oraz odsetek niespłaconych w podziale na `umowa`.
   Która cecha najbardziej różni obie grupy?
2. **Przygotowanie:** dodaj kolumnę `obciazenie` (rata ÷ dochód — jaką część
   dochodu pochłania rata) i kolumnę `umowa_o_prace` (1 — umowa o pracę,
   0 — pozostałe). Jako cechy weź `wiek`, `dochod`, `obciazenie`,
   `staz_pracy_lat`, `umowa_o_prace`, `opoznienia_12m`. Podziel dane na uczące
   i testowe (`test_size=0.25`, `random_state=42`, `stratify=y`) i wyświetl,
   ile wierszy jest w każdej części i jaki jest w nich odsetek niespłaconych.
3. **Model bazowy „wszyscy spłacą":** policz jego skuteczność na danych testowych,
   ilu niespłacających wykrywa i **ile kosztowałby bank** (liczba niespłacających
   w testowych × 12 000 zł). W komórce tekstowej napisz 1–2 zdania: dlaczego
   90% skuteczności nie znaczy, że model jest dobry?

### Część 2 — drzewo i ocena (ok. 35 min)

1. Wytrenuj drzewo z `max_depth=3` i `random_state=42`. Podaj skuteczność na
   danych uczących i testowych i **narysuj drzewo**. W komórce tekstowej zapisz
   słowami regułę, która prowadzi do prognozy „nie spłaci" („jeśli … i …,
   to …").
2. Zbuduj **macierz pomyłek** na danych testowych i policz **czułość**,
   **precyzję** oraz **koszt modelu**: przeoczeni × 12 000 zł + fałszywe
   alarmy × 1 500 zł. Ile bank oszczędza w porównaniu z modelem bazowym?
3. **Głębokość:** skopiuj z materiału pętlę i porównaj drzewa o głębokości 1, 2,
   3, 5, 10 i bez limitu (`None`) — skuteczność na uczących i testowych, tabela
   i wykres z linią modelu bazowego. Którą głębokość wybierasz? Czy drzewo bez
   limitu jest lepsze od modelu bazowego?
4. Na koniec dodaj **komórkę tekstową** z notatką dla zarządu banku (4–5 zdań):
   czy Twój model jest lepszy od modelu poprzednika, ilu złych kredytów
   pozwala uniknąć i ilu dobrych klientów odrzuca, ile bank na tym oszczędza
   (w złotówkach, na 750 wnioskach testowych) — i czego ten model nie mówi.

### Wskazówki

- Ściągawka jest kilka sekcji wyżej — cały dzisiejszy kod jest w materiale,
  trzeba go tylko przenieść na nowe dane.
- `obciazenie`: `df["rata"] / df["dochod"]`. Wartość 0,35 znaczy, że rata
  zjada 35% dochodu. `umowa_o_prace` robisz tak samo jak `karnet_roczny`
  w materiale.
- Jeśli Twoje drzewo prawie nikogo nie wskazuje jako „nie spłaci" — sprawdź,
  czy w liście `cechy` jest `obciazenie`, a nie `rata`.
- Model bazowy: skuteczność to `(y_test == 0).mean()`, a niespłacających
  w testowych jest `(y_test == 1).sum()`. Bazowy nie wykrywa żadnego, więc
  wszyscy są przeoczeni.
- Przeoczeni: `((prognozy == 0) & (y_test == 1)).sum()`, fałszywe alarmy:
  `((prognozy == 1) & (y_test == 0)).sum()`. Albo po prostu odczytaj je
  z macierzy pomyłek.
- W `plot_tree` ustaw `class_names=["spłaci", "nie spłaci"]` — kolejność jak
  wartości 0 i 1.
- Czego model nie mówi? Pomyśl m.in. o tym, **czyje** kredyty są w danych —
  wszyscy ci klienci kiedyś dostali kredyt.

!!! tip "Na co patrzę przy ocenie"

    Czy porównujesz model z **modelem bazowym** i czy ocena opiera się na
    **danych testowych**. Odpowiedź „model ma 93% skuteczności, więc jest
    świetny" jest zła — to dokładnie ten błąd, który popełnił poprzedni
    analityk. Dobra notatka mówi, ile złych kredytów model wyłapuje, ile
    kosztuje to dobrych klientów i ile to jest w złotówkach.

### Punktacja (12 pkt)

| Punkty | Za co |
|---|---|
| **12 pkt** | obie części zrobione **na zajęciach** i pokazane prowadzącemu |
| **8 pkt** | jedna z dwóch części zrobiona **na zajęciach** i pokazana prowadzącemu |
| **4 pkt** | zadanie dokończone po zajęciach i wysłane na Moodle **w terminie** |
| **0 pkt** | brak rozwiązania albo wysłane po terminie |

Termin przesłania na Moodle: **2027-01-17** (dwa tygodnie po zajęciach — to
ostatnie zadanie w semestrze).

!!! danger "Serio, róbcie to na zajęciach"

    Ta sama godzina pracy jest warta 12 pkt tu i teraz albo 4 pkt w domu. To
    ostatnie zadanie w semestrze — i ostatnia okazja, żeby zrobić je z moją
    pomocą. Pamiętajcie też o **2 pkt za regularność**: liczą się, jeśli na
    zajęciach zrobiliście co najmniej 3 z 4 zadań.

---

## Test końcowy

Ostatnia godzina zajęć to test — po zadaniu, więc najpierw zrób i pokaż
zadanie, a potem spokojnie siadaj do testu.

- Test na **Moodle**, **50 pytań** zamkniętych: jednokrotnego wyboru,
  prawda/fałsz i kilka do policzenia na kalkulatorze.
- Czas: **60 minut**. Każde pytanie to **1 punkt**, razem **50 pkt**.
- Zakres: **zajęcia 1–3** — Excel i pandas, statystyka opisowa, wykresy,
  jakość danych, braki, łączenie i grupowanie. Dzisiejszego modelu na teście
  nie ma.
- Pytania są w stylu „co oznacza ten wynik", „która miara jest tu właściwa",
  „co jest nie tak z tym wnioskiem". Składni nie trzeba pamiętać co do
  przecinka — trzeba rozumieć, **co robi** dana linijka.

!!! example "Przykładowe pytanie"

    Średni czas dostawy w firmie kurierskiej to 2,9 dnia, a mediana — 1,0 dnia.
    Co to najpewniej oznacza?

    - a) dane są błędne, bo średnia nie może być prawie trzy razy większa od mediany
    - b) **większość paczek dociera następnego dnia, a kilka bardzo spóźnionych
      zawyża średnią**
    - c) połowa paczek dociera po 2,9 dnia
    - d) mediana jest zawsze mniejsza od średniej, więc nic z tego nie wynika

Jak się przygotować: przejrzyj **ramki** (ostrzeżenia, wskazówki, „na co
uważać") i **ściągawki** z zajęć [1](zajecia_1.md), [2](zajecia_2.md)
i [3](zajecia_3.md). Tam jest wszystko, o co zapytam.
