# DataSentry

**A local-first data profiling and quality assessment tool for CSV and Parquet datasets.**

DataSentry helps data engineers inspect datasets, understand their structure, identify quality issues, detect anomalies, and generate profiling reports—all locally, without loading entire datasets into Pandas.

## Project Overview

DataSentry is designed to make dataset assessment easier before data enters downstream pipelines, warehouses, or analytical systems.

### Core Capabilities

- **Schema Discovery:** Identify columns and understand dataset structure.
- **Column Profiling:** Generate column-level statistics and summaries.
- **Data Quality Assessment:** Evaluate configurable quality rules.
- **Duplicate Detection:** Identify duplicate records.
- **Anomaly Detection:** Detect unusual patterns in data.
- **Report Generation:** Export profiling results in Excel, CSV, and JSON formats.
- **Desktop Interface:** Interact with profiling functionality through a local desktop application.

## Technology Stack

| Component | Technology |
|---|---|
| Language | Python |
| Data Processing | DuckDB |
| Configuration | YAML |
| Desktop UI | Tkinter |
| Testing | Pytest |
| Supported Formats | CSV, Parquet |

## Project Structure

```text
DataSentry-Project/
├── .github/
│   └── workflows/
├── config/
│   └── profiling_rules.yaml
├── datasentry/
│   ├── anomaly_detector.py
│   ├── column_profiler.py
│   ├── config_manager.py
│   ├── desktop_app.py
│   ├── duplicate_detector.py
│   ├── folder_monitor.py
│   ├── profiler.py
│   ├── quality_engine.py
│   ├── report_generator.py
│   └── schema_discovery.py
├── reports/
├── tests/
├── .gitignore
├── README.md
└── requirements.txt
```

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/ananta126/DataSentry-Project.git
cd DataSentry-Project
```

### 2. Create a virtual environment

**Windows:**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run tests

```bash
python -m pytest -q
```

### 5. Launch DataSentry

```bash
python -m datasentry.desktop_app
```

## Configuration

Profiling and quality rules are maintained in:

`config/profiling_rules.yaml`

The configuration supports:

- Dataset profiling limits
- Required-field rules
- Primary-key definitions
- Allowed-value constraints
- Regex-based validation
- Custom SQL rules
- Anomaly detection thresholds

## Reports

Generated reports are stored in the `reports/` directory.

Supported output formats include:

- Excel
- CSV
- JSON

## Development Roadmap

- [x] Initial profiling framework
- [x] Schema discovery
- [x] Column profiling
- [x] Duplicate detection
- [x] Initial data quality engine
- [x] Anomaly detection foundation
- [x] Desktop application foundation
- [x] Initial automated tests
- [ ] Expanded data quality rules
- [ ] Advanced anomaly detection
- [ ] Improved profiling visualizations
- [ ] Performance benchmarking
- [ ] Packaging as a standalone desktop application

## Project Philosophy

DataSentry is intended to be a reusable, dataset-independent tool. It should work with different CSV and Parquet datasets rather than being tied to a particular business domain or source.

---

**Status:** Initial milestone — profiling framework and desktop application foundation.