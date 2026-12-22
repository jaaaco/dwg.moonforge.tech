---
title: Wydruk DWG w skali 1:50 lub 1:100 krok po kroku
description: "Jak wydrukować rysunek DWG w prawdziwej skali 1:50 albo 1:100: dobór arkusza, pułapka z jednostką w pliku i druk PDF bez zmniejszania."
key: print-to-scale
locale: pl
slug: wydruk-dwg-w-skali
date: "2026-12-22"
cluster: convert:print-scale
tags:
  - print
  - pdf
  - convert
facts: []
tool: dwgToPdf
faq:
  - q: Czy wydruk z opcją dopasowania do arkusza jest w jakiejś skali?
    a: Formalnie tak, ale w przypadkowej, zależnej od proporcji rysunku i kartki. Wykonawca nie zmierzy z niego niczego linijką, więc do pracy na budowie wybierz stałą skalę.
  - q: Na jakim arkuszu zmieści się rzut domu w skali 1:50?
    a: Zwykle na A3 albo A2, zależnie od wymiarów budynku i marginesów. Podziel wymiary rzutu przez 50 i porównaj z arkuszem, a podgląd w panelu PDF pokaże, czy coś zostanie ucięte.
  - q: Skąd mam wiedzieć, że wydruk naprawdę wyszedł w skali?
    a: Przyłóż linijkę do odcinka, którego długość jest wpisana na rysunku, na przykład wymiaru ściany. Przy 1:50 metr w rzeczywistości to dwa centymetry na papierze.
  - q: Czy mogę wydrukować DWG bez instalowania programu CAD?
    a: Tak. Otwierasz plik w przeglądarce, zapisujesz wektorowy PDF w wybranej skali i drukujesz go jak każdy inny dokument. Plik nie jest nigdzie wysyłany.
  - q: Czy wydruk będzie wyglądał dokładnie jak z AutoCADa?
    a: Nie musi. Teksty rysujemy otwartą czcionką osifont, więc mogą wyglądać trochę inaczej, a zawartość odnośników xref się nie pokaże, jeśli nie ma jej w samym pliku.
---

# Jak wydrukować plik DWG w skali 1:50 albo 1:100

Krótko: otwórz rysunek w [darmowej przeglądarce DWG](/pl), zmierz jeden odcinek, którego długość znasz z rysunku, potem w panelu PDF wybierz fragment, arkusz i stałą skalę, a gotowy PDF wydrukuj w rzeczywistym rozmiarze, bez dopasowania do strony. Wszystko dzieje się w przeglądarce, plik nie opuszcza komputera. Poniżej po kolei, z miejscami, w których najłatwiej się pomylić.

## Co właściwie znaczy skala 1:50 na papierze

Skala mówi, ile milimetrów na kartce odpowiada jednemu milimetrowi w rzeczywistości. Przy 1:50 jeden milimetr na papierze to pięćdziesiąt milimetrów w budynku. Prościej: metr ściany zajmuje na wydruku dwa centymetry. Przy 1:100 ten sam metr to jeden centymetr.

Dlatego wykonawca może przyłożyć linijkę do wydruku i odczytać wymiar, którego nikt nie wpisał. To jest cały sens drukowania w skali.

## Który arkusz do której skali

Rozmiar na papierze to rzeczywisty wymiar podzielony przez mianownik skali. Weźmy jako przykład rzut parteru o wymiarach 12 na 10 m:

| Skala | Rzut na papierze | Arkusz, na którym się zmieści |
|---|---|---|
| 1:100 | 120 × 100 mm | A4 (210 × 297 mm) |
| 1:50 | 240 × 200 mm | A3 (297 × 420 mm), na A4 już nie |
| 1:20 (detal) | 600 × 500 mm | A1 (594 × 841 mm) ledwo, lepiej A0 |

Do tego dochodzą marginesy, tabelka i wymiary wystające poza obrys, więc zostaw zapas. Rzut do dyskusji z ekipą zwykle wystarczy w 1:100, do wytyczania ścian i otworów lepsze jest 1:50.

## Dlaczego „dopasuj do arkusza” to nie skala

Opcja dopasowania powiększa albo zmniejsza rysunek tak, żeby wypełnił kartkę. Wychodzi z tego skala w rodzaju 1:63,7, której nikt nie zna i której nie da się użyć z linijką. Do pokazania, jak wygląda projekt, to w porządku. Do pracy na budowie nie.

## Pułapka: jednostka zapisana w pliku

Skala jest liczona z jednostki, którą plik deklaruje w nagłówku (INSUNITS). Problem w tym, że ta deklaracja często kłamie. W 2 z 3 prawdziwych rysunków, na których testowaliśmy, jednostka w nagłówku była błędna: jeden deklarował milimetry, a był w centymetrach, drugi deklarował cale, a był metryczny.

