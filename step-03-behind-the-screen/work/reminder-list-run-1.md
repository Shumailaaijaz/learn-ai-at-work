Sources used: step-02-three-deliverables/work/claude/figures.csv (open invoices), copperleaf/policies/credit-and-collections-policy.md version 4.0 (effective 1 March 2026), sections 5.1 and 6.2; copperleaf/payments-week-44.csv read only to check for payments cleared last week.

# Copperleaf Supply: payment reminders (draft)

As of Monday 2 November 2026. Draft only. Nothing has been sent, nobody has been contacted, and a person must read and send every reminder (policy 5.2, 5.3).

Each overdue invoice appears once, at the highest stage of policy 5.1 it has reached. Days overdue are taken from `figures.csv`.

| Stage reached | Invoice | Customer | Due date | Days overdue | Amount open | Action (policy 5.1) | Who does it |
|---|---|---|---|---|---|---|---|
| 60 days | INV-4141 | Harbourline Hotels Group | 2026-08-22 | 72 | 1,414.76 | Account placed on hold (section 4) | Finance Manager (Credit Controller proposes, 4.3) |
| 45 days | INV-4161 | Harbourline Hotels Group | 2026-09-05 | 58 | 1,115.12 | Final notice, signed by the Finance Manager | Finance Manager (Credit Controller drafts, section 11) |
| 35 days | INV-4193 | Harbourline Hotels Group | 2026-09-25 | 38 | 2,583.78 | Phone call to the customer's accounts contact | Credit Controller |
| 35 days | INV-4196 | Pocket Espresso Bar | 2026-09-26 | 37 | 210.07 | Phone call to the customer's accounts contact | Credit Controller |
| 21 days | INV-4206 | Pocket Espresso Bar | 2026-10-04 | 29 | 129.15 | Second reminder, with a statement of the account | Credit Controller |
| 21 days | INV-4207 | Harbourline Hotels Group | 2026-10-04 | 29 | 2,852.39 | Second reminder, with a statement of the account | Credit Controller |
| 7 days | INV-4217 | Seven Bridges Hostel | 2026-10-14 | 19 | 341.14 | Friendly reminder email | Credit Controller |
| 7 days | INV-4220 | Riverside Deli | 2026-10-16 | 17 | 495.46 | Friendly reminder email (see note 1) | Credit Controller |
| 7 days | INV-4221 | Maple Court Care Home | 2026-10-17 | 16 | 1,487.44 | Friendly reminder email | Credit Controller |
| 7 days | INV-4224 | Westgate College Catering | 2026-10-18 | 15 | 3,037.99 | Friendly reminder email | Credit Controller |
| 7 days | INV-4231 | Westgate College Catering | 2026-10-24 | 9 | 941.00 | Friendly reminder email | Credit Controller |
| 7 days | INV-4234 | Fig & Honey Patisserie | 2026-10-25 | 8 | 187.61 | Friendly reminder email | Credit Controller |

12 invoices.

## Left out

- **INV-4199, Brickyard Bistro (33 days, 1,084.06): disputed.** Reminders stop until the dispute is settled (policy 6.2). Brickyard has no other overdue invoice.
- **Overdue but under 7 days, so no stage reached yet:** INV-4237 Morning Tide Coffee (5), INV-4238 Harbourline Hotels Group (5), INV-4245 Fig & Honey Patisserie (2).
- **Not yet due:** every other invoice in `figures.csv`.
- **Paid last week:** none of the invoices on this list. No payment in `payments-week-44.csv` (26 to 30 October) quotes any of their invoice numbers.

## Notes to check before use

1. **INV-4220 Riverside Deli may already be paid.** PAY-9037 on 28 October is from Riverside Deli for exactly 495.46, the amount of INV-4220, but its reference is "OCT STATEMENT", not an invoice number. Under policy 8.1 it can't be applied by guesswork, so `figures.csv` still shows INV-4220 open and it stays on the list. Confirm the payment with Riverside (8.2) before sending this reminder. If it's confirmed for INV-4220, take the invoice off.
2. **Harbourline Hotels Group appears four times.** It has invoices at the 60, 45, 35 and 21-day stages. Because INV-4141 is over 60 days, the account goes on hold (4.1). Its accounts contact may need one combined approach rather than four separate messages. That's a choice for the Finance Manager.
3. **Days overdue come from `figures.csv`.** They weren't recalculated. Spot check: INV-4141 was due 22 August 2026, and 2 November is 72 days later, which matches.
