# ZB3P Borshchiv Scenery

Borshchiv (Борщів) airfield, home of the aeroclub "Lastivka" (аероклуб «Ластівка», "Swallow") in Ternopil Region, Ukraine, for **X-Plane 12** and **Microsoft Flight Simulator 2024**: the hangar with the control tower standing through its roof, the white hangar and the east hangar, modelled for this airfield.

| | |
|---|---|
| Code | ZB3P; `XUK001J` in X-Plane 12, `ZB3P` in MSFS 2024 |
| Position | 48.812 N, 26.022 E, 873 ft |
| Runway | 12/30 hard surface, 489 x 28 m, no markings of its own |
| Stands | four, on gravel |
| Frequency | none in the X-Plane data |

Do not use this scenery for real-world navigation.

## About the airfield

- **The club.** The airfield is used by the Borshchiv sports aeroclub "Lastivka", a civic organisation. OurAirports lists the field as "Aeroclub Swallow".
- **The hangars.** In satellite imagery from 2019 only one hangar stands here, shorter than today and without a tower. Later imagery shows building work at its rear end, and photographs show it extended, with the tower in the added part. The white hangar appears in satellite imagery in 2021 and the east hangar in 2025.

No source was found for the year the airfield was built, who built it or its earlier history. If you know, please write in [Issues](https://github.com/501NotImplemented/ZB3P_Borshchiv_Scenery_Pack/issues).

Sources: [OurAirports](https://ourairports.com/airports/UA-0146/), [YouControl](https://youcontrol.com.ua/en/catalog/company_details/41663115/) (register entry of the club), Esri, Google and Sentinel-2 satellite imagery.

## Screenshots

**X-Plane 12**

![Airfield from the air: runway, tower hangar, white hangar and the gravel yard](docs/overview.jpg)

| | |
|---|---|
| ![Hangar with raised gate and the control tower behind its ridge](docs/tower.jpg) | ![Rear of the hangar with the tower standing through the roof](docs/tower_back.jpg) |
| ![White hangar with raised gate and a windsock beside it](docs/white_hangar.jpg) | ![White hangar from the side with the tower behind it](docs/hangars.jpg) |
| ![Grey east hangar with closed gate](docs/east_hangar.jpg) | ![Tower hangar seen from the gravel yard](docs/yard.jpg) |
| ![Runway 12 with cracked surface](docs/runway12.jpg) | ![White hangar, tower hangar and the town of Borshchiv](docs/field.jpg) |

The ground imagery, the town and the vegetation around the airfield come from other add-ons (XP Map Enhancement, simHeaven and others). The aircraft on the runway and some of the parked ones are not part of the package.

**Microsoft Flight Simulator 2024**

![Airfield from the air in MSFS 2024: runway, three hangars and the gravel yard](docs/msfs_overview.jpg)

| | |
|---|---|
| ![Hangar with raised gate and the control tower behind its ridge in MSFS](docs/msfs_tower.jpg) | ![Rear of the hangar with the tower in MSFS](docs/msfs_tower_back.jpg) |
| ![White hangar with a Cessna 172 inside in MSFS](docs/msfs_white_hangar.jpg) | ![White hangar from the side in MSFS](docs/msfs_hangars.jpg) |
| ![Grey east hangar with closed gate in MSFS](docs/msfs_east_hangar.jpg) | ![Yellow Cessna 172 on the gravel yard in MSFS](docs/msfs_yard.jpg) |
| ![Runway 12 without markings in MSFS](docs/msfs_runway12.jpg) | ![White hangar, tower hangar and the town of Borshchiv in MSFS](docs/msfs_field.jpg) |
| ![Tower hangar at sunset in MSFS](docs/msfs_dusk.jpg) | |

The three parked Cessna 172s, two white with blue and one yellow, are part of the package. The other aircraft are not: MSFS parks its own on the stands.

## In the scenery

- **Tower hangar**: concrete panel walls, a folding gate raised as a canopy, and the tower with its balcony and open roof. Inside, the tower stands on steel posts
- **White hangar** with a steel frame, open gate and a parked Cessna 172
- **East hangar** in grey corrugated steel, gate closed
- Fuel tank and drums, windsock, power line, concrete panel wall, gravel aprons and yard

What is estimated or assumed:

- Dimensions come from photographs and satellite imagery, not from measurements.
- The length of the tower hangar, 15.3 m, and the position of the tower, 1.2 m off the ridge line, are calculated from three photographs.
- No photograph shows the rear wall of the tower hangar. It is plain.
- The white and east hangars were located on Sentinel-2 imagery and can be a few metres off.
- No photograph of the east hangar was found, so its look is assumed.

In X-Plane the static aircraft and cars come from the simulator's library, so their type can differ between installations.

## Install

Download the file for your simulator from the [latest release](https://github.com/501NotImplemented/ZB3P_Borshchiv_Scenery_Pack/releases/latest). If you have an older copy, replace the folder completely.

### X-Plane 12

1. Unpack the `Borshchiv_Scenery_Pack` folder from `ZB3P_Borshchiv_XPlane12_<version>.zip` into `X-Plane 12/Custom Scenery`.
2. Install the `masts` module of [UA_Airfields_Library](https://github.com/501NotImplemented/UA_Airfields_Library/releases/latest) 1.0.1 or newer (11 MB), also into `Custom Scenery`.
3. Restart X-Plane and search for **Borshchiv** or `XUK001J`. In `scenery_packs.ini` keep the airfield above simHeaven, orthophotos and meshes.

### MSFS 2024

1. Unpack the `uaairfields-airport-zb3p` folder from `ZB3P_Borshchiv_MSFS2024_<version>.zip` into the `Community` folder.
2. Restart the simulator and look for **ZB3P** on the map. No libraries are needed.

MSFS 2024 has no airfield at Borshchiv, so this package adds a new one.

## Differences in the MSFS version

The MSFS version is generated from the X-Plane one, so the layout is the same. Some parts cannot be copied as they are:

| In X-Plane | In MSFS |
|---|---|
| Objects and fences of the standard X-Plane library | Similar objects from UA_Airfields_Library, or simple models made for this package, in the same places |
| Cars from the X-Plane library | Present-day cars of MSFS 2024 itself. At night the simulator turns their lights on |
| Static aircraft from the X-Plane library | Cessna 172P converted from FlightGear, white with a blue stripe or yellow |
| Bushes | MSFS vegetation of a similar kind; the exact plants differ |
| Elevation 873 ft (from the X-Plane airport data) | 882 ft, to match the MSFS terrain. The ground under the tower hangar and the east hangar is levelled |
| Layout aligned with Esri imagery | Moved 2.0 m west and 0.4 m north to match the Bing imagery of MSFS |

Not carried over: the worn tracks in the grass. The hangars and the runway have no lights. Taxi routes for AI and ATC are included but have not been tested.

## Repository

- `X-Plane 12/Borshchiv_Scenery_Pack`: the ready pack with its WED project (`earth.wed.xml`)
- `MSFS 2024/ua-airfields-zb3p`: the project for the MSFS 2024 SDK. Build it with `fspackagetool ua-airfields-zb3p.xml`; the built package is in the release only.

## Licence

GNU GPL version 3, see [LICENSE](LICENSE), except the parts of other authors listed in [CREDITS.md](CREDITS.md).
