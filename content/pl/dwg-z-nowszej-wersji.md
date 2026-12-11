---
title: Plik DWG z nowszej wersji a starszy program CAD
description: Starszy program nie przeczyta nowszego formatu DWG. Sprawdź wersję pliku w pierwszych 6 bajtach i wybierz jedno z trzech rozwiązań.
key: newer-dwg-version
locale: pl
slug: dwg-z-nowszej-wersji
date: "2026-12-11"
cluster: open:version-mismatch
tags:
  - open
  - format
  - versions
facts:
  - oda-dwg-version-ids
tool: home
faq:
  - q: Czy da się otworzyć nowszy DWG w starszym programie bez udziału nadawcy?
    a: Sam starszy program tego nie zrobi, bo nie zna nowszego formatu. Plik możesz obejrzeć, zmierzyć i wydrukować do PDF w naszej przeglądarce, a do edycji potrzebujesz wersji zapisanej przez nadawcę w starszym formacie.
  - q: Czy wasza przeglądarka zapisze plik w starszej wersji DWG?
    a: Nie. Przeglądarka tylko otwiera rysunki, nie edytuje ich i nie konwertuje między wersjami DWG ani do DXF. Może za to wyeksportować wektorowy PDF.
  - q: Skąd mam wiedzieć, jaką wersję DWG obsługuje mój program?
    a: Najprościej odczytaj identyfikator z pliku, który Twój program otwiera bez problemu, i porównaj go z identyfikatorem pliku, którego nie otwiera. Ten starszy kod to wersja, o którą warto poprosić nadawcę.
  - q: Czy DXF zawsze otworzy się w starszym programie?
    a: Nie zawsze. DXF też jest zapisywany w konkretnej wersji, więc prosząc o DXF podaj tę samą wersję, której potrzebujesz dla DWG.
---

# Jak otworzyć DWG z nowszej wersji w starszym programie?

Program pokazuje komunikat, że rysunek powstał w nowszej wersji, i nie chce go otworzyć. Albo wysłałeś plik koledze, a on widzi tylko błąd. W obu przypadkach plik zwykle jest cały i zdrowy. Problem polega na tym, że został zapisany w formacie, którego starszy program po prostu nie zna.

Masz trzy wyjścia: poprosić nadawcę o zapis w starszej wersji, poprosić o DXF w starszej wersji albo otworzyć plik w przeglądarce, która ten format czyta. Najpierw jednak sprawdź, z jaką wersją masz do czynienia. Zajmie to minutę.

## Dlaczego starszy program nie czyta nowszego DWG

DWG nie zmienia się z każdym wydaniem programu. Format zmieniał się co kilka lat, a każda zmiana dostała własny identyfikator. Program zna tylko te identyfikatory, które istniały w chwili, gdy go wydano. Nowszego nie rozpozna, bo w jego kodzie po prostu nie ma instrukcji, jak taki plik czytać.

W drugą stronę działa to dobrze: nowszy program zwykle otworzy starszy plik. Dlatego kłopot pojawia się prawie zawsze wtedy, gdy ktoś z nowym oprogramowaniem wysyła rysunek komuś ze starszym.

## Tabela identyfikatorów wersji DWG

Pierwsze 6 bajtów każdego pliku DWG to tekstowy identyfikator wersji formatu. Oto, co oznaczają:

| Identyfikator w pliku | Wersja formatu |
|---|---|
| AC1012 | R13 |
| AC1014 | R14 |
| AC1015 | R2000 |
| AC1018 | R2004 |
| AC1021 | R2007 |
| AC1024 | R2010 |
| AC1027 | R2013 |
| AC1032 | R2018 |

Zwróć uwagę, że nazwa formatu to nie to samo co rok wydania programu. Format R2018 zapisują także programy wydane później, bo od tamtej pory format mógł się nie zmienić. Liczy się identyfikator w pliku, a nie to, co pisze nadawca o swoim programie.

## Jak sprawdzić wersję pliku samemu

To konkretny test, który możesz zrobić od ręki i który rozwiewa wątpliwości.

**Edytorem tekstu (dowolny system):**

1. Kliknij plik DWG prawym przyciskiem i wybierz otwarcie w Notatniku albo innym prostym edytorze tekstu.
2. Spójrz na sam początek pierwszej linii. Pierwsze sześć znaków to identyfikator, na przykład `AC1032`.
3. Resztę pliku zobaczysz jako nieczytelne znaki. To normalne, bo DWG jest plikiem binarnym.
4. Zamknij edytor **bez zapisywania**. Zapis w edytorze tekstu może uszkodzić rysunek.

