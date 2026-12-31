# Tani test na zwykłym monitorze

Stan na 31 grudnia 2026.

> ⚠️ To koncept bez prototypu. Ta instrukcja też nie była jeszcze sprawdzona na prawdziwym sprzęcie.

Test kosztuje ok. 1570 zł, jeśli masz już monitor, klawiaturę, mysz i antenę. Sprawdza system, telewizję i filmy z USB, ale nie temperaturę kasety ani własną elektronikę telewizora.

## Lista zakupów

| Co | Propozycja | Cena | Uwaga |
| --- | --- | --- | --- |
| Mini PC | [GMKtec G3S, Intel N95, 8 GB, 256 GB](https://www.mediaexpert.pl/komputery-i-tablety/komputery-pc/mini-pc/pamiec-ram-gb_8) (Media Expert) | 1229,34 zł, dostawa 0 zł | Sprawdź, czy da się dodać do koszyka. Ten sam model jest w [Morele](https://www.morele.net/kategoria/komputery-mini-pc-i-nuc-714/,,,,,,,,0,,,,26445O839370/1/) za 1341,15 zł |
| Tuner | [Hauppauge WinTV-soloHD, model 01589](https://www.proshop.pl/Przechwytywanie-audio-i-wideo/Hauppauge-WinTV-soloHD/2560702) (Proshop) | 250 zł + 19 zł dostawy | Dostawa 6–7 dni. W [Kauflandzie](https://www.kaufland.pl/product/310614338/) 338,51 zł + 25,36 zł dostawy |
| Pendrive na instalator | [Philips 32 GB, USB 3.2](https://www.morele.net/kategoria/pendrive-8/,,,,,,,,0,,,,8761O370196/9/) (Morele) | 71,11 zł + dostawa | Pomiń, jeśli masz dowolny pendrive od 8 GB |

Ceny odczytano 31 grudnia 2026 i mogą się zmienić.

**Dlaczego N95 zamiast N100:** w sprawdzonych polskich sklepach nie znaleziono potwierdzonej oferty nowego N100 z 8 GB i 256 GB. [GMKtec G3 z N100](https://minipc.sh/processors/intel-n100) kosztuje u producenta 299,99 USD, czyli ok. 1243 zł bez kosztów wysyłki i podatków. N95 to ta sama rodzina procesorów, więc nadaje się do sprawdzenia oprogramowania. Pobiera jednak więcej mocy, więc nie mierz na nim chłodzenia kasety.

**Antena:** może być dachowa z gniazdka albo pokojowa. Do MUX-8 musi odbierać także pasmo VHF.

## Krok 1: Fedora i Bigscreen

Fedora 45 ma pakiet [plasma-bigscreen 6.8.4](https://packages.fedoraproject.org/pkgs/plasma-bigscreen/plasma-bigscreen/) w zwykłym repozytorium. Nie ma osobnego obrazu z Bigscreen, więc instaluje się [zwykłą Plasmę i dodaje pakiet](https://plasma-bigscreen.org/get/).

> ⚠️ Instalacja usuwa Windows i wszystkie pliki z dysku mini PC. Nie rób jej na komputerze, na którym masz swoje dane.

1. Na dowolnym komputerze pobierz Fedora Media Writer i obraz [Fedora KDE Plasma Desktop 45](https://fedoraproject.org/kde/download/) dla x86\_64 (3,3 GB). Nagraj go na pusty pendrive.
2. Podłącz do mini PC monitor, klawiaturę, mysz i pendrive. Włącz go i otwórz menu startowe. Klawisz podaje instrukcja komputera, zwykle jest to F7, Esc albo Del.
3. Uruchom system z pendrive’a, wybierz instalację na całym dysku i załóż konto.
4. Po restarcie połącz się z internetem, otwórz Konsole i zaktualizuj system:

```sh
sudo dnf upgrade --refresh
sudo reboot
```

5. Zainstaluj Bigscreen i KDE Connect:

```sh
sudo dnf install plasma-bigscreen kde-connect
sudo usermod -aG input $USER
```

6. Wyloguj się i na ekranie logowania wybierz sesję Plasma Bigscreen.
7. Zainstaluj KDE Connect na telefonie i sparuj go z komputerem. Telefon będzie wtedy [pilotem i myszką](https://plasma-bigscreen.org/docs/inputs/).
8. Gdy wszystko działa, ustaw [automatyczne logowanie do Bigscreen](https://www.newinlinux.com/trying-kde-plasma-bigscreen-in-december-2026/) w Ustawieniach systemowych, w części o ekranie logowania.

**Przełączanie TV/DESKTOP:** pakiet zawiera polecenie [plasma-bigscreen-swap-session](https://github.com/KDE/plasma-bigscreen/blob/master/bin/plasma-bigscreen-swap-session). Uruchomione w zwykłym pulpicie włącza Bigscreen, a uruchomione ponownie wraca do pulpitu, bez wylogowania. To gotowa podstawa dla przycisku na pilocie, dlatego warto je sprawdzić w teście.

## Krok 2: telewizja naziemna

Tuner powinien działać z polską telewizją, ale wymaga doinstalowania firmware i kodeków. Sterownik jest w [jądrze Linuksa](https://github.com/torvalds/linux/blob/master/drivers/media/usb/em28xx/em28xx-cards.c), a obraz HEVC dekoduje komputer. Nie znaleziono opisu testu dokładnie tego tunera z Fedorą 45 w Polsce, więc to pierwsza rzecz do sprawdzenia.

1. W zwykłym pulpicie Plasma dodaj repozytoria RPM Fusion i [pełne kodeki](https://computingforgeeks.com/rpm-fusion-codecs-fedora/):

```sh
sudo dnf install https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm https://mirrors.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm
sudo dnf swap ffmpeg-free ffmpeg --allowerasing
sudo dnf swap libva-intel-media-driver intel-media-driver --allowerasing
```

2. Zainstaluj [firmware tunera](https://github.com/rpmfusion/dvb-firmware), VLC i program Kaffeine:

```sh
sudo dnf install rpmfusion-nonfree-release-tainted
sudo dnf install dvb-firmware-nonfree kaffeine vlc libva-utils
sudo reboot
```

3. Podłącz antenę do tunera, a tuner do portu USB. Sprawdź, czy system go widzi:

```sh
lsusb | grep 2040
ls /dev/dvb
sudo dmesg | grep -iE "em28|si2168|firmware"
```

Powinno pojawić się urządzenie 2040:8268 (albo 2040:0264 lub 2040:8264) i katalog adapter0. Komunikat „firmware file not found” oznacza, że trzeba powtórzyć punkt 2.

4. W Kaffeine otwórz konfigurację telewizji i jako źródło DVB-T2 wybierz Autoscan. Nie wybieraj polskiego miasta z listy, bo [zapisane tam parametry](https://github.com/KDE/kaffeine/blob/master/src/scanfile.dvb) są dla starego DVB-T.
5. Otwórz listę kanałów, uruchom skanowanie i przenieś znalezione kanały na swoją listę. Autoscan szuka w obu standardach, DVB-T i DVB-T2.

| Multipleks | Standard | Przykładowe kanały |
| --- | --- | --- |
| MUX-1 | DVB-T2, HEVC | TTV, Polo TV, TV Trwam |
| MUX-2 | DVB-T2, HEVC | Polsat, TVN, TV4, TV Puls |
| MUX-3 | DVB-T2, HEVC | TVP1, TVP2, TVP3, TVP Info |
| MUX-6 | DVB-T2, HEVC | TVP Nauka, TVP Dokument, TVP Rozrywka |
| MUX-8 | DVB-T, H.264, pasmo VHF | Nowa TV, WP, Republika, wPolsce24 |

Skład multipleksów podaje [Dipvision, 20 października 2026](https://dipvision.pl/programy-tv-naziemnej-mux-kanaly/). MUX-4 jest płatny i nie wchodzi w ten test.

**Dźwięk:** Polsat i TVN używają [E-AC-3](https://www.elektroda.pl/rtvforum/topic3902937.html). TVP w 2024 roku [wyłączyła AC-4 i zostawiła E-AC-3](https://satkurier.pl/news/237890/tvp-wylaczyla-dzwiek-ac-4-w-tv-naziemnej.html). Pełny ffmpeg obsługuje E-AC-3, ale jeśli któryś kanał ma obraz bez dźwięku, zapisz jego nazwę.

## Krok 3: filmy z USB

Do filmów najlepiej nadaje się Kodi, bo da się go obsługiwać strzałkami z kanapy. VLC i Kaffeine wymagają myszki.

1. Zainstaluj Kodi. W Fedorze 45 jest to [wersja 22 RC](https://computingforgeeks.com/install-kodi-media-server-on-fedora/), czyli jeszcze nie finalna:

```sh
sudo dnf install kodi
```

2. Sprawdź sprzętowe dekodowanie. Na liście powinien być profil HEVC z dopiskiem VLD:

```sh
vainfo | grep -E "H264|HEVC"
```

3. Nagraj na pendrive trzy pliki: film Full HD H.264, film 4K HEVC 10-bit i film z polskimi napisami.
4. Otwórz je w Kodi z poziomu Bigscreen. Podczas filmu 4K sprawdź obciążenie procesora w Monitorze systemu.

## Krok 4: czy wystarczą 4 GB pamięci

Kaseta 1 ma mieć 4 GB, a mini PC ma 8 GB, więc na czas testu ogranicz pamięć w systemie:

```sh
sudo grubby --update-kernel=ALL --args="mem=5G"
sudo reboot
free -h
```

Część adresów zajmuje sprzęt, dlatego wpisana wartość jest większa niż 4 GB. Zmieniaj ją, aż `free -h` pokaże ok. 3,5–3,8 GB. Potem powtórz oglądanie telewizji i filmów. Limit usuwa polecenie:

```sh
sudo grubby --update-kernel=ALL --remove-args="mem"
sudo reboot
```

## Wyniki testu

Progi zaliczenia to propozycja, możesz je zmienić.

| Test | Zaliczone, gdy | Wynik |
| --- | --- | --- |
| Start systemu | Bigscreen pojawia się sam, bez klawiatury |  |
| Obsługa z kanapy | Telefon z KDE Connect uruchamia telewizję i film |  |
| Przełączanie TV/DESKTOP | Działa w obie strony, bez wylogowania |  |
| Odbiór telewizji | Są kanały ze wszystkich MUX dostępnych w Twojej okolicy |  |
| Płynność telewizji | 30 minut bez zacięć i utraty dźwięku |  |
| Film 4K HEVC z USB | Płynny obraz, procesor poniżej ok. 30% |  |
| Praca z 4 GB | Telewizja i filmy działają tak samo jak z 8 GB |  |

Jeśli telewizja lub Bigscreen nie zadziałają, trzeba to rozwiązać przed zamówieniem własnych płytek. Jeśli zawiedzie tylko praca z 4 GB, wystarczy zmienić kasetę 1 na 8 GB.

Instrukcja powstała na podstawie dokumentacji i kodu źródłowego. Nie była jeszcze sprawdzona na prawdziwym sprzęcie.
