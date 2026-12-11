# Renewables-Climate Mart

The Renewables-Climate Mart is an analytical data mart modelling the renewable energy generation portfolio of a German energy provider using publicly available data.

The project integrates corporate structures, renewable energy assets, historical electricity generation profiles and regional weather observations into a dimensional data model implemented in DuckDB.

It provides a unified data foundation for analysing:

- Portfolio composition and development
- Installed generation capacity and geographic distribution
- Electricity generation across energy sources and time periods
- Relationships between electricity generation, installed capacity and weather conditions

The portfolio is based on publicly available corporate information from enercity and its associated companies. For analytical purposes, the portfolio is represented under the fictional company name "Electricville".

While the underlying asset and weather information is derived from publicly available sources, asset-level electricity generation figures are modelled rather than directly measured. This is an independent project and is not affiliated with enercity.

## Project Scope

The Renewables-Climate Mart was developed as a small-scale data engineering project with a short development cycle. Its purpose was to revisit dimensional data modelling concepts and provide a demonstration dataset for a research prototype of a natural language database interface (NLIDB).

The ETL pipeline is implemented using Jupyter Notebooks and automated through Papermill, enabling rapid development, transparent documentation and reproducible processing of a defined historical dataset.

The focus is on data integration, dimensional modelling and analytical processing rather than continuous data ingestion, incremental loading and production-oriented orchestration.

## Analytical Examples

### Geographic Distribution of Generation Capacity

Analysis of installed generation capacity across Germany by energy source, operator and geographic location.

![Generation Capacity Map](images/example_capacity_map.png)

**Key Insight:** The portfolio exhibits distinct regional clusters, with the largest installed wind energy capacities concentrated in northern and eastern Germany. Biomass and solar installations complement the portfolio through a broader geographic distribution.

### Renewable Energy Mix

Analysis of the annual electricity generation mix across wind, solar, biomass and hydropower.

![Renewable Energy Mix](images/example_energy_mix.png)

**Key Insight:** Wind energy (55.2%) and biomass (42.2%) account for approximately 97% of the modelled renewable electricity generation in 2025. Despite its growing contribution, solar energy remains a relatively small component of the generation mix.

### Year-over-Year Generation Development

Comparison of monthly electricity generation between 2024 and 2025 across individual energy sources, including absolute and relative growth.

![YoY Generation Development](images/example_yoy_generation.png)

**Key Insight:** Total modelled renewable electricity generation increased by 17.1% between 2024 and 2025. Biomass accounted for the largest absolute increase (+325 GWh), while solar energy recorded the strongest relative growth (+108.7%). Wind energy generation declined slightly (-1.3%) and exhibited substantial monthly fluctuations.

## Data Sources

The data mart combines publicly available information from four sources.

