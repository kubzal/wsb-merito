# Zajęcia 3

## Jakość danych

Kolejne zebranie zarządu FreshBoxa, tym razem wyjątkowo nerwowe. Dyrektor
finansowa pokazuje przychód za ostatnie 12 miesięcy: **76,9 mln zł**. Dyrektor
sprzedaży ma w swoim raporcie **73,5 mln zł**. Różnica to prawie 3,5 mln zł,
czyli blisko 5%, a od tej liczby zależą premie, plan na przyszły rok i rozmowa
z bankiem o kredycie. Obie strony są pewne swoich danych. Prezes zadaje pytanie,
które w każdej firmie pada prędzej czy później: **„Czy my w ogóle możemy ufać
tym liczbom?”**

Na zajęciach 1 pytaliśmy, **co** FreshBox ma, a na zajęciach 2 — **ile** to
kosztuje. Dziś pytamy, czy to, co mamy, jest **dobre**. Zobaczysz, że jakość
danych da się zmierzyć jak każdy inny wskaźnik w firmie. Trzeba ją opisać
regułami, ustalić progi i przypisać komuś odpowiedzialność, a koszt złej jakości
da się policzyć w złotówkach.

Po dzisiejszych zajęciach będziesz w stanie:

- wymienić sześć wymiarów jakości danych i podać przykład naruszenia każdego
  z nich,
- zapisać reguły jakości jako zapytania SQL i zmierzyć, ile rekordów je łamie,
- zbudować **scorecard** jakości z progami i statusem OK / ALARM,
- zdecydować, co zrobić z rekordem, który łamie regułę: poprawić, odłożyć do
  kwarantanny, czy tylko ostrzec,
- oszacować, ile kosztuje zła jakość danych, i wyjaśnić regułę 1–10–100,
- opisać **kontrakt danych** między producentem a konsumentem danych.

!!! tip "Przykłady z zajęć w Colabie"

    Demo z dzisiejszych zajęć jest też w gotowym notatniku. Otwórz go
    i uruchamiaj komórki po kolei, czytając materiał. Żeby zachować swoje zmiany,
    zapisz kopię: **Plik → Zapisz kopię na Dysku**.

    [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kubzal/wsb-merito/blob/main/notebooks/semestr_zimowy_2026_27/zarzadzanie_big_data/zajecia_3.ipynb)

---

## Plan na dziś

| Blok | Czas |
|---|---|
| Co już wiemy o FreshBoxie | 5 min |
| Wymiary jakości danych | 15 min |
| Koszt złej jakości | 5 min |
| Zarządzanie jakością: reguły, progi, reakcje | 10 min |
| Kontrakt danych | 5 min |
| Demo: jakość Excela z reklamacjami | 15 min |
| Przerwa | 10 min |
| **Zadanie 3** | **60 min** |
| Konto w Databricks Free Edition (na zajęcia 4) | 5 min |

---

## Co już wiemy o FreshBoxie

Po zajęciach 1 wiemy, że każdy dział liczy „klientów” po swojemu i że za część
danych nikt formalnie nie odpowiada — np. za Excel z reklamacjami, który
prowadzi Ania K. Po zajęciach 2 wiemy, ile kosztuje dashboard kierowników miast
i dlaczego.

Dziś dochodzi nowy gracz: **system finansowo-księgowy**. Dział finansów nie
czyta danych z hurtowni. Co noc dostaje od zespołu integracji **eksport
zamówień** — plik CSV, z którego liczy przychód do raportów dla zarządu i banku.
Sprzedaż liczy przychód wprost z systemu sprzedażowego. Teoretycznie to te same
zamówienia. Praktycznie — różnica 3,5 mln zł.

---

## Wymiary jakości danych

### Dobre dane, czyli jakie?

Nie ma danych „dobrych w ogóle”. Dane są dobrej jakości, gdy **nadają się do
celu**, do którego chcemy ich użyć (*fitness for purpose*). Godzina zamówienia
zaokrąglona do pełnego dnia wystarczy do raportu miesięcznego, ale nie do
sprawdzania, czy kurier dowiózł zakupy w ciągu dwóch godzin. Ten sam zbiór może
być świetny dla finansów i bezużyteczny dla logistyki.

Żeby o jakości dało się rozmawiać konkretnie, a nie na zasadzie „coś mi tu nie
pasuje”, dzieli się ją na **wymiary**. Różne źródła (DAMA-DMBOK, norma ISO 8000,
ISO/IEC 25012) wymieniają ich od kilku do kilkunastu. Prawie wszystkie zgadzają
się co do sześciu podstawowych:

| Wymiar | Pytanie | Przykład naruszenia we FreshBoxie | Jak mierzyć |
|---|---|---|---|
| **Kompletność** (*completeness*) | Czy są wszystkie wymagane wartości i rekordy? | klient bez e-maila, brak zamówień z jednego dnia | % pustych pól, liczba rekordów kontra oczekiwana |
| **Unikalność** (*uniqueness*) | Czy każdy obiekt występuje tylko raz? | ten sam klient z dwoma kontami, zamówienie zapisane dwa razy | liczba nadmiarowych kopii klucza |
| **Ważność** (*validity*) | Czy wartość ma dozwolony format, typ, zakres albo pochodzi ze słownika? | kod pocztowy `00000`, e-mail bez `@`, data zamówienia z przyszłości | reguła formatu, zakresu, słownika |
| **Poprawność** (*accuracy*) | Czy wartość zgadza się z rzeczywistością? | adres dostawy w poprawnym formacie, ale to nie ten dom | porównanie z wiarygodnym źródłem |
| **Spójność** (*consistency*) | Czy ta sama informacja jest zapisana tak samo w różnych miejscach? | status `anulowane` / `cancelled` / `ANUL`; inne miasto klienta w CRM i w aplikacji | porównanie między systemami i rekordami |
| **Aktualność** (*timeliness*) | Czy dane są dostępne na czas i wystarczająco świeże? | o 8:00 dashboard pokazuje dane sprzed dwóch dni | opóźnienie od zdarzenia do pojawienia się w danych |

