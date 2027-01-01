# Stacja mini PC: druk i składanie

> ⚠️ To niesprawdzony prototyp. Pliki służą do próbnego wydruku i przymiarki. Przed podłączeniem zasilania projekt musi sprawdzić elektronik.

Stara kaseta po wymianie nie musi trafić do szuflady. W stacji ma działać dalej jako mały komputer.

![Stacja mini PC z kasetą 1 z czterech stron](../obrazy/stacja-mini-pc.png)

*Obraz z modelu 3D.*

## Co można teraz sprawdzić

Można wydrukować obudowę i sprawdzić kształt, śruby oraz dostęp do portów. Stacja jeszcze nie zadziała jako komputer, bo płytki z portami i kasety istnieją tylko jako modele 3D.

- **Sprawdzone w modelu:** obie kasety wsuwają się bez kolizji, a płytka wychodzi prosto do tyłu.
- **Niesprawdzone:** wydruk, wytrzymałość, temperatura płytki, elektronika i bezpieczeństwo zasilania.
- **Stabilność według obliczeń:** stację przewróci siła ok. 2,2 N (ok. 220 g) przyłożona na samej górze.

## Porty

| Opis na obudowie | Port | Miejsce |
| --- | --- | --- |
| USB-C | USB-C na dane | Przód |
| AUDIO | Jack 3,5 mm | Przód |
| POWER | Włącznik, pod nim dioda | Przód |
| eGPU | USB-C (USB4) do zewnętrznej karty graficznej, aktywny tylko z kasetą, która ma USB4 | Za kasetą |
| USB-A | USB-A | Za kasetą |
| HDMI | HDMI, wyjście obrazu | Za kasetą |
| DP | DisplayPort, wyjście obrazu | Za kasetą |
| LAN | Ethernet | Za kasetą |
| DC IN | USB-C, tylko zasilanie 20 V, od 65 W | Za kasetą |

Stacja ma w standardzie Wi-Fi i Bluetooth na wymiennej karcie M.2 2230. Ethernet ma działać niezależnie od tej karty.

### Dwa ekrany naraz

Złącze kasety ma jedno wyjście DisplayPort, więc DP i HDMI dzielą to samo łącze.