| Source | Data | Purpose |
|---|---|---|
| [enercity Annual Report 2024](https://www.enercity.de/konzern/downloads/enercity-konzernabschluss-2024.pdf), [enercity Annual Report 2025](https://www.enercity.de/konzern/downloads/enercity-konzernabschluss-2025.pdf) | Subsidiaries, associated companies and annual generation figures | Definition of the renewable energy portfolio |
| German Market Master Data Register (MaStR) | Generation assets, installed capacity, commissioning dates and operators | Asset and company master data |
| SMARD | Historical electricity generation by energy source and TSO region | Modelling daily electricity generation |
| Open-Meteo | Temperature, wind speed, solar radiation and surface pressure | Calculation of regional weather indicators |

The MaStR data is based on the export dated 2026-01-01.

SMARD generation profiles cover the four German transmission system operator (TSO) regions: 50Hertz, Amprion, TenneT and TransnetBW.

A supplementary geographic reference dataset (`cities_with_tso_and_coords.csv`) was generated with the assistance of Google Gemini to assign federal states and TSO regions and to substitute missing MaStR coordinates with city-level coordinates. The generated geographic information has not been independently validated.

### Data Licensing and Attribution

- **[Marktstammdatenregister](https://www.marktstammdatenregister.de/MaStR/Datendownload)** – Bundesnetzagentur, Datenlizenz Deutschland – Namensnennung – Version 2.0.
- **[SMARD](https://www.smard.de/home/datennutzung)** – Bundesnetzagentur, Creative Commons Attribution 4.0 International (CC BY 4.0).
- **[Open-Meteo](https://open-meteo.com/en/license)** – Creative Commons Attribution 4.0 International (CC BY 4.0).

The source data has been filtered, transformed, combined and partially aggregated for analytical purposes. Asset-level electricity generation figures have been modelled and do not represent actual measured generation.

## Data Model

The data mart follows a dimensional modelling approach, consisting of five dimension tables and two fact tables.

```mermaid
erDiagram
    dim_company_h ||--o{ dim_asset : company_id
    dim_area_h ||--o{ dim_asset : area_id
    dim_energy_source_h ||--o{ dim_asset : energy_source_id
    dim_date ||--o{ dim_asset : commissioning_date_id

    dim_asset ||--o{ fact_generation_daily : asset_id
    dim_date ||--o{ fact_generation_daily : date_id

    dim_area_h ||--o{ fact_weather_daily : area_id
    dim_date ||--o{ fact_weather_daily : date_id

    dim_company_h {
        INTEGER company_id PK
        VARCHAR company_name
        VARCHAR parent_company
        VARCHAR company_level
    }

    dim_area_h {
        INTEGER area_id PK
        VARCHAR zipcode
        VARCHAR city
        VARCHAR state
        VARCHAR tso_region
        DOUBLE latitude
        DOUBLE longitude
    }

    dim_energy_source_h {
        INTEGER energy_source_id PK
        VARCHAR energy_source_name
        VARCHAR energy_source_group
    }

    dim_date {
        INTEGER date_id PK
        DATE date
        INTEGER day_of_year
        VARCHAR weekday
        INTEGER weekday_num
        INTEGER week_iso
        VARCHAR month_name
        INTEGER month
        INTEGER quarter
        INTEGER year
        VARCHAR season
        BOOLEAN is_weekend
        BOOLEAN is_holiday
        BOOLEAN is_workday
    }

    dim_asset {
        INTEGER asset_id PK
        INTEGER company_id FK
        INTEGER area_id FK
        INTEGER energy_source_id FK
        INTEGER commissioning_date_id FK
        VARCHAR asset_name
        DOUBLE generation_capacity_MW
    }

    fact_generation_daily {
        INTEGER date_id FK
        INTEGER asset_id FK
        DOUBLE generation_MWh
    }

    fact_weather_daily {
        INTEGER area_id FK
        INTEGER date_id FK
        DOUBLE avg_temperature_C
        DOUBLE avg_wind_power_density_W_per_m2
        DOUBLE total_solar_irradiation_kWh_per_m2
    }
```

### Dimensions

| Table | Description |
|---|---|
| `dim_company_h` | Corporate and operator hierarchy |
| `dim_area_h` | Geographic locations and TSO regions |
| `dim_energy_source_h` | Classification of energy sources |
| `dim_date` | Calendar and time-related attributes |
| `dim_asset` | Renewable generation assets and their installed capacities |

### Fact Tables

| Table | Granularity | Measures |
|---|---|---|
| `fact_generation_daily` | Asset per day | Estimated electricity generation (MWh) |
| `fact_weather_daily` | Geographic area per day | Temperature, wind power density and solar irradiation |

## Project Structure

```text
.
├── notebooks/
│   ├── 01_extract_renewable_genUnits_from_mastr.ipynb
│   ├── 02_build_dimension_tables.ipynb
│   ├── 03_build_generation_fact_table.ipynb
│   ├── 04_build_weather_fact_table.ipynb
│   └── 05_load_mart_to_duckdb.ipynb
├── data/
│   ├── raw/
│   ├── interim/
│   └── processed/
├── database/
│   └── renewables_climate_mart.duckdb
├── images/
├── run_pipeline.py
├── run_full_pipeline.py
└── requirements.txt
```

## ETL Pipeline

The ETL pipeline consists of five processing stages, implemented as Jupyter Notebooks.

```mermaid
flowchart TD
    A[Corporate Annual Report] --> E
    B[MaStR] --> E
    E[01 - Extract Renewable Assets] --> F[02 - Build Dimension Tables]
    K[Geographic Reference Data] --> F
    C[SMARD] --> G
    D[Open-Meteo] --> H
    A --> G
    F --> G[03 - Build Generation Fact Table]
    F --> H[04 - Build Weather Fact Table]
    F --> I
    G --> I
    H --> I
    I[05 - Load and Validate] --> J[(DuckDB Data Mart)]
```

### 01 – Extract Renewable Electricity Generation Units

Extracts relevant renewable electricity generation units and market actors from the MaStR export based on the defined corporate portfolio.

### 02 – Build Dimension Tables

Transforms and harmonizes the extracted data to create the company, area, energy source, date and asset dimensions. A supplementary geographic reference dataset is used to enrich location attributes and substitute missing coordinates.

### 03 – Build Daily Generation Fact Table

Models daily asset-level electricity generation using installed capacity, commissioning dates, annual generation targets and TSO-specific generation profiles.

### 04 – Build Weather Fact Table

Retrieves historical weather observations from Open-Meteo and aggregates hourly observations into daily weather indicators.

### 05 – Load Mart to DuckDB

Creates the dimensional schema in DuckDB, loads all dimension and fact tables, validates the resulting data mart and stores the final database instance.

## Modelling Assumptions and Limitations

The data mart combines observed source data with modelled electricity generation figures.

- Generation asset characteristics are derived from publicly available master data.
- Daily asset-level electricity generation is estimated using annual generation targets, installed capacities and regional generation profiles.
- Weather indicators are calculated from historical meteorological observations.
- A fixed random seed is used during asset-level generation allocation to ensure reproducibility.

The resulting dataset supports exploratory and analytical use cases but does not represent actual measured electricity generation or operational performance at asset level.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Data extraction and transformation |
| SQL | Data modelling and analytical queries |
| DuckDB | Analytical database |
| Jupyter Notebooks | ETL development and documentation |
| Pandas | Data processing |

## Requirements

Install the required packages:

```bash
pip install -r requirements.txt
```

## Build the Data Mart

To rebuild the DuckDB mart from the included project data, run:

```bash
python run_pipeline.py
```

To execute the complete pipeline and recreate the data mart from scratch, including MaStR extraction, run:

```bash
python run_full_pipeline.py
```

**Note:** The full pipeline requires external source files that are not included in this repository, including the German Market Master Data Register (MaStR) XML export. These files must be downloaded separately and placed in the appropriate `data/raw/` directories before execution.

## Output

Running the pipeline produces the processed CSV tables and the final DuckDB database.

```text
data/processed/
├── dim_company_h.csv
├── dim_area_h.csv
├── dim_energy_source_h.csv
├── dim_date.csv
├── dim_asset.csv
├── fact_generation_daily.csv
└── fact_weather_daily.csv

database/
└── renewables_climate_mart.duckdb
```

The DuckDB database contains the complete Renewables-Climate Mart and can be queried directly using DuckDB, Python, BI tools, or natural-language-to-SQL systems.

## Project Background

The Renewables-Climate Mart was originally developed as a demonstration dataset for a Retrieval-Augmented Generation (RAG) based Natural Language Interface to Databases (NLIDB), designed and evaluated as part of my master's thesis.

Following the completion of the research project, the cloud infrastructure required to operate the prototype is no longer maintained. The accompanying project presentation documents the architecture, functionality and evaluation of the research prototype and provides interactive versions of selected analytical examples.

[Master's Thesis – Project Presentation](https://rag-nlidb.streamlit.app/)