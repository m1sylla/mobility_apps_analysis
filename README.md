# mobility_apps_analysis
Smart Mobility Applications security weakness analysis
# APKHunt Analysis Results of 1,630 Mobility & Transportation APKs (JSON)

[![DOI](https://zenodo.org)](https://doi.org/10.5281/zenodo.24762651)
[![License: CC BY 4.0](https://shields.io)](https://creativecommons.org)

A curated dataset of **1,630 static security analysis JSON reports** (13.4 GB) generated using **[APKHunt](https://github.com)** (an OWASP MASVS static code analysis tool for Android applications). The analyzed APKs span **10 global mobility, transit, and connected-vehicle sectors**.

## 📦 Download the Full Dataset (13.4 GB)
Due to GitHub's repository size limits, the complete collection of 1,630 JSON scan reports is permanently archived on Zenodo:

* **Zenodo Repository:** [https://doi.org/10.5281/zenodo.24762651](https://doi.org/10.5281/zenodo.24762651)
* **Total Files:** 1,630 `.json` scan outputs (approx. 1–12.5 MB per file)
* **Total Size:** 13.4 GB

## 🔍 Browse & Search All 1,630 Analyzed Apps
Before downloading the 13.4 GB archive, you can search all 1,630 Android package names, report file sizes, and mobility categories directly in your browser:
* 👉 **[Open Searchable App Index (`reports_index.csv`)](./reports_index.csv)** *(Use GitHub's search bar at the top of the table to filter by package name or category).*

## 📁 Dataset Categories
The 1,630 APKHunt JSON reports are organized into 10 mobility domains matching the `Subfolder` column in `reports_index.csv`:

| Mobility Category | Example Analyzed Apps |
| :--- | :--- |
| **Ride-hailing, Taxi & Carpooling** | Uber, Lyft, DiDi, Grab, Gojek, Bolt, Ola, Waymo, Zoox, Cabify, Careem |
| **Public Transit & Commuter Services** | MTA, TfL, DB Navigator, SBB, BART, Delhi Metro, Seoul Metro, Transit |
| **Fleet, Logistics & Delivery** | Samsara, Geotab, Wialon, Lalamove, KeepTruckin, TomTom Business |
| **EV Charging** | PlugShare, ChargePoint, IONITY, EVgo, Electrify America, ABRP, Monta |
| **Micromobility & Bike/Scooter Sharing** | Lime, Bird, Tier, Voi, Dott, Spin, Citi Bike, HelloBike |
| **Navigation, Traffic & Road Services** | Google Maps, Waze, HERE WeGo, Sygic, Baidu Map, Yandex Maps, ViaMichelin |
| **Vehicle Companion & Driving** | Tesla, BMW Connected, Porsche, Volkswagen WeConnect, Android Auto, Viper |
| **Parking** | ParkMobile, SpotHero, EasyPark, PayByPhone, RingGo, ParkWhiz |
| **Car Sharing & Rental** | Sixt, Free2Move, Car2Go, Avis, Enterprise Commute, Vay |
| **Multimodal Mobility & MaaS** | Citymapper, Moovit, Trafi, Whim/Maasify, TripGo |

## 🐍 Quick Start: Loading Reports in Python
Each file is named after its Android package identifier (with dots replaced by underscores, e.g., `com_ubercab.json`). You can load and inspect any report in Python:

```python
import json
import pandas as pd

# 1. Filter the index for a specific category
index_df = pd.read_csv("reports_index.csv")
ev_apps = index_df[index_df["Subfolder"] == "EV Charging"]
print(f"Found {len(ev_apps)} EV Charging app reports.")

# 2. Load an individual APKHunt JSON report (after downloading from Zenodo)
with open("com_xatori_Plugshare.json", "r", encoding="utf-8") as f:
    report = json.load(f)

print(report.keys())
```
<!-- 
## 📝 How to Cite
If you use this dataset in your research, please cite the Zenodo record:

> Sylla, M. (2026). *APKHunt analysis results of 1630 APKs in JSON* (Version v1) [Data set]. Florida Polytechnic University / Zenodo. https://doi.org/10.5281/zenodo.24762651
-->

## ⚖️ License
This dataset is licensed under the **[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org)** license.
