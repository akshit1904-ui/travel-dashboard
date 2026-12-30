# Travel Operations & Analytics Dashboard

An interactive business analytics application for a tours and travels operation. It brings booking records, vehicle utilization, route profitability and trip pricing into one Streamlit dashboard, using an Excel workbook as its local data source.

**Built with:** Python · Streamlit · pandas · Plotly · openpyxl

## Business questions this project answers

- How many trips were booked, and how much revenue, expense and profit did they generate?
- Which vehicles are used most, and which contribute the most revenue?
- Which routes contribute the most profit, and which clients contribute the most revenue?
- What price should be quoted for a proposed trip based on fuel, tolls, driver payment and a target markup?

## Features

| Module | What it does |
| --- | --- |
| **Dashboard** | Displays booking count, revenue, expenses and profit. Filters every KPI and chart by vehicle and client. |
| **Vehicle analysis** | Compares trip counts by vehicle and revenue share by vehicle. |
| **Route and client analysis** | Ranks routes by total profit and clients by total revenue using interactive Plotly charts. |
| **Booking management** | Adds trips through a form and saves the updated records to the local Excel workbook. |
| **Trip cost estimator** | Estimates fuel cost, total trip cost and a suggested customer price from configurable inputs. |
| **Reporting** | Displays the filtered booking records and exports them as a downloadable CSV. |

## Run locally

**Prerequisites:** Python 3 and pip. The sample Excel workbook is included in the repository.

```bash
git clone https://github.com/akshit1904-ui/travel-dashboard.git
cd travel-dashboard
python -m venv .venv
```

Activate the virtual environment:

- Windows PowerShell: `.\.venv\Scripts\Activate.ps1`
- macOS/Linux: `source .venv/bin/activate`

Install the dependencies and start the dashboard from the repository root:

```bash
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Open the local URL printed in the terminal (usually `http://localhost:8501`). No external API key or database is required.

## Try the application

1. Open **Dashboard** and review the four summary metrics.
2. Select a single vehicle or client in the sidebar; observe how the charts and table change.
3. Download the filtered CSV to inspect the underlying records.
4. Open **Trip Cost Estimator**. For a 100 km trip, 14 km/L mileage, ₹105/L fuel, ₹150 toll, ₹500 driver payment and ₹200 other costs, the expected fuel cost is ₹750, total cost is ₹1,600 and customer price at 25% markup is ₹2,000.
5. In **Add Booking**, add a test booking and return to Dashboard. This changes the local sample workbook; make a copy of it first if you want to keep the original unchanged.

## Data and analytics workflow

```text
Excel bookings → pandas → calculate cost / profit → filter vehicle / client
                                           ├─→ KPI summaries
                                           ├─→ Plotly charts
                                           └─→ CSV export
New booking form → local Excel workbook
Trip details → cost estimator → suggested price
```

The application expects the following booking fields from the included `Tours_Travels_Sample_Dataset.xlsx` workbook and computes two additional metrics:

| Field group | Columns |
| --- | --- |
| Booking details | Date, Client, Vehicle, Route, Trip Type |
| Trip details | Distance |
| Income | Revenue |
| Expenses | Fuel Cost, Toll, Driver Payment, Other Cost |
| Derived metrics | Total Cost, Profit |

The application calculates booking metrics with pandas and trip estimates with the following formulas:

```text
Total Cost = Fuel Cost + Toll + Driver Payment + Other Cost
Profit = Revenue - Total Cost
Total Bookings = number of filtered booking rows
Fuel Cost (estimator) = (Distance / Mileage) × Fuel Price
Suggested Customer Price = Estimated Trip Cost × (1 + Markup % / 100)
```

## Implementation highlights

- **Data processing:** loads Excel records into pandas, derives financial columns and uses filtered aggregations and grouped sums to support the dashboard.
- **Data visualization:** uses Plotly charts to explore vehicle activity, revenue share, route profitability and client revenue.
- **Application development:** provides navigation, interactive filters, a booking entry form, price estimation and CSV export in Streamlit.
- **Decision support:** connects the underlying booking records to operational and pricing questions rather than relying only on static reports.

## Repository structure

```text
travel-dashboard/
├── app.py                              # Streamlit application and analytics
├── requirements.txt                    # Python dependencies
├── Tours_Travels_Sample_Dataset.xlsx   # Local sample booking workbook
└── .devcontainer/                      # Development environment configuration
```

## Scope and limitations

- The documented setup is a local, sample-data demonstration; it does not establish production readiness. The included workbook is the data source; booking edits overwrite the local file.
- The dashboard's "Net Profit" metric is revenue minus the four recorded direct expense categories. It does not account for every possible business overhead, tax or other expense.
- The estimator's input is labelled "Profit Margin %" in the UI, but the current formula applies a **cost-based markup**. A 25% markup on ₹1,600 produces ₹2,000 revenue and a 20% revenue-based gross margin.
- Potential extensions include a SQL-backed booking store, date-range filters, validation and automated tests. These are future ideas, not claims about the current implementation.

## Author

**Akshit Upadhyay** — [GitHub profile](https://github.com/akshit1904-ui)
