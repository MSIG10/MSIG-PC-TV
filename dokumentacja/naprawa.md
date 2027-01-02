# Instrukcja naprawy

> ⚠️ To koncept bez prototypu. Kolejność kroków wynika z modelu 3D i nikt jej jeszcze nie sprawdził na prawdziwym telewizorze.

Telewizor ma być prosto naprawialny: same śruby, bez kleju, a pod jedną pokrywą cała elektronika. Kaseta wychodzi bez zdejmowania nogi.

## Zanim zaczniesz

1. Zamknij system, wyłącz telewizor i wyjmij wtyczkę 230 V. Odłącz pozostałe przewody.
2. Odczekaj kilka minut. Radiator kasety musi ostygnąć, a w zasilaczu może jeszcze zostać ładunek.
3. Do prac pod pokrywą połóż telewizor ekranem w dół na miękkim, równym podłożu. Przy modelach 55" i 65" potrzebne są dwie osoby.

> ⚠️ **Zasilacza nie otwieraj.** Wymienia się go w całości. Podłączenie 230 V i uziemienie po naprawie musi sprawdzić osoba z uprawnieniami.

## Co zdjąć po kolei

| Co wymienić | Co zdjąć |
| --- | --- |
| Cała kaseta | 2 śruby M3 |
| SSD lub RAM w kasecie 1 | Kaseta, potem jej radiator (4 śruby M2,5 od spodu) |
| SSD lub RAM w kasecie 2 | Kaseta, potem jej radiator razem z osłoną (4 śruby M2,5 od spodu) |
| Kurz w kasecie 2 | Sama osłona w plaster miodu (4 śruby M2,5 na górnej i dolnej krawędzi) |
| Zasilacz, głośnik | Noga (w 34" po [zablokowaniu sprężyn](#prace-pod-pokrywą)) lub uchwyt ścienny, kaseta, pokrywa |
| Płytka z portami | Jak wyżej i panel portów (2 śruby M3). W 34" także stalowy uchwyt VESA |

![Tył 34 i 55 cali ze stojakiem oraz po zdjęciu stojaka i pokrywy](../obrazy/tyl-i-wnetrze.png)

*Obraz z modelu 3D. Przewody nie są narysowane. Naklejka z kodem QR prowadzi do tego repozytorium.*

## Wymiana kasety

1. Odkręć dwie śruby M3 przy zaczepie, z boku kasety.
2. Wysuń kasetę w bok za zaczep, prosto, bez podważania. W 34" potrzeba na to ok. 13 cm wolnego miejsca.
3. Wsuń nową kasetę do oporu i przykręć ją.
4. Podłącz wtyczkę i włącz telewizor.

**Nie wkładaj kasety do zwykłego komputera ani karty PCIe do telewizora.** Złącza mają ten sam kształt, ale inne napięcia. Szczegóły są w [standardzie kasety](../standard-kasety/README.md#blokada-przed-włożeniem-do-komputera).

## Wymiana dysku w kasecie 1

1. Wyjmij kasetę i odwróć ją.
2. Odkręć cztery śruby M2,5 od spodu i zdejmij radiator.
3. Wymień dysk M.2 2280 NVMe.
4. Na procesor połóż nową podkładkę termiczną zamiast starej.
5. Przykręć radiator, wsuń kasetę i zainstaluj system z USB.

## Prace pod pokrywą

> ⚠️ **W 34" najpierw zablokuj sprężyny nogi.** Obie są napięte. Bez ekranu noga mogłaby gwałtownie wyskoczyć w górę albo obrócić głowicę.

1. Tylko w 34" z nogą: dokręć pokrętło blokady wysokości z boku słupka i włóż kołek 4 mm w otwór przegubu, przy ekranie ustawionym pionowo. Zostaw obie blokady, dopóki ekran nie wróci na nogę.
2. Odkręć nogę, nóżki albo uchwyt ścienny. W 34" to śruby M4, a w 55" i 65" śruby M6.
3. Wyjmij kasetę.
4. Odkręć pokrywę: 12 śrub M3 x 10 w 34", 15 w 55" i 65".
5. Wymień część. Płytka z portami, głośniki, gniazdo 230 V i zasilacz czuwania są takie same we wszystkich rozmiarach.
6. Złóż wszystko w odwrotnej kolejności. Śruby w plastiku dokręcaj lekko. W 34" na końcu wyjmij kołek i poluzuj pokrętło, trzymając ekran.

| Główny zasilacz | Model telewizora | Kandydat |
| --- | --- | --- |
| 24 V, 350 W | 34" | Mean Well UHP-350-24 |
| 24 V, 500 W | 55" i 65" | Mean Well UHP-500-24 |

## Po naprawie

- [ ] Wszystkie śruby są na miejscu, a pokrywa przylega na całej długości
- [ ] Telewizor stoi stabilnie, a pasek do ściany jest zapięty, jeśli go używasz
- [ ] HDMI, DisplayPort i USB-C DP pokazują obraz także bez kasety
- [ ] Z kasetą pojawia się ekran startowy

Części i ceny są na [liście części](lista-czesci.md), a stacja na starą kasetę w katalogu [stacja-mini-pc](../stacja-mini-pc/README.md).
