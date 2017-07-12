
## 1. Hurricane Sandy Data Collection
3M tweets from [Map of data collection](http://epic.cs.colorado.edu/Twitter-Movement-Derivation/dataset#7.15/39.783/-73.623).

This includes data from 144,728 users.

Raw GNIP data located at `/data/chime/MovementDerivationGeoGNIP/VulnerableLocations`. These data are separated into 6 different requests. (`vulnerable_locations2 - 7`)



| Region         | Users with at least 3 tweets | Geo Collection Location | GeoVulnerable Users? |
|----------------|------------------------------|-------------------------|----------------------|
| NYC - [Zone A](http://www.townsendjennings.com/geo/?src=http://epic-analytics.cs.colorado.edu:9000/jennings/geovulnerable_geoms/NYC_ZoneA.geojson&load=false#9.99/40.6820/-73.9107) | 6,872 | `/data/chime/geo2/NYC/ZoneA` | [75](https://docs.google.com/spreadsheets/d/1MvuhE3fb4cyMOs_mAbR4oGNWTS-feSIZpK-8zzzsum4/edit#gid=2035230902) |
| NYC - [Zone B](http://www.townsendjennings.com/geo/?src=http://epic-analytics.cs.colorado.edu:9000/jennings/geovulnerable_geoms/NYC_ZoneB.geojson&load=false#9.99/40.6820/-73.9107) | 15,500 | `/data/chime/geo2/NYC/ZoneB` | (Holding off) |
| NYC - [Zone C](http://www.townsendjennings.com/geo/?src=http://epic-analytics.cs.colorado.edu:9000/jennings/geovulnerable_geoms/NYC_ZoneC.geojson&load=false#9.99/40.6820/-73.9107) | 18371 | `/data/chime/geo2/NYC/ZoneC` | (Holding off) |
| NJ  - [Atlantic City](http://www.townsendjennings.com/geo/?src=http://epic-analytics.cs.colorado.edu:9000/jennings/geovulnerable_geoms/NJ_AtlanticCity.geojson#8.83/39.4199/-74.3570)      | 1,697 | `/data/chime/geo2/NJ/AtlanticCity` | [37](https://docs.google.com/spreadsheets/d/1VNJIM618wuJgcTUbB4jufai7Cg3Hb3rZ1xTVMxfgx2I/edit#gid=0) |
| NJ  - [Brigantine](http://www.townsendjennings.com/geo/?src=http://epic-analytics.cs.colorado.edu:9000/jennings/geovulnerable_geoms/NJ_Brigantine.geojson#8.83/39.4199/-74.3570)        | 109 | `/data/chime/geo2/NJ/Brigantine` | [7](https://docs.google.com/spreadsheets/d/1VNJIM618wuJgcTUbB4jufai7Cg3Hb3rZ1xTVMxfgx2I/edit#gid=1658336838) | 
| NJ  - [Central Interior](http://www.townsendjennings.com/geo/?src=http://epic-analytics.cs.colorado.edu:9000/jennings/geovulnerable_geoms/NJ_CentralInterior.geojson#8.83/39.4199/-74.3570)   | 936 | `/data/chime/geo2/NJ/CentralInterior` | [43](https://docs.google.com/spreadsheets/d/1VNJIM618wuJgcTUbB4jufai7Cg3Hb3rZ1xTVMxfgx2I/edit#gid=2065571756) |
| NJ  - [Northern Barrier](http://www.townsendjennings.com/geo/?src=http://epic-analytics.cs.colorado.edu:9000/jennings/geovulnerable_geoms/NJ_NorthernBarrier.geojson#7.85/40.022/-73.754)     | 3,279 | `/data/chime/geo2/NJ/NorthernBarrier` | [72](https://docs.google.com/spreadsheets/d/1VNJIM618wuJgcTUbB4jufai7Cg3Hb3rZ1xTVMxfgx2I/edit#gid=1561609074) |
| NJ  - [Northern Interior](http://www.townsendjennings.com/geo/?src=http://epic-analytics.cs.colorado.edu:9000/jennings/geovulnerable_geoms/NJ_NorthernInterior.geojson#9.13/39.7457/-73.9839)  | 1,372 | `/data/chime/geo2/NJ/NorthernInterior` |  [48](https://docs.google.com/spreadsheets/d/1VNJIM618wuJgcTUbB4jufai7Cg3Hb3rZ1xTVMxfgx2I/edit#gid=1030241297) | 
| NJ  - [Southern Barrier](http://www.townsendjennings.com/geo/?src=http://epic-analytics.cs.colorado.edu:9000/jennings/geovulnerable_geoms/NJ_SouthernBarrier.geojson#9.13/39.2025/-74.4508)   | 1,000 | `/data/chime/geo2/NJ/SouthernBarrier` | [24](https://docs.google.com/spreadsheets/d/1VNJIM618wuJgcTUbB4jufai7Cg3Hb3rZ1xTVMxfgx2I/edit#gid=378514204) |

The contents of these folders are full GNIP format `geojsonl` files of the geo located collection. These are synonymous with `stage0`, meaning that the next step is to feed these directories into `stage1` for geographic clustering

*Note*: These are not mutually exclusive, especially in New York City. Users can exist in more than one of these folders.

## 2. Hurricane Matthew Data Collection

This includes data from > 33,000 Users, filtered down to the following:

| Region         | Users with at least 3 tweets | Geo Collection Location | GeoVulnerable Users? |
|----------------|------------------------------|-------------------------|----------------------|
| FL  - [Brevard County (ZoneA)](http://www.townsendjennings.com/geo/?src=http://epic-analytics.cs.colorado.edu:9000/jennings/geovulnerable_geoms/FL_Brevard_ZoneA.geojson#8.93/28.3073/-80.6517)      | 737 | `/data/chime/geo2/FL/brevard_zone_a` | [users](https://docs.google.com/spreadsheets/d/1i07O08LnFdlIFLPRqhgGJMoVm4U7Dq1O0s2vQ8hnQY4/edit#gid=1252920606)
| FL  - [Duvall County](http://www.townsendjennings.com/geo/?src=http://epic-analytics.cs.colorado.edu:9000/jennings/geovulnerable_geoms/FL_DuvallCounty.geojson#8.62/30.2313/-81.6316)          | 2,467   | `/data/chime/geo2/FL/duvall_county` | [users](https://docs.google.com/spreadsheets/d/1i07O08LnFdlIFLPRqhgGJMoVm4U7Dq1O0s2vQ8hnQY4/edit#gid=1129962801)
| FL  - [Indian, Martin, Lucie Counties](http://www.townsendjennings.com/geo/?src=http://epic-analytics.cs.colorado.edu:9000/jennings/geovulnerable_geoms/FL_Indian_Martin_Lucie_Counties.geojson#6.55/27.756/-80.099)   | 440   | `/data/chime/geo2/FL/indian_martin_lucie_counties` | [users](https://docs.google.com/spreadsheets/d/1i07O08LnFdlIFLPRqhgGJMoVm4U7Dq1O0s2vQ8hnQY4/edit#gid=509315873)
| FL  - [Martin, Palm Beach Counties](http://www.townsendjennings.com/geo/?src=http://epic-analytics.cs.colorado.edu:9000/jennings/geovulnerable_geoms/FL_Martin_Palm_Beach_Counties.geojson#8.57/26.5367/-79.7688)      | 1,992 | `/data/chime/geo2/FL/martin_palm_beach_counties` | [users](https://docs.google.com/spreadsheets/d/1i07O08LnFdlIFLPRqhgGJMoVm4U7Dq1O0s2vQ8hnQY4/edit#gid=2034638888) 
| FL  - [Martin, Palm Beach Counties (Inland)](http://www.townsendjennings.com/geo/?src=http://epic-analytics.cs.colorado.edu:9000/jennings/geovulnerable_geoms/FL_Martin_Palm_Beach_Counties_Inland.geojson#8.14/26.8438/-80.2398)      | 14 | `/data/chime/geo2/FL/martin_palm_beach_counties_inland` | [users](https://docs.google.com/spreadsheets/d/1i07O08LnFdlIFLPRqhgGJMoVm4U7Dq1O0s2vQ8hnQY4/edit#gid=493670874)
| FL  - [Volusia County](http://www.townsendjennings.com/geo/?src=http://epic-analytics.cs.colorado.edu:9000/jennings/geovulnerable_geoms/FL_Volusia_County.geojson#8.44/29.1911/-80.9542)   | 799   | `/data/chime/geo2/FL/volusia_county` | [users](https://docs.google.com/spreadsheets/d/1i07O08LnFdlIFLPRqhgGJMoVm4U7Dq1O0s2vQ8hnQY4/edit#gid=9612936) |