!!! note "Ważność to nie poprawność"

    Te dwa wymiary najłatwiej pomylić. **Ważność** sprawdzisz, patrząc na sam
    rekord: czy data jest datą, czy kod pocztowy ma format `00-000`, czy status
    jest ze słownika. **Poprawności** z samego rekordu nie sprawdzisz — potrzebujesz
    wiarygodnego wzorca, z którym porównasz dane. Data urodzenia `1990-01-01`
    jest w pełni ważna. Czy jest poprawna? Jeśli połowa klientów urodziła się
    1 stycznia 1990 roku, to raczej domyślna wartość formularza niż prawda.

### Garbage in, garbage out — na poziomie decyzji

Informatycy znają zasadę *garbage in, garbage out*: śmieci na wejściu, śmieci na
wyjściu. W zarządzaniu skutek jest poważniejszy, bo na końcu łańcucha nie stoi
program, tylko **decyzja**:

```mermaid
flowchart LR
    D["Dane<br/>zdublowane zamówienia"] --> R["Raport<br/>przychód +2%"]
    R --> DEC["Decyzja<br/>premia dla kierownika,<br/>większy plan zakupów"]
    DEC --> S["Skutek<br/>przepłacone premie,<br/>zmarnowany towar"]
```

Zła jakość rzadko widać w danych. Widać ją dopiero w skutkach, często po
miesiącach i w zupełnie innym dziale niż ten, który dane wyprodukował.

---

## Koszt złej jakości

### Reguła 1–10–100

Najczęściej cytowana zasada w tym temacie (Labovitz i Chang, 1992) mówi, że koszt
błędu rośnie o rząd wielkości na każdym etapie:

| Kiedy łapiesz błąd | Koszt | Przykład |
|---|---|---|
| **zapobiegasz** przy wprowadzaniu | **1 zł** | formularz nie przyjmie kodu pocztowego bez myślnika |
| **poprawiasz** później | **10 zł** | analityk co miesiąc czyści dane przed raportem |
| **nic nie robisz** — błąd dociera do decyzji | **100 zł** | kurier jedzie pod zły adres, klient odchodzi, zarząd planuje na złych liczbach |

Liczby są umowne, ale proporcja się sprawdza. Najtańsza jakość to ta wbudowana
**u źródła**.

### Kilka prawdziwych historii

- **Mars Climate Orbiter (1999).** Jeden zespół podawał siłę ciągu w jednostkach
  imperialnych, drugi oczekiwał jednostek metrycznych. Sonda za ok. 125 mln
  dolarów spłonęła w atmosferze Marsa. Klasyczny problem **spójności** między
  dwoma systemami — i brak umowy, w jakich jednostkach są dane.
- **Public Health England (2020).** Wyniki testów na COVID-19 przesyłano
  w starym formacie Excela, który mieści ok. 65 tysięcy wierszy. Nadmiarowe
  wiersze po prostu ucinało. Prawie 16 tysięcy pozytywnych wyników nie trafiło
  do raportów, a kontakty zakażonych nie zostały na czas powiadomione. Problem
  **kompletności** — nikt nie sprawdzał, czy liczba rekordów się zgadza.
- **Gartner** szacuje, że zła jakość danych kosztuje przeciętną organizację
  ok. **12,9 mln dolarów rocznie** — w złych decyzjach, ręcznych poprawkach
  i utraconych klientach.

### Kto płaci, kto naprawia

Najtrudniejsze w jakości danych nie jest SQL, tylko to, że **koszt i przyczyna
leżą w różnych działach**. Błąd powstaje u **producenta** danych (zespół
integracji, infolinia, Ania K. z Excelem), a płaci za niego **konsument** (finanse,
marketing, zarząd). Producent nie widzi skutków, więc nie ma powodu niczego
zmieniać. Dlatego jakość danych to temat zarządczy, a nie techniczny. Ktoś musi
być **właścicielem** zbioru i odpowiadać za jego jakość, a umowa między
producentem i konsumentem musi być spisana. O właścicielach i rolach więcej
na zajęciach 4, a o umowie — za chwilę, przy kontrakcie danych.

---

## Zarządzanie jakością

### Cykl jakości

Jakości nie „robi się” raz. To proces, który kręci się w kółko:

```mermaid
flowchart LR
    A["<b>Zdefiniuj</b><br/>reguły i progi"] --> B["<b>Zmierz</b><br/>scorecard"]
    B --> C["<b>Monitoruj</b><br/>trend, alerty"]
    C --> D["<b>Reaguj</b><br/>popraw, kwarantanna"]
    D --> E["<b>Usuń przyczynę</b><br/>u źródła"]
    E --> A
```

### Reguły jako kod

**Reguła jakości** to warunek, który powinien spełniać każdy poprawny rekord,
zapisany tak, żeby komputer mógł go sprawdzić. Najprościej — jako zapytanie
SQL, które liczy rekordy łamiące regułę:

```sql
-- kompletność: zamówienie musi mieć wartość
SELECT COUNT(*) FROM zamowienia WHERE wartosc_brutto IS NULL;

-- ważność: data zamówienia nie może być z przyszłości
SELECT COUNT(*) FROM zamowienia WHERE CAST(ts_zamowienia AS DATE) > '2026-10-31';
```

Reguły zapisane jako kod mają trzy zalety nad regułami zapisanymi w Wordzie:
**sprawdzają się same** (przy każdym ładowaniu danych, a nie raz na kwartał),
**są jednoznaczne** (nie ma dyskusji, co znaczy „poprawna data”) i można je
**wersjonować** razem z resztą kodu. W firmach używa się do tego gotowych
narzędzi, np. testów w dbt, Great Expectations albo Soda. Wszystkie robią w gruncie
rzeczy to samo co nasze zapytania SQL.

### Progi, SLA i scorecard

Nie każde naruszenie jest alarmem. Zero pustych e-maili w 50 tysiącach klientów
to marzenie, a nie realny cel. Dlatego każda reguła dostaje **próg** — odsetek
naruszeń, który jeszcze akceptujemy. Próg to **decyzja biznesowa**, nie
techniczna: ustala go właściciel danych razem z ich konsumentami. Dla kwoty
w raporcie finansowym próg wynosi zwykle 0%, dla numeru telefonu w CRM może
wynosić 5%.

Obietnice dotyczące danych zapisuje się jako **SLA** (*Service Level
Agreement*), np. „dane z poprzedniego dnia są dostępne do 6:00”, „najwyżej 0,5%
zamówień bez wartości”.

