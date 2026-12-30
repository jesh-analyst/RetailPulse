# RetailPulse – Retail Sales Analytics Dashboard

RetailPulse is an interactive retail business intelligence dashboard built with
Python, Pandas, Plotly and Streamlit. It converts retail transaction data into
sales, customer, product and reporting insights.

## Dashboard capabilities

- Upload Excel (`.xlsx`) or CSV transaction data.
- Validate required columns and clean duplicate or invalid transaction rows.
- Filter the dashboard by transaction date, country and product.
- Track revenue, orders, customers, products and average order value.
- Review monthly revenue and month-over-month growth.
- Explore country revenue contribution and top-selling products.
- Analyze repeat purchasing and RFM customer segments.
- Classify product performance using cumulative revenue contribution.
- Review calendar-month seasonality.
- Generate an exploratory linear-trend revenue forecast.
- Export filtered analysis to Excel and PDF.

## Technology stack

- Python
- Pandas and NumPy
- Streamlit
- Plotly
- OpenPyXL
- ReportLab

## Dataset

The bundled sample dataset is the UCI Online Retail dataset:

https://archive.ics.uci.edu/dataset/352/online+retail

The dataset contains retail transactions. The sample data's monetary values are
in pounds sterling (GBP); the dashboard displays the currency symbol `£`.

## Project structure

```text
RetailPulse/
├── app.py
├── data/
│   └── Online Retail.xlsx
├── modules/
│   ├── __init__.py
│   ├── analytics.py
│   ├── data_cleaning.py
│   ├── reporting.py
│   ├── theme.py
│   └── visualizations.py
├── requirements.txt
├── explore_data.py
└── README.md
```

## Run locally (Windows)

Open PowerShell in the project folder:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
python -m streamlit run app.py
```

If PowerShell blocks virtual-environment activation, run the app directly:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m streamlit run app.py
```

Then open the local URL printed in the terminal (normally
`http://localhost:8501`).

## Expected input columns

Uploaded datasets must contain these columns:

`InvoiceNo`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`,
`UnitPrice`, `CustomerID`, `Country`.

`Quantity` and `UnitPrice` are converted to numeric values during cleaning.
Rows with invalid transaction dates are excluded. Missing or invalid customer
IDs are treated as unidentified customers.

## Methodology notes

- **Revenue:** `Quantity × UnitPrice` for valid positive-quantity sales rows.
- **Orders:** distinct invoice numbers in the filtered sales data.
- **MoM growth:** percentage change from the preceding calendar month. The
  first month and months following a zero-revenue month have no defined rate.
- **RFM:** heuristic customer segments based on recency, frequency and
  monetary value. Customers without a usable `CustomerID` are excluded.
- **Product performance:** groups products using cumulative revenue share.
- **Forecast:** a simple linear-trend projection requiring at least four
  historical monthly observations. It is exploratory, not a guarantee.

## Reports

The Reports page exports the active filtered dataset and analysis tables to
Excel. The PDF includes the KPI summary and selected analysis tables.

## Limitations

The dashboard is an analytical prototype. Forecasts and RFM labels are
heuristics and should be interpreted alongside business context. The dashboard
does not claim causal explanations or guaranteed future performance.

## Author

Jeshnavi
"# RetailPulse" 
## Link
https://retailpulse-cpznfhbyxwbhgg75noswij.streamlit.app