**Jednym poleceniem w terminalu (macOS, Linux):**

```
head -c 6 rysunek.dwg
```

**W PowerShellu (Windows):**

```
Format-Hex .\rysunek.dwg | Select-Object -First 1
```

PowerShell pokaże pierwszy wiersz bajtów, a po prawej ich odczyt jako tekst. Szukaj tam ciągu zaczynającego się od `AC10`.

Porównaj wynik z tabelą. Potem zrób to samo z rysunkiem, który Twój program otwiera bez problemu. Ten drugi identyfikator mówi Ci, jaką wersję formatu Twój program na pewno zna. Właśnie o tę wersję poproś nadawcę.

## Rozwiązanie 1: poproś o zapis w starszej wersji DWG

To najczystsze wyjście, jeśli musisz rysunek edytować. Napisz do nadawcy konkretnie, na przykład: „Mój program otwiera pliki AC1027, czyli R2013. Możesz zapisać rysunek w tym formacie?”. Podanie identyfikatora oszczędza wymiany kilku maili, bo nie trzeba zgadywać, który rok programu odpowiada której wersji formatu.

Pamiętaj, że zapis do starszej wersji może uprościć obiekty, których starszy format nie przewiduje. Po otwarciu przejrzyj rysunek i sprawdź, czy wszystko wygląda tak, jak powinno.

## Rozwiązanie 2: poproś o DXF

DXF to tekstowy format wymiany rysunków i wiele programów go czyta. Ma jednak tę samą pułapkę co DWG: też jest zapisywany w konkretnej wersji. Jeśli prosisz o DXF, podaj tę samą starszą wersję, której potrzebujesz. Sam DXF w najnowszej wersji może skończyć się tym samym komunikatem.

## Rozwiązanie 3: otwórz plik u nas, żeby go obejrzeć

Jeśli rysunek chcesz tylko zobaczyć, zmierzyć albo wydrukować, nie musisz czekać na nadawcę. Nasza [darmowa przeglądarka DWG](/pl) otwiera pliki w formacie AC1032 (R2018) i starszych. Plik czyta GNU LibreDWG skompilowany do WebAssembly, bezpośrednio na Twoim komputerze lub telefonie. Nic nie jest wysyłane na serwer, nie trzeba niczego instalować ani zakładać konta.

W naszym teście rzut instalacji smart home w DWG 2018 (AC1032), z multileaderami, 88 wymiarami, blokami dynamicznymi z atrybutami i zamrożonymi warstwami, otworzył się w 3,5 s bez błędów.

Co możesz zrobić z otwartym plikiem:

- przesuwać, przybliżać i dopasować rysunek do ekranu,
- włączać i wyłączać warstwy,
- mierzyć długości, kąty i pola z przyciąganiem do końców, środków i przecięć linii,
- [zapisać rysunek jako wektorowy PDF](/pl/dwg-na-pdf) w skali, na arkuszu od A4 do A0.

Czego nie zrobisz: przeglądarka nie edytuje rysunku, nie zapisuje go jako DWG ani DXF i nie konwertuje do starszej wersji. Jeśli musisz dalej rysować w swoim programie, wróć do rozwiązania 1 albo 2. Tekst rysujemy otwartą czcionką osifont, więc napisy mogą wyglądać nieco inaczej niż w AutoCADzie.

## A jeśli wersja się zgadza, a plik dalej nie chce się otworzyć

Wtedy przyczyna leży gdzie indziej: plik mógł zostać ucięty przy wysyłce, może mieć złe rozszerzenie albo w ogóle nie być rysunkiem DWG. Te przypadki opisujemy w poradniku [plik DWG się nie otwiera lub jest pusty](/pl/poradniki/plik-dwg-sie-nie-otwiera). Jeśli szukasz innych darmowych sposobów na podgląd rysunku, zajrzyj do porównania [jak otworzyć plik DWG bez AutoCADa](/pl/jak-otworzyc-plik-dwg).

Nasza opinia: zanim zaczniesz szukać nowego oprogramowania, odczytaj te sześć znaków na początku pliku. W większości przypadków wystarczy jeden krótki mail do nadawcy z konkretnym identyfikatorem wersji.