Wyniki zbiera **scorecard** jakości — jedna tabela, w której widać wszystko:

| Wymiar | Reguła | Naruszenia | % rekordów | Próg | Status |
|---|---|---|---|---|---|
| kompletność | e-mail wypełniony | 412 | 0,82% | 2% | OK |
| ważność | kod pocztowy w formacie `00-000` | 37 | 0,07% | 0% | ALARM |
| … | … | … | … | … | … |

Scorecard liczony codziennie i pokazany jako **trend** mówi więcej niż pojedynczy
pomiar. 0,8% pustych e-maili od roku to stan normalny. 0,8% dziś, gdy wczoraj
było 0,1%, to znak, że coś się zepsuło.

### Co zrobić ze złym rekordem

| Reakcja | Kiedy | Przykład |
|---|---|---|
| **popraw automatycznie** (standaryzacja) | wiadomo, jaka powinna być wartość | `cancelled` → `anulowane`, `Wwa` → `Warszawa` |
| **odrzuć duplikat** | rekord jest kopią innego | zostaw jedną kopię zamówienia |
| **kwarantanna** | wartość jest zła i nie wiadomo, jaka powinna być | brak kwoty, data z przyszłości — do wyjaśnienia ze źródłem |
| **ostrzeż** | rekord jest poprawny, ale coś jest nie tak z procesem | dane przyszły z opóźnieniem — są dobre, tylko późno |
| **zatrzymaj ładowanie** | błąd jest masowy | połowa zamówień bez kwoty — lepiej nie mieć raportu niż mieć zły |

**Kwarantanna** to osobna tabela na rekordy, które nie trafiają do raportów, ale
też nie znikają. Ktoś je przegląda, wyjaśnia ze źródłem i po poprawce wpuszcza
z powrotem. Ważna kontrola po każdym ładowaniu:

```text
liczba unikalnych rekordów na wejściu  =  czyste  +  kwarantanna
```

Jeśli się nie zgadza, rekordy giną po drodze — a to też problem jakości.

### Analiza przyczyn

Poprawianie danych w raporcie leczy objawy. Żeby błąd nie wrócił jutro, trzeba
znaleźć **przyczynę źródłową** (*root cause*). Prosta technika to **pięć razy
„dlaczego”**:

1. Dlaczego raport zwrotów dla Warszawy jest za niski? — Bo większość reklamacji
   z Warszawy nie ma w Excelu wpisanego miasta „Warszawa”.
2. Dlaczego? — Bo miasto wpisuje się ręcznie i każdy pisze po swojemu: `WAW`,
   `Wwa`, `warszawa`.
3. Dlaczego ręcznie? — Bo w Excelu nie ma listy rozwijanej.
4. Dlaczego w Excelu? — Bo obsługa klienta nie ma systemu do reklamacji.
5. Dlaczego? — Bo nikt nie jest właścicielem procesu reklamacji po stronie IT.

Poprawka w raporcie kosztuje 10 zł co miesiąc. Lista rozwijana w Excelu kosztuje
1 zł raz. Prawdziwa przyczyna (brak właściciela) to temat zajęć 4.

---

## Kontrakt danych

Między dwoma firmami nikt nie wymienia towaru bez umowy. Między dwoma działami
jednej firmy dane płyną zwykle „na gębę”: zespół integracji kiedyś coś
skonfigurował, finanse z tego korzystają, a gdy integracja zmieni format,
finanse dowiedzą się o tym z błędnego raportu.

**Kontrakt danych** (*data contract*) to spisana umowa między **producentem**
a **konsumentami** zbioru danych. Mówi, co producent obiecuje dostarczać, w jakiej
postaci i jakości, i co się dzieje, gdy obietnicy nie dotrzyma. Typowe elementy:

| Element | Co zawiera |
|---|---|
| **Właściciel** | kto odpowiada za zbiór i jego jakość (osoba lub dział, nie „IT”) |
| **Konsumenci** | kto z danych korzysta i do czego |
| **Schemat** | kolumny, typy, które są wymagane, co znaczą |
| **Reguły jakości** | warunki z progami — te same, które sprawdza scorecard |
| **SLA** | kiedy dane są dostępne, jak bardzo mogą być spóźnione |
| **Naruszenie** | co się dzieje, gdy reguła albo SLA nie są spełnione: kto dostaje alert, kto naprawia, w jakim czasie |
| **Zmiany** | jak i z jakim wyprzedzeniem producent ogłasza zmianę schematu |

Kontrakty zapisuje się coraz częściej w pliku tekstowym (np. YAML) obok kodu,
żeby dało się je sprawdzać automatycznie. Jest nawet otwarty standard takiego
pliku (*Open Data Contract Standard*). Tak mógłby wyglądać kontrakt dla
reklamacji, gdy już trafią z Excela do porządnego systemu:

```yaml
kontrakt: reklamacje
wersja: 1.0
wlasciciel: Dział Obsługi Klienta (kierownik: Anna K.)
konsumenci:
  - Finanse — koszty zwrotów w raporcie miesięcznym
  - Logistyka — analiza przyczyn reklamacji per kurier
schemat:
  - {kolumna: nr_zamowienia, typ: BIGINT,  wymagana: tak, opis: "numer z systemu sprzedażowego"}
  - {kolumna: data_zgloszenia, typ: DATE,  wymagana: tak}
  - {kolumna: miasto,        typ: VARCHAR, wymagana: tak, opis: "wartość ze słownika miasta.csv"}
  - {kolumna: kwota_zwrotu,  typ: DECIMAL(10,2), wymagana: tak}
reguly:
  - {wymiar: unikalność, regula: "jedna reklamacja na zamówienie",        prog: "0%"}
  - {wymiar: ważność,    regula: "miasto ze słownika",                    prog: "0%"}
  - {wymiar: poprawność, regula: "zwrot nie większy niż wartość zamówienia", prog: "0%"}
sla:
  dostepnosc: "dane z poprzedniego dnia do 7:00"
naruszenie: "alert do właściciela; poprawka do końca następnego dnia roboczego"
zmiany: "nowa kolumna — 2 tygodnie wcześniej; zmiana typu lub usunięcie — nowa wersja kontraktu"
```

Najważniejsza zmiana, jaką przynosi kontrakt, nie jest techniczna. Producent
**wie**, że ktoś z jego danych korzysta i czego potrzebuje. Konsument wie, czego
może się spodziewać i do kogo zadzwonić.

