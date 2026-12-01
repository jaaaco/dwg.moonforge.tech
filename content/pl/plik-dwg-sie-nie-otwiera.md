---
title: "Plik DWG się nie otwiera lub jest pusty: przyczyny"
description: "Sprawdź po kolei: czy to naprawdę DWG, jaka wersja, czy plik jest cały, czy brakuje xrefów i czy rysunek nie leży poza ekranem."
key: dwg-wont-open
locale: pl
slug: plik-dwg-sie-nie-otwiera
date: "2026-12-01"
cluster: open:troubleshooting
tags:
  - open
  - troubleshooting
facts:
  - oda-dwg-version-ids
  - oda-dwg-undocumented
  - libredwg-beta
tool: home
faq:
  - q: Jak bez programu CAD sprawdzić, w jakiej wersji zapisano DWG?
    a: Wystarczy zwykły edytor tekstu. Pierwsze sześć znaków to kod wersji, na przykład AC1024 oznacza R2010, a AC1018 oznacza R2004.
  - q: Czy przekonwertujecie mój DWG na starszą wersję albo na DXF?
    a: Nie. Nasza przeglądarka wyświetla, mierzy i drukuje do PDF, ale nie zapisuje DWG ani DXF. O starszą wersję albo DXF poproś osobę, która wysłała rysunek i ma program CAD.
  - q: Czy da się w przeglądarce naprawić uszkodzony plik?
    a: Nie naprawiamy plików. Najpierw pobierz go jeszcze raz i porównaj rozmiar z tym u nadawcy, bo ucięte pobranie wygląda dokładnie jak zepsuty rysunek.
  - q: Czy wysyłacie mój plik na serwer, żeby sprawdzić, co jest nie tak?
    a: Nie. Rysunek czyta GNU LibreDWG uruchomione w Twojej przeglądarce, więc plik nie opuszcza komputera ani telefonu. Z tego samego powodu nie widzimy Twoich błędów i nie zdiagnozujemy ich za Ciebie.
  - q: Dlaczego napisy wyglądają inaczej niż u architekta?
    a: Tekst rysujemy otwartą czcionką osifont, bo nie publikujemy i nie wczytujemy czcionek SHX. Treść jest ta sama, ale kształt i szerokość liter mogą się trochę różnić.
---

# Plik DWG się nie otwiera albo jest pusty: co sprawdzić

Zwykle winny jest plik, a nie program. Najczęstsze powody to zła końcówka, wersja nowsza niż ta, którą program rozumie, niepełne pobranie, brakujące odnośniki zewnętrzne i rysunek, który leży poza ekranem. Idziemy po kolei. Kolejność to nasza ocena z praktyki, nie statystyka: zacznij od góry i przerwij, kiedy znajdziesz przyczynę.

## Czy to naprawdę plik DWG?

Końcówka nazwy niczego nie gwarantuje. Plik mógł zostać spakowany, przemianowany albo zapisany w innym formacie. Sprawdzisz to w minutę:

1. Zrób kopię pliku.
2. Otwórz kopię w zwykłym edytorze tekstu.
3. Spójrz na pierwsze znaki.

Kod w rodzaju AC1018 albo AC1032 oznacza DWG. Litery PK na początku oznaczają archiwum zip: rozpakuj je i otwórz rysunek ze środka. Czytelny tekst ze słowami SECTION i HEADER to DXF pod złą nazwą. Zmień końcówkę na .dxf i otwórz go jak zwykły DXF (więcej w poradniku o [przeglądarce DXF](/pl/przegladarka-dxf)).

Plik z końcówką .bak to często kopia zapasowa, którą program CAD zostawia obok rysunku. Skopiuj go, zmień końcówkę na .dwg i spróbuj otworzyć. Może być starszy niż właściwy rysunek, więc traktuj go jako wyjście awaryjne.

## Czy wersja nie jest nowsza niż program?

Pierwsze sześć bajtów DWG to identyfikator wersji, czyli ten sam kod, który przed chwilą widziałeś w edytorze:

| Kod | Wersja |
|---|---|
| AC1012 | R13 |
| AC1014 | R14 |
| AC1015 | R2000 |
| AC1018 | R2004 |
| AC1021 | R2007 |
| AC1024 | R2010 |
| AC1027 | R2013 |
| AC1032 | R2018 |

Starszy program nie otworzy pliku zapisanego w nowszej wersji, a komunikat o błędzie nie zawsze mówi to wprost. Rozwiązanie leży po stronie nadawcy: poproś, żeby zapisał rysunek w starszej wersji DWG albo jako DXF. Sami nie konwertujemy plików między wersjami.

A nasza przeglądarka? Plik czyta GNU LibreDWG, wolna biblioteka, która sama określa się jako wersja w fazie beta. Rzut instalacji smart home w DWG 2018 (AC1032), z multileaderami, wymiarami, blokami dynamicznymi i zamrożonymi warstwami, otworzył się u nas w 3,5 s bez błędów. To jeden plik, nie gwarancja: niektóre zaawansowane obiekty z nowszych wersji mogą się nie pokazać. Open Design Alliance w swojej specyfikacji nazywa DWG formatem nieudokumentowanym i zamkniętym. Naszym zdaniem właśnie dlatego wolne narzędzia zawsze trochę gonią nowe wersje. Więcej o formacie w poradniku [czym jest plik DWG](/pl/poradniki/plik-dwg-co-to).

