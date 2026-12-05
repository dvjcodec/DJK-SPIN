# DJK-SPIN – wireless DVS

*[Wersja polska](README.md)*

![DJK-SPIN prototype on a record](zdjecia/prototyp_na_plycie.jpg)

DJK-SPIN is wireless record control for the **DJ KONTENER** app (Android).
Instead of a timecode record and a needle, a small gyroscope module sits on the record and turns with it.

**Module on the record** (gyro) → 2.4 GHz radio → **USB receiver** → USB-C / OTG → **DJ KONTENER** (Android)

- **Record module ("puck")** – Seeed XIAO nRF54LM20A Sense with an onboard gyroscope, a Li-Po battery and a 2.4 GHz
  antenna. It slides over the turntable spindle and rests on the record label, so it turns with the record, not with
  the platter. Scratching and holding the record work.
- **USB receiver** – Seeed XIAO nRF52840, connected to a tablet or phone over USB-C (OTG).
- **App** – DJ KONTENER turns the record's rotation into deck movement (speed, direction, scratch).

## Important

- DJK-SPIN works **only with the full version of DJ KONTENER** for Android. It does not work with other DJ software
  and does not emulate a timecode signal.
- **Get the full version of DJ KONTENER in the shop:** [DJ KONTENER – professional DJ player for Android](https://seasidecustomsgarage.myshopify.com/products/djkontener-profesjonalny-player-dla-dj-ow-dla-android).
- **The firmware is not published.** The DJ KONTENER app installs the firmware on the module and the receiver over USB.
  Connect the board with a USB-C cable to the device running the app and start flashing on the DJK-SPIN tab.
- One set (receiver + modules) can be paired with up to **3 devices** running the app.
- This repository contains **hardware only**: a parts list with manufacturer links, the 3D-printable enclosure and
  dimensioned drawings.

## Contents

| Path | What it is |
|---|---|
| [`HARDWARE.en.md`](HARDWARE.en.md) | parts list: Seeed boards, antenna, battery – dimensions, connectors, assembly, safety |
| [`obudowa/`](obudowa/) | module enclosure: STL and 3MF print files, model source, dimensioned drawings (SVG) |
| [`podglady/`](podglady/) | enclosure previews (PNG) |
| [`zdjecia/`](zdjecia/) | prototype photos |
| [`LICENSE`](LICENSE) | CC BY 4.0 license |

## Assembly

1. Buy the parts from the [hardware list](HARDWARE.en.md) – per deck: module + battery + antenna; one receiver per set.
2. Print the body and the lid from [`obudowa/`](obudowa/) (print notes: [`obudowa/README.md`](obudowa/README.md)).
3. Solder the battery to the BAT+ / BAT− pads of the module board, connect the antenna, assemble the enclosure.
4. Connect the receiver and the module with USB-C to a device running the [full version of DJ KONTENER](https://seasidecustomsgarage.myshopify.com/products/djkontener-profesjonalny-player-dla-dj-ow-dla-android) – the app
   installs the firmware and pairs the set.
5. Put the module over the spindle onto the record label and assign it to a deck in the app.

## Project status

Prototype (December 2026). The module → receiver → app link runs on development boards
(about 1000 packets/s, about 1 ms spacing). The enclosure is a 3D-print prototype.

| Prototype in hand | On a record | Enclosure model |
|:---:|:---:|:---:|
| <img src="zdjecia/tabela_dlon.jpg" width="260" alt="Prototype in hand"> | <img src="zdjecia/tabela_na_plycie.jpg" width="260" alt="Prototype on a record"> | <img src="zdjecia/tabela_model.jpg" width="260" alt="Enclosure model"> |

The blue LED on the module means the link to the receiver is up.

A do-it-yourself project for personal use. The assembled
device is not a CE-marked product. Li-Po batteries need care – read the notes in [`HARDWARE.en.md`](HARDWARE.en.md).

## License

Enclosure design, drawings and documentation in this repository: **CC BY 4.0**. See [`LICENSE`](LICENSE).
The license does not cover the firmware or the DJ KONTENER app. Seeed Studio and Nordic Semiconductor names and marks belong to their owners.
