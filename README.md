# Data Exploration and Cleaning with Pandas

**Dataset:** Superstore Sales Dataset  
**Tools:** Python, Pandas, NumPy, Jupyter Notebook

---

## Files

| File | Description |
|------|-------------|
| `superstore_analysis.ipynb` | Jupyter Notebook with all steps and outputs |
| `superstore_raw.csv` | Original dataset (1,025 rows × 21 columns) |
| `superstore_cleaned.csv` | Cleaned dataset (1,000 rows × 22 columns) |

---

## What's Covered

1. Load CSV into a Pandas DataFrame
2. Explore data — shape, columns, dtypes, summary stats
3. Handle missing values — median fill for numeric, mode fill for categorical
4. Filter rows and select columns
5. Remove duplicates
6. Create derived column: `total_amount = Sales × Quantity × (1 − Discount)`
7. Export cleaned dataset to CSV

---

## How to Run

```bash
pip install pandas numpy jupyter
jupyter notebook superstore_analysis.ipynb
```
