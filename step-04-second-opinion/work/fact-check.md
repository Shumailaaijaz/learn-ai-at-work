# Step 04: fact check of the bank summary

Every figure and policy claim in `work/bank-summary.md`, one per line, with its source and what I checked.

**Status:** lines 1 to 40 checked the first version of the summary. The writer thread then made the changes I accepted from the second opinion, and the re-check at the end covers every line that changed (R1 to R11). Line 20 was wrong in the first version and is fixed in R5. Line 29 (the old 45-day terms) is no longer in the summary.

## Headline and date

| # | Figure or claim in the summary | Source | Check | Result |
| --- | --- | --- | --- | --- |
| 1 | As of Monday 2 November 2026 | figures.csv | Days overdue are counted to 2 Nov (INV-4141, due 22 Aug, is 72 days). 2 Nov 2026 is a Monday. | Confirmed |
| 2 | Amounts in Copperleaf's local currency | README | README not attached | Not checked |
| 3 | Total owed 36,878.25 | figures.csv | Sum of amount_open, all rows | Confirmed |
| 4 | 40 open invoices | figures.csv | Row count | Confirmed |
| 5 | Overdue 18,849.70 | figures.csv | 17,765.64 + 1,084.06 | Confirmed |
| 6 | "mostly by less than 30 days" | figures.csv | 1–30 band is 12,441.91, which is 66.0% of 18,849.70. Oldest in the band is 29 days. | Confirmed (wording doesn't match the "1 to 30" label) |
| 7 | Hotel group owes 10,211.79, all overdue | figures.csv | C001 rows | Confirmed |
| 8 | Oldest invoice 72 days late meets hold trigger | figures.csv; policy 4.1 | 72 > 60 | Confirmed (whether a hold is in place is not in the sources) |

## Age table

| # | Band | Invoices | Amount | Share | Result |
| --- | --- | ---: | ---: | ---: | --- |
| 9 | Not yet due | 24 | 18,028.55 | 48.9% | Confirmed |
| 10 | 1–30 days | 11 | 12,441.91 | 33.7% | Confirmed |
| 11 | 31–60 days | 3 | 3,908.97 | 10.6% | Confirmed |
| 12 | 61–90 days | 1 | 1,414.76 | 3.8% | Confirmed |
| 13 | Disputed, 33 days | 1 | 1,084.06 | 2.9% | Confirmed |
| 14 | Total | 40 | 36,878.25 | 100% | Confirmed |

## Notes under the table

| # | Claim | Source | Check | Result |
| --- | --- | --- | --- | --- |
| 15 | Definition of "overdue" | Policy App. B | Wording matches | Confirmed |
| 16 | 17,765.64 in the three overdue bands | figures.csv | 12,441.91 + 3,908.97 + 1,414.76 | Confirmed |
| 17 | Disputed = challenged and logged with reason and evidence | Policy 6.1 | 6.1 describes how disputes are logged; it doesn't define "disputed". figures.csv says only "disputed". | Partly supported |
| 18 | Disputed invoice not chased until settled | Policy 6.2 | Matches | Confirmed |
| 19 | No invoice more than 90 days overdue | figures.csv | Highest days_overdue is 72 | Confirmed |
| 20 | "Amounts are shown as invoiced" | figures.csv | Column is amount_open. INV-4247 shows 50.50, a balance after part payment. | **Wrong; must be fixed** |
| 21 | Shares to 1 decimal place, sum 99.9% | figures.csv | 48.9 + 33.7 + 10.6 + 3.8 + 2.9 = 99.9 | Confirmed |

## Largest exposure

| # | Figure or claim | Source | Check | Result |
| --- | --- | --- | --- | --- |
| 22 | Harbourline 10,211.79 on five invoices | figures.csv | 1,414.76 + 1,115.12 + 2,583.78 + 2,852.39 + 2,245.74 | Confirmed |
| 23 | 27.7% of total | figures.csv | 10,211.79 ÷ 36,878.25 = 27.69% | Confirmed |
| 24 | All five overdue | figures.csv | Days overdue: 72, 58, 38, 29, 5 | Confirmed |
| 25 | Oldest 72 days, next 58 | figures.csv | INV-4141, INV-4161 | Confirmed |
| 26 | The Lantern Room 6,484.91, 17.6%, none yet due | figures.csv | Five rows, all not yet due. 6,484.91 ÷ 36,878.25 = 17.58%. Next after it is Westgate College Catering at 4,699.53. | Confirmed |
| 27 | Harbourline against its credit limit (not in summary) | customers.csv | customers.csv, row C001: credit_limit 25,000. The balance is 40.8% of the limit, 14,788.21 below it and far from the 10%-over trigger (27,500). | Confirmed. Kept out of the bank summary (goal criterion 2). |

## Policy

| # | Claim | Section | Result |
| --- | --- | --- | --- |
| 28 | 30-day terms from invoice date | 2.1 | Confirmed |
| 29 | Replaced 45-day terms from 1 March 2026 | 2.2 | Confirmed |
| 30 | Reminders at 7, 21, 35 days; final notice signed by Finance Manager at 45 | 5.1 | Confirmed |
| 31 | Two Harbourline invoices, 2,529.88, past 45 days | figures.csv; 5.1 | Confirmed (1,414.76 + 1,115.12; no other invoice is over 45 days) |
| 32 | No new orders delivered on credit while on hold | 4.2 | Confirmed |
| 33 | Hold at more than 60 days overdue or balance more than 10% over limit | 4.1 | Confirmed |
| 34 | Harbourline's 72-day invoice meets first trigger | 4.1; figures.csv | Confirmed |
| 35 | Finance Manager approves a hold | 4.3 | Confirmed |
| 36 | Only Finance Manager lifts it, when cause is cleared or a written payment plan is agreed | 4.4 | Confirmed |
| 37 | Disputed invoice not chased; other invoices still are | 6.2 | Confirmed |

## Sources line

| # | Claim | Check | Result |
| --- | --- | --- | --- |
| 38 | Policy version 4.0, effective 1 March 2026 | Policy header | Confirmed |
| 39 | figures.csv called "Copperleaf's open-invoice listing" | It's a working file from step 02, not a ledger report | Wording needs the Finance Manager's agreement |
| 40 | README called "client-files overview" | README not attached | Not checked |

## Tally

34 lines confirmed, 1 wrong (line 20), 1 partly supported (line 17), 1 needs the Finance Manager's agreement (line 39). Three aren't checked yet: the currency (line 2) and the README description (line 40), because the README wasn't attached, and Harbourline's limit (line 27), because customers.csv wasn't attached.

Left out because they aren't in the summary or the policy: 57.5% of overdue, an "over 90 days 0.00" row, "excluded from aging bands", and "rests with management".

## Re-check of the revised summary

The writer thread has made the changes I accepted from the second opinion. These are the lines that changed or are new, plus the two I couldn't check before (the README is in the repo now). For each one, I read the summary's line and its source myself, then fill in the Result: *Confirmed*, *Wrong* or *Partly supported*, with a short note if it isn't Confirmed.

| # | Line in the revised summary | Replaces | Source to open | What to check | Result |
| --- | --- | --- | --- | --- | --- |
| R1 | "All amounts are in Copperleaf's local currency." | line 2 | `copperleaf/README.md`, "Money" | The README says amounts have no currency symbol and are Copperleaf's local currency | Confirmed (README "Money": "Treat them as Copperleaf's local currency") |
| R2 | "66% of the overdue amount is 1 to 30 days overdue" | line 6 | figures.csv | 12,441.91 ÷ 18,849.70, rounded to a whole percent | Confirmed (66.0%) |
| R3 | "*Disputed* means the invoice is marked as under dispute in the open-invoice list." | line 17 | figures.csv | The disputed invoice is marked "disputed" there, and the sentence claims nothing more | Confirmed (INV-4199, age band "disputed") |
| R4 | "We have chosen to show it on its own line because … it is not chased until the dispute is settled (section 6.2)." | new | Policy 6.2 | The choice is labelled as ours, and 6.2 supports "not chased" | Confirmed |
| R5 | "Amounts are open balances (what is still unpaid on each invoice), to two decimal places." | line 20 | figures.csv | Column is `amount_open`; INV-4247 shows 50.50 after part payment | Confirmed |
| R6 | "No account currently has different terms (section 2.4)." | line 29 | Policy 2.4 | Wording matches 2.4 | Confirmed |
| R7 | "the sources do not show whether a hold has been applied" | new | figures.csv; policy | Neither file records a hold status | Confirmed |
| R8 | "The credit-limit test was not assessed, because limits are held only in Copperleaf's customer list (section 3.2), which this summary does not draw on." | new | Policy 3.2 | 3.2 names the customer list as the only source of limits | Confirmed (3.2: `customers.csv` is the only valid source) |
| R9 | Sources line: "an open-invoice list at 2 November 2026, prepared from Copperleaf's ledger and that week's matched payments (figures.csv)" | line 39 | step 02's work | That is how figures.csv was made in step 02 | Confirmed (step 02, instruction 3: invoices.csv with the "matched" payments from step 01 applied) |
| R10 | Sources line: "Copperleaf's client-files overview (README.md), for the currency" | line 40 | `copperleaf/README.md` | The README is the client-files overview and is used only for the currency | Confirmed (title: "Copperleaf Supply: client files") |
| R11 | "61 to 90 days overdue (Harbourline's 72-day invoice)" | line 12 | figures.csv | The only invoice in that band is Harbourline's INV-4141, 72 days | Confirmed |

**Re-check tally:** all 11 rows confirmed. With line 27 now confirmed against `customers.csv`, every figure and policy claim in the revised summary is traced and confirmed.

---

Checked by Shumaila Aijaz, 10 December 2026
