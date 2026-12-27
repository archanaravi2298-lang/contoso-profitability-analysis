# Why did revenue fall by a third? Contoso profitability analysis

Power BI project on 223,974 order lines from Contoso, a fictional retailer (sample data, May 2016 to December 2025).

## Main finding

Revenue fell from $43.8M in 2023 to $29.3M in 2025, a drop of $14.6M (33%).

- **New customers explain almost all of it.** Their revenue fell by $14.3M, from $24.6M to $10.3M.
- **Returning customers held steady** at about $19M.
- **Margin was not the cause.** Gross margin stayed at about 56%.

"New" means the customer's first order ever falls in that year.

## Report pages

![Overview page](images/overview.png)

![What changed page](images/what-changed.png)

![Products page](images/products.png)

![Customers page](images/customers.png)

| Page | Question it answers |
|---|---|
| Overview | How are revenue, profit and margin developing? |
| What changed | Which customers, prices and products caused the change? |
| Products | Which products earn the profit? |
| Customers | Who buys, where, and through which channel? |

One-page summary: [project details (PDF)](docs/Contoso_revenue_analysis.pdf)

## Data model

```mermaid
erDiagram
    Date ||--o{ Sales : "Order Date (active), Delivery Date (inactive)"
    Product ||--o{ Sales : ProductKey
    Customer ||--o{ Sales : CustomerKey
    Store ||--o{ Sales : StoreKey
```

- **Star schema:** one fact table and four dimensions, all one-to-many with single-direction filters.
- **Helper tables:** `Base Year` lets the reader choose the comparison year. `Bridge` and `Customer Bridge` hold the waterfall steps.
- **53 DAX measures:** year over year, new and returning customers, and a price-volume-mix breakdown. All tables and measures are explained with their DAX formulas in [this PDF](docs/Contoso_tables_and_measures.pdf).

## Open it

1. Open `powerbi/Contoso Profitability.pbip` in Power BI Desktop.
2. Under **Transform data > Edit parameters**, set `DataFolder` to your local `data` folder, ending with a backslash.
3. Select **Refresh**.

## Rebuild and check the data

```
python scripts/prepare_data.py <raw csv folder> data
python tests/verify_kpis.py
```

`verify_kpis.py` recalculates the key figures without Power BI, so they can be compared with the measures.

## Data source

[Contoso Data Generator V2](https://github.com/sql-bi/Contoso-Data-Generator-V2-Data) by SQLBI, MIT license (`data/DATA_LICENSE.txt`). Customer names and addresses were removed.

## Use of AI

I built this project with the help of an AI assistant (Claude), which I used for data preparation, data modeling, DAX measures, report design and documentation, with the right prompts i was able to build this project efficiently.
