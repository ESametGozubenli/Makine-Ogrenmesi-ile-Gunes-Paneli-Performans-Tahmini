# System architecture and data flow

[English README](../README.md) · [Türkçe README](../README_TR.md) · [Experimental results](experimental-results.md)

## Research hardware (manuscript)

Measurements were taken on a 50 W photovoltaic panel at the Kahramanmaraş Sütçü İmam University Electrical and Electronics Engineering laboratory. The INA219 monitored current and voltage, the DS18B20 monitored panel surface temperature, and the ESP32 processed readings. The manuscript describes calculated power as P = V × I, one-minute sampling under varying illumination and 2,154 records saved to Excel.

The repository does not include the acquisition firmware, raw workbook, sensor wiring diagram or a telemetry channel. The following diagram is a conceptual architecture derived from the manuscript and the checked repository code, not a photograph or a verified circuit schematic.

```mermaid
flowchart TD
    subgraph HW["Research hardware — described in manuscript"]
        P["50 W solar panel"] --> INA["INA219: voltage/current"]
        P --> DS["DS18B20: temperature"]
        INA --> ESP["ESP32 processing"]
        DS --> ESP
        ESP --> XL["Excel measurement file"]
    end
    subgraph SW["Repository — local web application"]
        UI["Browser: upload Excel"]
        N["Express :3000 — parse and cache rows"]
        F["Flask :5000 — preprocess DataFrame"]
        D["Dashboard: cards, charts, recent records"]
        M["ML interface: select inputs, target, models, test proportion"]
        T["Train/test split → scaling → model fit → metrics"]
        UI --> N
        UI --> F
        N --> D
        F --> M
        M --> T
        T --> M
    end
    XL --> UI
    XL -. "local workbook required" .-> B["panel.py: offline benchmark"]
    B --> R["Excel result table"]
```

## Software components

| Layer | Implementation |
| --- | --- |
| Dashboard web server | [server.js](../server.js): Express, static frontend, SheetJS parser, Multer in-memory upload (20 MB limit); first worksheet converted to JSON; last upload held in process memory |
| Dashboard client | [index.html](../index.html), [app.js](../app.js): initial preview of up to 20 rows; remaining recorded rows replayed every 2 seconds, up to 50 recent entries in charts and 10 in table |
| ML server | [ml_server.py](../ml_module/ml_server.py): Flask, pandas and scikit-learn; uploaded DataFrame stored in process memory |
| ML client | [ml.html](../ml_module/ml.html), [ml.js](../ml_module/ml.js): feature/target selection, recommended feature defaults, algorithm selection, training requests, scores and chart |
| Offline benchmark | [panel.py](../panel.py): independent batch script; loads local workbook, iterates target columns and compares 10 regressors with fixed 80/20 split; exports spreadsheet |

The browser attempts to upload the same workbook to both backends; it retains file metadata in localStorage and can reload server-cached data when switching pages. The servers do not share a database or persist uploaded data across restarts. The replay interval is a presentation choice, separate from the one-minute acquisition period.

## Data schema

Expected Excel fields based on manuscript Table 1 and repository parsers. Headers in actual workbooks must match the code's keywords; numeric measurements should be stored as numeric cells, not text.

| Example header | Meaning | Unit as labelled in manuscript | Origin |
| --- | --- | --- | --- |
| `TARİH` | Date | — | Recorded metadata |
| `SAAT` | Time | — | Recorded metadata |
| `PANEL VOLTAJI (V)` | Panel voltage | V | INA219 |
| `PANEL AKIMI (mA)` | Panel current | mA | INA219 |
| `PANEL SICAKLIĞI (°C)` | Panel temperature | °C | DS18B20 |
| `ÜRETİLEN GÜÇ (mW)` | Generated power | mW (verify) | Calculated, as described in manuscript |
| `VERİM KAYBI` | Efficiency loss | Not specified in Table 1 | Target |
| `PERFORMANS ORANI` | Performance ratio | Not specified in Table 1 | Target |

The dashboard renders performance ratio and efficiency loss with percent labels; verify the actual ratio/percent representation before interpreting values. The manuscript does not give full target formulas and its example power value is not consistent with its labelled voltage/current product. See [unit and formula limitations](experimental-results.md#data-and-methodological-limitations).

## ML service workflow

1. Read the first Excel worksheet and trim column names.
2. Where recognized, derive date/time features; drop incompatible object/time columns.
3. Remove incomplete/non-numeric rows and near-constant columns before storing the DataFrame. This is existing behavior, not a claim of fully isolated train-only preprocessing.
4. User selects features, target, algorithms and test fraction (default 0.20); explicit target-as-feature selection is rejected.
5. Random `train_test_split` with `random_state=42`; `StandardScaler` is fit on training features and applied to the test features.
6. Fit fresh model instances and report R², MAE, MSE and RMSE, sorted by descending R².

The service checks that selected columns exist, requires at least 20 usable rows and warns about low target variation. It does not automatically detect mathematically derived targets or future-information leakage. XGBoost and LightGBM are optional imports; the other eight models use scikit-learn. The batch script uses all remaining numeric columns as inputs for each target, so its feature sets are not necessarily those of the academic experiment.

## API reference

| Service | Method | Endpoint | Purpose |
| --- | --- | --- | --- |
| Express :3000 | POST | `/api/upload` | Accept workbook as multipart field `excel`; return parsed rows |
| Express :3000 | GET | `/api/veriler` | Retrieve cached parsed rows |
| Express :3000 | GET | `/api/kolonlar` | Retrieve original columns |
| Flask :5000 | POST | `/ml/upload` | Accept workbook as multipart field `excel`; return usable rows, columns and data quality summary |
| Flask :5000 | GET | `/ml/columns` | Return available columns, row count and ready status |
| Flask :5000 | GET | `/ml/algorithms` | List available models |
| Flask :5000 | POST | `/ml/train` | Train configured regressors and return scores, split sizes and warnings |

Illustrative request body for `POST /ml/train` (adapt to the actual uploaded column names and confirm feature availability):

```json
{
  "features": ["PANEL SICAKLIĞI (°C)"],
  "target": "VERİM KAYBI",
  "algorithms": ["Decision Tree", "Extra Trees", "Gradient Boosting", "Support Vector Machine"],
  "test_size": 0.2
}
```

This is an API usage example, not a reconstruction of the exact academic training configuration.

## Operational scope

Run the two services locally according to the README. The frontend uses external CDN assets and localhost API addresses; both backends enable CORS. The application uses shared in-memory state, without authentication or tenant isolation, and accepts user-provided workbooks. It is not designed for an internet-facing production deployment. No live sensor ingestion, persisted model registry or standalone deployed prediction endpoint is demonstrated by the current code.
