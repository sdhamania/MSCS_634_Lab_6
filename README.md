# MSCS 634 — Big Data Lab 6

**Student:** Shobhit  
**Assignment:** Lab 6 — Association Rule Mining (Apriori & FP-Growth)  
**Repository:** [sdhamania/MSCS_634_Lab_6](https://github.com/sdhamania/MSCS_634_Lab_6)

## Purpose

This lab applies **Apriori** and **FP-Growth** to the UCI Online Retail transactional dataset. The workflow covers cleaning invoice-level item records, exploring frequent products and co-occurrence patterns with Seaborn, mining frequent itemsets, generating association rules (support, confidence, lift), and comparing the efficiency and output of both algorithms.

## Setup

```bash
cd "Big Data/Lab 6/MSCS_634_Lab_6"
python -m venv venv
venv\Scripts\activate        # Windows
pip install -r requirements.txt
jupyter notebook MSCS634_Lab6_Association_Rules.ipynb
```

If `data/Online_Retail.xlsx` is missing, the notebook downloads it automatically from the UCI repository.

## Dataset

- **Source:** [UCI Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail)
- **Local file:** `data/Online_Retail.xlsx`
- **Raw size:** 541,909 rows × 8 columns
- **After cleaning (UK, non-cancelled, valid qty/price):** 485,123 line items → **18,019** invoices × **2,122** items (items appearing in ≥50 invoices)
- **Transaction format:** one-hot basket matrix (`InvoiceNo` × product `Description`) for Apriori / FP-Growth

## Key Insights

### Exploration

- Most frequent UK items include **WHITE HANGING HEART T-LIGHT HOLDER**, **JUMBO BAG RED RETROSPOT**, **REGENCY CAKESTAND 3 TIER**, and lunch-bag / party lines.
- The co-occurrence heatmap shows strong pairs within product families (e.g., jumbo bag color variants; Regency teacup colors).

### Frequent Itemsets (`min_support = 0.02`)

- Both algorithms found **401** frequent itemsets (300 size-1, 97 size-2, 4 size-3) with **identical** sets.
- Strong multi-item patterns are mostly same-family variants, e.g.:
  - `{JUMBO BAG PINK POLKADOT, JUMBO BAG RED RETROSPOT}` (support ≈ 0.044)
  - `{ROSES REGENCY TEACUP AND SAUCER, GREEN REGENCY TEACUP AND SAUCER}` (support ≈ 0.039)
  - `{ALARM CLOCK BAKELIKE GREEN, ALARM CLOCK BAKELIKE RED}` (support ≈ 0.031)

### Association Rules (`min_confidence = 0.50`)

- Both algorithms produced **76** rules with the same metrics.
- Highest-lift example: **WOODEN STAR CHRISTMAS SCANDINAVIAN → WOODEN HEART CHRISTMAS SCANDINAVIAN** (confidence ≈ 77%, lift ≈ **27.2**).
- Regency teacup color rules are also very strong (lift ≈ 15–18; some triple-item rules with confidence > 85%).
- These patterns support cross-sell / bundling of matching giftware rather than unrelated groceries.

### Comparison

| Metric | Apriori | FP-Growth |
|--------|---------|-----------|
| Runtime | ~4.64 s | ~0.82 s |
| Frequent itemsets | 401 | 401 |
| Rules (conf ≥ 0.50) | 76 | 76 |
| Identical itemsets? | Yes | Yes |

**FP-Growth was ~5.7× faster** on this wide, sparse retail basket because it uses a compressed FP-tree instead of Apriori’s repeated candidate generation and full scans. Output quality is the same for a fixed support threshold.

## Challenges and Decisions

- **Wide catalog:** ~4k products made unrestricted Apriori expensive; keeping items in ≥50 invoices reduced sparsity while preserving mainstream giftware associations.
- **Cancellations & nulls:** Dropped `InvoiceNo` values starting with `C`, missing descriptions, and non-positive quantity/price so baskets reflect completed purchases.
- **UK-only filter:** Most rows are United Kingdom; restricting to one country avoids mixing incompatible regional assortments.
- **Threshold choice:** `min_support=0.02` and `min_confidence=0.50` yielded interpretable multi-item sets and high-lift rules without flooding the results with trivial single-item “rules.”

## File Structure

```
MSCS_634_Lab_6/
├── MSCS634_Lab6_Association_Rules.ipynb   # Main notebook
├── data/
│   └── Online_Retail.xlsx                 # UCI Online Retail dataset
├── requirements.txt                       # Python dependencies
└── README.md                              # This file
```