---

## Demo: jakość Excela z reklamacjami

Na zajęciach 1 Excel z reklamacjami trafił na listę najbardziej ryzykownych
zbiorów. Dziś zmierzymy jego jakość: zapiszemy reguły, zbudujemy scorecard,
policzymy, ile kosztuje zła jakość, i rozdzielimy dane na czyste i kwarantannę.

### Dane

```python
!pip install -q -U duckdb
```

```python
import os
import urllib.request

import duckdb
import pandas as pd

URL = "https://kubzal.github.io/wsb-merito/semestr_zimowy_2026_27/zarzadzanie_big_data/dane/"
os.makedirs("freshbox", exist_ok=True)
for plik in ["reklamacje.xlsx", "zamowienia.parquet", "miasta.csv"]:
    urllib.request.urlretrieve(URL + plik, f"freshbox/{plik}")

DZIS = "2026-10-31"                      # „dziś” w danych FreshBoxa
reklamacje = pd.read_excel("freshbox/reklamacje.xlsx", skiprows=2)
reklamacje.head()
```

```text
  Data zgłoszenia  Nr zamówienia   Miasto                                               Opis  Kwota zwrotu     Status Przyjął
0      2026-01-04        5056391   Krakow                           brak produktu w dostawie         10.25  zamknięta      PW
1      2026-01-02        5056735     Lodz  rozmrożone mrożonki, proszę o kontakt 722 773 289         15.23  zamknięta      JS
2      2026-01-01        5056845  Wroclaw        brak paragonu, proszę o kontakt 734 152 179         26.82  zamknięta      JS
3      2026-01-02        5056912      KTW                            przeterminowany produkt         26.17  zamknięta      AK
4      2026-01-05        5057063      WAW                            przeterminowany produkt         68.30     w toku      MN
```

Część reguł potrzebuje danych spoza Excela: słownika miast (ważność) i wartości
zamówienia z systemu sprzedażowego (poprawność). Doklejamy je raz, w jednej
tabeli roboczej. Przy okazji numerujemy kopie tego samego zamówienia
(`ROW_NUMBER`): pierwsza kopia dostaje 1, każda następna 2, 3… — to przyda się
do reguły unikalności:

```python
duckdb.sql("""
CREATE OR REPLACE TABLE rekl AS
SELECT r.*,
       m.miasto         AS miasto_ze_slownika,
       z.wartosc_brutto AS wartosc_zamowienia,
       ROW_NUMBER() OVER (PARTITION BY r."Nr zamówienia" ORDER BY r."Data zgłoszenia") AS nr_kopii
FROM reklamacje AS r
LEFT JOIN 'freshbox/miasta.csv'        AS m ON m.miasto = r."Miasto"
LEFT JOIN 'freshbox/zamowienia.parquet' AS z ON z.id_zamowienia = r."Nr zamówienia"
""")

duckdb.sql("""
SELECT "Nr zamówienia", "Miasto", miasto_ze_slownika, "Kwota zwrotu", wartosc_zamowienia, nr_kopii
FROM rekl
LIMIT 5
""")
```

```text
┌───────────────┬───────────┬────────────────────┬──────────────┬────────────────────┬──────────┐
│ Nr zamówienia │  Miasto   │ miasto_ze_slownika │ Kwota zwrotu │ wartosc_zamowienia │ nr_kopii │
│     int64     │  varchar  │      varchar       │    double    │       double       │  int64   │
├───────────────┼───────────┼────────────────────┼──────────────┼────────────────────┼──────────┤
│       5056391 │ Krakow    │ NULL               │        10.25 │             102.48 │        1 │
│       5057746 │ Warszawa  │ Warszawa           │          0.0 │             214.84 │        1 │
│       5058170 │ Poznan    │ NULL               │        29.86 │             298.55 │        1 │
│       5060831 │ Warszawa  │ NULL               │          0.0 │             246.88 │        1 │
│       5061996 │ Warszawa  │ Warszawa           │        15.08 │             150.77 │        1 │
└───────────────┴───────────┴────────────────────┴──────────────┴────────────────────┴──────────┘
```

Przyjrzyj się czwartemu wierszowi. Warszawa, a słownik jej nie zna? To nie błąd
w złączeniu: w Excelu jest tam `"Warszawa "` — ze spacją na końcu. Na ekranie
tego nie widać, a dla komputera to inne słowo.

### Reguły jako kod

Każda reguła to jedna linijka: wymiar, opis zrozumiały dla biznesu, **warunek
naruszenia** w SQL i próg. Lista reguł to zwykła lista w Pythonie — można ją
przejrzeć, zmienić i wersjonować:

```python
REGULY = [
    # (wymiar,       reguła,                                     warunek NARUSZENIA,                    próg w %)
    ("kompletność", "opis, kwota zwrotu i status wypełnione",
        '"Opis" IS NULL OR "Kwota zwrotu" IS NULL OR "Status" IS NULL',                                  1.0),
    ("unikalność",  "jedna reklamacja na zamówienie",            "nr_kopii > 1",                        0.0),
    ("ważność",     "data zgłoszenia nie z przyszłości",         f"\"Data zgłoszenia\" > '{DZIS}'",     0.0),
    ("ważność",     "miasto ze słownika miast",                  "miasto_ze_slownika IS NULL",          0.0),
    ("poprawność",  "zwrot nie większy niż wartość zamówienia",  '"Kwota zwrotu" > wartosc_zamowienia', 0.0),
    ("spójność",    "pracownik zapisany zawsze tak samo",        '"Przyjął" <> UPPER("Przyjął")',       0.0),
]
```

### Scorecard

Pętla przechodzi po regułach, dla każdej liczy naruszenia i porównuje odsetek
z progiem:

```python
WIERSZE = duckdb.sql("SELECT COUNT(*) FROM rekl").fetchall()[0][0]

wyniki = []
for wymiar, regula, naruszenie, prog in REGULY:
    n = duckdb.sql(f"SELECT COUNT(*) FROM rekl WHERE {naruszenie}").fetchall()[0][0]
    procent = round(100 * n / WIERSZE, 2)
    wyniki.append({"wymiar": wymiar, "reguła": regula, "naruszenia": n, "procent": procent,
                   "próg": prog, "status": "OK" if procent <= prog else "ALARM"})

scorecard = pd.DataFrame(wyniki)
scorecard
```

