# MSIG PC-TV

![Trzy rozmiary telewizora MSIG PC-TV w 3D, od lewej: 34, 55 i 65 cali](obrazy/trzy-rozmiary.png)

*Obraz z modeli 3D z tego repozytorium. Ekran jest narysowany, a urządzenie jeszcze nie powstało.*

Telewizor, który jest komputerem PC. Cały komputer to płaska kaseta z tyłu, którą wymienia się dwiema śrubami, podobnie jak kartę graficzną w PC.

> ⚠️ **To koncept, nie ma jeszcze prototypu.** Nie buduj ani nie podłączaj do prądu urządzenia według tych plików bez sprawdzenia przez elektronika i osobę z uprawnieniami do 230 V. Zobacz, [co nie jest sprawdzone](#co-nie-jest-sprawdzone).

**Kod QR spod pokrywy przyprowadził Cię tutaj?** Przejdź do [instrukcji naprawy](dokumentacja/naprawa.md).

## Najważniejsze cechy

- **Wymienny komputer:** po latach wymieniasz kasetę, a ekran, głośniki i obudowa zostają.
- **Zwykły PC:** procesor x86-64, Fedora 45 z Plasma Bigscreen, a do wyboru także inny Linux lub Windows 11. System instaluje się z USB. Na kasecie 1 można dodatkowo spróbować nieoficjalnego [Android TV](dokumentacja/specyfikacja.md#android-tv-na-kasecie-1), ale nie sprawdzono go na Intel N100. Domyślna zostaje Fedora.
- **Działa bez kasety:** HDMI, DisplayPort i USB-C DP mają pokazywać obraz nawet po jej wyjęciu.
- **Prosta naprawa:** śruby zamiast kleju, jedna pokrywa i wspólne części w trzech rozmiarach.
- **Mniej elektrośmieci:** stara kaseta ma działać dalej jako [mini PC](stacja-mini-pc/README.md).

## Trzy rozmiary

| | 34" | 55" | 65" |
| --- | --- | --- | --- |
| Proporcje | 21:9 | 16:9 | 16:9 |
| Rozdzielczość | 3440 x 1440 | 3840 x 2160 | 3840 x 2160 |
| Podświetlenie | MiniLED | MiniLED | MiniLED |
| Grubość bez nogi | 59 mm | 59 mm | 59 mm |
| Noga | Regulacja wysokości i odchyłu | Dwie stałe nóżki | Dwie stałe nóżki |
| Masa z nogą, szacunek | 16,5 kg | 25,4 kg | 32,0 kg |
| Zasilacz | 24 V, 350 W | 24 V, 500 W | 24 V, 500 W |
| Montaż na ścianie | VESA 100 x 100 | VESA 300 x 200 | VESA 300 x 200 |

Konkretnej matrycy jeszcze nie wybrano. To główna niewiadoma projektu.

## Noga z regulacją w 34"

![Tył modelu 34 cali w trzech ustawieniach: ekran najniżej, najwyżej i odchylony do tyłu](obrazy/noga-34.png)

Ekran podnosi się i opuszcza w zakresie 120 mm, odchyla o 15° do tyłu i 3° do przodu. Wysokość blokuje pokrętło z boku. Siłę sprężyn i stabilność musi jeszcze sprawdzić konstruktor. Szczegóły są w [specyfikacji](dokumentacja/specyfikacja.md#noga-w-wersji-34).

## Dwie kasety

![Kaseta 1 z aluminiowym radiatorem i kaseta 2 z osłoną w plaster miodu, po prawej jej koniec z portem eGPU](obrazy/kasety.png)

| | Kaseta 1: telewizor | Kaseta 2: lekkie granie i praca |
| --- | --- | --- |
| Procesor | Intel N100, 4 rdzenie | AMD Ryzen 5 7640U, 6 rdzeni |
| RAM | 4 GB DDR4 SODIMM | 2x 8 GB DDR5 SODIMM |
| Dysk NVMe | 128 GB, wymienny | 512 GB, wymienny |
| Wymiary bez zaczepu i złącza | 120 x 110 x 29 mm | 120 x 110 x 29 mm |
| Chłodzenie | Bez wentylatora | Półpasywne: wentylator ma stać przy małym obciążeniu |
| Port eGPU (USB4) | Nie | Tak |
| System | Fedora 45, Plasma Bigscreen | Plasma Bigscreen i Plasma Desktop |
| Cena części w sklepach, szacunek | ok. 1490 zł | ok. 3200 zł |

Szczegóły są w [specyfikacji](dokumentacja/specyfikacja.md), a ceny na [liście części](dokumentacja/lista-czesci.md).

## Tył i wnętrze

![Tył modeli 34 i 55 cali ze stojakiem oraz po zdjęciu stojaka i pokrywy](obrazy/tyl-i-wnetrze.png)

Wszystko jest skupione w środkowo-dolnej części, w kształcie odwróconej litery T. Płytka z portami, głośniki, gniazdo 230 V i zasilacz czuwania są identyczne we wszystkich rozmiarach. Pomarańczowa linia to podświetlenie ściany (ambient light). Przyciski głośniej, ciszej, źródło i power są z tyłu w prawym dolnym rogu, patrząc od przodu.

## Porty

![Panel portów z podpisami: AUX OUT, AUX IN, OPTICAL, 5G, DP 2, DP 1, ANT, HDMI 1 eARC, HDMI 2, 5G, 5G i LAN](obrazy/panel-portow.png)

- **Obraz:** 2x HDMI (jedno z eARC), DisplayPort (podpis „DP 1”) i USB-C z obrazem („DP 2”).
- **Dane:** 2x USB-C i USB-A, wszystkie z podpisem „5G”, czyli do 5 Gb/s, oraz Ethernet.
- **Zewnętrzna karta graficzna:** port „40G eGPU” (USB-C, USB4) jest na samej kasecie 2, na dok z projektu [MSIG PC-PHONE 01 7"](https://github.com/MSIG10/MSIG-PC-PHONE-01-7). Obraz wraca osobnym przewodem do DP, HDMI albo USB-C DP. Kaseta 1 nie ma tego portu. Sygnału USB4 jeszcze nie zasymulowano ani nie zmierzono. [Jak to podłączyć](dokumentacja/schemat-polaczen.md#zewnętrzna-karta-graficzna-egpu)
- **Telewizja i dźwięk:** antena DVB-T2, jack 3,5 mm wejście i wyjście, wyjście optyczne.
- **Bezprzewodowo:** Wi-Fi i Bluetooth na wymiennym module.

## Pilot

<img src="obrazy/pilot.png" alt="Pilot z kółkiem kierunków, głośnością, kanałami, przyciskiem myszki i przyciskiem TV/DESKTOP" width="220">

Pilot Bluetooth ma działać też jako myszka: kursor idzie za ruchem dłoni. Przycisk TV/DESKTOP przełącza między telewizorem a zwykłym pulpitem. Pomarańczowy suwak z boku fizycznie wyłącza mikrofon. Elektronika i program pilota nie są jeszcze gotowe.

## Stara kaseta jako mini PC

![Stacja mini PC z kasetą 1, z kasetą 2 i od tyłu](obrazy/stacja-mini-pc.png)

Mała stacja (171 x 75 x 128 mm) z drukowaną obudową na stalowej podstawie. Ma DisplayPort, HDMI, USB-C i USB-A na dane, Ethernet, jack oraz w standardzie Wi-Fi i Bluetooth. Zasila ją osobne gniazdo USB-C.

Stacja jest jedna dla wszystkich zgodnych kaset, także przyszłych. Zewnętrzną kartę graficzną podłącza się do portu eGPU na kasecie 2, tak samo jak w telewizorze. Nie sprawdzono tego na prototypie.

Obudowę można już wydrukować na próbę, ale płytki elektroniczne trzeba dopiero zaprojektować. Pliki i składanie: [stacja-mini-pc](stacja-mini-pc/README.md).

## Od czego zacząć

1. **Sprawdź pomysł tanio:** [test na zwykłym monitorze](dokumentacja/tani-test.md) kosztuje ok. 1570 zł i nie wymaga budowania niczego.
2. **Obejrzyj modele:** pliki STEP są w katalogu [model-3d](model-3d/README.md).
3. **Zaprojektuj własną kasetę:** opis złącza i wymiarów jest w [otwartym standardzie](standard-kasety/README.md).

## Co jest w repozytorium

| Katalog | Zawartość |
| --- | --- |
| [dokumentacja/specyfikacja.md](dokumentacja/specyfikacja.md) | Kasety, porty, rozmiary i instalacja systemu |
| [dokumentacja/schemat-polaczen.md](dokumentacja/schemat-polaczen.md) | Schemat blokowy, zasilanie i układ 98 styków |
| [dokumentacja/lista-czesci.md](dokumentacja/lista-czesci.md) | Części, ceny i otwarte sprawy |
| [dokumentacja/naprawa.md](dokumentacja/naprawa.md) | Instrukcja naprawy |
| [dokumentacja/stabilnosc.md](dokumentacja/stabilnosc.md) | Masy, przewrócenie i montaż na ścianie |
| [dokumentacja/tani-test.md](dokumentacja/tani-test.md) | Test systemu i telewizji na gotowym mini PC |
| [standard-kasety](standard-kasety/README.md) | Otwarty standard kasety, wersja robocza 0.5 |
| [model-3d](model-3d/README.md) | Pliki STEP telewizorów, kaset i pilota |
| [stacja-mini-pc](stacja-mini-pc/README.md) | Model, pliki do druku i składanie stacji |
| [druk-probny](druk-probny/README.md) | Pliki STL obudowy przycisków i pilota do przymiarki |
| [kod-qr](kod-qr/README.md) | Naklejka serwisowa z kodem QR |

## Co nie jest sprawdzone

| Obszar | Stan |
| --- | --- |
| Zasilanie 230 V | Tylko założenia. Izolację, uziemienie i temperaturę musi sprawdzić osoba z uprawnieniami |
| Elektronika | Jest schemat blokowy i układ styków. Nie ma schematu elektrycznego, projektu płytek ani UEFI |
| Matryca i skaler | Niewybrane. Dostępność matrycy 34" jest niepewna |
| Temperatury | Szacunki ręczne, bez pomiaru |
| Stabilność i noga 34" | Obliczenia z modelu. Najsłabszy kierunek to przewrócenie do tyłu, [szczegóły](dokumentacja/stabilnosc.md). Sprężyny regulowanej nogi nie są dobrane, a zaczepy sprężyny skrętnej nie są narysowane |
| Blokada złącza | Kaseta ma kształt PCIe x8, ale inne napięcia. Wypusty mają utrudnić włożenie jej do komputera, ale nikt ich nie wypróbował i nie działają w każdym gnieździe. Zwykłej karty PCIe w telewizorze nic nie blokuje |
| Port eGPU na kasecie 2 | Tylko założenie. Sygnału USB4 na płycie kasety nikt nie zasymulował ani nie zmierzył |
| Mała płyta kasety 2 | Układ na 112 x 105 mm jest bardzo ciasny i musi go potwierdzić elektronik |
| Druk 3D i wytrzymałość | Nic jeszcze nie wydrukowano ani nie obciążono |
| Oprogramowanie | Instrukcja testu nie była sprawdzona na sprzęcie. Program pilota trzeba napisać |
| Zakłócenia (EMC) | Niezmierzone |

## Jak pomóc

Najbardziej przyda się pomoc elektronika, wyniki [taniego testu](dokumentacja/tani-test.md) i zdjęcia próbnych wydruków. Uwagi można zgłaszać w zakładce Issues.

Podobne projekty: [MSIG PC-PHONE](https://github.com/MSIG10/MSIG-PC-PHONE-01-7), telefon, który jest komputerem PC, i [MSIG nanoPC](https://github.com/MSIG10/MSIG-nanoPC), mały komputer w wymiarach Dell Wyse 3040, z wentylatorem albo bez.

## Licencje

Otwarty dla ludzi, symboliczna opłata dla korporacji. Prywatnie i do 10 urządzeń rocznie za darmo, a większa produkcja i sprzedaż wymagają umowy i opłaty 1% od sprzedaży: msig@tutamail.com. Sprzęt, dokumentacja i obrazy: [Licencja MSIG 1.0](LICENSE). Otwarty standard kasety: CERN-OHL-W-2.0, bez opłat także dla firm. Dokładny podział jest w [LICENCJE.md](LICENCJE.md).

Projekt powstał z pomocą Claude (Anthropic). Nazwy producentów i układów należą do ich właścicieli i służą tylko do opisu. Projekt nie jest z nimi powiązany.
