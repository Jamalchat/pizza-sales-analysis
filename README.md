# 🍕 Pizza Place Sales Analysis

A full exploratory data analysis of one year's worth of sales from a fictitious
pizza restaurant, built entirely in Python (pandas, numpy, matplotlib, seaborn)
inside a Jupyter notebook.

## What's inside

- `Pizza_Place_Sales_Analysis.ipynb` — the full analysis notebook, with markdown
  explanations, code, charts, and insights for every step.
- `data/` — the four raw source CSV files plus the data dictionary:
  - `orders.csv`
  - `order_details.csv`
  - `pizzas.csv`
  - `pizza_types.csv`
  - `data_dictionary.csv`
- `requirements.txt` — the Python packages needed to run the notebook.

## Questions answered

- Total revenue, quantity sold, and total orders
- Number of pizza types on the menu and their average price
- Peak sales hours and best-selling day of the week
- Top 5 best-selling pizzas (by quantity and by revenue)
- Monthly sales trend across the year
- Under-performing pizza types
- Bonus: category performance, size preferences, order basket size, and
  most common ingredients across the menu

## How to run it locally

```bash
git clone https://github.com/<your-username>/pizza-place-sales-analysis.git
cd pizza-place-sales-analysis
pip install -r requirements.txt
jupyter notebook Pizza_Place_Sales_Analysis.ipynb
```

## Key findings (see notebook for full detail)

- **$817,860.05** total revenue from **21,350 orders** (**49,574** pizzas sold)
- **Friday** is the best-selling day of the week
- Sales peak around **midday**, with a second rush in the early evening
- Revenue is steady year-round with only mild seasonal variation

## Author

Jeremiah O. Alika
