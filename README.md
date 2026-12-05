# DJK-SPIN – bezprzewodowy DVS

*[English version](README.en.md)*

![Prototyp DJK-SPIN na płycie](zdjecia/prototyp_na_plycie.jpg)

DJK-SPIN to bezprzewodowe sterowanie płytą dla aplikacji **DJ KONTENER** (Android).
Zamiast płyty z timecode i igły ruch płyty mierzy mały moduł z żyroskopem, który leży na płycie i obraca się razem z nią.

**Moduł na płycie** (żyroskop) → radio 2,4 GHz → **odbiornik USB** → USB-C / OTG → **DJ KONTENER** (Android)

- **Moduł na płycie („krążek”)** – Seeed XIAO nRF54LM20A Sense z wbudowanym żyroskopem, akumulatorem Li-Po i anteną
  2,4 GHz. Nakłada się go na trzpień gramofonu i leży na naklejce płyty, więc obraca się z płytą, a nie z talerzem.
  Dzięki temu działa także scratch i przytrzymanie płyty.
- **Odbiornik USB** – Seeed XIAO nRF52840 podłączony do tabletu lub telefonu przez USB-C (OTG).
- **Aplikacja** – DJ KONTENER zamienia obrót płyty na ruch decku (prędkość, kierunek, scratch).

## Ważne

- DJK-SPIN działa **wyłącznie z pełną wersją DJ KONTENER** na Androida. Nie współpracuje z innymi programami DJ
  i nie udaje sygnału timecode.
- **Pełną wersję DJ KONTENER kupisz w sklepie:** [DJ KONTENER – profesjonalny player dla DJ-ów (Android)](https://seasidecustomsgarage.myshopify.com/products/djkontener-profesjonalny-player-dla-dj-ow-dla-android).
- **Firmware nie jest publikowany.** Oprogramowanie modułu i odbiornika wgrywa sama aplikacja DJ KONTENER przez USB.
  Podłączasz płytkę kablem USB-C do urządzenia z aplikacją i wybierasz wgrywanie w zakładce DJK-SPIN.
- Jeden zestaw (odbiornik + moduły) można sparować z najwyżej **3 urządzeniami** z aplikacją.
- To repozytorium zawiera tylko **sprzęt**: listę części z linkami do producenta, projekt obudowy do druku 3D
  i rysunki z wymiarami.

## Zawartość

| Ścieżka | Co to |
|---|---|
| [`SPRZET.md`](SPRZET.md) | lista części: płytki Seeed, antena, akumulator – wymiary, złącza, montaż, bezpieczeństwo |
| [`obudowa/`](obudowa/) | obudowa modułu: pliki STL i 3MF do druku, źródło modelu, rysunki z wymiarami (SVG) |
| [`podglady/`](podglady/) | podglądy obudowy (PNG) |
| [`zdjecia/`](zdjecia/) | zdjęcia prototypu |
| [`LICENSE`](LICENSE) | licencja CC BY 4.0 |

## Jak złożyć

1. Kup części z [listy sprzętu](SPRZET.md) – na jeden deck: moduł + akumulator + antena; odbiornik jeden na zestaw.
2. Wydrukuj korpus i pokrywę z folderu [`obudowa/`](obudowa/) (opis druku: [`obudowa/README.md`](obudowa/README.md)).
3. Przylutuj akumulator do pól BAT+ / BAT− płytki modułu, podłącz antenę, złóż moduł w obudowie.
4. Podłącz odbiornik i moduł kablem USB-C do urządzenia z [pełną wersją DJ KONTENER](https://seasidecustomsgarage.myshopify.com/products/djkontener-profesjonalny-player-dla-dj-ow-dla-android) – aplikacja wgra firmware
   i sparuje zestaw.
5. Nałóż moduł na trzpień, na naklejkę płyty, i przypisz go w aplikacji do decku.

## Stan projektu

Prototyp (grudzień 2026). Łącze moduł → odbiornik → aplikacja działa na płytkach rozwojowych
(ok. 1000 paczek/s, odstęp ok. 1 ms). Obudowa to wersja do druku 3D na prototyp.

| Prototyp w dłoni | Na płycie | Model obudowy |
|:---:|:---:|:---:|
| <img src="zdjecia/tabela_dlon.jpg" width="260" alt="Prototyp w dłoni"> | <img src="zdjecia/tabela_na_plycie.jpg" width="260" alt="Prototyp na płycie"> | <img src="zdjecia/tabela_model.jpg" width="260" alt="Model obudowy"> |

Niebieska dioda na module oznacza łącze z odbiornikiem.

Projekt do samodzielnego złożenia na własny użytek.
Złożone urządzenie nie jest produktem z oznaczeniem CE. Akumulatory Li-Po wymagają ostrożności –
przeczytaj uwagi w [`SPRZET.md`](SPRZET.md).

## Licencja

Projekt obudowy, rysunki i dokumentacja w tym repozytorium: **CC BY 4.0**. Szczegóły w [`LICENSE`](LICENSE).
Licencja nie obejmuje firmware ani aplikacji DJ KONTENER. Nazwy płytek i znaki Seeed Studio oraz Nordic Semiconductor należą do ich właścicieli.