```text
        wymiar                                    reguła  naruszenia  procent  próg status
0  kompletność    opis, kwota zwrotu i status wypełnione           0     0.00   1.0     OK
1   unikalność            jedna reklamacja na zamówienie           0     0.00   0.0     OK
2      ważność         data zgłoszenia nie z przyszłości          11     0.42   0.0  ALARM
3      ważność                  miasto ze słownika miast        1877    72.19   0.0  ALARM
4   poprawność  zwrot nie większy niż wartość zamówienia           0     0.00   0.0     OK
5     spójność        pracownik zapisany zawsze tak samo         524    20.15   0.0  ALARM
```

Excel „którego nie wolno ruszać” wypada lepiej, niż można się było spodziewać.
Nic nie brakuje, nie ma duplikatów, a kwoty zwrotów są wiarygodne. Za to ¾ miast
jest zapisanych spoza słownika, co piąta reklamacja ma pracownika zapisanego
małymi literami (`ak` zamiast `AK`), a 11 zgłoszeń pochodzi z przyszłości.
Zajrzyjmy do nich:

```python
duckdb.sql(f"""
SELECT "Nr zamówienia", "Data zgłoszenia", "Miasto", "Opis"
FROM rekl
WHERE "Data zgłoszenia" > '{DZIS}'
ORDER BY "Data zgłoszenia", "Nr zamówienia"
LIMIT 5
""")
```

```text
┌───────────────┬─────────────────────┬─────────┬────────────────────────────────────────────────────────┐
│ Nr zamówienia │   Data zgłoszenia   │ Miasto  │                          Opis                          │
│     int64     │      timestamp      │ varchar │                        varchar                         │
├───────────────┼─────────────────────┼─────────┼────────────────────────────────────────────────────────┤
│       5403922 │ 2026-11-01 00:00:00 │ kraków  │ brak produktu w dostawie                               │
│       5404407 │ 2026-11-01 00:00:00 │ KRK     │ przeterminowany produkt                                │
│       5404932 │ 2026-11-01 00:00:00 │ Gdansk  │ zgnieciony chleb                                       │
│       5405215 │ 2026-11-01 00:00:00 │ Krakow  │ brak produktu w dostawie, proszę o kontakt 654 228 894 │
│       5405311 │ 2026-11-01 00:00:00 │ Wrocław │ brak produktu w dostawie                               │
└───────────────┴─────────────────────┴─────────┴────────────────────────────────────────────────────────┘
```

Daty z początku listopada w danych, które kończą się 31 października. Może ktoś
wpisał datę planowanego kontaktu zamiast daty zgłoszenia, a może Excel był
uzupełniany już po wyciągnięciu danych. Z samego pliku tego nie rozstrzygniemy —
to kandydaci do kwarantanny i pytanie do Ani K.

!!! warning "Scorecard nie widzi wszystkiego"

    W kolumnie `Opis` są **numery telefonów** klientów („proszę o kontakt 722 773
    289”). Żadna z naszych reguł tego nie złapie, bo to nie jest problem jakości,
    tylko ochrony danych osobowych. Wrócimy do tego na zajęciach 5, przy RODO.
    W Excelu nie zmierzymy też **aktualności** — nie ma kolumny z datą wpisu.
    Brak metadanych to też informacja o jakości.

### Ile kosztuje zła jakość

72% naruszeń reguły „miasto ze słownika” brzmi abstrakcyjnie. Przełóżmy to na
pytanie biznesowe: kierownik Warszawy chce wiedzieć, ile w tym roku oddaliśmy
klientom w zwrotach. Ktoś filtruje Excel po `Miasto = 'Warszawa'` i podaje wynik.

Żeby policzyć, ile powinno wyjść, potrzebujemy **tabeli standaryzacji** — każdy
znany wariant zapisu (po zamianie na małe litery i obcięciu spacji) przypisujemy
do miasta ze słownika:

```python
WARIANTY = pd.DataFrame([
    ("warszawa", "Warszawa"), ("wwa", "Warszawa"), ("waw", "Warszawa"),
    ("kraków", "Kraków"), ("krakow", "Kraków"), ("krk", "Kraków"),
    ("wrocław", "Wrocław"), ("wroclaw", "Wrocław"), ("wro", "Wrocław"),
    ("poznań", "Poznań"), ("poznan", "Poznań"), ("poz", "Poznań"),
    ("gdańsk", "Gdańsk"), ("gdansk", "Gdańsk"), ("gda", "Gdańsk"), ("trójmiasto", "Gdańsk"),
    ("łódź", "Łódź"), ("lodz", "Łódź"), ("ldz", "Łódź"),
    ("katowice", "Katowice"), ("ktw", "Katowice"), ("kato", "Katowice"),
    ("lublin", "Lublin"), ("lub", "Lublin"),
], columns=["wariant", "miasto"])

duckdb.sql("""
SELECT w.miasto,
       ROUND(SUM("Kwota zwrotu") FILTER (WHERE r."Miasto" = w.miasto)) AS zwroty_z_excela,
       ROUND(SUM("Kwota zwrotu"))                                     AS zwroty_naprawde,
       ROUND(100 * (1 - zwroty_z_excela / zwroty_naprawde), 1)       AS brakuje_proc
FROM rekl AS r
JOIN WARIANTY AS w ON w.wariant = LOWER(TRIM(r."Miasto"))
GROUP BY w.miasto
ORDER BY zwroty_naprawde DESC
""")
```

```text
┌──────────┬─────────────────┬─────────────────┬──────────────┐
│  miasto  │ zwroty_z_excela │ zwroty_naprawde │ brakuje_proc │
│ varchar  │     double      │     double      │    double    │
├──────────┼─────────────────┼─────────────────┼──────────────┤
│ Warszawa │          6742.0 │         22034.0 │         69.4 │
│ Kraków   │          2570.0 │         15907.0 │         83.8 │
│ Wrocław  │          5260.0 │         14286.0 │         63.2 │
│ Gdańsk   │          2554.0 │         12083.0 │         78.9 │
│ Poznań   │          3091.0 │          8664.0 │         64.3 │
│ Katowice │          2270.0 │          8622.0 │         73.7 │
│ Łódź     │          3071.0 │          7557.0 │         59.4 │
│ Lublin   │          1976.0 │          5015.0 │         60.6 │
└──────────┴─────────────────┴─────────────────┴──────────────┘
```

