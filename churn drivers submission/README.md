# Explore Churn Drivers — Submission Package

**Curriculum:** Data Science Internship – Task 02  
**Assignment:** Compare churn rates by tenure and support tickets  
**Date:** 2026-12-24  

---

## 1. Deliverables

| Item | File / Location | Status |
|------|-----------------|--------|
| EDA notebook + plots | `eda_churn_drivers.ipynb` + `plots/` | Present |
| Working input copy | `practice-data.csv` | Present (exact copy of supplied file) |
| Data dictionary | `data-dictionary.csv` | Present (exact copy of supplied file) |
| Validation evidence | `validation-template.csv` + `run_validations.py` | Present |
| README / report | this file | Present |
| Original-to-output workflow | Section 4 | Documented |

---

## 2. Inputs, Assumptions, Setup & Limitations

### Inputs
- **practice-data.csv** – supplied practice file (160 records, 6 fields).  
  Fields kept exactly as provided: `customer_id`, `tenure_months`, `monthly_charge`, `tickets`, `contract`, `churn`.
- **data-dictionary.csv** – supplied field meanings / units.
- No real customer or production data was used.

### Assumptions
- Each row is treated as an independent record (customer_id values repeat in the practice set).
- Tenure is measured in whole months; bins used for readability only.
- `tickets` is a non-negative integer count.
- `churn` is binary (0 = retained, 1 = churned).
- No missing-value imputation (none exist; learning guide forbids silent replacement).

### Setup
```bash
# Required packages
pip install pandas numpy matplotlib seaborn jupyter

# Open the notebook
jupyter notebook eda_churn_drivers.ipynb

# Or run the validation suite
python run_validations.py
```

### Limitations
- Practice / synthetic data only (n = 160).
- Some tenure × ticket cells have small sample sizes → percentages can be noisy.
- No ticket severity, reason or resolution-time information.
- No survival / cohort analysis over calendar time.
- Contract type is shown for context only; the core requirement is tenure + tickets.

---

## 3. Key Results

**Overall churn rate:** 20.00 % (32 / 160)

**By Tenure**
| Tenure Bin | Customers | Churn Rate |
|------------|-----------|------------|
| 0-12 mo    | 35        | **34.3 %** |
| 13-24 mo   | 33        | 18.2 %     |
| 25-36 mo   | 27        | 11.1 %     |
| 37-48 mo   | 27        | 14.8 %     |
| 49+ mo     | 38        | 18.4 %     |

**By Support Tickets** (selected)
| Tickets | Customers | Churn Rate |
|---------|-----------|------------|
| 0       | 19        | 15.8 %     |
| 2       | 17        |  5.9 %     |
| 4       | 15        | 26.7 %     |
| 6       | 16        | **37.5 %** |

**Interpretation**
- Short-tenure customers (first 12 months) show the highest churn.
- Elevated ticket volumes (especially around 6 tickets) are associated with higher churn.
- The heatmap highlights short tenure + 3+ tickets as the highest-risk segment.

Plots saved in `plots/`:
- `churn_by_tenure.png`
- `churn_by_tickets.png`
- `churn_heatmap_tenure_tickets.png`
- `churn_by_contract.png` (contextual)

---

## 4. Original-to-Output Workflow

1. **Supplied inputs**  
   - `practice-data.csv` and `data-dictionary.csv` copied into the working directory (exact copies).

2. **EDA notebook**  
   - `eda_churn_drivers.ipynb` loads the data, creates tenure bins, computes churn rates by tenure and by tickets, produces four plots, and records key findings.

3. **Validation**  
   - Three required cases (Normal, Missing/Empty, Constraint violation) plus two supporting cases are executed and recorded in `validation-template.csv`.  
   - Executable proof: `python run_validations.py`.

4. **Documentation**  
   - This README captures tools, steps, assumptions, limitations and the complete workflow so a reviewer can reproduce the work.

All artefacts live in one flat directory.

---

## 5. Validation Summary

| ID  | Case                        | Result |
|-----|-----------------------------|--------|
| T01 | Normal input                | PASS   |
| T02 | Missing or empty input      | PASS   |
| T03 | Constraint violation        | PASS   |
| T04 | Tickets effect (supporting) | PASS   |
| T05 | Data integrity (supporting) | PASS   |

Full expected / observed / evidence columns are in `validation-template.csv`.

---

## 6. Submission Hygiene

- No passwords, API keys or real personal data.
- All sample data is the supplied practice set (fictional).
- Files open with standard tools (CSV, Jupyter, PNG).
- Structure is self-contained and reproducible.

---

*End of README*
