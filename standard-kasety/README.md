# Otwarty standard kasety MSIG PC-TV

Wersja robocza 0.2 z 31 grudnia 2026.

Ten standard opisuje, jak zbudować kasetę, czyli wymienny komputer, który pasuje do telewizorów MSIG PC-TV 34", 55" i 65". Ma działać też ze [stacją](../stacja-mini-pc/README.md), w której kaseta staje się mini PC. To wersja robocza 0.2: projekt jest konceptem i nie ma jeszcze prototypu.

## Stan i zasady

Wersja 0.2 nadaje się do projektowania i dyskusji, ale nie do zamawiania płytek. Żadna wartość nie została zmierzona na gotowym urządzeniu.

- **Musi:** bez tego kaseta nie jest zgodna.
- **Powinna:** zalecenie, od którego można odejść z ważnego powodu.
- **Może:** funkcja opcjonalna.

Kaseta zawiera procesor, RAM, dysk i UEFI. Porty, skaler obrazu, dźwięk, sieć, tuner i zasilacz 230 V są w telewizorze. Autor kasety pracuje więc tylko z napięciem 24 V i 5 V. Wymagania dla telewizora dotyczą też stacji mini PC, chyba że napisano inaczej.

⚠️ Złącze ma wielkość PCIe x8, ale inny układ styków. Kasety nie wolno wkładać do zwykłego komputera, a karty PCIe do telewizora. W komputerze styki 12 V trafiłyby na masę kasety. Wypusty blokady mają to utrudnić, ale nie działają w każdym gnieździe.

## Wymiary i mocowanie

Kaseta to płaska nakładka na tył telewizora. Wsuwa się ją w lewo, patrząc od tyłu, i przykręca dwiema śrubami M3.

![Obie kasety od zewnątrz: złota krawędź między dwoma wypustami blokady, po drugiej stronie zaczep z dwoma otworami na śruby](../obrazy/kasety.png)

*Widok z modelu 3D, od tyłu telewizora. Styki 1 są na dole. Modele: [kaseta 1](../model-3d/kaseta-1.step) i [kaseta 2](../model-3d/kaseta-2.step).*

X liczy się od końca złącza w głąb kasety, Y w górę od osi złącza, a Z od tylnej ściany telewizora.

| Element | Wymiar | Wymóg |
| --- | --- | --- |
| Korpus | X od 12 do 172 mm, Y ±60 mm | Musi się w nim mieścić |
| Wysokość z podkładkami | Z do 29 mm | Musi. Wnęka w modelu 34" ma 30,5 mm |
| Podkładki pod tacą | 1 mm | Powinna mieć. Zostawiają szczelinę na powietrze |
| Płyta główna | 152 x 110 mm, grubość 1,6 mm | Obrys może być mniejszy, grubość jest stała |
| Dwa wypusty blokady na płycie | Y od 34 do 50 mm po obu stronach osi, do X = −13 mm | Musi. Bez miedzi, wystają 13 mm przed złotą krawędź |
| Środek grubości płyty | Z = 6,8 mm | Musi |
| Zaczep na palce | X od 172 do 194 mm, Y ±36 mm | Musi się w nim mieścić |
| Otwory do telewizora | 2 x Ø 3,4 mm, X = 182 mm, Y = ±18 mm | Musi. Śruby M3 x 10 |
| Otwory płyty w tacy | 4 x Ø 3,2 mm, X = 21 i 163 mm, Y = ±50 mm | Powinna. Śruby M2,5 x 10 |
| Masa z płytą, RAM i dyskiem | do 0,6 kg | Powinna |

- **Naprawa:** kaseta musi dać się rozebrać śrubami, bez kleju i zatrzasków jednorazowych. RAM i dysk powinny być wymienne.
- **Izolacja:** spód musi być z materiału nieprzewodzącego. Metalowe części z wierzchu muszą być połączone z masą płyty.
- **Tworzywo:** taca powinna być trudnopalna, klasy V-0.
- **Tolerancje:** na razie ±0,2 mm dla złącza i otworów, ±0,5 mm dla reszty. To propozycja do sprawdzenia na wydruku.

