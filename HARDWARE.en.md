# DJK-SPIN – hardware list

*[Wersja polska](SPRZET.md)*

**One deck** needs one module (board + battery + antenna + enclosure).
**One receiver** serves the whole set (up to 2 decks).
Names and SKUs checked on the Seeed Studio website in December 2026.

| Part | Product | Seeed SKU | Qty | Link |
|---|---|---|---|---|
| Module board | **Seeed Studio XIAO nRF54LM20A Sense** | 100018440 | 1 per deck | [seeedstudio.com](https://www.seeedstudio.com/Seeed-Studio-XIAO-nRF54LM20A-Sense-p-6840.html) |
| (alternative) | Seeed Studio XIAO nRF54LM20A Sense (Pre-Soldered) – with soldered pin headers, not needed in the enclosure | 100066112 | – | [seeedstudio.com](https://www.seeedstudio.com/Seeed-Studio-XIAO-nRF54LM20A-Sense-Pre-Soldered-p-6842.html) |
| Module antenna | 2.4GHz FPC Antenna A-04 – **included with the board** | – | 1 per deck | as above |
| USB receiver | **Seeed Studio XIAO nRF52840 (XIAO BLE)** – not the Sense version | 102010448 | 1 per set | [seeedstudio.com](https://www.seeedstudio.com/Seeed-XIAO-BLE-nRF52840-p-5201.html) |
| Battery | Li-Po 3.7 V, approx. 200 mAh, size **402030**, with protection circuit | – | 1 per deck | any shop (requirements below) |
| Enclosure | 3D print: body + lid | – | 1 per deck | [`obudowa/`](obudowa/) |
| Cable | USB-C ↔ USB-C (OTG) for the receiver; USB-C for charging and first flashing of the module | – | – | – |

Manufacturer documentation: [XIAO nRF54LM20A Sense wiki](https://wiki.seeedstudio.com/xiao_nrf54lm20a_getting_started/),
[XIAO nRF52840 wiki](https://wiki.seeedstudio.com/XIAO_BLE/).

## Module board – XIAO nRF54LM20A Sense

- Board size 21 × 17.8 mm, USB-C, onboard gyroscope/accelerometer, Nordic nPM1300 charger and power management.
- **The radio has an external antenna connector only** (IPEX4, also called MHF4). Without an antenna the link barely works.
- The USB-C port of this board is used to charge the battery and to install the firmware from the DJ KONTENER app.

## 2.4 GHz antenna (module)

- Use the **2.4GHz FPC Antenna A-04** that ships in the box with the board.
- Replacement: flat 2.4 GHz FPC antenna with an **IPEX4 / MHF4** plug (not IPEX1 / U.FL – that is a different, larger
  connector), cable about **10 cm**, antenna body at most about **47 × 7 × 1 mm**.
- Placement in the enclosure (the body is designed for this):
  - the antenna stands **on its edge along the long side wall**, stuck to the wall with double-sided tape;
    the lid rim has a 52 mm gap there so it does not press on the antenna;
  - coil the cable loosely in the free space between the XIAO board and the spindle sleeve (about 9 mm), no sharp bends;
  - do not lay the antenna flat on the battery or the board – metal and the cell attenuate the signal.
- The IPEX4 plug is tiny: press it straight down until it clicks, remove it by levering, never pull the cable.
  The connector is not meant for frequent unplugging.

## USB receiver – XIAO nRF52840

- Size 21 × 17.8 mm, antenna **built into the board** – nothing to add.
- No battery needed, the receiver is powered from USB.
- Connect it to the tablet or phone with a USB-C ↔ USB-C (OTG) cable. Keep metal objects from shielding the board
  on the turntable side.

## Module battery

| Parameter | Value |
|---|---|
| Type | Li-Po 3.7 V (charged to 4.2 V), single cell, **with protection circuit (PCM)** |
| Recommended size | **402030** – 30 × 20 × 4 mm (including the protection board) |
| Space in the enclosure | 30 × 20 mm compartment, the cell lies flat on the floor; enclosure checked for 4 mm thickness |
| Capacity | about **150–250 mAh** (402030 cells are usually 180–200 mAh) |
| Charge current | set to 150 mA in the firmware – so the cell must be **at least 150 mAh** |
| Leads | short wires for soldering (a JST plug usually does not fit – cut it off) |
| Run time | estimated tens of hours on 200 mAh (to be confirmed on the prototype) |

The enclosure has a **30 × 20 mm** battery compartment on the opposite side of the spindle from the XIAO board.
Longer or wider cells do not fit. Thicker cells (e.g. 502030, 5 mm) have not been checked in the enclosure.

### Connecting BAT+ / BAT−

- Solder the battery to the **BAT+** and **BAT−** pads of the XIAO nRF54LM20A Sense (location: "Battery wiring"
  picture in the [Seeed wiki](https://wiki.seeedstudio.com/xiao_nrf54lm20a_getting_started/) and the board silkscreen).
- **BAT+** = cell positive (usually the red wire), **BAT−** = negative (usually black). Wire colours are not
  guaranteed – check polarity with a multimeter before soldering.
- Voltage and charging are handled by the nPM1300 on the board; the app shows the battery state.

### Safety

- Buy only cells **with a protection circuit** (overcharge, deep discharge and short circuit).
- Seeed warns: do not short the terminals while soldering and do not solder a charged cell to the board – it can
  damage the board. Solder quickly, do not heat the cell.
- Before closing the enclosure insulate the pads and wires (Kapton tape) so nothing touches metal on the board.
- The lid must not squeeze the cell. Replace a swollen, dented or punctured cell immediately and take it to a
  battery collection point.
- Do not charge unattended and do not leave the module in the sun or next to a heater.
- Shipping Li-Po cells (post, air travel) has its own rules – check them before sending a finished module.

## Enclosure

3D print – see [`obudowa/README.md`](obudowa/README.md): dimensions, part layout, print settings.
