# DJK-SPIN – lista sprzętu

*[English version](HARDWARE.en.md)*

Na **jeden deck** potrzebny jest jeden moduł (płytka + akumulator + antena + obudowa).
**Odbiornik** jest jeden na cały zestaw (do 2 decków).
Nazwy i numery SKU sprawdzone na stronach Seeed Studio w grudniu 2026.

| Część | Produkt | SKU Seeed | Ile | Link |
|---|---|---|---|---|
| Płytka modułu | **Seeed Studio XIAO nRF54LM20A Sense** | 100018440 | 1 na deck | [seeedstudio.com](https://www.seeedstudio.com/Seeed-Studio-XIAO-nRF54LM20A-Sense-p-6840.html) |
| (zamiennie) | Seeed Studio XIAO nRF54LM20A Sense (Pre-Soldered) – z przylutowanymi goldpinami, niepotrzebnymi w obudowie | 100066112 | – | [seeedstudio.com](https://www.seeedstudio.com/Seeed-Studio-XIAO-nRF54LM20A-Sense-Pre-Soldered-p-6842.html) |
| Antena modułu | 2.4GHz FPC Antenna A-04 – **w zestawie z płytką** | – | 1 na deck | jak wyżej |
| Odbiornik USB | **Seeed Studio XIAO nRF52840 (XIAO BLE)** – bez wersji Sense | 102010448 | 1 na zestaw | [seeedstudio.com](https://www.seeedstudio.com/Seeed-XIAO-BLE-nRF52840-p-5201.html) |
| Akumulator | Li-Po 3,7 V, ok. 200 mAh, typ **402030**, z płytką zabezpieczającą | – | 1 na deck | dowolny sklep (wymagania niżej) |
| Obudowa | druk 3D: korpus + pokrywa | – | 1 na deck | [`obudowa/`](obudowa/) |
| Kabel | USB-C ↔ USB-C (OTG) do odbiornika; USB-C do ładowania i pierwszego wgrania modułu | – | – | – |

Dokumentacja producenta: [wiki XIAO nRF54LM20A Sense](https://wiki.seeedstudio.com/xiao_nrf54lm20a_getting_started/),
[wiki XIAO nRF52840](https://wiki.seeedstudio.com/XIAO_BLE/).

## Płytka modułu – XIAO nRF54LM20A Sense

- Wymiary płytki 21 × 17,8 mm, USB-C, wbudowany żyroskop/akcelerometr, ładowarka i układ zasilania Nordic nPM1300.
- **Radio ma tylko złącze anteny zewnętrznej** (IPEX4, czyli MHF4). Bez anteny łącze praktycznie nie działa.
- Gniazdo USB-C tej płytki służy do ładowania akumulatora i do wgrania firmware z aplikacji DJ KONTENER.

## Antena 2,4 GHz (moduł)

- Użyj anteny **2.4GHz FPC Antenna A-04**, która jest w pudełku z płytką.
- Zamiennik: płaska antena FPC 2,4 GHz z wtykiem **IPEX4 / MHF4** (nie IPEX1 / U.FL – to inne, większe złącze),
  przewód ok. **10 cm**, sama antena najwyżej ok. **47 × 7 × 1 mm**.
- Ułożenie w obudowie (tak zaprojektowany jest korpus):
  - antena stoi **na sztorc wzdłuż długiej ścianki bocznej**, przyklejona taśmą dwustronną do ścianki;
    w tym miejscu pokrywa ma przerwę w rancie (52 mm), żeby nie przygnieść anteny;
  - przewód zwiń luźno w wolnym miejscu między płytką XIAO a tulejką trzpienia (ok. 9 mm), bez ostrych zagięć;
  - antena nie powinna leżeć płasko na akumulatorze ani na płytce – metal i ogniwo tłumią sygnał.
- Wtyk IPEX4 jest bardzo mały: wciskaj go pionowo, aż kliknie, a zdejmuj przez podważenie, nie ciągnąc za przewód.
  Złącze nie jest przeznaczone do częstego rozłączania.

## Odbiornik USB – XIAO nRF52840

- Wymiary 21 × 17,8 mm, antena **wbudowana w płytkę** – nic nie trzeba dokładać.
- Akumulator nie jest potrzebny, odbiornik zasila się z USB.
- Podłączenie do tabletu lub telefonu kablem USB-C ↔ USB-C (OTG). Odbiornik ustaw tak, żeby nic metalowego nie zasłaniało
  płytki od strony gramofonu.

## Akumulator modułu

| Parametr | Wartość |
|---|---|
| Typ | Li-Po 3,7 V (ładowany do 4,2 V), jedno ogniwo, **z płytką zabezpieczającą (PCM)** |
| Rozmiar zalecany | **402030** – 30 × 20 × 4 mm (z płytką zabezpieczającą) |
| Miejsce w obudowie | komora 30 × 20 mm, ogniwo leży płasko na dnie; obudowa sprawdzona dla grubości 4 mm |
| Pojemność | ok. **150–250 mAh** (402030 ma zwykle 180–200 mAh) |
| Prąd ładowania | ustawiony w firmware na 150 mA – dlatego ogniwo **co najmniej 150 mAh** |
| Przewody | krótkie przewody do lutowania (wtyk JST zwykle się nie zmieści – odetnij go) |
| Czas pracy | szacunek kilkadziesiąt godzin z 200 mAh (do potwierdzenia na prototypie) |

Obudowa ma komorę na ogniwo **30 × 20 mm** po drugiej stronie trzpienia niż płytka XIAO. Dłuższe ani szersze ogniwo
się nie zmieści. Grubsze (np. 502030, 5 mm) nie było sprawdzane w obudowie.

### Podłączenie BAT+ / BAT−

- Akumulator lutuje się do pól **BAT+** i **BAT−** na płytce XIAO nRF54LM20A Sense (rozmieszczenie: rysunek
  „Battery wiring” w [wiki Seeed](https://wiki.seeedstudio.com/xiao_nrf54lm20a_getting_started/) i opis na płytce).
- **BAT+** = plus ogniwa (zwykle czerwony przewód), **BAT−** = minus (zwykle czarny). Kolory przewodów nie są
  obowiązujące – sprawdź biegunowość miernikiem przed lutowaniem.
- Napięcie i ładowanie nadzoruje nPM1300 na płytce; aplikacja pokazuje stan akumulatora.

### Bezpieczeństwo

- Kupuj tylko ogniwa **z płytką zabezpieczającą** (przed przeładowaniem, głębokim rozładowaniem i zwarciem).
- Seeed ostrzega: nie zwieraj biegunów przy lutowaniu i nie lutuj naładowanego ogniwa do płytki – może to uszkodzić
  płytkę. Lutuj szybko, nie grzej ogniwa.
- Przed zamknięciem obudowy zaizoluj pola i przewody (taśma kaptonowa), żeby nic nie dotykało metalu płytki.
- Ogniwo nie może być ściskane przez pokrywę. Spuchnięte, wgniecione lub przebite ogniwo od razu wymień i oddaj do
  punktu zbiórki baterii.
- Nie ładuj bez nadzoru i nie zostawiaj modułu na słońcu ani przy grzejniku.
- Transport Li-Po (wysyłka, samolot) ma osobne przepisy – sprawdź je przed wysłaniem gotowego modułu.

## Obudowa

Druk 3D – patrz [`obudowa/README.md`](obudowa/README.md): wymiary, ułożenie części, ustawienia druku.