### Blokada przed włożeniem do komputera

W zwykłym komputerze wypusty opierają się o płytę główną, zanim złota krawędź dojdzie do gniazda. Gniazdo PCIe ma do [11,25 mm wysokości](https://www.farnell.com/cad/2876352.pdf), a wypusty wystają 13 mm, więc zapas to 1,75 mm.

Telewizor lub inne urządzenie na kasetę musi zostawić na nie miejsce:

- **Obok gniazda:** wolne pole Y od 33 do 51 mm po obu stronach osi, co najmniej do X = −14 mm, na grubość płyty z luzem. Śruby pod wypustami muszą mieć niskie łby.
- **Gniazdo z obudową:** musi zmieścić się w Y ±33 mm.
- **Otwory w osłonie:** 4 x 56 mm na złącze i dwa po 4 x 18 mm na wypusty, ze środkami w Y = ±42 mm.

Blokada nie działa na przedłużaczach PCIe ani w gnieździe przy krawędzi płyty głównej, bo wypust nie ma się tam o co oprzeć. Nie chroni też telewizora przed zwykłą kartą PCIe.

## Złącze i układ styków

Kaseta ma złotą krawędź płyty o kształcie karty PCIe x8, a telewizor zwykłe gniazdo x8 z 98 stykami. Własny jest tylko układ sygnałów.

| Cecha krawędzi | Wartość |
| --- | --- |
| Szerokość | 51,3 mm |
| Rozstaw styków | 1 mm |
| Styki 1–11 | po jednej stronie wycięcia, odcinek 11,2 mm |
| Wycięcie | 1,9 mm |
| Styki 12–49 | po drugiej stronie wycięcia, odcinek 38,2 mm |
| Pole styku | 0,7 x 4,3 mm |
| Krótsze pola PRSNT1# i PRSNT2# | 0,7 x 3,2 mm, cofnięte o 1,1 mm od końca |
| Fazowanie brzegów wycięcia i narożników | 0,5 mm |

Wymiary pochodzą z [otwartego wzoru krawędzi x8 w bibliotece KiCad](https://gitlab.com/kicad/libraries/kicad-footprints/-/blob/master/Connector_PCBEdge.pretty/BUS_PCIexpress_x8.kicad_mod). Wzór skraca pola A1 i B48, a ten standard A1 i B49, więc pola B48 i B49 trzeba zamienić. Przed zamówieniem płytki trzeba je porównać z rysunkiem wybranego gniazda.

- **Położenie:** styki 1 są na dole. Strona A jest zwrócona do osoby patrzącej na tył telewizora, strona B do telewizora.
- **Powierzchnia:** pola powinny mieć twarde złoto.
- **Trwałość:** zależy od gniazda. [Amphenol](https://www.farnell.com/datasheets/2913804.pdf) podaje 200 wpięć, a [Molex](https://www.farnell.com/datasheets/1711386.pdf) 50. Oba podają 1,1 A na styk.

TX i RX są nazwane od strony kasety.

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

Styki „puste” nie mogą mieć złotego pola, bo oddzielają 24 V od reszty. Styki „rezerwa” muszą zostać niepodłączone po obu stronach.

## Sygnały

Najprostsza zgodna kaseta potrzebuje zasilania, pamięci ID, DisplayPort, jednej pary USB 2.0 i trzech sygnałów sterujących. Reszta jest opcjonalna.

| Sygnał | Kierunek | Wymóg | Opis |
| --- | --- | --- | --- |
| DisplayPort | kaseta → TV | Musi | 4 linie, co najmniej HBR2. Niesie obraz i dźwięk |
| USB2\_B | kaseta = host | Musi | Pilot jako klawiatura i mysz, tuner, Bluetooth |
| USB3 i USB2\_A | kaseta = host | Powinna | Porty USB telewizora, 5 Gb/s |
| PCIE1 | kaseta = host | Powinna | Ethernet, linia x1, 5 GT/s |
| PCIE2 | kaseta = host | Powinna | Wi-Fi, linia x1, 5 GT/s |
| PERST# | kaseta → TV | Musi, jeśli ma PCIe | Reset kart sieciowych |
| CLKREQ1#, CLKREQ2# | TV → kaseta | Powinna | Usypianie linii PCIe |
| WAKE# | TV → kaseta | Może | Budzenie przez sieć |
| PRSNT1#, PRSNT2# | kaseta → TV | Musi | Na płycie kasety każdy zwarty do GND |
| I2C\_SDA, I2C\_SCL | dwukierunkowe | Musi | Odczyt pamięci ID, 100 kHz |
| ID\_INT# | kaseta → TV | Może | Prośba o ponowny odczyt pamięci ID |
| CASS\_PGOOD | kaseta → TV | Musi | Stan wysoki: wszystkie napięcia kasety są poprawne |
| PWR\_BTN# | TV → kaseta | Musi | Przycisk zasilania |
| SLP\_S5# | kaseta → TV | Musi | Stan niski: system jest zamknięty |
| SLP\_S3# | kaseta → TV | Może | Stan niski: system jest uśpiony |
| BOOT\_MENU# | TV → kaseta | Powinna | Stan niski przy starcie otwiera menu startowe |
| UART\_TX, UART\_RX | nazwy od strony kasety | Może | Konsola serwisowa, 115200 b/s |
| USB4\_EN# | stacja → kaseta | Musi, jeśli kaseta ma USB4 | Stan niski przy starcie włącza tryb USB4. Używa go stacja i telewizor |

- **Poziomy:** sterowanie, I2C i UART używają 3,3 V. Sygnały z # to otwarty dren, aktywny w stanie niskim, z rezystorem podciągającym po stronie odbiornika. Rezystory I2C są w telewizorze.
- **Kondensatory szeregowe:** są po stronie nadajnika. Kaseta ma je na DisplayPort, USB3\_TX i PCIE\_TX.
- **Kaseta bez zasilania:** nie może pobierać prądu przez linie sygnałowe ani zostać uszkodzona przez napięcie na nich.
- **System:** kaseta musi startować przez UEFI i nie może blokować instalacji innego systemu z USB.

Cztery linie HBR2 [przenoszą 17,28 Gb/s](https://en.wikipedia.org/wiki/DP_1.4). Wystarcza to na 4K 60 Hz w 10 bitach, które potrzebuje 15,68 Gb/s.

## Zasilanie i kolejność włączania

Puste gniazdo jest bez napięcia. Telewizor podaje 24 V dopiero po wykryciu kasety na obu końcach złącza i odczytaniu jej typu.

| Parametr | 24 V | 5 V czuwania |
| --- | --- | --- |
| Zakres na złączu | 22,8–25,2 V | 4,75–5,25 V |
| Kiedy jest obecne | Po kroku 4 | Po kroku 1 |
| Pobór kasety | Według klasy mocy | do 100 mA, w czuwaniu do 10 mA |
| Do czego służy | Cały komputer | Pamięć ID i układ budzenia |
| Pojemność na wejściu kasety | do 470 µF | do 10 µF |

**Włączanie**

1. Telewizor widzi stan niski na PRSNT1# i PRSNT2# przez co najmniej 100 ms. Wtedy podaje 5 V z ograniczeniem prądu.
2. Odczytuje pamięć ID. Próbuje najwyżej 3 razy.
3. Sprawdza sumę kontrolną, wersję standardu i klasę mocy.
4. Podaje 24 V, zwiększając napięcie przez ok. 20 ms. Limit prądu wynika z klasy mocy.
5. Kaseta uruchamia przetwornice i ustawia CASS\_PGOOD w czasie zapisanym w pamięci ID, najwyżej 1000 ms. Komputer jeszcze nie startuje.
6. Telewizor wciska PWR\_BTN# na 200 ms. Kaseta startuje, zwalnia SLP\_S5# i wysyła obraz.

**Wyłączanie**

1. Telewizor wciska PWR\_BTN# na 200 ms, a system się zamyka.
2. Kaseta ustawia SLP\_S5# w stan niski.
3. Po 500 ms telewizor odcina 24 V. W czuwaniu zostaje tylko 5 V.

**Błędy:** telewizor musi odciąć 24 V, gdy zniknie PRSNT1#, PRSNT2# lub CASS\_PGOOD albo zadziała limit prądu. Nie ponawia próby sam, tylko czeka na włącznik lub pilota. HDMI, DisplayPort i USB-C DP mają działać dalej.

- **Wyjęcie podczas pracy:** krótsze styki PRSNT rozłączają się pierwsze. Telewizor musi odciąć 24 V w ciągu 1 ms. Zapisane dane są bezpieczne tylko po zamknięciu systemu.
- **Styki po wyjęciu:** napięcie na polach 24 V kasety musi spaść poniżej 5 V w ciągu 1 s.
- **Uśpienie:** kaseta musi znosić brak 24 V w czuwaniu. Usypianie z zawartością RAM wymaga włączonego zasilacza, więc nie spełni limitu czuwania 0,5 W. Zalecana jest hibernacja na dysk.
- **Zegar:** kaseta powinna mieć własną baterię zegara.

## Opcjonalny tryb USB4

> ⚠️ Tego trybu nikt jeszcze nie symulował ani nie mierzył. To propozycja, a nie potwierdzona funkcja.

Kaseta z USB4 ma przesyłać przez złącze sygnał dla zewnętrznej karty graficznej (eGPU). Decyduje o tym pamięć ID, a nie lista modeli, więc ta sama stacja i ten sam telewizor mają obsłużyć obecne i przyszłe kasety zgodne ze standardem.

| Kaseta | Tryb złącza | Port eGPU |
| --- | --- | --- |
| Bez USB4, np. Intel N100 | DisplayPort | Nieaktywny, reszta portów działa |
| Z USB4, np. [Ryzen 5 7640U](https://www.notebookcheck.net/AMD-Ryzen-5-PRO-7640U-Processor-Benchmarks-and-Specs.725654.0.html) | USB4 | Aktywny |

W tym rozdziale „stacja” oznacza też telewizor z portem „USB4 eGPU”. W telewizorze kontroler USB4 przekazuje obraz z kasety do skalera.

W trybie USB4 cztery pary DisplayPort zmieniają znaczenie. Pozostałe styki działają bez zmian.

| Styki | DisplayPort | USB4 | Kierunek w USB4 |
| --- | --- | --- | --- |
| A16, A17 | DP\_L2 | USB4\_TX0 | kaseta → stacja |
| B16, B17 | DP\_L3 | USB4\_RX0 | stacja → kaseta |
| B13, B14 | DP\_L1 | USB4\_TX1 | kaseta → stacja |
| A13, A14 | DP\_L0 | USB4\_RX1 | stacja → kaseta |
| A19, A20 | DP\_AUX+, DP\_AUX− | SBU1, SBU2 | dwukierunkowe |
| B19 | DP\_HPD | nieużywany |  |

Podział ma odpowiadać parom w porcie USB-C, żeby kaseta mogła użyć wyjścia USB-C procesora bez dodatkowego przełącznika. Elektronik musi to potwierdzić w dokumentacji procesora.

**Wybór trybu**

1. Stacja czyta pamięć ID przed podaniem 24 V.
2. Gdy bit funkcji 7 ma wartość 1, stacja zwiera USB4\_EN# do masy, a potem podaje 24 V. W przeciwnym razie zostawia styk wolny.
3. Kaseta odczytuje USB4\_EN# raz, zanim ustawi CASS\_PGOOD. Stan wysoki oznacza DisplayPort.
4. Jeśli połączenie USB4 nie powstanie w ciągu 60 s od startu, stacja wyłącza kasetę i uruchamia ją w trybie DisplayPort.

- **Bez zmiany w czasie pracy:** nowy tryb wymaga ponownego włączenia kasety. Samo eGPU można podłączyć później.
- **Obraz ze stacji:** w trybie USB4 sygnał dla zwykłych wyjść DisplayPort i HDMI idzie wewnątrz USB4. Stacja musi go wydzielić swoim kontrolerem, np. [Intel JHL8440](https://www.intel.com/content/www/us/en/products/sku/189982/intel-jhl8440-thunderbolt-4-controller/specifications.html).
- **Ustawienia UEFI:** obraz może pojawić się dopiero po starcie systemu. Stacja powinna więc uruchamiać DisplayPort, gdy użytkownik przytrzyma przycisk menu startowego.
- **Zasilanie:** eGPU ma własny zasilacz. Port eGPU nie może pobierać prądu z 24 V kasety.
- **Port nieaktywny:** stacja nie podaje na nim napięcia.
- **USB4\_EN#:** rezystor podciągający do 3,3 V jest w kasecie. Kaseta bez USB4 zostawia styk niepodłączony.

## Limity mocy i ciepła

Są dwie klasy: 15 W i 45 W. Klasa oznacza najwyższy pobór z 24 V, także chwilowy, a ciepło kaseta musi odprowadzić sama.

|  | Klasa 1 | Klasa 2 |
| --- | --- | --- |
| Najwyższy pobór | 15 W | 45 W |
| Prąd przy 24 V | 0,63 A | 1,88 A |
| Prąd na styk | 0,10 A | 0,31 A |
| Próg odcięcia w telewizorze | 0,8 A | 2,3 A |
| Przykład | Intel N100, bez wentylatora | Ryzen 5 7640U, wentylator |

- **Moc ciągła:** autor podaje ją w pamięci ID. Zależy od chłodzenia, a nie od złącza. Dla pasywnej kasety 1 przyjęto ok. 9 W. Trzeba to potwierdzić pomiarem.
- **Limit w UEFI:** kaseta musi ograniczać moc procesora tak, żeby z RAM i dyskiem nie przekroczyć klasy.
- **Przepływ powietrza:** z dołu do góry. Wylot nie może być skierowany na telewizor. Otwory telewizora nie są częścią chłodzenia kasety.
- **Warunki obliczeń:** 25 °C w pokoju. Kaseta powinna też działać bez uszkodzenia przy 35 °C, zwalniając procesor.
- **Temperatura w dotyku:** metal do 60 °C, tworzywo do 77 °C. Zalecane jest do 48 °C.
- **Przegrzanie:** kaseta musi sama zwolnić, a potem się wyłączyć.

Te limity dotyku odpowiadają krótkiemu dotknięciu, od 1 do 10 s, a 48 °C dłuższemu niż minuta. Pochodzą z [opracowania UL z 2010 r.](https://japan.ul.com/wp-content/uploads/sites/27/2014/06/1_techbrief_touchtemp.pdf), więc trzeba je porównać z aktualną normą IEC 62368-1. Radiator kasety 1 ma według szacunku ok. 48–52 °C przy 9 W, czyli jest na granicy zalecenia albo ponad nią.

## Wykrywanie typu kasety

Kaseta ma małą pamięć EEPROM zgodną z 24C02, 256 bajtów, pod adresem I2C 0x50. Telewizor czyta z niej 128 bajtów, zanim poda 24 V.

Pamięć jest zasilana z 5 V czuwania przez stabilizator 3,3 V na płycie kasety. Po produkcji zapis powinien być zablokowany zworką. Liczby wielobajtowe mają najpierw młodszy bajt.

| Adres | Bajty | Zawartość |
| --- | --- | --- |
| 0x00 | 4 | Znacznik „MPTV” |
| 0x04 | 1 | Wersja główna standardu |
| 0x05 | 1 | Wersja poboczna standardu |
| 0x06 | 1 | Klasa mocy: 1 = 15 W, 2 = 45 W |
| 0x07 | 1 | Chłodzenie: 0 = pasywne, 1 = wentylator |
| 0x08 | 2 | Najwyższy pobór, w 0,1 W |
| 0x0A | 2 | Moc ciągła, w 0,1 W |
| 0x0C | 2 | Funkcje, po jednym bicie |
| 0x0E | 1 | Prędkość DisplayPort: 0x14 = HBR2, 0x1E = HBR3 |
| 0x0F | 1 | Liczba linii DisplayPort |
| 0x10 | 2 | Najdłuższy czas do CASS\_PGOOD, w ms |
| 0x12 | 1 | Wysokość kasety, w mm |
| 0x13 | 1 | Prędkość USB4: 0 = brak, 1 = 20 Gb/s, 2 = 40 Gb/s |
| 0x14 | 12 | Rezerwa, zera |
| 0x20 | 16 | Producent, tekst UTF-8 |
| 0x30 | 24 | Model, tekst UTF-8 |
| 0x48 | 16 | Numer seryjny, może być pusty |
| 0x58 | 38 | Rezerwa, zera |
| 0x7E | 2 | Suma CRC-16 bajtów 0x00–0x7D |
| 0x80 | 128 | Do użytku producenta, telewizor tego nie czyta |

- **Bity funkcji:** 0 DisplayPort, 1 USB3, 2 USB2\_A, 3 USB2\_B, 4 PCIE1, 5 PCIE2, 6 UART. Bit 7 to USB4. Bity 8–15 są zarezerwowane i mają wartość 0.
- **Suma kontrolna:** CRC-16/CCITT-FALSE, wielomian 0x1021, wartość początkowa 0xFFFF. Dla tekstu „123456789” wynik to 0x29B1.
- **Zła pamięć:** gdy znacznik, suma, wersja lub klasa się nie zgadza, telewizor nie podaje 24 V i pokazuje komunikat.

Przykład dla kasety 1: klasa 1, 15 W, 9 W pracy ciągłej, wysokość 25 mm. Pominięte bajty to zera.

```
00: 4D 50 54 56 00 02 01 00 96 00 5A 00 7F 00 14 04
10: E8 03 19 00 00 00 00 00 00 00 00 00 00 00 00 00
20: 4D 53 49 47 00 00 00 00 00 00 00 00 00 00 00 00
30: 4B 61 73 65 74 61 20 31 00 00 00 00 00 00 00 00
70: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 C4 D9
```

## Wersjonowanie

Wersja ma dwie liczby, np. 1.2. Pierwsza zmienia się, gdy stare kasety przestają pasować, a druga przy zgodnych dodatkach.

| Zmiana | Co rośnie | Przykład |
| --- | --- | --- |
| Wymiary, znaczenie istniejącego styku, napięcie | Główna | 1.4 → 2.0 |
| Nowa funkcja na styku rezerwowym, nowy bit lub klasa mocy | Poboczna | 1.0 → 1.1 |
| Poprawka opisu bez zmiany wymagań | Żadna | Wpis w historii zmian |

- **Wersje 0.x:** są robocze i mogą się zmienić bez zachowania zgodności. Telewizor przyjmuje tylko tę samą wersję 0.x.
- **Od wersji 1.0:** telewizor przyjmuje każdą kasetę z tą samą wersją główną. Funkcji, których nie zna, nie używa.
- **Nieznana klasa mocy:** telewizor nie podaje 24 V.
- **Warunek wydania 1.0:** działający prototyp i dwie różne kasety sprawdzone w tym samym telewizorze.
- **Propozycje zmian:** jako zgłoszenia (Issues) w tym repozytorium. Każda zmiana trafia do historii.

| Wersja | Data | Zmiany |
| --- | --- | --- |
| 0.1 | 31 grudnia 2026 | Pierwszy opis roboczy |
| 0.2 | 31 grudnia 2026 | Opcjonalny tryb USB4: styk B42, bit funkcji 7 i bajt 0x13 |
| 0.2 | 1 stycznia 2027 | Poprawka opisu: z trybu USB4 korzysta też telewizor. Wymagania dla kaset bez zmian |

## Lista kontrolna zgodności

Pierwsze uruchomienie powinno odbyć się na stole, z zasilaczem laboratoryjnym 24 V i ograniczeniem prądu, a nie w telewizorze.

- [ ] Kaseta mieści się w obrysie, a śruby i złącze trafiają bez siły.
- [ ] Między 24 V a masą nie ma zwarcia, a styki puste i rezerwowe są niepodłączone.
- [ ] Pamięć ID odczytuje się przy samym 5 V, a suma kontrolna się zgadza.
- [ ] Pobór z 5 V nie przekracza 100 mA, a w czuwaniu 10 mA.
- [ ] Bez PWR\_BTN# komputer nie startuje po podaniu 24 V.
- [ ] CASS\_PGOOD pojawia się w zapisanym czasie.
- [ ] Pod pełnym obciążeniem pobór nie przekracza klasy przez 30 minut.
- [ ] Po tych 30 minutach temperatura obudowy mieści się w limicie.
- [ ] Po zamknięciu systemu SLP\_S5# jest w stanie niskim.
- [ ] Po odłączeniu napięcie na polach 24 V spada poniżej 5 V w ciągu 1 s.
- [ ] Obraz 4K 60 Hz i dźwięk działają, a pilot działa w UEFI.
- [ ] System instaluje się z USB.

## Co nie jest sprawdzone

Największe ryzyko to pomylenie kasety ze zwykłą kartą PCIe, bo złącza mają ten sam kształt. Blokada jest zaprojektowana, ale trzeba ją sprawdzić przed wersją 1.0.

| Sprawa | Stan | Jak sprawdzić |
| --- | --- | --- |
| Karta PCIe w telewizorze | Otwarte. Karta PCIe może zewrzeć oba styki PRSNT. Bez pamięci ID nie dostanie 24 V, ale dostanie 5 V na stykach 3,3 V | Dodatkowe zabezpieczenie 5 V albo inne gniazdo |
| Blokada kasety w komputerze | Zaprojektowana, bez próby. Szacowany zapas wytrzymałości to 2,5 przy łącznym nacisku 150 N | Płytka próbna bez elektroniki w kilku płytach głównych bez zasilania |
| Krawędź w modelu 3D | Model ma te same wymiary co standard, ale nie był porównany z prawdziwym gniazdem | Wydruk próbny i rysunek wybranego gniazda |
| Głębokość wsunięcia | Założona z modelu | Pomiar z prawdziwym gniazdem |
| Jakość DisplayPort, USB 3.2 i PCIe | Brak symulacji i pomiaru | Elektronik, płytka próbna |
| USB4 na złączu krawędziowym | Brak symulacji i pomiaru. Przy 40 Gb/s każda para niesie 20 Gb/s, więc może być potrzebne szybsze gniazdo i układ regenerujący sygnał | Symulacja, potem płytka próbna, najpierw przy 20 Gb/s |
| Przełączanie DisplayPort i USB4 | Nieznane: przypisanie par w procesorze, kondensatory na parach zmieniających kierunek i na AUX, który jako SBU musi przenosić napięcie stałe, oraz obsługa w UEFI | Dokumentacja AMD i kontrolera stacji, płytka próbna |
| Czasy, progi prądu, pojemności | Propozycje bez obliczeń szczegółowych | Schemat elektryczny i próba na stole |
| Odcięcie 24 V przy wyjęciu | Zależy od szybkości ręki i układu | Próba z oscyloskopem |
| Temperatury | Szacunek ręczny | Pomiar w obudowie telewizora |
| Zakłócenia bez metalowego pudełka | Nieznane | Pomiar EMC |
| Wytrzymałość mocowania | Przybliżona analiza zaczepu | Próba na wydruku |

Niezależny elektronik musi sprawdzić cały dokument przed zamówieniem pierwszej płytki.

## Licencja

Ten standard jest na licencji CERN-OHL-W-2.0. Pełny tekst jest w pliku [LICENSE](LICENSE). Reszta repozytorium ma [inne licencje](../LICENCJE.md).

W skrócie, bez zastępowania tekstu licencji:

- **Własne kasety:** można je projektować i sprzedawać, także zamknięte, jeśli łączą się z telewizorem tylko przez opisane tu złącze.
- **Zmiany standardu:** kto rozpowszechnia zmieniony standard, musi udostępnić zmiany na tej samej licencji.
- **Patenty:** licencja zawiera zgodę patentową od autorów projektu.
- **Nazwa:** warto osobno ustalić, kto może pisać „zgodne z MSIG PC-TV”. Proponowany warunek to przejście listy kontrolnej.
- **Programy:** kod, np. do odczytu pamięci ID, potrzebuje osobnej licencji programistycznej, np. MIT.

To nie jest porada prawna.
