# Supply Chain & Inventory Overview — Power BI Dashboard

A Power BI dashboard I built to analyse supply chain and inventory performance across
1,000 orders, 4 product categories, 4 warehouses (Mumbai, Delhi, Bangalore, Ahmedabad)
and 6 suppliers.

![Supply Chain & Inventory Dashboard](dashboard.png)

## Key numbers

| KPI | Value |
| --- | --- |
| Defect Rate % | 2.55% |
| On-Time Delivery % | 69.10% |
| Dead Stock Value | ₹ 848K |
| Total Inventory Value | ₹ 5M |
| Total Orders | 1,000 (691 on time, 309 late) |

## What the dashboard shows

- **Inventory Value by Category** — Electronics holds the most inventory value (₹3.2M)
- **Monthly Shipping Cost** — waterfall of shipping cost from January to November
- **Orders by Delivery Status** — on-time vs late deliveries
- **Defect Rate % by Supplier** — which suppliers send the most defective items
- **Warehouse Capacity vs Current Stock** — stock levels across the 4 warehouses
- **Dead Stock Value by Product** — products that have not sold in over 90 days
- **Orders by Stock Status** — in stock, low stock (order now) and out of stock
- **Order to Stock Flow** — order quantity vs received quantity vs current stock
- **Monthly On-Time Delivery %** — delivery performance trend by month
- **State and Stock Status map** — warehouse locations on a map

The dashboard is interactive: clicking any chart filters the whole page, and the
Product Category and Warehouse slicers filter every visual.

## Tools used

- Power BI Desktop
- Microsoft Excel (data)

## Files in this project

- `Supply_chain_Deshbored.pbix` — the Power BI dashboard file (open in Power BI Desktop)
- `Supply_Chain_Inventory_Data.xlsx` — the data used (orders, product master, warehouse master)
- `dashboard.png` — screenshot of the dashboard

## How to open

1. Download `Supply_chain_Deshbored.pbix`
2. Open it in Power BI Desktop
3. Click any chart or use the slicers to filter the dashboard

---

Made by **Suzan** as a computer class Power BI project.