| Wariant | Jak działa | Koszt i ograniczenia |
| --- | --- | --- |
| Rozdzielacz MST (założony w projekcie) | Dwa ekrany z różnym obrazem | Dodatkowy układ na płytce, np. [Synaptics VMM6210](https://www.synaptics.com/products/video-interface-ics) (wejście DP 1.4, wyjścia DP 1.4 i HDMI). Ceny nie znaleziono. |
| Przełącznik | Działa DP albo HDMI | Prostsza i tańsza płytka, ale tylko jeden ekran naraz |

MST musi obsługiwać także komputer w kasecie. Trzeba to sprawdzić na prawdziwej kasecie w Windows i w Linuksie.

### Zewnętrzna karta graficzna (eGPU)

Stacja jest jedna dla obu kaset i dla przyszłych kaset zgodnych ze standardem. Port eGPU jest w niej zawsze. Po włożeniu kasety stacja odczytuje jej pamięć ID: gdy kaseta ma USB4, port się włącza, a gdy nie ma, port jest nieaktywny. Pozostałe porty mają działać w obu przypadkach.

| Kaseta | Port eGPU | Dlaczego |
| --- | --- | --- |
| Kaseta 1, Intel N100 | Nieaktywny | [Intel podaje](https://www.intel.com/content/www/us/en/products/sku/231803/specifications.html) tylko USB 2.0 i 3.2 |
| Kaseta 2, Ryzen 5 7640U | Ma być aktywny | [Procesor ma USB4](https://www.notebookcheck.net/AMD-Ryzen-5-7640U-Processor-Benchmarks-and-Specs.716513.0.html), a użytkownicy laptopów z tej serii [podłączają eGPU](https://community.frame.work/t/egpu-with-amd-processor/36535) |
| Przyszłe kasety | Zależy od kasety | Decyduje wpis o USB4 w pamięci ID |

Założenia projektu:

- **Złącze:** cztery pary styków DisplayPort mają drugi, opcjonalny tryb USB4. Domyślny jest DisplayPort. Z tego samego trybu ma korzystać port USB4 eGPU w telewizorze. Szczegóły są w [otwartym standardzie kasety](../standard-kasety/README.md#opcjonalny-tryb-usb4), wersja 0.2.
- **Kaseta 2:** jej płyta główna musi doprowadzić USB4 procesora do złącza. Trzeba to uwzględnić przed zaprojektowaniem płyty.
- **Stacja:** potrzebny jest kontroler USB4, np. [Intel JHL8440](https://www.intel.com/content/www/us/en/products/sku/189982/intel-jhl8440-thunderbolt-4-controller/specifications.html) (cena katalogowa 13,62 USD), i układ przełączający oba tryby. Z tego samego łącza korzystają wtedy DP i HDMI, więc przepustowość jest wspólna.
- **Zasilanie:** eGPU musi mieć własną obudowę i zasilacz. Stacja jej nie zasila.
- **Menu startowe:** przytrzymanie POWER przy włączaniu ma otworzyć menu startowe i wymusić DisplayPort. W trybie USB4 obraz może nie działać, zanim wystartuje system.

Największe ryzyko to jakość sygnału USB4 na złączu krawędziowym. Elektronik musi ją zasymulować i zmierzyć. Do tego czasu nie wiadomo, czy eGPU zadziała.

## Części jednej stacji

| Część | Sztuk | Skąd |
| --- | --- | --- |
| Korpus, tylna pokrywa, wspornik kasety, włącznik | po 1 | Druk 3D |
| Podstawa stalowa 210,5 x 75 x 4 mm, malowana proszkowo | 1 | Cięcie laserem i 4 otwory z pogłębieniem, plik STEP |
| Śruba M3 x 10 z łbem kulistym, ISO 7380 | 5 | 3 do pokrywy, 2 do kasety |
| Śruba M3 x 10 z łbem stożkowym, ISO 10642 | 4 | Do podstawy |
| Mosiężna wkładka M3 do wtapiania, średnica 4 mm, długość 5,7 mm | 9 | Sklep |
| Gumowa stopka samoprzylepna 10 x 2,5 mm | 4 | Sklep |
| Płytka z portami 64 x 101 mm, u góry zwężona do 28 mm | 1 | Do zaprojektowania |
| Płytka kątowa z gniazdem kasety i przednimi portami | 1 | Do zaprojektowania |
| Karta Wi-Fi i Bluetooth M.2 2230 (klucz E) z 2 antenami | 1 | Sklep |

Narzędzia: lutownica z końcówką do wkładek i klucze imbusowe 2 mm.

## Druk 3D

Plik 3MF zawiera wszystkie cztery części już ułożone. Mieści się na stole 256 x 256 mm, a najwyższa część ma 81 mm. Materiał to PETG, warstwa 0,2 mm, 4 obrysy.

| Część | Strona na stole | Wypełnienie | Podpory |
| --- | --- | --- | --- |
| Korpus | Prawy bok | 25% | Tak |
| Tylna pokrywa | Tył, napisami w dół | 25% | Nie |
| Wspornik kasety | Lewy bok | 40% | Bardzo mało |
| Włącznik | Kołnierz | 100% | Nie |

Najpierw wydrukuj sam włącznik i wspornik. Sprawdź na nich, czy wkładki pasują do otworów 4 mm. Jeśli producent wkładek podaje inną średnicę otworu, trzeba poprawić model przed drukiem korpusu.

## Składanie

Przy pierwszej przymiarce, bez płytek i kasety, pomiń kroki 5, 6, 8, 9 i 10.

![Stacja rozłożona na części: kaseta wysunięta w lewo, z tyłu zdjęta pokrywa](stacja-rozlozona.png)

1. **Wtop wkładki.** Trzy w słupki wewnątrz korpusu, dwie od spodu korpusu i cztery we wspornik (dwie z przodu, dwie od spodu). Końcówka lutownicy jest gorąca, a przy topieniu PETG potrzebne jest wietrzenie.
2. **Przyklej stopki** pod stalową podstawę, blisko rogów.
3. **Włóż włącznik** od środka w otwór z napisem POWER. Kołnierz ma zostać w środku.
4. **Przykręć korpus i wspornik** do podstawy czterema śrubami z łbem stożkowym, od spodu. Dokręcaj lekko, aż łby zrównają się z blachą.
5. **Połącz obie płytki** i wsuń je razem od tyłu, prosto do przodu. Przednie USB-C i jack muszą trafić w otwory.
6. **Włóż kartę Wi-Fi i Bluetooth** i naklej anteny u góry po wewnętrznej stronie pokrywy.
7. **Załóż tylną pokrywę** i przykręć ją trzema śrubami. Te same śruby trzymają płytkę.
8. **Postaw kasetę na półeczkach** ok. 3 cm w lewo od końcowego położenia i dosuń ją w prawo do oporu.
9. **Przykręć kasetę** dwiema śrubami z przodu, po lewej stronie.
10. **Podłącz przewody** od lewej, za kasetą. Zasilanie podłącz na końcu.

## Naprawa i kontrola

Przed każdą naprawą odłącz przewód zasilania.

- **Wymiana kasety:** dwie śruby z przodu, potem przesuń kasetę ok. 3 cm w lewo.
- **Płytka z portami, płytka kątowa albo Wi-Fi:** wyjmij kasetę, odkręć trzy śruby pokrywy i wysuń płytki do tyłu.

Po złożeniu próbnego wydruku sprawdź:

- [ ] Pokrywa i korpus schodzą się bez szpary
- [ ] Stacja stoi równo i nie przewraca się przy lekkim pchnięciu
- [ ] Wspornik nie wygina się przy dokręcaniu śrub
- [ ] Wtyczki wszystkich portów za kasetą mieszczą się obok siebie, zwłaszcza eGPU i USB-A
- [ ] Napisy przy portach są czytelne

Model 3D całej stacji: [stacja-mini-pc.step](stacja-mini-pc.step). Pliki do druku: [3MF](stacja-prototyp-druk.3mf). Stalowa podstawa: [STEP](podstawa.step). Zasady działania złącza: [otwarty standard kasety](../standard-kasety/README.md).
