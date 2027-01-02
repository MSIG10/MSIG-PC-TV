# Lista części i ceny

Stan na 2 stycznia 2027.

> ⚠️ To koncept bez prototypu. Ceny odczytano 30 i 31 grudnia 2026. To orientacyjne ceny pojedynczych sztuk.

## Koszt w skrócie

Obie kasety da się dziś wycenić z części sklepowych. Pełnego kosztu telewizora jeszcze nie, bo matryca, skaler i eARC nie mają publicznej ceny.

| Zespół | Cena części sklepowych | Najtańszy gotowy komputer tej klasy |
| --- | --- | --- |
| Kaseta 1 (N100, 4 GB, SSD 128 GB) | ok. 1490 zł | ok. 1240 zł (N100, 8 GB, 256 GB) |
| Kaseta 2 (Ryzen 5 7640U, 16 GB, SSD 500 GB) | ok. 3200 zł | ok. 2580 zł (Ryzen 5 7640HS, 16 GB, 1 TB) |
| Elektronika telewizora, tylko wycenione pozycje | ok. 705 zł | brak odpowiednika |

To ceny pojedynczych sztuk, a nie koszt produkcji. Własna płyta kasety w serii powinna wyjść taniej, ale projekt i pierwsze sztuki będą droższe. Kwoty w dolarach i euro przeliczono po [średnich kursach NBP podanych 28 grudnia 2026](https://comparic.pl/dolar-odbija-euro-bez-zmian-co-dzieje-sie-z-kursem-zlotego-28-12-2026-r/): 4,1433 zł i 4,4261 zł. Ceny z USA nie zawierają polskiego VAT ani wysyłki.

## Części telewizora 34"

| Część | Propozycja | Cena za sztukę |
| --- | --- | --- |
| Matryca | 34" 3440 x 1440, płaska, MiniLED, taka klasa jak w [AOC AG344UXM](https://tftcentral.co.uk/news/aoc-agon-ag344uxm-with-34-flat-ultrawide-panel-170hz-and-1152-zone-mini-led-backlight) (1152 strefy) | Zapytanie do producenta |
| Skaler | Kandydat: Realtek RTD2718Q, [HDMI 2.0 i DP 1.4](https://www.gcct.co.kr/theme/gcct/02/product02.php) | Zapytanie do dystrybutora |
| Gniazdo DisplayPort | Kandydat: Molex 47272-0001, kątowe, 20 styków. Wymiary trzeba porównać z rysunkiem producenta | Jeszcze niesprawdzona |
| Przełącznik DisplayPort 2:1 | Kandydat: TI HD3SS214, DP 1.4. Wybiera USB-C DP albo kasetę | Jeszcze niesprawdzona |
| eARC | [Lattice SiI9438](https://www.latticesemi.com/en/Products/ASSPs/HDMI21eARC), jeśli skaler nie ma eARC | Zapytanie do dystrybutora |
| Zasilacz | 34": [Mean Well UHP-350-24](https://www.buerklin.com/en/p/mean-well/built-in-power-supplies/uhp-350-24/62C2072/). 55" i 65": [Mean Well UHP-500-24](https://onninen.pl/en/product/MEAN-WELL-Switching-power-supply-500W-24V-20-9A-UHP-500-24-UHP-500-24-526304). Oba 24 V, bez wentylatora | ok. 224 zł (34") / ok. 440 zł brutto (55", 65") |
| Tuner | [Hauppauge WinTV-soloHD](https://www.kaufland.pl/product/310614338/), DVB-T2/C na USB, do prototypu | ok. 346 zł |
| Wi-Fi i Bluetooth | [Intel AX210](https://www.newegg.com/intel-ax210-m-2-key-e/p/0XM-00HX-000C4), karta M.2 | ok. 99 zł |
| Sterownik i odbiór pilota | [Nordic nRF52840](https://www.lcsc.com/product-detail/C190794.html), Bluetooth 5 i USB | ok. 21 zł |
| Hub USB 5 Gb/s | [Genesys GL3523](https://www.lcsc.com/product-detail/C394874.html), 4 porty | ok. 6 zł |
| Ethernet 1 Gb/s | [Realtek RTL8111H](https://www.lcsc.com/product-detail/C2761340.html) | ok. 5 zł |
| Wzmacniacz głośników | [TI TAS5805M](https://www.lcsc.com/product-detail/C478472.html), 2 x 23 W przy 21 V | ok. 4 zł |

Ceny układów scalonych to najniższe stawki „od” z LCSC, zwykle przy większej liczbie sztuk.

Niewycenione: płytka PCB z montażem, złącze 98 styków, mały zasilacz 5 V na czuwanie z przekaźnikiem, układ dźwięku dla jacka i Toslinku, przetwornice, głośniki, ambient light, pilot i obudowa.

**Gniazdo kasety, kandydat:** [Samtec PCIE-098-02-F-D-RA](https://uk.rs-online.com/web/p/edge-connectors/7677048?gb=s), kątowe, 98 styków co 1 mm. W RS kosztuje 8,47 GBP netto, a 31 grudnia 2026 było chwilowo niedostępne (wysyłka od 26 marca 2027). Wymiary trzeba porównać z rysunkiem producenta.

**Noga 34" z regulacją wysokości i odchyłu:** kandydat na sprężynę gazową to [Pneumat 6/15, skok 120 mm, długość 305 mm, 100 N](https://onninen.pl/en/product/PNEUMAT-Gas-spring-6-15-100N-stroke-120mm-length-305mm-ST-120-100N-D6-262456), ok. 204 zł brutto w detalu. Ruchoma część waży ok. 11 kg, więc siłę trzeba jeszcze dobrać. Niewycenione: słupek teleskopowy, głowica z płytą VESA, sprężyna skrętna, oś M10 z podkładkami ciernymi, ślizgi, pokrętło i stalowa podstawa.

**W zestawie (propozycja, jeszcze niezatwierdzona):** pasek do ściany z kołkiem i śrubą, chroni przed przewróceniem. Przechodzi przez ucho 32 x 6 mm na górze nogi, takie samo w 34", 55" i 65". Ceny jeszcze nie sprawdzono, a kołek trzeba dobrać do rodzaju ściany.

## Matryca RGB MiniLED

Propozycja: RGB MiniLED jako wersja premium 55" i 65", a zwykły MiniLED z kropkami kwantowymi (QD) w 34". To jeszcze nie jest decyzja.

„QD-RGB” nie jest ustaloną nazwą. To [dwie osobne techniki](https://www.ecoustics.com/ask-an-expert/wtf/rgb-miniled/): RGB MiniLED ma w podświetleniu czerwone, zielone i niebieskie diody, a QD-MiniLED niebieskie diody i warstwę kropek kwantowych.

| Rozmiar | Co jest na rynku | Propozycja |
| --- | --- | --- |
| 34" 21:9 | Nie znaleziono RGB. Zapowiedziane [monitory RGB](https://www.displayninja.com/new-mini-led-monitor/) to 27" i 31,4" w 16:9 | QD-MiniLED |
| 55" | Gotowe telewizory, np. [Samsung R85H](https://www.coolblue.be/en/product/978739/samsung-micro-rgb-55-inches-r85h-2026.html), 1299 EUR | RGB jako opcja |
| 65" | Gotowe telewizory, [od ok. 1199 USD](https://www.techradar.com/televisions/2026-was-supposed-to-be-the-year-of-rgb-mini-led-tvs-but-did-they-live-up-to-the-hype) | RGB jako opcja |

- **Kolor:** różnica bywa mała. [Tom’s Guide](https://www.tomsguide.com/tvs/rgb-led-vs-super-quantum-dot-sqd-which-tv-tech-should-you-buy-in-2026) podaje 93% BT.2020 dla telewizora RGB i 90% dla telewizora z kropkami kwantowymi.
- **Sterownik:** każda strefa potrzebuje [trzech kanałów zamiast jednego](https://bestofhighend.com/rgb-mini-led-explained/), a kolory stref trzeba zgrać z obrazem. Matryca i sterownik podświetlenia powinny być od jednego dostawcy.
- **Zasilanie:** Samsung R85H 55" pobiera średnio ok. 77 W w SDR i 195 W w HDR. Planowane 230 W na ekran 55" i zasilacz 500 W powinny wystarczyć. Dla 65" brakuje danych, trzeba je dostać od producenta.
- **Dostępność:** nie znaleziono samej matrycy RGB w sprzedaży detalicznej. Potrzebne jest zapytanie do producentów.
- **Kaseta:** bez zmian, bo podświetleniem steruje stała elektronika telewizora.

## Kaseta 1

| Część | Punkt odniesienia | Cena |
| --- | --- | --- |
| Płyta z Intel N100 | [Komputer N100 bez RAM i SSD](https://minipc.sh/processors/intel-n100), 289 USD | ok. 1197 zł |
| RAM 4 GB DDR4 SODIMM | [A-Tech 3200 MHz](https://www.newegg.com/p/pl?d=ddr4+sodimm), 34,99 USD | ok. 145 zł |
| SSD NVMe 128 GB | [GoodRam PX500](https://www.morele.net/kategoria/dyski-ssd-518/,,,,,,,,0,,,,15254O893729,15252O!1149/1/) | ok. 146 zł |

Płyta jest tu zawyżona, bo cena obejmuje cały komputer przemysłowy z obudową.

**Zdecydowane: 128 GB zamiast 64 GB.** W sprawdzonych sklepach nie było nowego dysku NVMe 64 GB. Znalezione [dyski M.2 64 GB](https://www.morele.net/kategoria/dyski-ssd-518/,,,,,329,,,0,,,,15254O891680/1/) mają złącze SATA i kosztują ok. 1246 zł. Mniejszy dysk nie obniżyłby więc ceny.

## Kaseta 2

| Część | Punkt odniesienia | Cena |
| --- | --- | --- |
| Płyta z Ryzen 5 7640U | [Płyta Framework](https://frame.work/products/mainboard-amd-ryzen-7040-series?v=FRANGV0007), 349 USD w promocji | ok. 1446 zł |
| RAM 2 x 8 GB DDR5 SODIMM | [Kingston 5600](https://www.newegg.com/kingston-8gb/p/0RM-001W-006C0), 167,06 USD za sztukę | ok. 1384 zł |
| SSD NVMe 500 GB | [Kingston NV3](https://cheapestssd.com/), 89,99 USD | ok. 373 zł |

RAM kosztuje prawie tyle co płyta z procesorem. Jeden moduł 8 GB obniżyłby cenę o ok. 690 zł, ale zintegrowana grafika mocno zależy od pamięci dwukanałowej, więc do gier zostają dwa.

**Niewycenione:** aluminiowy radiator, osłona w plaster miodu i wentylator 60 x 10 mm na 5 V, który musi dać się całkowicie zatrzymać. Mniejsza kaseta (120 x 110 mm) potrzebuje płyty głównej o ok. 30% mniejszej niż poprzednio. Oszczędności w złotówkach jeszcze nie policzono.

**Port eGPU na kasecie 2:** gniazdo USB-C, sterownik zasilania portu i układ wzmacniający sygnał USB4. Kandydaci: [Parade PS8830](https://www.paradetech.com/products/ps8830/) albo [Kandou KB8001](https://www.kandou.com/wp-content/uploads/2023/11/KA-000246-PB-5-KB8001-Product-Brief-1.pdf). Ceny nie są znane. Odpada za to kontroler USB4 w telewizorze i w stacji.

Gotowym odpowiednikiem jest [Minisforum UM760 Slim](https://store.minisforum.com/products/minisforum-um760-slim) za 623 USD. Ma mocniejszy wariant 7640HS, który bierze więcej prądu niż zakładane 45 W na kasetę, jeśli nie ustawi się limitu.

## Co trzeba rozstrzygnąć

1. **Matryca i skaler.** To największa niewiadoma. AOC AG344UXM jest archiwalny w [Komputroniku](https://www.komputronik.pl/product/769916/aoc-ag344uxm.html) (ostatnia cena 3699 zł) i niedostępny w [Media Expert](https://www.mediaexpert.pl/komputery-i-tablety/monitory-led/monitor-aoc-agon-pro-ag344uxm-34-3440x1440px-ips-170hz-1-ms-gtg) (6399,99 zł). Trzeba potwierdzić, czy taka matryca jest nadal produkowana. Dla RTD2718Q nie znaleziono publicznego potwierdzenia eARC, sterowania strefami MiniLED ani liczby wejść. Potrzebne są dwa HDMI i dwa DisplayPort. Taki zestaw gniazd jest spotykany: AOC AG344UXM ma dwa HDMI 2.1, DisplayPort 1.4 i USB-C z obrazem.
2. **Zasilanie 24 V zamiast 19 V.** Zmienione w schemacie i modelu 3D, bo gotowe płaskie zasilacze bez wentylatora są na 24 V. Budżet z kasetą 2 to 217 W. [UHP-200-24](https://www.proconnecting.de/en/enclosed-power-supplies/2087/uhp-200-24) daje tylko 201,6 W, dlatego 34" ma UHP-350-24 (350 W, 220 x 62 x 31 mm), a 55" i 65" mają UHP-500-24 (500 W, 232 x 81 x 31 mm). Mniejszy zasilacz w 34" to ok. 58 euro netto mniej w cenie detalicznej (RS: 84 zamiast 142 euro). Do sprawdzenia zostaje temperatura w zamkniętej obudowie.
3. **Moc ekranu.** Podobny monitor AOC pobiera wg Media Expert 142 W, a w budżecie jest 100 W. Potrzebny będzie limit jasności albo większy budżet.
4. **Odbiór telewizji.** Polska naziemna telewizja używa [DVB-T2 z HEVC](https://www.gov.pl/web/dvbt2/co-to-jest-dvb-t2). Tuner tylko odbiera sygnał, a obraz dekoduje komputer w kasecie. W Fedorze trzeba sprawdzić dekodowanie HEVC i [firmware tunera](https://www.hauppauge.com/linux), który instaluje się osobno. Producent potwierdza [działanie w Windows 11](https://hauppauge.co.uk/site/support/support_solohd.html).

Dobór zasilacza i całą część 230 V musi sprawdzić uprawniony elektronik.

## Pierwszy prototyp z gotowych urządzeń

Najpierw warto sprawdzić system i odbiór TV, zanim powstanie jakakolwiek płytka. Wystarczy dowolny monitor lub telewizor, bez otwierania go:

- komputer N100, np. [GMKtec G3](https://minipc.sh/processors/intel-n100) z 8 GB i 256 GB: ok. 1240 zł
- tuner WinTV-soloHD: ok. 346 zł

Razem ok. 1590 zł. Taki zestaw pokaże, czy N100 płynnie obsługuje Plasma Bigscreen, telewizję HEVC i filmy z USB. Po wyjęciu połowy pamięci lub ograniczeniu jej w systemie da się też ocenić, czy wystarczą 4 GB.

Drugi krok to płytka testowa samego złącza kasety. Trzeci to matryca ze skalerem od jednego dostawcy, bo wtedy to on odpowiada za ich zgodność.
