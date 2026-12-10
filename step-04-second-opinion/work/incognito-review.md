# Second opinion on the bank summary

*Reviewer: a fresh incognito Claude chat, outside the project, that never saw the drafting or grading threads. Review date: 9 December 2026. Summary reviewed: as of Monday 2 November 2026.*

The reviewer ran twice. The first run didn't have `figures.csv` or the credit policy, so it rebuilt the figures from `invoices.csv` and `payments-week-44.csv` and couldn't check the policy (it is kept at the end of this file). The second run, below, had all four files: `goal.md`, `bank-summary.md`, `figures.csv` and the policy. It is the one I respond to.

Under each point, my decision: *accepted*, *rejected* (and why) or *checked, not a problem*.

---

## Second run: with figures.csv and the policy

### Points from the first run now settled

- **The Riverside Deli payment is no longer an issue.** The summary is right not to apply the unreferenced 495.46. Policy section 8.1 says a payment that can't be matched is never applied to an invoice by guesswork.
- **The hold wording is no longer a contradiction.** The summary mirrors sections 4.1 and 4.3 faithfully.

### Wrong, unclear or missing

**1. "Amounts are shown as invoiced, to two decimal places."**
This is wrong. figures.csv gives open amounts (its column is amount_open), not invoiced amounts. One not-yet-due invoice for Bluebell Tea House is listed at 50.50, the balance left after a part payment.
*How sure:* high.

**My decision:** *accepted.* figures.csv's column is `amount_open`, and Bluebell Tea House's INV-4247 shows 50.50, a balance after part payment. The amounts are open balances, so the line is a wrong fact (criterion 4).

**2. "Sources: Copperleaf's open-invoice listing at 2 November 2026 (figures.csv)"**
This overstates where the numbers come from. figures.csv is a working file prepared in an earlier step (step-02-three-deliverables/work/claude/), not a report from Copperleaf's ledger. A bank will read "Copperleaf's open-invoice listing" as a system extract. The Finance Manager should confirm she can stand behind that description.
*How sure:* medium-high.

**My decision:** *accepted.* figures.csv is the open-invoice list I built in step 2 from Copperleaf's ledger and last week's matched payments, not a system report. The Sources line should say that, so Rosa can sign it.

**3. "whose oldest invoice (72 days late) meets the trigger for a credit hold" and "Harbourline's 72-day invoice meets the first trigger."**
This is accurate but leaves the obvious question open. The reminder schedule (section 5.1) has the hold at 60 days overdue, so a bank will ask whether Harbourline is on hold. The answer isn't in the sources, and the goal rightly forbids claiming it. The summary doesn't say the status is unconfirmed, though, so it fails "nothing the bank would need to ask about".
*How sure:* high that a bank will ask.

**My decision:** *accepted.* The goal forbids claiming a hold status, but the bank will ask (criterion 5). The summary should say the sources don't show whether the hold has been applied.

**4. "or when its balance is more than 10% over its credit limit (section 4.1)"**
This trigger is stated but never applied to the figures, because credit limits aren't in figures.csv. Under section 3.2, limits live only in the customer list. A reader could take the silence to mean no account breaches its limit. It would be safer to say this test was not assessed.
*How sure:* medium-high.

**My decision:** *accepted.* Credit limits are only in `customers.csv` (section 3.2), which isn't a source for this summary. Saying the limit test wasn't assessed stops the bank reading silence as "no breach".

**5. "A disputed invoice is one the customer has challenged and Copperleaf has logged with the reason and evidence (section 6.1)."**
This is mostly supported, but it goes a step beyond the sources:

- Section 6.1 is a procedure ("logged within 2 working days… with the invoice number, the reason and the evidence"), not a definition, and Appendix B does not define "disputed".
- figures.csv only marks the invoice "disputed". It doesn't show that it was logged with reason and evidence.

So the sentence asserts something about this invoice that can't be traced.
*How sure:* medium.

**My decision:** *accepted.* Section 6.1 is how a dispute is logged, not a definition, and figures.csv only marks the invoice as disputed. The definition should say only what the sources support.

**6. "All amounts are in Copperleaf's local currency."**
This is unchanged from the first run. The README wasn't provided, so the reviewer couldn't check what it says. If it names the currency, the summary should name it, because a bank officer will ask which currency.
*How sure:* medium.

**My decision:** *checked, not a problem.* `copperleaf/README.md` says amounts have no currency symbol and are Copperleaf's local currency, and goal.md allows this wording for the currency.

**7. Nothing on unallocated payments.**
Policy section 8 and Appendix B treat unmatched and overpaid receipts as a recognised category. The week-44 payments file shows several: about 1,917.76 not matched to any open invoice, plus the 495.46 statement payment. Those last two figures come from the first run's check against payments-week-44.csv. A bank assessing receivables would usually want the gross balance and any cash held against it. figures.csv doesn't contain these amounts, so the summary can't include them under the goal's rules. This is a gap in the goal or the source file rather than an error in the summary.
*How sure:* high on the facts; low on whether it belongs on this page.

