# Specyfikacja kaset i telewizora

Stan na 2 stycznia 2027.

> ⚠️ To koncept bez prototypu. Temperatury, masy i pobór mocy to szacunki, a nie pomiary.

Kaseta 1 dostaje Intel N100: 4 rdzenie, 6 W, bez wentylatora. Kaseta 2 dostaje AMD Ryzen 5 7640U: 6 rdzeni, 15 W, grafika Radeon 760M. Oba procesory są na liście Microsoftu dla Windows 11. Kaseta 1 ma dysk 128 GB, który można samodzielnie wymienić na większy. Kaseta 2 ma 512 GB.

## Porównanie kaset

|  | Kaseta 1: telewizor | Kaseta 2: lekkie granie i praca |
| --- | --- | --- |
| Zastosowanie | TV z anteny, HDMI, filmy z USB | To samo, lekkie gry, praca biurowa |
| Procesor | [Intel N100](https://www.intel.com/content/www/us/en/products/sku/231803/intel-processor-n100-6m-cache-up-to-3-40-ghz/specifications.html), 4 rdzenie | [AMD Ryzen 5 7640U](https://techpowerup.com/cpu-specs/ryzen-5-7640u.c3205), 6 rdzeni, 12 wątków |
| Moc procesora | 6 W | 15 W |
| Grafika | Zintegrowana Intel | Radeon 760M |
| Chłodzenie | Pasywny radiator | Półpasywne: radiator i wentylator 60 x 10 mm, który stoi przy małym obciążeniu |
| RAM | 1x 4 GB DDR4-3200 SODIMM, do 16 GB | 2x 8 GB DDR5-5600 SODIMM |
| Dysk NVMe | 128 GB, wymienny po odkręceniu radiatora | 512 GB, wymienny |
| Domyślny system | Fedora 45, Plasma Bigscreen | Fedora 45, Plasma Bigscreen i Plasma Desktop |
| Windows 11 | Tak, na minimum RAM. Zalecane 8 GB RAM | Tak |

Obie kasety to płaskie nakładki 120 x 110 mm (bez uszu i zaczepu), obie grubości ok. 29 mm. Wcześniej miały 160 x 120 mm, więc zajmują ok. 31% mniej miejsca. Trzymają je dwie śruby M3 i pasują do tego samego złącza. Porty, tuner, skaler HDMI, Wi-Fi i Bluetooth są na stałej płytce w telewizorze, więc są wspólne.

## Budowa nakładki

Nakładka nie ma metalowego pudełka. Składa się z plastikowej tacy, płyty głównej i aluminiowego radiatora. Kaseta 2 ma na wierzchu osłonę z otworami w plaster miodu.

|  | Kaseta 1 | Kaseta 2 |
| --- | --- | --- |
| Pokrywa | Aluminiowy radiator, oddaje ciepło wprost do pokoju | Aluminiowa osłona w plaster miodu na 4 śrubach, pod nią radiator i wentylator |
| Masa z płytą, RAM i SSD | ok. 0,28 kg (było 0,36 kg) | ok. 0,37 kg (było 0,34 kg) |

- **Mocowanie:** śruby zamiast kleju. Ciepło osłabia klej, a RAM, SSD i cała płyta mają pozostać wymienne.
- **Zakłócenia:** metalowe pudełko było też ekranem. Radiator kasety 1 oraz radiator i osłonę kasety 2 trzeba połączyć z masą płyty. Rozstrzygnie to pomiar EMC.
- **Dotyk:** radiator jest na wierzchu. Zgrubny szacunek to ok. 51 °C na jego powierzchni w 55" i 65" oraz ok. 55 °C w 34", gdzie stalowa płyta zasłania część radiatora. Założenia: 9 W, 25 °C w pokoju, 12 malowanych lub anodowanych żeber. Trzeba to zmierzyć.

**Blokada:** złącze ma kształt PCIe x8, ale inne napięcia, więc kasety nie wolno wkładać do zwykłego komputera. Płyta główna ma dlatego dwa wypusty 16 mm obok złotej krawędzi, dłuższe od niej o 13 mm. W telewizorze mijają gniazdo bokiem, a w komputerze powinny oprzeć się o płytę, zanim styki dojdą do gniazda. [Gniazdo PCIe TE](https://www.farnell.com/cad/2876352.pdf) ma na rysunku najwyżej 11,25 mm. Blokada nie działa na przedłużaczach PCIe, trzeba też sprawdzić ją na prawdziwej płycie.

## Naprawa

Zasada projektu: wszystko ma być prosto naprawialne. Tył ma kształt odwróconego T i osobną pokrywę, której zdjęcie odsłania całą elektronikę bez ruszania ekranu.

| Co wymienić | Co zdjąć po kolei |
| --- | --- |
| SSD kasety 1 | Kaseta (2 śruby M3), potem jej radiator (4 śruby M2,5 od spodu) |
| Cała kaseta | 2 śruby M3, potem wysunąć w bok. Noga zostaje |
| Zasilacz, głośnik | Noga (w 34" po [zablokowaniu sprężyn](naprawa.md#prace-pod-pokrywą)) lub uchwyt ścienny, kaseta, pokrywa |
| Płytka z portami | Jak wyżej i panel portów, 2 śruby M3. W 34" także stalowy uchwyt VESA |

- **Śruby:** kaseta, pokrywa i panel portów mają takie same śruby M3 x 10. Pokrywa ma ich 12 w 34" i 15 w 55" i 65". Siedzą w ciągłej krawędzi 12 x 5 mm dookoła pokrywy, bez uszek i języczków, które mogłyby pękać.
- **230 V:** gniazdo jest we wnęce z tyłu dolnej belki, obrócone o 5 stopni do tyłu. Podpis „230 V” jest obok, na płaskim tyle. Próg pod wnęką zasłania wtyczkę od spodu. Prosta wtyczka C13 o długości do 7 cm z odgiętką ma się mieścić w obrysie obudowy, a przewód schodzi w dół przez wycięcie w progu. W 55" i 65" plastikowy tył gniazda jest ok. 6 mm od stalowej listwy, więc styki 230 V trzeba tam osłonić izolacją. Zasilacz leży tuż obok: w 55" i 65" pod dolną stalową listwą VESA, w 34" zaraz pod stalową płytą. Przed zdjęciem pokrywy trzeba wyjąć wtyczkę, a zasilacz wymienia się w całości, bez otwierania. Zabezpieczenie części 230 V musi sprawdzić osoba z uprawnieniami.
- **Wspólne części:** płytka z portami, zasilacz czuwania, gniazdo 230 V i głośniki są identyczne w 34", 55" i 65". Główne zasilacze są dwa: 24 V 350 W w 34" i 24 V 500 W w 55" i 65". Modele 55" i 65" mają też taką samą pokrywę i stalowe listwy.
- **Do ustalenia:** gwinty w plastiku powinny dostać metalowe wkładki, żeby zniosły wiele odkręceń.

## Noga w wersji 34"

Model 34" ma nogę z regulacją wysokości i odchyłu. Wersje 55" i 65" mają dwie stałe nóżki. Liczby są szacunkami z [modelu 3D](../model-3d/pc-tv-34.step), dla jednej kasety.

![Tył modelu 34 cali w trzech ustawieniach: ekran najniżej, najwyżej i odchylony do tyłu](../obrazy/noga-34.png)

|  | Wartość |
| --- | --- |
| Wysokość | 120 mm zakresu, po 60 mm w górę i w dół |
| Odchył | 15° do tyłu, 3° do przodu |
| Masa telewizora z nogą | ok. 16,5 kg |
| Podstawa | stal, 320 x 242 x 8 mm |
| Siła u góry, która przewraca do tyłu | ok. 27 N, w najwyższej pozycji i przy odchyle 15° |

- **Budowa:** słupek teleskopowy ze ślizgami z tworzywa. W środku sprężyna gazowa niesie ekran, a sprężyna skrętna i podkładki cierne trzymają odchył. Z boku jest pokrętło blokady wysokości.
- **Zdejmowanie ekranu:** najpierw dokręcić pokrętło i włożyć kołek 4 mm w przegub, bo obie sprężyny są napięte.
- **Przewody:** potrzebują ok. 12 cm zapasu na zmianę wysokości. Nie prowadź ich między słupkiem a ekranem. Przewodów nie ma w modelu, więc ich ułożenie trzeba sprawdzić.
- **Ściana:** po odkręceniu czterech śrub M4 zostają gwinty VESA 100 x 100 na uchwyt.
- **Do sprawdzenia:** siła sprężyn, zaczepy sprężyny skrętnej i stabilność. Powinien to ocenić konstruktor.

## Rozmiary i proporcje ekranu

Wersja 34" ma proporcje 21:9, a 55" i 65" mają 16:9.

| Przekątna | Proporcje | Obraz, ok. | Proponowana rozdzielczość |
| --- | --- | --- | --- |
| 34" | 21:9 | 80 x 33 cm | 3440 x 1440 |
| 55" | 16:9 | 122 x 68 cm | 3840 x 2160 |
| 65" | 16:9 | 144 x 81 cm | 3840 x 2160 |

Na wersji 34" zwykły program TV 16:9 ma czarne pasy po bokach i wielkość ok. 27". Filmy kinowe i praca w kilku oknach wykorzystują całą szerokość. Płaskie matryce tego typu z MiniLED istnieją, np. w monitorze [AOC AG344UXM](https://www.pcgamer.com/aoc-unveils-a-flat-ultrawide-34-inch-mini-led-gaming-monitor).

## Porty na stałej płytce

Porty są z boku telewizora i służą obu kasetom. Wszystkie opisy biegną pionowo i stoją po tej samej stronie gniazda, od tyłu telewizora. Przy portach USB na dane jest prędkość, tak jak w [MSIG nanoPC](https://github.com/MSIG10/MSIG-nanoPC), a wejścia DisplayPort mają numery. Pozostałe podpisy to LAN, ANT, OPTICAL oraz AUX z dopiskami IN i OUT. Wszystkie wtyczki mieszczą się naraz przy założonych rozmiarach: HDMI 21 x 12 mm, DisplayPort 21 x 11 mm z zatrzaskiem, USB-C 12,4 x 6,5 mm, antenowa 15 mm średnicy, także kątowa skierowana do tyłu. Grubsze przejściówki mogą zasłonić sąsiedni port.

**Przyciski ręcznego sterowania** są z tyłu w prawym dolnym rogu, patrząc na ekran od przodu. Od góry: głośniej, ciszej, wybór źródła i niżej, w większym odstępie, power. Patrzą w bok, więc prawa ręka ma trafiać na nie po sięgnięciu za krawędź. To ten sam moduł we wszystkich rozmiarach, połączony z płytką cienkim przewodem. W 34" siedzi w pokrywie serwisowej, a w 55" i 65" w małej obudowie na dwóch śrubach M3.

**Port eGPU** jest na kasecie 2, na dole jej wolnego końca. Telewizor nie ma już osobnego portu USB4.

![Port 40G eGPU na dole kasety 2, stacja równa z kasetą, cztery przyciski i nowe opisy portów](../obrazy/egpu-i-przyciski.png)

*Obraz z modelu 3D. Rozmiary wtyczek to założenia.*

| Port | Liczba | Uwagi |
| --- | --- | --- |
| HDMI, wejście | 2 | Mają działać bez kasety. Dolne ma eARC do soundbara, podpis „HDMI 1 eARC”, górne „HDMI 2” |
| USB-C z obrazem, wejście, podpis „DP 2” | 1 | Ma działać bez kasety |
| DisplayPort 1.4, wejście, podpis „DP 1” | 1 | Dla mocnego zewnętrznego PC, bez przejściówki. Ma działać bez kasety. Odświeżanie zależy od matrycy i skalera |
| USB-A, podpis „5G” | 1 | Starsze pendrive’y i klawiatury |
| USB4 do zewnętrznej karty graficznej, podpis „40G eGPU”, na kasecie 2 | 1 | Ma działać tak samo w telewizorze i w stacji mini PC. Kaseta 1 nie ma tego portu. Obraz z karty wraca osobnym przewodem do DP, HDMI albo USB-C DP |
| USB-C na dane, podpis „5G” | 2 | Pendrive, dysk, klawiatura, instalacja systemu |
| Ethernet | 1 |  |
| Antena | 1 | DVB-T2 |
| Jack 3,5 mm, wyjście | 1 | Słuchawki lub głośniki, zielony |
| Jack 3,5 mm, wejście | 1 | Dźwięk z innego urządzenia, niebieski |
| Audio optyczne (Toslink), wyjście | 1 | Starsze soundbary i amplitunery: stereo PCM i Dolby Digital 5.1 |

Wyjście optyczne [nie przenosi Dolby Digital Plus (E-AC-3)](https://cinemaconfig.com/reference/toslink-optical). Dźwięk przestrzenny z telewizji naziemnej trzeba dla niego przekodować na Dolby Digital albo stereo. HDMI eARC przenosi ten format bez zmian, więc jest lepszym wyborem dla nowych soundbarów.

## Kaseta 1: telewizor

Intel N100 wystarcza do telewizji, HDMI i filmów, a pobiera mniej niż nowszy N150. W [porównaniu Notebookcheck](https://www.notebookcheck.net/Processor-N150-vs-N100_18713_14932.247596.0.html) całe komputery z N100 pobierały w spoczynku średnio 7,3 W, a z N150 10,2 W. Wydajność obu jest prawie taka sama.

- **HDMI:** obraz obsługuje skaler na stałej płytce, więc procesor może wtedy spać. Ta funkcja ma działać nawet bez kasety.
- **TV z anteny:** Polska nadaje w [DVB-T2 z kodekiem HEVC](https://www.gov.pl/web/dvbt2/co-to-jest-dvb-t2). Tuner odbiera sygnał, a obraz dekoduje układ graficzny procesora.
- **Dźwięk TV:** [przepisy wymagają E-AC-3](https://api.sejm.gov.pl/eli/acts/DU/2019/2125/text.html), więc program TV musi go dekodować.
- **Filmy z USB:** N100 dekoduje sprzętowo popularne formaty, także AV1.
- **Temperatura:** szacunek to ok. 90 °C na procesorze przy 9 W ciepła z całej kasety i ok. 104 °C przy 12 W. Limit układu to 105 °C, więc moc kasety trzeba ograniczyć do ok. 9 W. Nie ma jeszcze pomiaru ani symulacji.

Dysk 128 GB mieści Fedorę z zapasem ponad zalecane 40 GB i ma dwa razy więcej niż minimum Windows 11. Filmy zostają na USB. RAM jest jednym z droższych elementów: [ceny pamięci mocno wzrosły w 2026 r.](https://raspberry.tips/en/raspberrypi-tutorials/mini-pc-comparison-n100-n150-n350), dlatego 4 GB trzyma koszt w dół.

Wymiana dysku na większy:

1. Wyłącz telewizor, wyjmij wtyczkę z gniazdka i poczekaj, aż radiator ostygnie. Odkręć 2 śruby M3 i wysuń kasetę w bok.
2. Odwróć kasetę, odkręć cztery śruby M2,5 od spodu i zdejmij radiator.
3. Wymień dysk M.2 NVMe. Na procesor połóż nową podkładkę termiczną zamiast starej.
4. Przykręć radiator, wsuń kasetę i zainstaluj system z USB.

Zalecenie 40 GB pochodzi ze [strony Fedora KDE](https://fedoraproject.org/kde/download/). Dysk 128 GB w zwykłym formacie 2280 kosztuje [ok. 146 zł](https://www.morele.net/kategoria/dyski-ssd-518/,,,,,,,,0,,,,15254O893729,15252O!1149/1/). Nowego NVMe 64 GB nie było w sprawdzonych sklepach, dlatego większy dysk zastąpił wcześniejsze 64 GB.

## Kaseta 2: lekkie granie i praca

Ryzen 5 7640U ma mocniejszą grafikę niż nowszy Ryzen AI 5 340: [12,5 do 8,7 punktu w zestawieniu Technical City](https://technical.city/en/cpu/Ryzen-5-7640U-vs-Ryzen-AI-5-340), przy niższej mocy nominalnej (15 W zamiast 28 W).

- **Gry:** w 1080p na niskich ustawieniach [Notebookcheck](https://www.notebookcheck.net/AMD-Radeon-760M-GPU-Benchmarks-and-Specs.680920.0.html) podaje dla Radeona 760M ok. 63–73 kl./s w Civilization 7 i 53 kl./s w F1 25. Najcięższe nowe gry mają poniżej 20 kl./s. To wyniki innych laptopów, więc przy 15 W może być wolniej.
- **Pamięć:** dwa moduły są potrzebne, bo zintegrowana grafika korzysta z dwóch kanałów RAM.
- **Praca:** Plasma Desktop i Plasma Bigscreen są w tym samym systemie. Pakiet Plasma Bigscreen ma polecenie [plasma-bigscreen-swap-session](https://github.com/KDE/plasma-bigscreen/blob/master/bin/plasma-bigscreen-swap-session), które według kodu przełącza nakładki bez wylogowania. Trzeba je sprawdzić i połączyć z przyciskiem „TV / DESKTOP”.

### Chłodzenie półpasywne

Przy małym obciążeniu ciepło oddaje sam radiator, a wentylator stoi. Rusza dopiero, gdy radiator osiągnie ok. 55 °C, i wyłącza się przy ok. 48 °C. Progi to propozycja. Pomysł na otwory w plaster miodu i cichą pracę pochodzi z projektu [MSIG nanoPC](https://github.com/MSIG10/MSIG-nanoPC).

| Ciepło z kasety | Radiator w 55" i 65" | Radiator w 34" | Wentylator |
| --- | --- | --- | --- |
| 5 W | 46–51 °C | 52–57 °C | Stoi, w 34" może ruszać |
| 7 W | 53–59 °C | 61–67 °C | Może ruszać, w 34" pracuje |
| 22 W (procesor 15 W) | 46–52 °C | Nie policzono | Pracuje, procesor ok. 66–73 °C |
| 32 W (procesor 25 W) | Nie policzono | Nie policzono | Pracuje, procesor ok. 89–93 °C |

- **Skąd liczby:** to ręczne szacunki przy 25 °C w pokoju. Wartości bez nawiewu policzono dla stojącego wentylatora. Trzeba je zmierzyć.
- **Wersja 34":** stalowa płyta zasłania większość kasety, dlatego wentylator włączy się tam wcześniej.
- **Limit procesora:** najlepiej 15–20 W ciągłej mocy.
- **Czyszczenie:** osłona schodzi po odkręceniu 4 śrub M2,5, bez wyjmowania płyty. Najpierw wyłącz telewizor i wyjmij wtyczkę.
- **Płyta główna:** oba moduły RAM leżą obok siebie, a nie jeden na drugim. Jest ciasno, więc układ musi potwierdzić elektronik.
- **Sterowanie:** układ wentylatora musi pozwalać na całkowite zatrzymanie. Nie wybrano jeszcze konkretnego modelu.

## Instalacja systemu z USB

Obie kasety mają zwykłe UEFI, więc system instaluje się z pendrive’a tak jak na komputerze.

1. Włóż pendrive z instalatorem do dowolnego portu z podpisem „5G” i podłącz klawiaturę USB.
2. Przytrzymaj przycisk „Źródło” z tyłu telewizora, w prawym dolnym rogu, i włącz go. To propozycja skrótu do menu startowego.
3. Wybierz pendrive i zainstaluj system na dysku NVMe w kasecie.

| Wymaganie [Windows 11](https://learn.microsoft.com/en-us/windows/whats-new/windows-11-requirements) | Kaseta 1 | Kaseta 2 |
| --- | --- | --- |
| Procesor z listy Microsoftu | [N100](https://learn.microsoft.com/en-us/windows-hardware/design/minimum/supported/windows-11-25h2-supported-intel-processors) | [Ryzen 7000](https://techdows.com/windows-11-26h2-supported-cpu-list.html) |
| RAM od 4 GB | 4 GB, czyli samo minimum | 16 GB |
| Dysk od 64 GB | 128 GB | 512 GB |
| TPM 2.0, UEFI, Secure Boot | Do włączenia w UEFI płyty | Do włączenia w UEFI płyty |

Intel N150 nie jest wymieniony na tej liście Microsoftu, co jest drugim powodem wyboru N100.

- **Fedora:** [Plasma Bigscreen jest w pakietach Fedory 45](https://packages.fedoraproject.org/pkgs/plasma-bigscreen/plasma-bigscreen/index.html). Kodeki HEVC trzeba doinstalować, np. z [RPM Fusion](https://discussion.fedoraproject.org/t/how-do-i-enable-h265-hevc-playback-in-fedora-43-or-44-2026/147870). Bez nich TV z anteny nie pokaże obrazu.
- **Windows 11:** nie ma Plasma Bigscreen, więc obsługa pilotem będzie gorsza. Potrzebna jest też licencja i sterownik tunera dla Windows.
- **Wspólna płytka:** pilot i przyciski mają zgłaszać się jako zwykła klawiatura USB, więc działają w obu systemach. Tuner jest na USB, a Wi-Fi i Ethernet na PCIe. Potrzebują sterowników dostępnych w Linuksie i Windows 11.

### Android TV na kasecie 1

Android TV może być systemem dodatkowym, a Fedora z Plasma Bigscreen zostaje domyślna. Nie sprawdzono tego na Intel N100.

| Sposób | Co to jest | Ograniczenia |
| --- | --- | --- |
| Android TV wewnątrz Fedory (zalecany) | [Waydroid-ATV](https://github.com/supechicken/waydroid-androidtv-builds), Android TV 13 dla x86-64, z aplikacjami Google lub bez | Widevine L3. Jedna osoba z [podobnym zestawem na Fedorze 45](https://forum.level1techs.com/t/my-journey-to-make-my-own-custom-androidtv-experience-from-a-mini-pc-using-fedora-45/261151) miała kłopoty z YouTube |
| Android TV zamiast Fedory | [LineageOS TV x86](https://sourceforge.net/projects/lineageos-tv-x86/), nieoficjalny, wersja 21 z 31 marca 2026 | Różne wyniki u użytkowników. Tuner i przycisk TV / DESKTOP trzeba by dopisać |
| Oficjalny Google TV | System z certyfikatem Google | Wymaga współpracy producenta z Google. Obrazu do samodzielnej instalacji na x86 nie znaleziono |

- **Filmy z serwisów:** zabezpieczenie Widevine L3 [ogranicza obraz poniżej HD](https://www.androidauthority.com/widevine-explained-821935/), np. w Netflixie.
- **Aplikacje Google:** na urządzeniu bez certyfikatu [nie są licencjonowane](https://support.google.com/googleplay/answer/7165974), więc nie można go sprzedawać jako Google TV.
- **Najprostszy sposób na pełną jakość:** certyfikowana przystawka Google TV w porcie HDMI.
- **HDMI, DP i głośność:** obsługuje je stała płytka, więc mają działać z każdym systemem.

## Ryzyka i otwarte decyzje

- **Dostępność N100:** układ jest z 2023 r. i Intel nie podaje dla niego wersji do urządzeń wbudowanych. Przed produkcją trzeba potwierdzić dostawy.
- **Tuner:** konkretny model nie jest wybrany. Musi mieć DVB-T2 oraz sterowniki dla Linuksa i Windows 11.
- **Licencje kodeków:** przy sprzedaży telewizora z HEVC trzeba sprawdzić opłaty licencyjne.
- **Płyty główne:** obie są własnym projektem. Jest już [koncepcja połączeń i układ styków](schemat-polaczen.md), ale nie ma pełnego schematu elektrycznego ani oprogramowania UEFI. Na płycie kasety 2 trzeba też doprowadzić USB4 procesora do [portu eGPU](schemat-polaczen.md#zewnętrzna-karta-graficzna-egpu). Sygnał nie jest zasymulowany ani zmierzony.
