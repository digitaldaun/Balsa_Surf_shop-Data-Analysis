# Surf Shop Data Analysis (2022-2026) Using Excel, SQL, Python and Tableau

A real-life data analysis project for Balsa Surf Shop.

## Project overview

This repository contains an end-to-end data analysis project covering the period 2022–2026. The primary aims are to:

- Analyse sales and revenue performance across stores and online channels.
- Investigate customer behaviour and segmentation.
- Identify seasonal and product-category trends.
- Optimise inventory levels and replenishment strategies.
- Produce interactive dashboards for business stakeholders.

The work is intended to be practical and reproducible, using a mix of Excel, SQL, Python and Tableau so the findings can be validated and operationalised.

## Data sources

Typical data sources used in this project include (examples):

- Sales transactions (CSV / exported from point-of-sale systems)
- Inventory snapshots and stock movements (SQL database / CSV)
- Online orders and returns
- Customer records and loyalty programme data
- Product master data (category, cost, price)
- Manual surveys or feedback forms

Sensitive information has been removed or anonymised where necessary. See individual data folders and notebooks for details on sample data and schema.

## Tools and libraries

Analyses and visualisations were produced using:

- Microsoft Excel (pivot tables, data cleansing, quick charts)
- SQL (PostgreSQL / SQLite) for data extraction and aggregation
- Python (pandas, numpy, matplotlib, seaborn, scikit-learn) for cleaning, analysis and modelling
- Tableau for interactive dashboards and business-ready visualisations

## Repository structure

- data/                 — sample datasets and exports (CSV, SQLite)
- notebooks/            — Jupyter notebooks for analysis and modelling
- sql/                  — SQL scripts and queries used to create aggregates
- tableau/              — Tableau workbooks and packaged data extracts
- reports/              — PDF or markdown reports and key takeaways
- README.md             — this file

(If a directory is missing, check the commit history or use the provided sample files.)

## Getting started

1. Clone the repository:

   git clone https://github.com/digitaldaun/Surf-shop_Data-Analysis_22-26.git
   cd Surf-shop_Data-Analysis_22-26

2. Create a virtual environment and install Python dependencies (if using Python notebooks):

   python -m venv .venv
   source .venv/bin/activate   # macOS / Linux
   .\.venv\Scripts\activate  # Windows PowerShell
   pip install -r requirements.txt

3. Open the notebooks in JupyterLab / Jupyter Notebook and follow the top-level notebook instructions. SQL scripts can be run against the included SQLite files or connected to a local PostgreSQL instance after adjusting connection details.

4. Open Tableau workbooks from the tableau/ directory and point them at the packaged extracts or the CSV files in data/.

## Notebooks and dashboards

Each notebook is accompanied by a short description of its purpose. Typical notebooks include:

- 01_data_prep.ipynb — data cleaning, type conversions, and sample joins
- 02_exploratory_analysis.ipynb — descriptive statistics and visual explorations
- 03_time_series_analysis.ipynb — seasonality and trend decomposition
- 04_customer_segmentation.ipynb — clustering and segment profiling
- 05_forecasting.ipynb — simple demand forecasts and evaluation

Tableau dashboards provide executive-level views and interactive filters for stakeholders.

## Key findings (summary)

A short summary of the principal findings and recommended actions will be included in reports/ and updated as the analysis evolves. Expect insights on high-performing products, slow-moving stock, seasonal peaks, and customer segments that deliver the most lifetime value.

## Contributing

Contributions are welcome. Please follow these guidelines:

- Open an issue describing the change or suggestion.
- Create a branch for your work and submit a pull request.
- Document any new datasets or processing steps in the relevant notebook or a new markdown file in reports/.

## Licence

This repository is provided for educational and demonstration purposes. Check the LICENSE file for details (or add one if you intend to publish under a specific licence).

## Contact

For questions or collaboration enquiries, contact the repository owner: https://github.com/digitaldaun