## Czy plik jest cały?

Ucięty plik zachowuje się różnie: nie otwiera się wcale, otwiera się w połowie albo program zgłasza błąd odczytu. Typowe przyczyny to przerwane pobieranie, duży załącznik, który poczta odrzuciła albo zamieniła na link, który zdążył wygasnąć, i dysk w chmurze, który jeszcze nie skończył synchronizacji.

1. Porównaj rozmiar pliku u siebie z rozmiarem u nadawcy. Różnica oznacza, że czegoś brakuje.
2. Pobierz plik jeszcze raz.
3. Jeśli to nie pomaga, poproś o ponowne wysłanie, spakowane do zip albo jako link do pobrania.

Nie myl wolnego otwierania z uszkodzeniem. Na telefonie przeglądarka ostrzega, że pliki powyżej 25 MB mogą otwierać się dłużej. Poczekaj, zanim uznasz, że coś jest nie tak.

## Czy rysunek korzysta z xrefów?

Rysunek może wstawiać inne pliki jako odnośniki zewnętrzne (xref): podkład architektoniczny, mapę, ramkę. Jeśli nadawca wysłał tylko plik główny, zobaczysz puste miejsca albo same opisy bez tego, do czego się odnoszą.

Uczciwie: nasza przeglądarka nie wczytuje xrefów, nawet jeśli masz wszystkie pliki na dysku. Masz dwa wyjścia. Poproś nadawcę, żeby przed wysłaniem związał odnośniki z rysunkiem (bind) i przysłał jeden plik. Albo poproś o wszystkie pliki i otwieraj je osobno, każdy w swojej karcie.

## Rysunek jest, tylko go nie widać

Plik otworzył się bez błędu, a ekran jest pusty albo widać jedną kropkę. Często rysunek tam jest, tylko nie tam, gdzie patrzysz.

1. Dopasuj rysunek do ekranu. Rób to po każdym otwarciu.
2. Jeśli widzisz małą plamkę i coś daleko od niej, pojedynczy obiekt leży z dala od reszty. Dopasowanie obejmuje oba, więc właściwy rysunek robi się mikroskopijny. Przybliż kółkiem myszy albo szczypnięciem tam, gdzie jest więcej kresek.
3. Otwórz panel warstw i włącz wszystkie. Wyłączona albo zamrożona warstwa jest niewidoczna, a u nas włączenie zamrożonej warstwy od razu ją odmraża.
4. Część rysunków trzyma geometrię w modelu, a ramkę, opisy i skalę na arkuszu (layout) z viewportami. Jeśli widzisz geometrię bez ramki albo samą ramkę, poproś nadawcę o DXF albo o PDF wydrukowany z arkusza. PDF obejrzysz w zwykłej przeglądarce PDF, nasza go nie otwiera.

## Kwadraty zamiast tekstu

Rysunki DWG często używają czcionek SHX. Program, który ich nie ma, pokazuje w miejscu tekstu kwadraty, znaki zapytania albo nic. My czcionek SHX nie publikujemy i nie wczytujemy, więc tekst rysujemy otwartą czcionką osifont. Zwykle zobaczysz treść, ale litery mogą wyglądać trochę inaczej niż w AutoCADzie.

Jeśli opis wymiaru jest nieczytelny, a liczy się wartość, zmierz ją sam. Przyciąganie do końców i przecięć linii działa na geometrii, nie na tekście ([pomiar w pliku DWG](/pl/pomiar-dwg)). Sprawdź tylko jednostkę: w 2 z 3 prawdziwych rysunków, na których testowaliśmy, nagłówek podawał złą, dlatego pozwalamy ją zmienić.

## Ściąga: objaw, przyczyna, co zrobić

| Objaw | Prawdopodobna przyczyna | Co zrobić |
|---|---|---|
| Na początku PK albo czytelny tekst | Archiwum albo DXF pod złą nazwą | Rozpakuj albo zmień końcówkę |
| Program odrzuca plik od razu | Za nowa wersja | Poproś o starszy DWG albo DXF |
| Błąd w trakcie, plik mniejszy niż u nadawcy | Niepełne pobranie | Pobierz ponownie, poproś o zip lub link |
| Puste ramki, brak podkładu | Brakujące xrefy | Poproś o jeden plik ze związanymi odnośnikami |
| Pusty ekran albo kropka | Obiekt daleko od reszty, wyłączone warstwy | Dopasuj widok, przybliż, włącz warstwy |
| Kwadraty zamiast liter | Brak czcionek SHX | U nas osifont, wymiary sprawdź pomiarem |

Chcesz sprawdzić plik bez instalowania czegokolwiek? [Otwórz go w naszej przeglądarce DWG](/pl). Rysunek czyta biblioteka działająca w Twojej przeglądarce, więc nic nie jest wysyłane.
