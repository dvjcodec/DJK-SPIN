# DJK-SPIN – obudowa modułu / module enclosure

![Zestaw / set](../podglady/modul_zestaw.png)

## PL

Płaski moduł **76,2 × 26,8 × 10,7 mm** (korpus 8,9 mm + pokrywa 1,8 mm; ścianki 2,0 mm, dno 1,6 mm) na
XIAO nRF54LM20A Sense, akumulator Li-Po 402030 (30 × 20 × 4 mm) i płaską antenę 2,4 GHz (do 47 × 7 × 1 mm, IPEX4/MHF4,
przewód 10 cm). Otwór Ø7,9 mm z tulejką na trzpień gramofonu w środku modułu.

| Plik | Co to |
|---|---|
| `modul_baza.stl` / `.3mf` | korpus do druku |
| `modul_pokrywa.stl` / `.3mf` | pokrywa, już odwrócona do druku (góra na stole) |
| `modul_rysunek.svg` | rysunek całości (złożonej) z wymiarami |
| `modul_baza_rysunek.svg`, `modul_pokrywa_rysunek.svg` | rysunki każdej części z wymiarami |
| `modul.forma` | źródło modelu (Forma, jednostki mm) |
| `../podglady/*.png` | podglądy |

### Układ wnętrza
- **XIAO** leży wprost na dnie, gniazdo USB-C w owalnym otworze 9,6 × 3,9 mm w krótkim boku.
- **Akumulator** po drugiej stronie trzpienia.
- **Antena** stoi na sztorc wzdłuż długiej ścianki bocznej, przyklejona taśmą dwustronną. Rant pokrywy ma w tym miejscu
  przerwę 52 mm. Przewód zwinąć w wolnym miejscu między XIAO a tulejką trzpienia.
- Dwa otwory Ø2,2 mm w pokrywie nad diodami płytki (stan łącza, ładowanie).

### Druk
- Materiał: PLA albo PETG. Warstwa 0,2 mm (napis na pokrywie ładniejszy przy 0,12–0,16 mm).
- Korpus dnem do stołu, pokrywa górą do stołu (plik już tak ustawiony). Podpory niepotrzebne, poza ewentualnie
  otworem USB-C w ściance.
- Pokrywa wchodzi rantem w korpus na wcisk; w razie luzu kropla kleju lub cienka taśma.
- Na spód warto nakleić cienką podkładkę antypoślizgową, żeby moduł nie przesuwał się po naklejce płyty.

## EN

Flat module **76.2 × 26.8 × 10.7 mm** (body 8.9 mm + lid 1.8 mm; 2.0 mm walls, 1.6 mm floor) for the
XIAO nRF54LM20A Sense, a 402030 Li-Po cell (30 × 20 × 4 mm) and a flat 2.4 GHz antenna (up to 47 × 7 × 1 mm, IPEX4/MHF4,
10 cm cable). Ø7.9 mm spindle hole with a sleeve in the middle of the module.

| File | What it is |
|---|---|
| `modul_baza.stl` / `.3mf` | body, ready to print |
| `modul_pokrywa.stl` / `.3mf` | lid, already flipped for printing (top face on the bed) |
| `modul_rysunek.svg` | dimensioned drawing of the assembly |
| `modul_baza_rysunek.svg`, `modul_pokrywa_rysunek.svg` | dimensioned drawings of each part |
| `modul.forma` | model source (Forma, units mm) |
| `../podglady/*.png` | previews |

### Inside
- The **XIAO** board lies directly on the floor, its USB-C port in a 9.6 × 3.9 mm slot in the short side.
- The **battery** sits on the other side of the spindle.
- The **antenna** stands on its edge along the long side wall, fixed with double-sided tape. The lid rim has a 52 mm gap
  there. Coil the cable in the free space between the XIAO and the spindle sleeve.
- Two Ø2.2 mm holes in the lid above the board LEDs (link, charging).

### Printing
- PLA or PETG, 0.2 mm layers (0.12–0.16 mm gives a cleaner lid lettering).
- Body floor down, lid top down (file already oriented). No supports needed, except possibly for the USB-C slot.
- The lid rim is a press fit into the body; if loose, use a drop of glue or thin tape.
- Add a thin anti-slip pad under the module so it does not slide on the record label.

## Licencja / License
CC BY 4.0 (see [`../LICENSE`](../LICENSE)).
