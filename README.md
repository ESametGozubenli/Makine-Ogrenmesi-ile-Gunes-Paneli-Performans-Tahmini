# Solar Panel Performance Monitoring and Analysis System

[Türkçe](README_TR.md) · [System architecture](docs/architecture.md) · [Experimental results](docs/experimental-results.md)

An IoT and machine learning research prototype that combines physical photovoltaic measurements, an interactive monitoring dashboard, and supervised regression experiments to study solar panel performance ratio and efficiency loss.

| Research dataset | Hardware | Sampling interval | Academic models |
| --- | --- | --- | --- |
| 2,154 records / 8 columns | 50 W solar panel | 1 minute | 4 regressors |

## Project overview

Solar panel output varies with electrical and environmental conditions. The project investigates how measured voltage, current, panel temperature and calculated power relate to performance indicators. Measurements were collected in the Electrical and Electronics Engineering laboratory of Kahramanmaraş Sütçü İmam University using an ESP32, INA219 and DS18B20.

The repository provides a local, Excel-driven web application for exploring these measurements and comparing regression models. It is a research prototype, not a deployed live telemetry or future forecasting system.

## System architecture

```mermaid
flowchart LR
    A["50 W PV panel"] --> B["INA219: voltage and current"]
    A --> C["DS18B20: temperature"]
    B --> D["ESP32: measurement"]
    C --> D
    D --> E["Recorded Excel dataset"]
    E --> F["Node.js / Express"]
    E --> G["Python / Flask"]
    F --> H["Dashboard: recorded-data replay"]
    G --> I["Regression training and evaluation"]
```

The physical data acquisition process is documented in the manuscript. The repository contains the web and ML software; the ESP32 firmware and original measurement workbook are not included. See [architecture and data flow](docs/architecture.md).

## Academic machine learning experiment

- **Task:** supervised regression for performance ratio and efficiency loss.
- **Data:** 2,154 measurements; voltage, current, panel temperature, calculated power and two performance targets, with date and time.
- **Method:** the manuscript reports an 80/20 train/test split and compares Decision Tree, Extra Trees, Gradient Boosting and Support Vector Regression (SVR).
- **Target scenarios:** the results section describes calculated power as an input for performance ratio and temperature as an input for efficiency loss. It does not provide a complete per-target feature manifest.
- **Metrics:** R², MAE, MSE and RMSE.

### Reported results

| Target | Model | R² | MAE | MSE | RMSE |
| --- | --- | ---: | ---: | ---: | ---: |
| Performance ratio | Gradient Boosting | 0.9879 | 0.0004 | 0 | 0.0041 |
| Performance ratio | Decision Tree | 0.9875 | 0.0003 | 0 | 0.0042 |
| Efficiency loss | Extra Trees | 1 (reported) | 0.0038 | 0.0006 | 0.0249 |
| Efficiency loss | Decision Tree | 1 (reported) | 0.0069 | 0.0009 | 0.0301 |

Source: supplied manuscript, Tables 2–3. These are **reported experimental values**, not results reproduced from the repository in this update. Gradient Boosting leads on R² and RMSE for performance ratio; Decision Tree has the lowest MAE. For efficiency loss, both tree models share the reported rounded R² of 1, but Extra Trees has lower MAE, MSE and RMSE. The manuscript's narrative names Decision Tree in the results section; the abstract identifies both.

A reported R² of 1 or rounded MSE of 0 does not imply error-free prediction. [Full results, metric interpretation, inconsistencies and methodological limitations](docs/experimental-results.md).

## Current application

| Component | Capability |
| --- | --- |
| Monitoring dashboard | Replay uploaded Excel records every 2 seconds; show voltage, current, power, temperature, performance ratio and efficiency loss |
| Interactive ML interface | Select features, target, algorithms and test proportion; compare metrics and R² charts |
| Flask training service | Numeric preprocessing; configurable holdout split; training-only feature scaling; train and evaluate selected regressors |
| Offline benchmark | `panel.py` compares 10 models across available target columns and exports an Excel results table |

The academic experiment used **four models**. The current application additionally supports Linear Regression, Ridge, Lasso, Random Forest, XGBoost and LightGBM (the last two are optional imports in the Flask service). The repository does not contain verified academic results for those additional algorithms.

## Technology stack

- **Hardware (research setup):** ESP32, INA219, DS18B20.
- **ML/data:** Python, pandas, NumPy, scikit-learn, optional XGBoost and LightGBM, OpenPyXL.
- **APIs:** Node.js, Express, Multer, SheetJS (xlsx), Flask, Flask-CORS.
- **Frontend:** HTML, CSS, JavaScript, Bootstrap, Chart.js.

## Run locally

Prerequisites: Node.js/npm, Python 3 and a compatible Excel workbook (`.xlsx` recommended; `.xls` supported with the appropriate Excel reader). From the repository root:

**Terminal 1 — dashboard**
```bash
npm ci
node server.js
```

**Terminal 2 — machine learning (Windows PowerShell)**
```powershell
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe ml_module/ml_server.py
```

On Linux/macOS, replace `.venv\Scripts\python.exe` with `.venv/bin/python`.

Open http://localhost:3000, upload your Excel workbook, then navigate to **Makine Öğrenmesi** (Machine Learning). Upload it again if the shared data is unavailable, choose a target and predictors, select models and test size, and train. The ML API runs on port 5000. The interface is currently in Turkish.

The original workbook is not distributed here. [Expected data fields and API details](docs/architecture.md). Use trusted local files only; this prototype is not hardened for public deployment.

## Repository map

| Path | Purpose |
| --- | --- |
| [index.html](index.html), [app.js](app.js), [style.css](style.css) | Dashboard and recorded-data replay |
| [server.js](server.js) | Excel upload and dashboard API |
| [ml_module/](ml_module/) | ML interface, Flask API, local test scripts |
| [panel.py](panel.py) | Offline multi-target benchmark |
| [requirements.txt](requirements.txt), [package.json](package.json) | Dependencies |
| [docs/architecture.md](docs/architecture.md) | Data flow, schema and API |
| [docs/experimental-results.md](docs/experimental-results.md) | Academic results and limitations |

## Research scope and reproducibility

The code currently uses a random holdout split, not chronological validation. Nearby measurements can appear in both training and test sets. Because performance indicators may be mathematically derived from inputs, high scores must be checked against formula-based baselines and leakage-free time-based validation. The original workbook, target formulas, exact academic split indices and model settings are unavailable in this repository. The manuscript also requires clarification about power units and sample values. No general-purpose future forecasting, fault diagnosis or causal temperature effect has been independently validated here.

## Academic work and authors

**Solar Panel Performance Monitoring and Analysis System** (Güneş Paneli Performans İzleme ve Analiz Sistemi)

Ebubekir Samet Gözübenli, Sevim Aleyna Tok, Göksel Karaçalı, Mustafa Mert Ertit, Doç. Dr. Yavuz Canbay, Doç. Dr. Furkan Dinçer.

Kahramanmaraş Sütçü İmam University, Faculty of Engineering and Architecture — Computer Engineering and Electrical and Electronics Engineering.

The supplied manuscript is the source of the research setup and reported statistics. Publication venue, DOI and publication link are not verified and are therefore omitted.
