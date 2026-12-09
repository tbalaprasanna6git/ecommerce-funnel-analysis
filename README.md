# E-Commerce Conversion Funnel & Drop-Off Analysis

![Dashboard Preview](dashboard.png.png)

## Project Overview
An online retail store experienced steady website traffic across marketing channels, yet overall purchase conversions remained flat. This project analyzes **4,900+ cleaned user sessions** across the three core stages of the e-commerce customer journey—**Product View → Add to Cart → Completed Purchase**—to identify where revenue is leaking and provide actionable product recommendations.

## Repository Contents
* `ecommerce_funnel_data.csv` — Cleaned session-level dataset containing device types, traffic sources, and funnel progression flags.
* `funnel_analysis.ipynb.ipynb` — Complete Google Colab notebook covering data cleaning, SQL aggregation, and interactive visualization.
* `dashboard.png.png` — Executive summary dashboard highlighting overall funnel drop-offs and device-level conversion efficiency.

## Tools & Methodology
* **Data Cleaning (Python & Pandas):** Removed incomplete session logs with null device values and standardized inconsistent string formatting (`mobile` vs. `Mobile`).
* **Funnel Aggregation (SQL / SQLite):** Queried session data using `GROUP BY` and conditional `SUM` logic to calculate stage-to-stage conversion rates across device segments.
* **Data Visualization (Plotly):** Designed an executive dark-mode dashboard combining a conversion funnel chart with a grouped bar comparison.

## Key Analytical Findings
1. **Mobile Drives Traffic:** Mobile devices generate roughly **60%** of all website product views, making mobile the primary acquisition channel.
2. **Checkout Bottleneck on Mobile:** While Desktop users complete **~55%** of checkouts after adding an item to their cart, Mobile users complete only **~25%**—representing a **75% drop-off** at the payment stage.
3. **Add-to-Cart Gap:** Mobile users also add items to their carts at a lower rate (**~30%**) compared to Desktop users (**~45%**), indicating friction on mobile product pages.

## Business Recommendations
* **Streamline Mobile Checkout:** Implement one-click payment gateways (Apple Pay, Google Pay, and UPI) and guest checkout to reduce form-filling friction on small screens.
* **Optimize Mobile Product Pages:** Keep the "Add to Cart" button sticky at the bottom of mobile viewports so users can add items without scrolling.
* **Launch Cart Recovery Campaigns:** Trigger automated email or push reminders within two hours for mobile users who abandon items in their carts.
