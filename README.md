# NYC Yellow Taxi Data Pipeline — Azure Data Factory

An Azure Data Factory (ADF) project that ingests NYC Yellow Taxi trip data from a public HTTP source, lands it in a Data Lake, transforms it with Mapping Data Flows, and loads it into an Azure SQL Database star schema (fact + dimension tables) for analytics.

## Architecture

```mermaid
flowchart LR
    subgraph Source
        A[NYC TLC Open Data<br/>CloudFront HTTP endpoint]
    end

    subgraph ADLS["Azure Data Lake Storage Gen2"]
        B[raw/trip-data<br/>parquet]
        C[curated/trip-data<br/>parquet]
    end

    subgraph SQL["Azure SQL Database — nyc_taxi_db"]
        D[Dim_Date]
        E[Dim_Location]
        F[Dim_Payment]
        G[Fact_Trips]
    end

    A -- "Copy Data activity" --> B
    B -- "df_raw_to_curated<br/>(clean, cast, derive, filter)" --> C
    C -- "df_dim_payment" --> F
    C -.-> D
    C -.-> E
    C -.-> G
```

**Pipeline flow (`pl_web_to_raw`):**
1. **Copy data** — downloads the monthly Yellow Taxi parquet file over HTTP and writes it to the `raw` filesystem in ADLS.
2. **Data flow** — runs `df_raw_to_curated` (depends on Copy data completing) to clean and reshape the data into the `curated` filesystem.

## Repository structure

```
.
├── factory/
│   └── data-factory-ayoub.json      # Data Factory resource definition (region, managed identity)
├── linkedService/
│   ├── ls_http_nyc.json             # HTTP connection to the NYC TLC data source
│   ├── ls_adls.json                 # Connection to Azure Data Lake Storage Gen2
│   └── ls_sql.json                  # Connection to the Azure SQL Database
├── dataset/
│   ├── ds_http_yellow_taxi.json     # Source: monthly parquet file over HTTP
│   ├── ds_raw_yellow_taxi.json      # Raw zone parquet in ADLS
│   ├── ds_curated_parquet.json      # Curated zone parquet in ADLS
│   ├── ds_sql_dim_date.json         # Dim_Date table
│   ├── ds_sql_dim_location.json     # Dim_Location table
│   ├── ds_sql_dim_payment.json      # Dim_Payment table
│   └── ds_sql_fact_trips.json       # Fact_Trips table
├── dataflow/
│   ├── df_raw_to_curated.json       # Cleans, casts, derives columns, filters outliers
│   └── df_dim_payment.json          # Builds the Payment dimension with a surrogate key
└── pipeline/
    └── pl_ingest_web_data.json      # Orchestrates Copy + Data Flow (pipeline name: pl_web_to_raw)
```

## Components

### Linked services
| Name | Type | Target |
|---|---|---|
| `ls_http_nyc` | HTTP Server | NYC TLC trip data (CloudFront) |
| `ls_adls` | Azure Data Lake Storage Gen2 | Raw/curated data lake |
| `ls_sql` | Azure SQL Database | `nyc_taxi_db` |

### Datasets
| Name | Format / Type | Location |
|---|---|---|
| `ds_http_yellow_taxi` | Parquet (HTTP) | `trip-data/yellow_tripdata_2025-01.parquet` |
| `ds_raw_yellow_taxi` | Parquet | ADLS `raw` filesystem → `trip-data/` |
| `ds_curated_parquet` | Parquet | ADLS `curated` filesystem → `trip-data/` |
| `ds_sql_dim_date` | SQL table | `dbo.Dim_Date` |
| `ds_sql_dim_location` | SQL table | `dbo.Dim_Location` |
| `ds_sql_dim_payment` | SQL table | `dbo.Dim_Payment` |
| `ds_sql_fact_trips` | SQL table | `dbo.Fact_Trips` |

### Data flows
- **`df_raw_to_curated`** — reads raw parquet, selects the relevant taxi columns, casts pickup/dropoff timestamps and numeric IDs, derives `Revenue` (fare + tip), `pickup_hour`, and `trip_duration`, fills nulls (passenger count, fees, rate code), and filters out invalid/outlier rows (bad timestamps, zero/negative passengers, unrealistic distance or fare amounts) before writing to the curated zone.
- **`df_dim_payment`** — reads curated data, deduplicates distinct `payment_type` values, maps each code to a human-readable name (Credit Card, Cash, No Charge, Dispute, Unknown, Voided Trip), generates a surrogate `PaymentKey`, and inserts into `Dim_Payment`.

### Pipeline
- **`pl_web_to_raw`** (file: `pl_ingest_web_data.json`) — `Copy data` (HTTP → raw ADLS) → `Data flow` (`df_raw_to_curated`, runs on an 8-core General compute cluster).

## Data model (star schema)

- **Fact_Trips** — one row per trip: `TripID`, `PickupDateKey`, `DropoffDateKey`, `PickupLocationKey`, `DropoffLocationKey`, `PaymentKey`, `VendorID`, `PassengerCount`, `TripDistance`, `FareAmount`, `TipAmount`, `TotalAmount`, `Revenue`, `TripDuration`.
- **Dim_Date** — calendar attributes (`Year`, `Quarter`, `Month`, `Day`, `Week`, `Hour`, etc.).
- **Dim_Location** — pickup/dropoff zone lookup (`LocationID`, `Borough`, `Zone`, `ServiceZone`).
- **Dim_Payment** — payment type lookup (`PaymentType`, `PaymentName`).

## Getting started

### Prerequisites
- An Azure subscription
- An Azure Data Factory instance
- An Azure Data Lake Storage Gen2 account with `raw` and `curated` filesystems
- An Azure SQL Database with the `Dim_Date`, `Dim_Location`, `Dim_Payment`, and `Fact_Trips` tables created

### Deploy with the Azure Data Factory VS Code / CLI tooling
1. Clone this repo and open it in VS Code.
2. Install the [Azure Data Factory extension](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-azuredatafactory) (or use the ADF "Import Resources" feature from the Azure Data Factory Studio UI).
3. Update the linked service connection details (server names, database, storage account URL) for your environment — the connection secrets in this repo use ADF-managed **encrypted credentials**, which are tied to the original Data Factory's managed identity and **will not work as-is** in another factory. You'll need to re-enter credentials once imported.
4. Publish the factory (or use `az datafactory` CLI / ARM deployment) to your target Data Factory instance.
5. Trigger `pl_web_to_raw` manually, or attach a schedule/tumbling window trigger for recurring monthly loads.

### Local development notes
- JSON files follow the standard ADF "Git mode" export structure (`factory/`, `linkedService/`, `dataset/`, `dataflow/`, `pipeline/`), so this repo can be linked directly as an ADF Git repository (Azure DevOps Git or GitHub) from Data Factory Studio.
- If linking this repo as the live Git integration for a Data Factory, point the **root folder** to the repository root and the branch to your default branch (e.g., `main`).

## Security note

The `linkedService/*.json` files contain `encryptedCredential` values. These are Azure-encrypted references tied to a specific Data Factory's managed identity (not plaintext secrets), but as a best practice:
- Don't reuse or publish credential blobs from one environment into another.
- Consider using **Azure Key Vault**–backed linked services instead of stored credentials for any fork or production use of this project.
- Rotate/regenerate credentials if this repository is or was ever public.

## License

Add a license of your choice (e.g., MIT) if you plan to open-source this repository.