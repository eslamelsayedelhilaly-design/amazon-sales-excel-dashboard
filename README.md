# Amazon Sales Dashboards | FY26 (Excel)

![Amazon Sales Dashboard FY26](dashboard.png)

## 📌 Project Overview
Interactive Excel sales dashboard analyzing FY26 Amazon e-commerce performance across revenue, targets, profitability, order fulfillment, payment methods, categories, and regional targets.

## 📊 Executive KPIs (FY26)
| Metric | Value | Notes |
| :--- | :--- | :--- |
| **Total Sales** | `16,204K` | Vs. `16,936K` target (~95.7% attainment) |
| **Sales Target** | `16,936K` | Annual FY26 benchmark |
| **Total Profit** | `5,759K` | ~35.5% overall profit-to-sales ratio |
| **Total Orders** | `1,000` | Tracked across Slicers (`Month` & `Region`) |
| **Delivery Rate** | `68%` | Order status breakdown: Delivered `72%`, Shipped `17%`, Cancelled `11%` |
| **Avg. Order Value (AOV)** | `16K` | Average order size |

## 🛠️ Tools & Features
- **Data Prep & Modeling:** Excel, Power Query, Pivot Tables, Pivot Charts.
- **Interactivity:** `Month` (Jan–Dec) and `Region` (East, North, South, West) slicers, plus navigation tabs (`Dashboard`, `Analysis`, `Data`).
- **Visual Breakdowns:**
  - **Sales by Region:** East (`4,666K`), West (`4,287K`), North (`3,888K`), South (`3,363K`).
  - **Payment Method:** Net Banking (`3,474K`), Credit Card (`3,440K`), Amazon Pay (`2,943K`), Cash on Delivery (`2,608K`), UPI (`2,305K`), Debit Card (`1,434K`).
  - **Sales by Category:** Beauty, Electronics, Fashion, Grocery, Home & Kitchen.
  - **Target vs. Actual:** Regional comparison (e.g., East `4,666K` vs. `4,948K`, South `3,363K` vs. `3,461K`, West `4,287K` vs. `4,415K`).
  - **Trends & Fulfillment:** Monthly revenue trend (peaking around `2,249K` in Mar and `1,883K` in Nov) and order status share.

## 🔍 Key Takeaways
- **Regional Concentration:** East and West drive the largest share of sales, while South has the biggest gap to close.
- **Payment Mix:** Digital rails (Net Banking, Credit Card, Amazon Pay) lead volume, alongside meaningful COD/UPI usage.
- **Fulfillment Watchout:** Delivery Rate (`68%`) and Cancelled orders (`11%`) highlight a practical opportunity to reduce cancellations and lag.

## 📂 Repository Contents
- `Amazon E-Commerce-Dataset.xlsm` — Interactive Excel workbook with macros, cleaned data, and dashboard sheets *(enable content/macros only after reviewing if prompted)*.
- `dashboard.png` — Snapshot of the final FY26 dashboard.