Skutek jest prosty. Jeśli plik twierdzi, że jest w milimetrach, a naprawdę jest w centymetrach, każdy wymiar zostanie potraktowany jako dziesięć razy mniejszy i „1:50” wyjdzie na papierze dziesięć razy za małe. Wtedy wybierz 1:5, a dostaniesz prawdziwe 1:50 (analogicznie 1:10 zamiast 1:100). W odwrotnej sytuacji wydruk wyjdzie za duży i mianownik trzeba zwiększyć. Przy pomyłce z calami nie ma tak okrągłego przelicznika, więc tym bardziej sprawdź wynik linijką.

Jak to sprawdzić przed drukiem:

1. Znajdź na rysunku wymiar wpisany przez projektanta, na przykład długość ściany zewnętrznej.
2. Włącz [pomiar w pliku DWG](/pl/pomiar-dwg) i kliknij oba końce tej ściany. Przyciąganie złapie końce linii.
3. Porównaj odczyt z wpisanym wymiarem. Jeśli się zgadza, jednostka jest dobra. Jeśli różni się dziesięć albo sto razy, wiesz już, o ile przesunąć skalę.

Sam pomiar jest dokładny: sprawdziliśmy go na linii o znanej z bazy rysunku długości i odczyt zgodził się co do wartości. Zawodzi tylko nagłówek pliku.

## Wydruk z DWG krok po kroku w panelu PDF

1. Otwórz plik DWG lub DXF w przeglądarce. Jeśli się nie otwiera albo jest pusty, zajrzyj do poradnika [plik DWG się nie otwiera](/pl/poradniki/plik-dwg-sie-nie-otwiera).
2. Wyłącz warstwy, których nie chcesz na papierze (na przykład pomocnicze albo z instalacjami).
3. Otwórz panel eksportu do PDF i wybierz zakres: cały rysunek, bieżący widok albo okno. Do rzutu jednej kondygnacji najwygodniej zaznaczyć okno wokół niej.
4. Wybierz arkusz (od A4 do A0 albo Letter) i orientację: automatyczną, pionową lub poziomą.
5. Ustaw stałą skalę, na przykład 1:50 albo 1:100, a nie dopasowanie do arkusza. Jeśli test jednostki coś wykazał, wpisz poprawioną skalę.
6. Wybierz czarno‑biały wydruk. Kolorowe linie na zwykłej drukarce potrafią wyjść blado, a w czerni wszystko jest czytelne.
7. Wybierz jedną z trzech grubości linii. Przy 1:100 cieńsza zwykle daje czytelniejszy rysunek, przy 1:50 można dać grubszą.
8. Obejrzyj podgląd. Jeśli panel ostrzega, że rysunek wychodzi poza arkusz, część zostanie ucięta: weź większy arkusz, zmień orientację, zawęź okno albo podziel rysunek na dwa wydruki.
9. Pobierz PDF. Jest wektorowy, więc linie zostają ostre przy każdym powiększeniu. Więcej o samym eksporcie w poradniku [DWG na PDF za darmo](/pl/dwg-na-pdf).

## Jak wydrukować PDF, żeby drukarka go nie zmniejszyła

Tu ginie najwięcej skal. Wiele okien drukowania domyślnie dopasowuje stronę do papieru i po cichu zmniejsza ją o kilka procent, żeby zmieściła się w marginesach drukarki.

1. W oknie drukowania znajdź ustawienie rozmiaru lub skalowania strony.
2. Wybierz rzeczywisty rozmiar (bywa opisany jako brak skalowania albo sto procent). Wyłącz wszelkie „dopasuj”, „zmniejsz duże strony” i podobne.
3. Ustaw w drukarce ten sam format papieru, który wybrałeś w panelu PDF. PDF na A3 wydrukowany na A4 zawsze zostanie przeskalowany albo ucięty.
4. Po wydruku przyłóż linijkę do wymiaru wpisanego na rysunku. Metr ma mieć dwa centymetry przy 1:50 i jeden przy 1:100. Dopiero wtedy kartka nadaje się dla wykonawcy.

Jeśli nie masz drukarki wielkoformatowej, zanieś PDF do punktu ksero i powiedz wprost: drukować bez skalowania.

## Czego się spodziewać

Teksty rysujemy otwartą czcionką osifont, więc mogą wyglądać trochę inaczej niż w AutoCADzie. Elementy dołączone jako xref nie pojawią się, jeśli nie ma ich w samym pliku, a przeglądarka nie edytuje rysunku, tylko go pokazuje i eksportuje. Jeśli dostałeś projekt domu od architekta i chcesz go najpierw spokojnie obejrzeć, zacznij od poradnika [projekt domu w DWG od architekta](/pl/poradniki/projekt-domu-dwg-od-architekta).