**My decision:** *rejected.* goal.md allows figures only from figures.csv, which has no unallocated payments, so they can't go on this page. It's a gap in the goal for a later version, not an error in the summary.

**8. "of which 18,849.70 is overdue, mostly by less than 30 days"**
"Less than 30" doesn't match the "1 to 30 days" band label, though it's true in practice because the oldest invoice in that band is 29 days overdue. "Mostly" is vague: the band is 66% of the overdue total.
*How sure:* high, but minor.

**My decision:** *accepted.* "Less than 30" doesn't match the "1 to 30 days" label, and 66% (12,441.91 of 18,849.70) is clearer than "mostly".

**9. "61 to 90 days overdue | 1 | 1,414.76"**
The summary never says this single invoice is Harbourline's 72-day invoice. The reader has to connect the table to a later section.
*How sure:* high; a minor clarity point.

**My decision:** *accepted.* A short note in the table saying this is Harbourline's oldest invoice saves the reader joining two sections.

**10. "It is shown on its own because it is not chased until the dispute is settled."**
The reason for showing the invoice separately is the writer's choice, not policy. Section 6.2 supports the "not chased" part. Criterion 4 at level 3 asks for judgements to be labelled, and this one isn't.
*How sure:* low-medium.

**My decision:** *accepted.* Showing the invoice on its own line is our choice, so it should be labelled as one (criterion 4, level 3). Section 6.2 still supports the "not chased" part.

**11. "This replaced 45-day terms from 1 March 2026 (section 2.2)."**
This is accurate. But criterion 3 marks down use of the superseded 45-day rule, and a strict grader could trip on its mere mention. It also adds little for the bank. Section 2.4 ("No account currently has different terms") would be more useful to a credit officer.
*How sure:* low; a judgement call.

**My decision:** *accepted.* Mentioning the old 45-day terms is accurate but invites questions the bank doesn't need (criterion 5). Section 2.4, "No account currently has different terms", is more useful.

### Checked and correct

**Figures, against figures.csv:**

- The band counts and amounts are all correct: 24 invoices / 18,028.55 not yet due, 11 / 12,441.91 at 1 to 30 days, 3 / 3,908.97 at 31 to 60, 1 / 1,414.76 at 61 to 90, and 1 / 1,084.06 disputed.
- The totals (40 invoices / 36,878.25) and the overdue figures 18,849.70 and 17,765.64 are correct.
- All shares are correct and sum to 99.9%.
- Harbourline's five invoices total 10,211.79, all overdue. The oldest are 72 and 58 days overdue, and those two sum to 2,529.88.
- The Lantern Room's 6,484.91, none yet due, is the next-largest balance; Westgate College Catering is third at 4,699.53.
- The disputed invoice is 33 days overdue. 2 November 2026 is a Monday.

**Policy statements, against the policy:**

- Section 2.1: 30-day terms.
- Section 2.2: 45-day terms replaced from 1 March 2026.
- Section 5.1: reminders at 7, 21, 35 and 45 days, with the final notice signed by the Finance Manager.
- Section 4.1: both hold triggers.
- Section 4.2: no delivery on credit while an account is on hold.
- Section 4.3: the Finance Manager approves a hold.
- Section 4.4: only the Finance Manager lifts a hold, once the cause is cleared or a written payment plan is agreed.
- Section 6.2: reminders stop on a disputed invoice, and the customer's other invoices are still chased.
- Appendix B: the definition of "overdue". The disputed invoice meets it, so counting it in the overdue total is consistent.
- Not used: no superseded rule from Appendix A is applied.

---

<details>
<summary>First run (without figures.csv or the policy), kept for the record</summary>

### How the summary was checked

figures.csv and the Credit and Collections Policy were not available for this review. The figures were instead checked against invoices.csv and payments-week-44.csv: the referenced payments were applied, and the open balance at 2 November was rebuilt from them. That rebuild matches the summary to the cent in every band, count and share, except where noted below, so figures.csv was very likely built the same way. Policy statements could only be checked against goal.md, not against the policy itself.

### Findings: wrong, unclear or missing

**1. "Amounts are shown as invoiced, to two decimal places."**
This is wrong. One not-yet-due invoice (INV-4247, 100.99) was half paid on 27 October (50.49). The 18,028.55 not-yet-due total only reconciles if its remaining 50.50 is used, so the figures are outstanding balances, not invoiced amounts.
*Confidence:* high, since the band total only adds up with 50.50.

