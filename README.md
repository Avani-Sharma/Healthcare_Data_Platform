# 🏥 Healthcare Data Platform

An end-to-end **Medallion Architecture (Bronze → Silver → Gold)** data platform for healthcare analytics, built on **Azure Data Factory**, **Azure Data Lake Storage Gen2** and **Azure Synapse (serverless + dedicated SQL)**.

It ingests four healthcare sources (hospital cost reports, ICD-10 codes, FHIR patient/claims JSON and Medicare Part D prescriber data), standardises them into a star schema, and exposes business-ready views for claims, drug spend, facility utilisation and patient population analytics.

---

## 📊 Dashboard

![Healthcare Data Platform Dashboard](docs/dashboard.png)

> The interactive version lives in [`dashboard/healthcare_data_platform_dashboard.html`](dashboard/healthcare_data_platform_dashboard.html). Download the repo and open it in any browser (GitHub does not execute HTML, so use [htmlpreview.github.io](https://htmlpreview.github.io/?https://github.com/Avani-Sharma/Healthcare_Data_Platform/blob/main/dashboard/healthcare_data_platform_dashboard.html) or enable GitHub Pages to view it online).

**What the dashboard shows**

| Section | Description |
|---|---|
| **KPI strip** | Bronze rows ingested, Silver star-schema size, Gold claims & drug spend, cost per discharge and bed occupancy |
| **Claims by Diagnosis** | Spend, claim count and average cost per claim for the top ICD-10 diagnoses (`AGG_ClaimsByDiagnosis`) |
| **Cost per Discharge & Bed Utilisation** | Quarterly trend vs. target benchmark (`RPT_CostPerDischarge`, `AGG_FacilityUtilisation`) |
| **Drug Spend by Specialty** | Brand vs. generic spend, stacked or grouped (`AGG_DrugSpendBySpecialty`) |
| **Pharmacy Mix & Bed Occupancy** | Brand/generic split and per-facility occupancy (`RPT_TopDrugs`) |
| **Lineage explorer** | Click any node in the Bronze → Silver → Gold graph to inspect its schema, grain, upstream/downstream objects and SQL |
| **Filters & custom data** | Layer tabs, region and time-window filters, plus a *Load Custom Data* option for your own JSON/CSV |

> ⚠️ The numbers shown in the dashboard are **sample/illustrative values** for demonstrating the design; they are not computed live from the warehouse.

---

## 🏗️ Architecture

```
 Sources                 Ingestion (ADF)               Lake / Warehouse                      Consumption
┌──────────────┐      ┌───────────────────┐      ┌──────────────────────────────┐      ┌─────────────────┐
│ Hospital CSV │────▶ │ hospital_extract  │      │  ADLS Gen2  /Landing (Parquet)│      │                 │
│ ICD-10 TXT   │────▶ │ icd_extract       │────▶ │            │                 │      │  Dashboard /    │
│ Patient JSON │────▶ │ patient_main_*    │      │            ▼                 │      │  BI tools       │
│ Prescriber   │────▶ │ prescriber_extract│      │   BRONZE  external tables    │      │                 │
│ (MUP) CSV    │      └───────────────────┘      │            ▼                 │ ───▶ │  GOLD views &   │
└──────────────┘       Event triggers (BlobCreated)│   SILVER  dims + facts      │      │  reports        │
                                                  │            ▼                 │      └─────────────────┘
                                                  │   GOLD    aggregates/reports │
                                                  └──────────────────────────────┘
```

### Layers

| Layer | Purpose | Location |
|---|---|---|
| **Bronze** | Raw data exposed as Synapse external tables over Parquet/CSV in the lake | [`bronze layer/`](bronze%20layer) |
| **Silver** | Conformed star schema: 5 dimensions + 3 facts (SCD Type 2 style `eff_from` / `eff_to` / `is_current`) | [`silver layer/`](silver%20layer) |
| **Gold** | Business views: 4 aggregates + reports for BI | [`gold layer/`](gold%20layer) |

---

## 🔄 Ingestion pipelines (Azure Data Factory)

Each source has an **event-based trigger** that fires on `BlobCreated` in the storage account and runs the matching pipeline.

| Source | Trigger | Pipeline | What it does |
|---|---|---|---|
| Hospital cost report (`.csv`) | `hospital_trigger` | `hospital_extract` | Copy activity: CSV → Parquet |
| ICD-10-CM codes (`.txt`) | `icd_trigger` | `icd_extract` | Copy activity: TXT → Parquet |
| Prescriber / Medicare Part D (`.csv`) | `mup_trigger` | `prescriber_extract` | Copy activity: CSV → Parquet |
| Patient FHIR bundle (`.json`) | `patient_trigger` | `patient_main_pipeline` → `patient_dataflow_extract` | Get Metadata + ForEach, then runs the `patient_insurance_flow` mapping data flow |

### `patient_insurance_flow` (Mapping Data Flow)

1. Flatten the FHIR bundle `entry[]` array.
2. **Patient branch:** filter `Patient` resources, parse `birthDate`, derive `age_band` (`0-17`, `18-34`, `35-49`, `50-64`, `65+`).
3. **Claim branch:** filter `Claim` resources, extract insurer and patient reference, aggregate to the latest claim per patient.
4. Derive `insurance_tier`: *Premium* (Humana, UnitedHealthcare, Aetna), *Government* (Medicare, Medicaid), *Standard*, or *Unknown*.
5. Left-join patients to claims and write `final_combined_patient_insurance.csv`.

---

## 🗄️ Data model

**Dimensions (Silver)**

| Table | Source | Notes |
|---|---|---|
| `DIM_DATE` | Generated | Daily calendar 2015–2030 with year, quarter, month, weekend flag |
| `DIM_PATIENT` | `bronze.patient` | Gender, birth date, age band, insurance tier |
| `DIM_FACILITY` | `bronze.hospital` | Provider CCN, address, rural/urban type |
| `DIM_DIAGNOSIS` | `bronze.icd` | ICD-10 code, description, chapter, severity tier |
| `DIM_PHYSICIAN` | `bronze.prescriber` | NPI, name, specialty, state |

**Facts (Silver)**

| Table | Grain | Distribution |
|---|---|---|
| `FACT_CLAIMS` | One row per claim | `HASH(claim_id)` |
| `FACT_DRUG_SPEND` | One row per prescriber/drug record | `HASH(physician_sk)` |
| `FACT_CAPACITY` | One row per facility/period | `HASH(facility_sk)` |

**Gold views**

`AGG_ClaimsByDiagnosis` · `AGG_DrugSpendBySpecialty` · `AGG_FacilityUtilisation` · `RPT_CostPerDischarge` · `RPT_PatientPopulation` · `RPT_TopDrugs`

---

## 📁 Repository structure

```
Healthcare_Data_Platform/
├── bronze layer/          # External tables over the landing zone
├── silver layer/
│   ├── dimension tables/  # dim date / patient / facility / diagnosis / physician
│   └── fact tables/       # Fact Claims / Drug Spend / Capacity
├── gold layer/            # Aggregate and report views
├── pipeline/              # ADF pipelines
├── dataflow/              # ADF mapping data flow (patient + insurance)
├── dataset/               # ADF datasets
├── linkedService/         # ADF linked services (ADLS Gen2, MySQL, ...)
├── integrationRuntime/    # Self-hosted integration runtimes
├── trigger/               # Storage event triggers
├── factory/               # Data factory definition
├── dashboard/             # Interactive HTML dashboard
├── docs/                  # README images
└── publish_config.json
```

---

## 🛠️ Tech stack

Azure Data Factory · Azure Data Lake Storage Gen2 · Azure Synapse Analytics (T-SQL) · Parquet · FHIR JSON · Self-hosted Integration Runtime · HTML/SVG dashboard

---

## 🚀 Getting started

1. **Provision** an ADLS Gen2 account (container with a `Landing/` folder), an Azure Data Factory and a Synapse workspace.
2. **Import the ADF artifacts** (`pipeline`, `dataset`, `linkedService`, `dataflow`, `trigger`, `integrationRuntime`) by connecting the factory to this repo, and update the linked services and trigger `scope` to your own storage account.
3. **Drop source files** into the trigger folders (`hospital_csv/`, `icd_txt/`, `patient_json/`, `prescriber_mup_csv/`); pipelines run automatically and write Parquet to the landing zone.
4. **Run the SQL in order** in Synapse:
   1. `bronze layer/bronze_prescriber.sql` (creates the database, credential, data source and `bronze` schema)
   2. the remaining `bronze layer/*.sql`
   3. `silver layer/dimension tables/*.sql`, then `silver layer/fact tables/*.sql`
   4. `gold layer/*`
5. **Open the dashboard** at `dashboard/healthcare_data_platform_dashboard.html`.

---

## ⚠️ Known limitations / TODO

- `FACT_CLAIMS`, `FACT_DRUG_SPEND` and `FACT_CAPACITY` currently use placeholder values (e.g. fixed billed/paid amounts, `-1` facility/diagnosis keys); real joins to the dimensions are still to be implemented.
- Gold views reference column names (`FACILITY_ID`, `DATE_KEY`, `DIAGNOSIS_ID`, ...) that differ from the Silver surrogate keys (`facility_sk`, `date_sk`, `diag_sk`, ...) and use Snowflake-style syntax (`CREATE OR REPLACE VIEW`, `LIMIT`); they need aligning with the Synapse schema.
- Secrets should be moved to Azure Key Vault (see the security note below).
- Dashboard values are static sample data.

## 🔐 Security note

`bronze layer/bronze_prescriber.sql` contains a hard-coded master key password. Replace it with a secret from Key Vault or a placeholder before publishing, and rotate the existing one.

## 👤 Author

**Avani Sharma** · [GitHub](https://github.com/Avani-Sharma)
