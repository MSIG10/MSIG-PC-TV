# Schemat połączeń

Stan na 1 stycznia 2027.

> ⚠️ To koncept bez prototypu. Przed zamówieniem płytek elektronik musi przygotować pełny schemat elektryczny.

Kaseta jest samym komputerem. Wszystkie porty, skaler obrazu, dźwięk i zasilanie są na stałej płytce w telewizorze, a łączy je jedno złącze krawędziowe z 98 stykami.

## Schemat blokowy

```mermaid
flowchart LR
  subgraph K["Kaseta (wymienna)"]
    CPU["Procesor N100 lub 7640U<br/>RAM, SSD, UEFI, TPM"]
    ID["Pamięć ID: typ kasety"]
  end
  Z{{"Złącze krawędziowe<br/>98 styków"}}
  subgraph P["Stała płytka w telewizorze"]
    U4["Kontroler USB4"]
    SW["Przełącznik DisplayPort"]
    SK["Skaler obrazu"]
    AU["Dźwięk"]
    HUB["Huby USB"]
    NET["Ethernet i Wi-Fi"]
    MCU["Sterownik, działa też w czuwaniu"]
  end
  CPU --- Z
  ID --- Z
  Z -- "DisplayPort albo USB4" --- U4
  U4 -- "obraz" --> SW --> SK
  U4 --- EG["Port USB4 eGPU"]
  Z -- "USB 3.2 i 2.0" --- HUB
  Z -- "2x PCIe x1" --- NET
  Z -- "sygnały" --- MCU
  HDMI["2x HDMI, jedno z eARC"] --- SK
  DP["DisplayPort"] --> SK
  UDP["USB-C DP"] --> SW
  SK --> EK["Ekran MiniLED"]
  SK --> AU
  AU --- GL["Głośniki, 2x jack 3,5 mm, wyjście optyczne"]
  HUB --- UB["1x USB-C, 1x USB-A, tuner, Bluetooth"]
  NET --- LAN["Gniazdo Ethernet, antena Wi-Fi"]
  MCU --- PI["Pilot, przyciski, włącznik, ambient light"]
```

HDMI, DP i USB-C DP nie przechodzą przez kasetę, dlatego mają działać bez niej.

- **Obraz:** skaler wybiera HDMI, DisplayPort, USB-C DP albo kasetę i wysyła obraz na ekran. Gniazdo DisplayPort idzie prosto do skalera. USB-C DP i kaseta dzielą drugie wejście DisplayPort skalera przez przełącznik.
- **Port USB4 eGPU:** działa z kasetą, która ma USB4, np. z kasetą 2. Kontroler na stałej płytce dzieli wtedy sygnał z kasety na obraz dla skalera i na port dla zewnętrznej karty graficznej.
- **Dźwięk:** idzie razem z obrazem do skalera, a z niego do głośników, jacka, wyjścia optycznego i soundbara na HDMI eARC.
- **Pilot:** łączy się ze sterownikiem na stałej płytce, a nie z komputerem. Dzięki temu może włączyć telewizor z czuwania. Komputer widzi go jako klawiaturę i mysz USB, także w UEFI.

## Co przechodzi przez złącze