**2. "1 to 30 days overdue | 11 | 12,441.91"**
This band includes INV-4220 (495.46, Riverside Deli), but Riverside Deli paid exactly 495.46 on 28 October with the reference "OCT STATEMENT". Without that invoice:

- the band is 10 invoices totalling 11,946.45
- total overdue is 18,354.24
- the total owed is 36,382.79 on 39 invoices

Leaving an unreferenced payment unapplied can be a fair call. But then the summary overstates both the overdue amount and the total, and the Finance Manager may not be able to sign it as fact.
*Confidence:* high that a matching payment exists; medium that it should have been applied.

**3. Unapplied cash is not mentioned anywhere.**
The same week's payments include about 1,917.76 that went to no open invoice:

- 640.00 from Kestrel Events, with no invoice reference
- 212.40 from Little Fern Café, quoting INV-9999, which does not exist
- 152.91 from Quarry Lane Café for INV-4122, which was already paid
- a duplicate payment of 792.45 from Sunny Side Diner for INV-4215
- a 120.00 overpayment from Station Square Kiosks on INV-4242

A credit officer looking at receivables would usually want to know about cash held against them. This falls outside the two named sources, so it may be a scope question rather than an error.
*Confidence:* high on the facts; low to medium on whether it belongs on the page.

**4. "whose oldest invoice (72 days late) meets the trigger for a credit hold under Copperleaf's policy" and "Harbourline's 72-day invoice meets the first trigger."**
This is unclear. The invoice passed 60 days overdue around 22 October, and the summary never says whether a hold is in place. A bank will ask straight away, which breaks criterion 5 ("nothing the bank would need to ask about"). The goal is right not to let the summary claim a hold status the sources don't support, but the gap should at least be acknowledged.
*Confidence:* high that this leaves an open question for the reader.

**5. "an account is placed on hold when any invoice is more than 60 days overdue… The Finance Manager approves a hold"**
These two sentences pull against each other: the first reads as automatic and the second as discretionary. Which one the policy means cannot be told without section 4.
*Confidence:* medium.

**6. "All amounts are in Copperleaf's local currency."**
No currency is named. The goal allows this wording because Copperleaf's README says it, but a bank officer will still ask which currency. If the README names the currency, the summary should name it too.
*Confidence:* medium; depends on what the README says.

**7. "of which 18,849.70 is overdue, mostly by less than 30 days"**
The band is labelled "1 to 30 days", which includes day 30, so "less than 30" doesn't match the label. The sentence is true in practice, because the oldest invoice in the band is 29 days overdue. "Mostly" is also vague: the band is 66% of the overdue amount, and saying so would be clearer.
*Confidence:* high, but minor.

**8. "61 to 90 days overdue | 1 | 1,414.76"**
The summary never says that this single invoice is Harbourline's 72-day invoice, so a reader has to connect two separate sections to work it out.
*Confidence:* high; a minor clarity point.

**9. "This replaced 45-day terms from 1 March 2026 (section 2.2)."**
Mentioning the superseded rule is accurate and does not amount to using it. But it adds nothing for the bank and invites questions about older invoices, which is weak against criterion 5's "every sentence earns its place". All invoices in invoices.csv are on 30-day terms.
*Confidence:* low; this is a judgement call.

**10. "Disputed (33 days overdue) | 1 | 1,084.06"**
Neither the customer nor the nature of the dispute is given, and a bank may ask whether it concerns pricing or delivery. The customer is Brickyard Bistro, which paid its other invoice of the same date.
*Confidence:* low; this is optional detail.

**11. Policy sections cited (2.1, 2.2, 4.1 to 4.4, 5.1, 6.1, 6.2, Appendix B)**
None of these could be verified in this review. The rules match what goal.md describes, but the section numbers themselves need checking against the policy file.
*Confidence:* not verifiable.

### Figures checked and found correct

These figures match the rebuild from invoices.csv and payments-week-44.csv.

- **Band amounts and counts:** the 31 to 60 day band (3,908.97 on 3 invoices), the 61 to 90 day band (1,414.76), the disputed invoice (1,084.06) and not yet due (18,028.55 on 24 invoices) all match.
- **Overall totals:** the total owed is 36,878.25 on 40 invoices, subject to finding 2. The overdue figures of 18,849.70 and 17,765.64 match.
- **Shares:** 48.9%, 33.7%, 10.6%, 3.8%, 2.9%, 27.7% and 17.6% are all correct, and the band shares do sum to 99.9%.
- **Harbourline:** its five open invoices total 10,211.79, and all are overdue. The oldest are 72 and 58 days overdue, and those two sum to 2,529.88. They are the only invoices more than 45 days overdue.
- **Next-largest balance:** 6,484.91 on five invoices, none yet due. No other customer's balance exceeds it.
- **Date:** 2 November 2026 is a Monday.

</details>