Kierownik Warszawy dostałby 6,7 tys. zł zamiast 22 tys. zł — wynik zaniżony
o prawie 70%. Każdy, kto planuje budżet na zwroty z takiego raportu, planuje
go źle. Tak wygląda reguła 1–10–100 w praktyce: lista rozwijana w Excelu
kosztowałaby kilka minut pracy.

`FILTER (WHERE …)` przy `SUM` działa jak `WHERE`, ale tylko dla jednej kolumny
wyniku — w jednym zapytaniu liczymy sumę „naiwną” i prawdziwą.

### Czyste dane i kwarantanna

Teraz rozdzielamy reklamacje. Nie każde naruszenie kończy się tak samo:

- **miasto i pracownik** — wiadomo, jaka powinna być wartość, więc
  **poprawiamy automatycznie** (tabela wariantów, `UPPER`),
- **duplikaty** — zostawiamy pierwszą kopię (`nr_kopii = 1`),
- **data z przyszłości, braki, zwrot większy niż zamówienie** — nie wiadomo,
  jaka powinna być wartość, więc **kwarantanna** z podaniem powodu.

```python
duckdb.sql(f"""
CREATE OR REPLACE TABLE rekl_ocenione AS
SELECT r.* EXCLUDE ("Miasto", "Przyjął"),
       w.miasto         AS "Miasto",
       UPPER("Przyjął") AS "Przyjął",
       CASE WHEN "Opis" IS NULL OR "Kwota zwrotu" IS NULL OR "Status" IS NULL THEN 'kompletność'
            WHEN "Data zgłoszenia" > '{DZIS}'                                  THEN 'data z przyszłości'
            WHEN "Kwota zwrotu" > wartosc_zamowienia                           THEN 'zwrot większy niż zamówienie'
       END AS powod
FROM rekl AS r
LEFT JOIN WARIANTY AS w ON w.wariant = LOWER(TRIM(r."Miasto"))
WHERE nr_kopii = 1
""")

duckdb.sql("CREATE OR REPLACE TABLE rekl_czyste AS SELECT * EXCLUDE (powod) FROM rekl_ocenione WHERE powod IS NULL")
duckdb.sql("CREATE OR REPLACE TABLE rekl_kwarantanna AS SELECT * FROM rekl_ocenione WHERE powod IS NOT NULL")

duckdb.sql("""
SELECT (SELECT COUNT(DISTINCT "Nr zamówienia") FROM rekl) AS unikalne,
       (SELECT COUNT(*) FROM rekl_czyste)                AS czyste,
       (SELECT COUNT(*) FROM rekl_kwarantanna)           AS kwarantanna
""")
```

```text
┌──────────┬────────┬─────────────┐
│ unikalne │ czyste │ kwarantanna │
│  int64   │ int64  │    int64    │
├──────────┼────────┼─────────────┤
│     2600 │   2589 │          11 │
└──────────┴────────┴─────────────┘
```

2600 = 2589 + 11 — nic nie zginęło. `CASE WHEN` zwraca nazwę **pierwszej**
złamanej reguły albo `NULL`, gdy rekord jest w porządku. `EXCLUDE` usuwa
z `SELECT *` wymienione kolumny, żeby można je było dodać z powrotem już
poprawione. Sprawdźmy, czy standaryzacja zadziałała:

```python
duckdb.sql("""
SELECT "Miasto", COUNT(*) AS reklamacje
FROM rekl_czyste
GROUP BY "Miasto"
ORDER BY reklamacje DESC
""")
```

```text
┌──────────┬────────────┐
│  Miasto  │ reklamacje │
│ varchar  │   int64    │
├──────────┼────────────┤
│ Warszawa │        683 │
│ Wrocław  │        385 │
│ Kraków   │        370 │
│ Gdańsk   │        290 │
│ Poznań   │        260 │
│ Katowice │        248 │
│ Łódź     │        222 │
│ Lublin   │        131 │
└──────────┴────────────┘
```

Osiem miast zamiast 28 wariantów. Gdyby dział danych puszczał scorecard co noc,
a nie raz w semestrze, problem z miastami zostałby zauważony po pierwszym dniu,
a nie po roku.

---

## Ściągawka

| Chcę… | Kod |
|---|---|
| jedna liczba z zapytania | `duckdb.sql("SELECT COUNT(*) FROM t WHERE ...").fetchall()[0][0]` |
| wynik jako DataFrame | `duckdb.sql("...").df()` |
| tabela z wyniku zapytania | `CREATE OR REPLACE TABLE t AS SELECT ...` |
| tabela z pliku, tylko moje miasto | `CREATE OR REPLACE TABLE t AS SELECT * FROM 'plik.csv.gz' WHERE miasto = '{MIASTO}'` |
| dokleić dane z drugiej tabeli | `FROM a LEFT JOIN b ON b.klucz = a.klucz` |
| numer kopii tego samego klucza | `ROW_NUMBER() OVER (PARTITION BY klucz ORDER BY kol) AS nr_kopii` |
| liczba nadmiarowych kopii | `COUNT(*) - COUNT(DISTINCT klucz)` |
| puste pole | `kol IS NULL` (nie `kol = NULL`!) |
| wartość spoza słownika | `kol NOT IN ('a', 'b', 'c')` |
| dzień z daty i godziny | `CAST(ts AS DATE)` |
| dzień później | `CAST(ts AS DATE) + 1` |
| miesiąc jako tekst, np. `2026-03` | `strftime(ts, '%Y-%m')` |
| suma tylko części wierszy | `SUM(kol) FILTER (WHERE warunek)` |
| zamiana wariantów na jedną wartość | `CASE WHEN status IN ('cancelled', 'ANUL') THEN 'anulowane' ELSE status END` |
| pierwsza złamana reguła | `CASE WHEN war1 THEN 'regula1' WHEN war2 THEN 'regula2' END` |
| wszystkie kolumny poza wybranymi | `SELECT * EXCLUDE (kol1, kol2) FROM t` |
| małe i wielkie litery, spacje | `UPPER(x)`, `LOWER(x)`, `TRIM(x)` |
| zmienna Pythona w SQL | `f"... WHERE miasto = '{MIASTO}'"` |
| DataFrame z listy słowników | `pd.DataFrame([{"a": 1, "b": 2}, {"a": 3, "b": 4}])` |
| złączyć dwa DataFrame'y | `pd.merge(df1, df2, on="miesiac")` |

