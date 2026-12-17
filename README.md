# SaferStreetsNYC: Who Actually Got Safer on New York City Streets?

An interactive Tableau data story on traffic safety in NYC from 2018 to 2025. It looks at two major policy changes, **24/7 school-zone speed cameras (August 2022)** and **congestion pricing (January 2025)**, and asks who actually benefited.

Built from 1.1 million police-reported crashes (January 2018 – November 2026) plus speed-camera ticket and congestion-zone traffic data.

![Final story](images/Final_Story_Who_Got_Safer.png)

## Findings

**1. Deaths fell to a record low, but injuries stalled.** NYPD-reported deaths fell from about 300 a year to 229 in 2025. NYC DOT's own count, 205, is the lowest since 1910. People injured per month have barely moved since 2021.

**2. Fewer crashes, not safer crashes.** Crashes fell 63% from 2018 to 2025 (231,564 → 85,560), but people injured or killed fell only 20%. Injuries per 1,000 crashes more than doubled (268 → 583), starting when the pandemic emptied the streets in 2020.

**3. Speed cameras: a real but small effect.** After cameras went 24/7, injuries in the newly covered hours (overnight and weekends) fell 4.7%, while weekday daytime injuries rose 3.6%. Camera tickets jumped 41% (4.67M → 6.58M).

**4. Congestion pricing cut minor crashes, not injury crashes.** Inside the zone, property-damage-only crashes fell 4.3%, but injury and fatal crashes stayed flat (2,966 → 2,962). About 15 million vehicles still entered the zone every month.

**5. People outside cars carry more of the harm.** Motorists' share of the injured and killed fell from 74% to 70%, while pedestrians (18% → 20%) and cyclists (8% → 10%) rose. Crashes involving e-bikes, e-scooters or mopeds grew more than tenfold.

**6. Midtown is still the biggest hotspot.** The densest cluster of 2025 crashes that hurt pedestrians or cyclists sits inside the congestion zone. Other clusters are in central Brooklyn, the South Bronx and western Queens.

## Dashboards

| | |
|---|---|
| ![Headline](images/Dash_1_The_Headline.png) | ![Volume vs. severity](images/Dash_2_Volume_vs_Severity.png) |
| **The headline:** deaths vs. injuries over time | **Volume vs. severity:** crashes vs. injuries per 1,000 crashes |
| ![Speed cameras](images/Dash_3_Speed_Cameras.png) | ![Congestion pricing](images/Dash_4_Congestion_Pricing.png) |
| **Speed cameras:** before/after 24/7 enforcement | **Congestion pricing:** zone vs. rest of Manhattan |
| ![Who benefited](images/Dash_5_Who_Benefited.png) | ![Danger map](images/Dash_6_Danger_Map.png) |
| **Who benefited:** share of harm by road user | **Danger map:** 2025 pedestrian and cyclist crash density |

## Open it

Download `NYC_Street_Safety.twbx` and open it in [Tableau Desktop](https://www.tableau.com/products/desktop) or the free [Tableau Reader](https://www.tableau.com/products/reader). The packaged workbook includes its data. The map has Borough and Congestion-zone filters.

## Data

| File | Contents |
|---|---|
| `data/nyc_crashes_monthly.csv` | Monthly crashes, injuries and deaths by road user (pedestrian, cyclist, motorist) and micromobility, 2018–2025 |
| `data/nyc_ped_cyclist_crashes_2025.csv` | Every 2025 crash that injured or killed a pedestrian or cyclist, with coordinates and a congestion-zone flag |
| `data/camera_and_congestion_data.csv` | Before/after speed-camera windows, monthly camera tickets and congestion-zone vehicle entries |

**Sources:** [NYPD Motor Vehicle Collisions – Crashes](https://data.cityofnewyork.us/Public-Safety/Motor-Vehicle-Collisions-Crashes/h9gi-nx95) (NYC OpenData) · NYC Dept. of Finance Open Parking and Camera Violations · MTA Congestion Relief Zone Vehicle Entries (NY State Open Data) · NYC DOT.

**Data preparation:** monthly aggregation of the crash file, cleanup of messy NYPD vehicle-type labels to identify e-bikes, e-scooters and mopeds, and an approximate congestion-zone flag (Manhattan south of 60th St, from crash coordinates).

## Caveats

- Some of the rise in injuries per crash may come from fewer minor, no-injury crashes being reported to police after 2020.
- The camera network also grew after 2022, so ticket counts are only a rough signal of enforcement.
- The congestion zone is approximated from coordinates, and there are no pre-toll vehicle-entry counts.
- 507 crashes with no borough or ZIP code are hidden on the map.

## Tools

Tableau (dashboards, story, maps, calculated fields)
