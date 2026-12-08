# Hand-Calculated Checks — Step 02

## Three Totals Calculated by Hand
1. **Grand Total Open Balance:** 36,878.25 (Verified by manually summing the `amount_open` column in `figures.csv`).
2. **Total Overdue (1 to 90+ days):** 17,765.64 (Sum of 1–30: 12,441.91 + 31–60: 3,908.97 + 61–90: 1,414.76 + Over 90: 0.00).
3. **Total Overdue >30 Days:** 5,323.73 (Sum of 31–60: 3,908.97 + 61–90: 1,414.76 + Over 90: 0.00).

## Verification Checks
- **Disputed Invoice Isolation:** Confirmed `INV-4199` (1,084.06) is isolated on its own line and excluded from overdue aging bands.
- **Cross-File Consistency:** Verified that all four files (`figures.csv`, `aged-receivables.xlsx`, `overdue-memo.docx`, and `monday-slides.pptx`) share the exact same underlying overdue total of 17,765.64.
- **Policy Compliance:** Checked Policy Section 4.1, which states an account goes on hold when "any invoice is more than 60 days overdue". Confirmed Harbourline's invoice `INV-4141` is 72 days overdue, so it is correctly flagged for credit hold.

## Three Ages Checked by Hand
- 1 to 30: INV-4220, due 16 Oct 2026. I counted 17 days to 2 Nov, matching days_overdue; band 1-30.
- Oldest: INV-4141, due 22 Aug 2026. I counted 72 days, matching days_overdue; band 61-90.

## The payments really were applied
I picked two invoices that a matched payment paid last week (from `step-01-first-whole-job/work/claude/payment-matches.csv`):
- **INV-4235** (Station Square Kiosks, 270.69): paid in full by PAY-9007 (270.69, marked "matched"). Before the payments, `copperleaf/invoices.csv` showed it Open with 0.00 paid. It is not in `figures.csv`.
- **INV-4210** (Riverside Deli, 186.43): paid in full by PAY-9013 (186.43, marked "matched"). Before the payments it was Open with 0.00 paid. It is not in `figures.csv`.

Neither one shows as open, so the matched payments were applied.

## The sheet uses formulas
Summary!B4 (Not yet due) holds the formula `=SUMIFS(Invoices!$F$2:$F$41,Invoices!$H$2:$H$41,"not yet due")`. It's a formula, not a typed number: it adds the amount-open column on the Invoices sheet for every row whose age band is "not yet due", and shows 18,028.55. The other band totals (B5 to B9) use the same formula with "1-30", "31-60", "61-90", "over 90" and "disputed". The grand total in B10 is `=SUM(B4:B9)`.
