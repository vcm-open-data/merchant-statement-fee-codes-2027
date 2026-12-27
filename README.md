# Merchant Credit Card Statement Fee Codes & Junk-Fee Taxonomy (2027)

> **Live Interactive Calculator & Auto-Updating Terminal:** [https://swipespreads.com/fees/](https://swipespreads.com/fees/)  
> **Free Zero-Ad Embeddable Widget (for Blogs, CPAs, Brokers & Newsrooms):** [https://swipespreads.com/widgets/](https://swipespreads.com/widgets/)  
> **Publisher:** VCM Open Data · **License:** CC BY 4.0 (Attribution Required)

Classification of 20 cryptic merchant processing statement abbreviations (NABU, APF, FANF, PCI non-compliance, Regulatory Product Fee) separating real Visa/Mastercard passthroughs from negotiable junk fees.

## Files Included
- `merchant_statement_fees_2027.csv` — Clean RFC-4180 CSV (`20` rows) ready for pandas, R, Excel, and Google Sheets.
- `merchant_statement_fees_2027.json` — Structured JSON with official source references and verification metadata.
- `datapackage.json` — Frictionless Data tabular package descriptor.
- `dataset-metadata.json` — Kaggle dataset descriptor.

## Key Verified 2027 Highlights
- Classifies **20 real merchant statement line items** into **Real Card-Network Passthrough (6)**, **Negotiable / Often Padded (10)**, and **Pure Processor Junk Fee (4)**.
- Tracks 2027 **Durbin Amendment / Reg II** status (*Corner Post v. Board of Governors*, Eighth Cir. vacatur stay — `$0.21 + 0.05%` regulated debit cap remains provisionally active entering Jan 1, 2027).
- Live searchable fee decoder & flat-rate vs. interchange-plus auditor: [https://swipespreads.com/fees/](https://swipespreads.com/fees/)

## Primary Source Verification
Verified against published Visa U.S.A. Interchange Reimbursement Fees, Mastercard U.S. Region Interchange Programs, Federal Reserve Regulation II, and processor fee schedules.

## How to Cite (CC BY 4.0)
When referencing this dataset in articles, newsletters, or research notebooks, please attribute:
```markdown
Data via [SwipeSpreads.com](https://swipespreads.com/fees/) (VCM Open Data, CC BY 4.0).
```