Złącze ma [98 styków, tak jak PCIe x8](https://www.mouser.com/datasheet/3/85/1/pcie.pdf). Układ sygnałów jest własny, więc kaseta nie pasuje elektrycznie do zwykłego komputera.

| Grupa | Styki | Do czego służy |
| --- | --- | --- |
| 24 V | 6 | Zasilanie kasety |
| 5 V w czuwaniu | 2 | Odczyt typu kasety i budzenie |
| Masa | 33 | Powrót prądu i ekran między sygnałami |
| DisplayPort | 11 | Obraz i dźwięk do skalera albo USB4 dla eGPU |
| USB 3.2 Gen 1 | 4 | Porty USB, 5 Gb/s |
| USB 2.0 | 4 | Jedna para dla portów, druga dla tunera, sterownika i Bluetooth |
| PCIe | 16 | Jedna linia dla Ethernetu, druga dla Wi-Fi |
| Sterowanie | 13 | Wykrycie kasety, włączanie, uśpienie, menu startowe, tryb USB4, serwis |
| Puste obok 24 V | 4 | Odstęp od innych styków |
| Rezerwa | 5 | Na przyszłe kasety |

Obraz w 10 bitach mieści się w DisplayPort HBR2, który [przenosi 17,28 Gb/s](https://en.wikipedia.org/wiki/DP_1.4). Dla 4K 60 Hz potrzeba 15,68 Gb/s. Dla 3440 x 1440 i 100 Hz szacunek to ok. 16 Gb/s. Ten sam układ ma więc wystarczyć dla 34", 55" i 65" przy 60 Hz w 4K.

**Gniazdo DisplayPort dla zewnętrznego PC:** DisplayPort 1.4 [przenosi 25,92 Gb/s](https://en.wikipedia.org/wiki/DP_1.4). Szacunkowo bez kompresji wystarcza to na 3440 x 1440 do 157 Hz w 10 bitach i 4K do 97 Hz w 10 bitach albo 120 Hz w 8 bitach. Wyższe wartości wymagają kompresji DSC w skalerze. Faktyczne odświeżanie zależy od matrycy, a jej jeszcze nie wybrano. Kandydatem na przełącznik jest [TI HD3SS214](https://www.ti.com/product/HD3SS214).

## Zewnętrzna karta graficzna (eGPU)

![Panel portów telewizora i dok eGPU. Dane idą przewodem USB-C z portu USB4 eGPU do doku, a obraz wraca przewodem DisplayPort](../obrazy/port-egpu-tv.png)

Dok eGPU podłącza się dwoma przewodami. Obraz wraca osobnym przewodem, więc gotowe klatki nie zajmują łącza USB4.

1. Port „USB4 eGPU” w telewizorze łączy się z dokiem przewodem USB-C 40 Gb/s. Tędy idą dane.
2. Wyjście karty w doku łączy się z wejściem DisplayPort, HDMI albo USB-C DP w telewizorze. Tędy wraca obraz.

Ma do tego pasować skrzynka eGPU z projektu [MSIG PC-PHONE 01 7"](https://github.com/MSIG10/MSIG-PC-PHONE-01-7). Ma własny zasilacz, więc telewizor jej nie zasila.

| Kaseta | Port „USB4 eGPU” |
| --- | --- |
| Kaseta 1, Intel N100 | Nieaktywny, bo procesor nie ma USB4 |
| Kaseta 2, Ryzen 5 7640U | Dane do eGPU, do 40 Gb/s |
| Bez kasety | Nie działa |

- **Tryb USB4:** sterownik odczytuje z pamięci kasety, czy obsługuje USB4, i przed podaniem 24 V zwiera styk B42 USB4\_EN# do masy. Kaseta wysyła wtedy USB4 na czterech parach DisplayPort. Opis jest w [standardzie kasety](../standard-kasety/README.md).
- **Kontroler:** kandydatem jest [Intel JHL8440](https://www.intel.com/content/www/us/en/products/sku/189982/intel-jhl8440-thunderbolt-4-controller/specifications.html), 10,7 x 10,7 mm. Dzieli sygnał z kasety na obraz dla skalera i port eGPU.
- **Gdy USB4 nie ruszy:** po 60 s kaseta ma uruchomić się ponownie w zwykłym trybie DisplayPort.

Nikt jeszcze nie zbudował ani nie zmierzył tego połączenia.

## Zasilanie

```mermaid
flowchart LR
  G["Gniazdo 230 V"] --> CZ["Zasilacz czuwania 5 V"]
  G --> PR["Przekaźnik"] --> ZA["Zasilacz 24 V<br/>350 W lub 500 W"]
  CZ --> MCU["Sterownik<br/>sprawdza typ kasety"]
  MCU -. "włącza" .-> PR
  ZA --> EK["Ekran MiniLED"]
  ZA --> PW["Przetwornice 12 V, 5 V i 3,3 V"] --> PL["Stała płytka: porty, dźwięk, LED"]
  ZA --> WK["Wyłącznik kasety z limitem prądu"] --> KA["Kaseta, do 45 W"]
  MCU -. "zezwala na 24 V" .-> WK
```

Są dwa gotowe zasilacze 24 V bez wentylatora: 350 W w 34" i 500 W w 55" i 65". W 34" przy pełnym poborze 217 W zasilacz będzie obciążony w ok. 62%, a w 65" przy szacowanych 360 W w ok. 72%, więc zostaje zapas na wyższą temperaturę w obudowie. Wszystkie wartości to założenia projektowe, a nie pomiary.

Karta tego zasilacza nie podaje osobnego wyjścia 5 V na czuwanie. Dlatego sterownik dostaje mały, osobny zasilacz 5 V, a główny zasilacz włącza przez przekaźnik. Tak łatwiej zmieścić się w limicie poboru w czuwaniu. W modelu 3D jest tylko miejsce na ten moduł, bez dobranych części.

| Odbiornik, maksimum | Z kasetą 1 | Z kasetą 2 |
| --- | --- | --- |
| Ekran MiniLED | 100 W | 100 W |
| Kaseta | 15 W | 45 W |
| Porty USB | 35 W | 35 W |
| Dźwięk | 15 W | 15 W |
| Ambient light | 12 W | 12 W |
| Stała płytka | 10 W | 10 W |
| **Razem** | **187 W** | **217 W** |

- **Ekran:** podobna matryca w monitorze AOC pobiera [typowo 142 W](https://aoc.com/uk/gaming/products/monitors/ag344uxm/specification) razem z elektroniką. Limit 100 W oznacza więc niższą jasność maksymalną niż w tym monitorze.
- **Kaseta 1:** 15 W to krótki szczyt. Chłodzenie pasywne pozwala na ok. 9 W w pracy ciągłej.
- **Styki:** 45 W przy 24 V to ok. 1,9 A, czyli 0,3 A na styk. Przykładowe złącze tego typu dopuszcza [1,1 A na styk zasilania i 200 cykli wpinania](https://www.farnell.com/datasheets/2913804.pdf).

## Włączanie i wymiana kasety

Puste gniazdo ma być bez napięcia 24 V. Sterownik podaje je dopiero po rozpoznaniu kasety.

**Włączanie telewizora**

1. W czuwaniu działa tylko sterownik na 5 V. Czeka na pilota albo włącznik, a potem włącza przekaźnikiem główny zasilacz.
2. Sprawdza oba styki wykrywania, na dwóch końcach złącza. Dzięki temu krzywo wsunięta kaseta nie dostanie zasilania.
3. Odczytuje z pamięci kasety jej typ i limit mocy: 15 W albo 45 W.
4. Włącza 24 V przez wyłącznik elektroniczny z tym limitem.
5. Kaseta zgłasza gotowość, a skaler przełącza obraz na komputer.

Jeśli któryś krok się nie uda, 24 V się wyłącza. HDMI, DisplayPort i USB-C DP mają działać dalej.

**Wymiana kasety**

1. Wyłącz telewizor i poczekaj, aż system się zamknie.
2. Odłącz telewizor od gniazdka 230 V.
3. Odkręć dwie śruby i wysuń kasetę.

Styki wykrywania są krótsze od pozostałych, więc rozłączają się pierwsze. Wtedy wyłącznik odcina 24 V, nawet gdy ktoś wysunie kasetę podczas pracy. Niezapisane dane mogą jednak przepaść.

**Pobór w czuwaniu:** przepisy UE dopuszczają [0,5 W, a w czuwaniu sieciowym 2 W](https://www.legislation.gov.uk/eur/2019/2021/annex/II). Budzenie przez sieć musi więc dać się wyłączyć.

## Układ 98 styków

Styk 1 jest najbliżej krótszej części złącza. Między stykami 11 i 12 jest wycięcie. TX i RX są nazwane od strony kasety.

| Nr | Strona A | Strona B |
| --- | --- | --- |
| 1 | PRSNT1# | GND |
| 2 | GND | GND |
| 3 | GND | GND |
| 4 | puste | puste |
| 5 | 24 V | 24 V |
| 6 | 24 V | 24 V |
| 7 | 24 V | 24 V |
| 8 | puste | puste |
| 9 | GND | GND |
| 10 | 5 V czuwania | 5 V czuwania |
| 11 | GND | GND |
| 12 | GND | GND |
| 13 | DP\_L0+ | DP\_L1+ |
| 14 | DP\_L0− | DP\_L1− |
| 15 | GND | GND |
| 16 | DP\_L2+ | DP\_L3+ |
| 17 | DP\_L2− | DP\_L3− |
| 18 | GND | GND |
| 19 | DP\_AUX+ | DP\_HPD |
| 20 | DP\_AUX− | GND |
| 21 | GND | GND |
| 22 | USB3\_TX+ | USB3\_RX+ |
| 23 | USB3\_TX− | USB3\_RX− |
| 24 | GND | GND |
| 25 | USB2\_A+ | USB2\_B+ |
| 26 | USB2\_A− | USB2\_B− |
| 27 | GND | GND |
| 28 | PCIE1\_TX+ | PCIE1\_RX+ |
| 29 | PCIE1\_TX− | PCIE1\_RX− |
| 30 | GND | GND |
| 31 | PCIE1\_CLK+ | PCIE2\_TX+ |
| 32 | PCIE1\_CLK− | PCIE2\_TX− |
| 33 | GND | GND |
| 34 | PCIE2\_RX+ | PCIE2\_CLK+ |
| 35 | PCIE2\_RX− | PCIE2\_CLK− |
| 36 | GND | GND |
| 37 | PERST# | I2C\_SDA |
| 38 | WAKE# | I2C\_SCL |
| 39 | CLKREQ1# | ID\_INT# |
| 40 | CLKREQ2# | CASS\_PGOOD |
| 41 | GND | GND |
| 42 | PWR\_BTN# | USB4\_EN# |
| 43 | SLP\_S3# | rezerwa |
| 44 | SLP\_S5# | rezerwa |
| 45 | BOOT\_MENU# | rezerwa |
| 46 | UART\_TX | rezerwa |
| 47 | UART\_RX | rezerwa |
| 48 | GND | GND |
| 49 | GND | PRSNT2# |

Styk B42 (USB4\_EN#) włącza [opcjonalny tryb USB4](../standard-kasety/README.md#opcjonalny-tryb-usb4) dla eGPU. Używa go telewizor i stacja mini PC.

- **PRSNT1# i PRSNT2#:** wykrycie, że kaseta jest wsunięta do końca.
- **PCIE1:** Ethernet. **PCIE2:** moduł Wi-Fi.
- **USB2\_A:** porty z boku. **USB2\_B:** tuner, sterownik i Bluetooth.
- **BOOT\_MENU#:** przytrzymany przycisk „Źródło” otwiera menu startowe, z którego instaluje się system z USB.

## Pilot jako myszka

Pilot dostaje czujnik ruchu, więc kursor idzie za ruchem dłoni. Złącze kasety się nie zmienia, bo mysz i klawiatura idą tą samą linią USB2\_B.

| Przycisk | W trybie myszki |
| --- | --- |
| Myszka (niebieski) | Włącza i wyłącza kursor |
| OK | Lewy przycisk myszy |
| Menu | Prawy przycisk myszy |
| Kółko góra i dół | Przewijanie |
| TV / DESKTOP | Zmiana trybu, działa też bez myszki |

- **Droga sygnału:** czujnik ruchu w pilocie, Bluetooth, sterownik na stałej płytce, USB, komputer.
- **Czujnik:** kandydatem jest [BNO086](https://www.mouser.in/new/ceva/ceva-bno085-bno086-imus/), 3,8 x 5,2 x 1,1 mm. Ma działać tylko przy włączonej myszce, żeby oszczędzać baterię.
- **TV / DESKTOP:** przycisk wysyła skrót klawiszowy. Program w Fedorze ma po nim otworzyć drugą nakładkę. Podstawą może być gotowe polecenie `plasma-bigscreen-swap-session` ([tani test](tani-test.md)), ale połączenie z pilotem trzeba dopiero napisać. W kasecie 1 jest tylko Plasma Bigscreen, więc przycisk otworzy ekran główny.
- **Telefon:** [KDE Connect](https://www.ghacks.net/2025/07/31/how-to-use-your-phone-as-a-mouse-with-kde-connect/) zamienia ekran telefonu w touchpad, gdy telefon i telewizor są w tej samej sieci Wi-Fi. Nie wymaga żadnych zmian w sprzęcie.

## Decyzje i otwarte sprawy

To projekt koncepcyjny. Przed zamówieniem płytek elektronik musi narysować pełny schemat, dobrać układy i sprawdzić sygnały.

- **Ładowanie laptopa przez USB-C „DP”:** zdecydowane, że go nie będzie. Port służy tylko do obrazu.
- **Zasilacz:** kandydatem w 34" jest [Mean Well UHP-350-24](https://www.simpex.ch/wp-content/uploads/2024/01/UHP-350-spec.pdf), 220 x 62 x 31 mm, a w 55" i 65" [UHP-500-24](https://docs.rs-online.com/9680/0900766b816438df.pdf), 232 x 81 x 31 mm. Oba są z tej samej serii i leżą na aluminiowej ramie, bo producent wymaga montażu na płycie aluminiowej. Podłączenie 230 V, uziemienie i temperaturę musi sprawdzić uprawniony elektronik.
- **Skaler:** musi obsłużyć 3440 x 1440, dwa HDMI, w tym jedno z eARC, dwa wejścia DisplayPort 1.4 i strefy MiniLED. Konkretny układ nie jest wybrany. Dla kandydata RTD2718Q liczba wejść nie jest publicznie potwierdzona.
- **Sygnał USB4:** przejście przez złącze kasety i ok. 10 cm płytki nie jest zasymulowane ani zmierzone. Przy 40 Gb/s każda para niesie 20 Gb/s. Najpierw potrzebna jest symulacja i płytka próbna. Obraz w UEFI w trybie USB4 też wymaga sprawdzenia.
- **Dekodowanie E-AC-3 na wyjście optyczne:** robi to komputer w kasecie, więc bez kasety optyczne przeniesie tylko format wspierany przez źródło HDMI.
- **Krótsze styki wykrywania:** trzeba je zaprojektować na krawędzi płyty kasety i sprawdzić na próbce.
