# Renewable Energy Site Screening Tools

**Two free, installable desktop tools that screen renewable-energy sites in Korea, built only on open-source GIS and public data.**

| Tool | What it does |
|---|---|
| **A. PSHSite v2.4**: Pumped Storage Site Analysis | Draw upper and lower reservoirs on terrain data. Get storage volume, head and installed capacity, and check the key siting requirements. |
| **B. WindSiting v2.0**: Offshore Wind Site Analysis | Screen all Korean waters on a 5 km grid. For a chosen site, get exclusion checks, a 100-point score, a grid connection and annual energy production. |

Both tools follow the same workflow, **input → calculation → assessment → report**. Both install from a single `.exe` file, with no Python or commercial GIS required.

> Developed as a Capstone Design project (SOC Comprehensive Design), Dept. of Civil Engineering, University of Seoul, 2026.

---

## Download

**[⬇ Download the latest installers (Releases)](../../releases/latest)**

| | A. Pumped storage | B. Offshore wind |
|---|---|---|
| Installer | `PSHSite_Setup_2.4.exe` | `WindSiting_Setup_2.0.exe` (about 1.25 GB) |
| OS | Windows 10 / 11, 64-bit | Windows 10 / 11, 64-bit |
| Python | Not required | Not required |

After installing, start each app from its desktop icon.

> **"Windows protected your PC" warning?** The installers are not code-signed, so Windows SmartScreen may show this message. Click **More info → Run anyway**.

---

## A. Pumped Storage Site Analysis (PSHSite)

<img width="1400" height="851" alt="image" src="https://github.com/user-attachments/assets/ac807f7a-9acc-44a1-9338-dc3ed6aa3330" />

### How it works
1. **Load terrain.** Open DEM tiles (`.img`) from the National Geographic Information Institute. Several tiles are merged automatically.
2. **Draw the reservoirs.** Draw the upper and lower reservoirs with dam-axis, seed-point or polygon tools.
3. **Set water levels.** Adjust the full and low water levels with sliders; everything recalculates instantly.
4. **Add the waterway.** Enter the waterway route, connection point and substation.
5. **Review and export.** Review the results, constraint layers, grid connection and assumptions, then export a **Word report**.

### What it calculates
- **Reservoir area and volume** at every water level, giving the height–area–volume curve.
- **Effective head** during combined operation of the two reservoirs.
- **Head loss** in the waterway (Darcy–Weisbach), with the pipe size set from economic velocity. The waterway layout (inclined shaft, or horizontal tunnel–vertical shaft) is chosen automatically.
- **Stored energy and installed capacity.**
- **Tunnel rock cover check.** Sections with too little cover are flagged for lining.

### Siting check
| Requirement | Threshold |
|---|---|
| Installed capacity | ≥ 400 MW |
| Head | ≥ 250 m |
| Geology | Sound rock, no faults nearby |

- **Hazard and environmental maps:** landslide risk, ecological zoning, environmental assessment, water-source and Baekdudaegan protected areas. These are overlaid on the reservoirs, dams and waterway and flagged as *warning* or *caution*.
- **Grid connection:** the nearest substation at the required voltage (default 345 kV), by straight-line distance and by least-cost route.

### Example (demo terrain)
| Item | Result |
|---|---|
| Installed capacity | **2,022 MW** (6-hour generation) |
| Mean gross head | **509.5 m** |
| Assessment | Capacity and head met. A fault lies within 100 m, so the site **does not meet the requirements** and needs relocation. |

---

## B. Offshore Wind Site Analysis (WindSiting)

<img width="1456" height="819" alt="image" src="https://github.com/user-attachments/assets/99e13e40-81b0-435f-8f60-7efa05986bfa" />

### 1. Nationwide screening
- **Grid:** Korean waters (territorial sea, internal waters and EEZ) are divided into **10,851 cells of 5 km**.
- **Scoring:** every cell is scored automatically and shown as a colour map and a ranked list (CSV export).
- **Next step:** click a cell to open it in site-evaluation mode.

<img width="830" height="760" alt="image" src="https://github.com/user-attachments/assets/c0e5da9a-c940-42f9-978f-4776963927eb" />

### 2. Site evaluation
Define a site by drawing a polygon, entering corner coordinates or loading a turbine layout file. The app checks it in two stages:
- **8 exclusion criteria.** If any one applies (e.g. a protected area, a shipping lane or a depth limit), the site is ruled out regardless of score.
- **14 evaluation items, 100 points.** Site 35, environment 30, construction 35.

Turbines are laid out automatically, choosing the layout and rotation that give the highest annual energy production (AEP).

### 3. Grid connection
- **Substation choice:** the best substation is picked by cable length and expected connection date.
- **Capacity check:** the substation's spare capacity is also checked.

### 4. Energy yield
| Step | What it means |
|---|---|
| Wind data | 10 years of ERA5 reanalysis (a European global weather dataset), scaled to hub height |
| Measurement correction | ERA5 is adjusted using KMA ocean buoys within 60 km |
| Wake loss | Energy lost when upstream turbines slow the wind for those behind them. Three models are compared: **TurbOPark**, **Bastankhah** and **Jensen** |
| Other losses | Availability, electrical, turbine performance, environmental and curtailment losses, estimated automatically following IEC international guidance |

### 5. Map layers and output
- **Map layers:** 32 layers in 10 categories, including shipping, fisheries, protected areas, existing facilities and seabed.
- **Reports:** an A4 report (PDF) and an Excel export. Candidate sites can be saved and compared.
- **Sources:** the *Data* tab lists the source, licence and reference date of every layer.

### Example: west of Uido, Sinan, Jeollanam-do
| Item | Result |
|---|---|
| Site | 54.9 km², 15 MW × 31 turbines (465 MW), monopile |
| Score | **82.7 / 100**, conditionally suitable |
| Exclusion check | 7 of 8 passed, 1 partially overlapped |
| Grid connection | Anjwa 154 kV substation, about 44.2 km of cable, expected connection June 2033 |
| Net AEP | **1,408.1 GWh/yr** (net capacity factor 34.6 %) |

### Validation
| Test | Compared with | Result |
|---|---|---|
| Wind measurements | 9 met masts, 22 measurement heights | Mean error in long-term wind speed **0.93 %** |
| Commercial software | windPRO, same inputs | Wind speed within **0.3 %**, wake loss within **1 %p** |
| Operating wind farms | Planned capacity factors of 5 wind farms | Mean absolute difference **2.2 %p** |
| Nationwide screening | 24 existing or planned project sites | **19 / 24** scored as viable for development |

---

## Data and libraries

**Pumped storage data:**
- National Geographic Information Institute DEM
- KIGAM digital geological maps
- Korea Forest Service landslide risk maps
- National Institute of Ecology ecological zoning maps
- Environmental Assessment Maps
- VWorld

**Offshore wind data:**
- ECMWF ERA5
- KMA ocean buoys
- Korea Hydrographic and Oceanographic Agency
- Ministry of Oceans and Fisheries
- Global Fishing Watch

**Both tools:**
- Base map: OpenStreetMap contributors
- Libraries: MapLibre, Leaflet and PyWake

Some data are fetched with an API key and are not bundled in the installers.

## Notice
Both tools are for **preliminary screening only**. Results must be confirmed by detailed surveys, wind measurement, field investigation, environmental impact assessment and permitting review.