---

## Zadanie 3 — Czy możemy ufać przychodom? (9 pkt)

**Czas:** ok. 60 minut
**Środowisko:** Google Colab (DuckDB)
**Oddanie:** notatnik `.ipynb` na Moodle (*Plik → Pobierz → Pobierz plik .ipynb*)

Zadanie ma dwie części. Rób je po kolei i **pokaż mi wynik każdej części, gdy
będzie gotowa** — punktacja zależy od tego, ile zrobisz na zajęciach.

Prezes zlecił działowi danych sprawdzenie **eksportu zamówień**, z którego
finanse liczą przychód. Każdy sprawdza eksport dla jednego miasta i porównuje go
z systemem sprzedażowym.

### Twoje miasto i dane

Pierwsze komórki notatnika:

```python
!pip install -q -U duckdb
```

```python
import os
import urllib.request

import duckdb
import pandas as pd

NR_ALBUMU = 123456                 # ← wpisz swój numer albumu

MIASTA = ["Warszawa", "Kraków", "Wrocław", "Poznań", "Gdańsk", "Łódź", "Katowice", "Lublin"]
MIASTO = MIASTA[NR_ALBUMU % 8]
print(f"Moje miasto: {MIASTO}")

URL = "https://kubzal.github.io/wsb-merito/semestr_zimowy_2026_27/zarzadzanie_big_data/dane/"
os.makedirs("freshbox", exist_ok=True)
for plik in ["eksport_finanse.csv.gz", "zamowienia.parquet"]:
    urllib.request.urlretrieve(URL + plik, f"freshbox/{plik}")

DZIS = "2026-10-31"
STATUSY = ["dostarczone", "anulowane", "zwrot", "w_realizacji"]    # słownik statusów

# eksport do finansów i system sprzedażowy — tylko Twoje miasto
duckdb.sql(f"""CREATE OR REPLACE TABLE eksport AS
               SELECT * FROM 'freshbox/eksport_finanse.csv.gz' WHERE miasto = '{MIASTO}'""")
duckdb.sql(f"""CREATE OR REPLACE TABLE sprzedaz AS
               SELECT * FROM 'freshbox/zamowienia.parquet' WHERE miasto = '{MIASTO}'""")
print(duckdb.sql("SELECT COUNT(*) AS wiersze_eksportu FROM eksport"))
```

Tabela `eksport` to zamówienia Twojego miasta w eksporcie do finansów. Każdej
nocy integracja dopisuje do niego zamówienia z poprzedniego dnia, a kolumna
`data_eksportu` mówi, kiedy wiersz trafił do pliku. Tabela `sprzedaz` to te same
zamówienia w systemie sprzedażowym — traktujemy go jako **wiarygodne źródło**.

Rozwiązania z cudzym miastem nie zaliczam.

### Część 1 — scorecard eksportu (ok. 25 min)

Dyrektor finansowa i właściciel eksportu uzgodnili takie reguły i progi:

| Wymiar | Poprawny wiersz eksportu… | Próg |
|---|---|---|
| kompletność | ma wypełnioną `wartosc_brutto` | 0,5% |
| unikalność | nie jest kolejną kopią zamówienia, które już jest w eksporcie | 0% |
| ważność | ma datę zamówienia (`ts_zamowienia`) nie późniejszą niż `DZIS` | 0% |
| poprawność | ma `wartosc_brutto` równą wartości tego zamówienia w systemie sprzedażowym | 0% |
| spójność | ma `status` ze słownika `STATUSY` | 1% |
| aktualność | trafił do eksportu najpóźniej dzień po dniu zamówienia | 1% |

1. Zapisz sześć reguł jako warunki **naruszenia** w SQL, jak w demo (lista
   `REGULY`). Najpierw zbuduj tabelę roboczą z eksportu z doklejoną wartością
   z systemu sprzedażowego i numerem kopii zamówienia.
2. Zbuduj scorecard: wymiar, reguła, liczba naruszeń, procent wierszy eksportu,
   próg, status (OK / ALARM). Dodaj kolumnę `kwota`: suma `wartosc_brutto`
   wierszy naruszających regułę (dla reguły kompletności wyjdzie pusta — i dobrze).
3. W komórce Markdown odpowiedz w 3–4 zdaniach: które naruszenie jest
   **najgroźniejsze dla raportu przychodu** i dlaczego? Czy to to samo, które ma
   najwięcej naruszeń? Czy status OK oznacza, że reguła nie wpływa na przychód?

### Część 2 — skutki i zapobieganie (ok. 35 min)

1. **Czyste dane i kwarantanna.** Zbuduj tabele `czyste` i `kwarantanna`:
   zostaw jedną kopię każdego zamówienia, ujednolić statusy (`cancelled` i `ANUL`
   → `anulowane`), a do kwarantanny odłóż wiersze łamiące reguły kompletności,
   ważności i poprawności, z kolumną `powod`. Spóźnionych wierszy **nie** odkładaj
   — są poprawne, tylko przyszły późno. Sprawdź w kodzie, że liczba różnych
   zamówień w eksporcie = czyste + kwarantanna.
2. **Ile to kosztuje.** Zbuduj tabelę przychodu miesięcznego od 2025-11 do
   2026-10 z trzema kolumnami:

    - `finanse` — tak, jak liczą finanse: z surowego `eksport`, wszystkie wiersze
      ze statusem różnym od `anulowane`,
    - `czyste` — z tabeli `czyste`, statusy różne od `anulowane`,
    - `sprzedaz` — z tabeli `sprzedaz`, statusy różne od `anulowane`, `cancelled`
      i `ANUL`.

    Dodaj różnice procentowe `finanse` i `czyste` względem `sprzedaz` oraz wiersz
    z sumą za cały rok. W komórce Markdown (2–3 zdania): który miesiąc odbiega
    najbardziej i dlaczego? Dlaczego `czyste` wciąż nie zgadza się co do złotówki
    ze sprzedażą?

