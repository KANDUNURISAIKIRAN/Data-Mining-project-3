# BasketIQ — Market Basket Analysis

A browser-based market basket analysis dashboard for exploring grocery transactions with Apriori, FP-Growth, and association rule mining.

## Run locally

```bash
npm install
npm run dev
```

Open the local URL printed by Vite. The included `public/Market_Basket_Optimisation.csv` is loaded automatically. Use **Import CSV** to analyze another transaction file.

## Dataset format

CSV rows are transactions and columns are product names. The supplied dataset is headerless; its first row is treated as a basket, not as column headings. Empty cells and repeated products within a basket are ignored. Uploaded CSV files use the same row-per-transaction format.

## Analysis

- **Apriori** generates candidate itemsets level by level and prunes candidates whose subsets are not frequent.
- **FP-Growth** builds a compressed FP-tree and recursively mines conditional pattern bases without candidate generation.
- **Association rules** report support, confidence, and lift; a selected product can constrain matches to the basket side, recommendation side, or either.
- **Product relationships** show pairwise phi correlation and lift for frequently co-purchased items.
- **Algorithm comparison** checks both miners' itemset counts and reports local execution times.

Minimum support is the fraction of all transactions containing an itemset. Lift above 1 indicates co-occurrence more often than expected under independence. Phi correlation is calculated from the two products' binary presence/absence across all baskets.

## Checks

```bash
npm test
npm run lint
npm run build
```
