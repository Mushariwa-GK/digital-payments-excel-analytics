# Digital Payments Analytics — Excel BI Solution

**Business Intelligence Portfolio Project | Financial Technology | Southeast Asia | 2025**

## Project Overview

An end-to-end Business Intelligence and analytics solution developed in Microsoft Excel to analyze digital payment transactions, business performance, revenue and customer engagement across six Southeast Asian markets.

The solution integrates Power Query, Power Pivot, DAX, PivotTables and PivotCharts to transform raw transactional data into interactive, decision-ready dashboards.

This independent portfolio project uses synthetic data to demonstrate practical business analytics capabilities.

## Business Objectives

- Monitor digital payment transaction volumes and payment values.
- Evaluate revenue trends and market performance.
- Analyze transaction success rates and payment method performance.
- Identify transaction failure patterns.
- Assess customer activation, repeat usage and acquisition.
- Support data-driven business decision-making.

## Dashboard Overview

The solution includes:

- 3 interactive dashboards
- 18 KPI cards
- 12 charts
- 9 slicers
- Dashboard navigation controls

### 1. Executive Overview

Provides a consolidated view of transaction activity, payment value, revenue, customer engagement and market performance.

![Executive Overview](images/Digital_Payments_Executive_Overview.png)

### 2. Transaction Performance

Analyzes transaction success rates, payment methods, failure reasons and operational performance.

![Transaction Performance](images/Digital_Payments_Transaction_Performance.png)

### 3. Customer Growth

Examines customer activation, repeat usage, acquisition trends and customer engagement.

![Customer Growth](images/Digital_Payments_Customer_Growth.png)

## Dataset Overview

| Dataset | Records | Description |
|---|---:|---|
| Transactions | 50,000 | Digital payment transactions |
| Customers | 8,000 | Customer records |
| Merchants | 350 | Merchant records |

The datasets are synthetic and cover digital payment activity during 2025.

Source files:

- [Transactions](data/transactions.csv)
- [Customers](data/customers.csv)
- [Merchants](data/merchants.csv)

## Data Architecture

The solution uses a star schema implemented through the Excel Data Model and Power Pivot.

### Fact Table

- FactTransaction

### Dimension Tables

- DimCustomer
- DimMerchant
- DimDate

Each dimension table maintains a one-to-many relationship with the transaction fact table.

Power Query supports data preparation and transformation, while DAX measures enable dynamic KPI calculations and analytical reporting.

## Tools and Technologies

- Microsoft Excel 365
- Power Query
- Power Pivot
- Data Analysis Expressions (DAX)
- PivotTables
- PivotCharts
- Relational data modeling
- Interactive data visualization

## Key Analytical Findings

| Metric | Result |
|---|---:|
| Total transactions | 50,000 |
| Total payment value | S$2,191,864.48 |
| Total revenue | S$17,535.44 |
| Transaction success rate | 95.48% |
| Active customers | 7,981 |
| Repeat customer rate | 98.35% |
| Customer acquisitions in 2025 through November 12 | 5,050 |

Additional observations:

- QR payments achieved a transaction success rate of 97.04%.
- Card payments recorded a lower success rate of 92.96%.
- Repeat usage was high among active customers within the synthetic dataset.
- Revenue represents transaction fees from successful transactions only.

## Interactive Excel Workbook

[Download the Excel Analytics Workbook](excel/Digital_Payments_Analytics_Portfolio.xlsx)

## Usage

### Viewing and interacting with the dashboards

1. Download or clone this repository. If downloading as a ZIP file, extract its contents first.
2. Open `excel/Digital_Payments_Analytics_Portfolio.xlsx` in desktop Microsoft Excel 365 for Windows with Power Pivot support.
3. Use the navigation buttons and slicers to explore the dashboards.
4. Clear the slicers to restore the default view.

The workbook contains an embedded Data Model, allowing dashboard interaction without access to the original CSV files. A data refresh is not required to explore the existing dashboards.

### Refreshing the data

1. Locate the `data` folder in the downloaded repository.
2. In Excel, navigate to Data > Queries & Connections.
3. Double-click the `DataFolder` query to open Power Query Editor.
4. Navigate to Home > Manage Parameters > Manage Parameters.
5. Update the `DataFolder` parameter to the full path of your local `data` folder, including the trailing backslash.
6. Select OK, then Close & Load.
7. Select Data > Refresh All.

The default source directory is `C:\DigitalPayments\data\`.

After refreshing the original datasets, the expected record counts are:

| Query | Records |
|---|---:|
| FactTransaction | 50,000 |
| DimCustomer | 8,000 |
| DimMerchant | 350 |
| DimDate | 365 |

### Filtering behavior

Dashboard filters operate independently. Registered customer and acquisition metrics respond to the Customer Market slicer only, while other customer activity metrics respond to applicable transaction filters.

## Project Documentation

[Download the Project Case Study (PDF)](documentation/Digital_Payments_Excel_Case_Study.pdf)

## Project Limitations

- All datasets are synthetic and do not represent actual customer or business records.
- The project does not represent a paid client engagement or verified commercial impact.
- Total payment value includes transactions across all statuses.
- Revenue represents fees from successful transactions, not profit.
- Customer activation and repeat usage metrics do not represent cohort-based retention.
- November customer acquisition data is partial, ending on November 12, 2025.
- Cross-computer and cross-platform compatibility have not been independently tested.
- Performance with larger datasets has not been tested.

## Skills Demonstrated

- Business Intelligence
- Business and customer analytics
- Financial technology analytics
- Data cleaning and transformation
- Relational data modeling
- DAX calculations
- KPI development
- Interactive dashboard design
- Business performance reporting
- Analytical communication

## Author

**Gift (Kimbini) Mushariwa**

Business Intelligence | Marketing Analytics | Data Science

MSc in Data-Driven Marketing — Data Science for Marketing

[LinkedIn](https://www.linkedin.com/in/gift-k-mush/)