3. **Kontrakt danych.** W komórce Markdown napisz kontrakt danych dla eksportu
   zamówień do finansów według szablonu niżej. Reguły i progi weź z części 1,
   a zapisy o naruszeniu i zmianach ułóż tak, żeby błędy, które dziś znalazłeś,
   nie mogły się powtórzyć po cichu.

```text
Kontrakt danych: eksport zamówień do systemu finansowego
- Wersja:
- Właściciel (producent):
- Konsumenci i cel:
- Schemat (min. 4 kolumny: nazwa, typ, wymagana, opis):
- Reguły jakości (min. 4, z wymiarem i progiem):
- SLA (kiedy dane są dostępne, maksymalne opóźnienie):
- Co się dzieje przy naruszeniu (kto dostaje alert, kto naprawia, w jakim czasie,
  co z raportem):
- Zmiany (jak i z jakim wyprzedzeniem są ogłaszane):
- Kontakt:
```

### Wskazówki

- Demo jest kilka sekcji wyżej — budowa tabeli roboczej, lista reguł, pętla
  scorecardu i podział na czyste i kwarantannę są tam w całości. Zmieniają się
  tabele, kolumny i warunki.
- Część 1, punkt 1: wartość z systemu sprzedażowego doklejasz `LEFT JOIN sprzedaz
  AS s ON s.id_zamowienia = e.id_zamowienia`, numer kopii — `ROW_NUMBER() OVER
  (PARTITION BY e.id_zamowienia ORDER BY e.data_eksportu)`.
- Część 1, punkt 1: `ts_zamowienia` to data **z godziną**. Warunek
  `ts_zamowienia > '2026-10-31'` złapie też zamówienia z 31 października po
  północy. Porównuj dni: `CAST(ts_zamowienia AS DATE) > '{DZIS}'`.
- Część 1, punkt 1: status spoza słownika sprawdzisz przez `status NOT IN
  ('dostarczone', ...)`. Listę zrobisz z `STATUSY`, np.
  `", ".join(f"'{s}'" for s in STATUSY)`.
- Część 1, punkt 2: kwotę naruszeń policzysz w tej samej pętli:
  `SELECT COUNT(*), SUM(wartosc_brutto) FROM robocza WHERE {naruszenie}` —
  `fetchall()[0]` zwróci wtedy obie liczby naraz.
- Część 1, punkt 3: porównaj liczbę naruszeń z kolumną `kwota`. Pomyśl też, co
  jest w kwocie poprawności: wartość z eksportu czy prawdziwa wartość zamówienia?
- Część 2, punkt 1: duplikaty w eksporcie są identycznymi kopiami, więc wystarczy
  zostawić wiersze z `nr_kopii = 1`. Każdy zły wiersz łamie tylko jedną z trzech
  reguł, więc kolejność `WHEN` w `CASE` nie zmienia wyniku.
- Część 2, punkt 2: trzy zapytania z kolumną `strftime(ts_zamowienia, '%Y-%m') AS
  miesiac`, `GROUP BY miesiac` i filtrem `ts_zamowienia < '2026-11-01'` (`.df()`),
  potem `pd.merge` po miesiącu. Najwygodniej napisać jedną funkcję z nazwą tabeli
  i warunkiem na status jako parametrami.
  Wiersz sumy dodasz np. przez `raport.loc["razem"] = raport.sum(numeric_only=True)`
  i przeliczenie procentów.
- Część 2, punkt 2: zajrzyj do `kwarantanna` — jakie zamówienia tam są i ile
  były warte w systemie sprzedażowym?

!!! tip "Na co patrzę przy ocenie"

    W części 1 — na liczby w scorecardzie (są deterministyczne, mam je dla
    każdego miasta) i na to, czy w odpowiedzi odróżniasz **liczbę** naruszeń od
    ich **skutku** w złotówkach. W części 2 — na zgodność `unikalne = czyste +
    kwarantanna`, na tabelę przychodów i na kontrakt: czy jest na tyle konkretny,
    że zespół integracji wiedziałby, co ma zrobić, gdy jutro znowu przyjdą kwoty
    w groszach albo zdublowany dzień.

### Punktacja (9 pkt)

| Punkty | Za co |
|---|---|
| **9 pkt** | obie części zrobione **na zajęciach** i pokazane prowadzącemu |
| **6 pkt** | jedna z dwóch części zrobiona na zajęciach |
| **3 pkt** | zadanie dokończone po zajęciach i wysłane na Moodle **w terminie** |
| **0 pkt** | brak rozwiązania albo wysłane po terminie |

Termin przesłania na Moodle: **2026-12-19** (dzień przed kolejnymi zajęciami).

!!! danger "Reguła 1–10–100 dotyczy też punktów"

    Zadanie zrobione na zajęciach — 9 pkt. To samo zadanie dokończone w domu —
    3 pkt. Zostawione na później, aż „samo się zrobi” — 0 pkt. Zapobieganie
    jest najtańsze.

---

## Na koniec: konto w Databricks Free Edition

Na zajęciach 4 będziemy pracować w **Databricks** — w katalogu danych Unity
Catalog będziemy opisywać tabele FreshBoxa, nadawać uprawnienia i oglądać, skąd
pochodzą dane. Konto zakładamy dziś, żeby na zajęciach 4 nie tracić na to czasu.

1. Wejdź na
   [databricks.com/signup/free-edition](https://www.databricks.com/signup/free-edition)
   i zarejestruj się (najprościej kontem Google).
2. Potwierdź adres e-mail i zaloguj się do swojego workspace'u.
3. Sprawdź, że widzisz stronę główną workspace'u z menu po lewej stronie
   (**Workspace**, **Catalog**, **SQL Editor**…). To wszystko — resztę zrobimy
   na zajęciach 4.

!!! warning "Free Edition, nie Free Trial"

    Jeśli formularz każe Ci wybrać dostawcę chmury (AWS, Azure, GCP) albo podać
    kartę płatniczą, to trafiłeś na 14-dniowy *Free Trial*. Wróć i wybierz
    **Free Edition** — darmową bezterminowo, bez karty.

!!! tip "Mail z potwierdzeniem"

    Mail z kodem czasem przychodzi z opóźnieniem albo wpada do spamu. Jeśli nie
    zdążysz dziś, załóż konto w domu — byle przed zajęciami 4.
