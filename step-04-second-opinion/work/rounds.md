# Step 04 rounds

## Round 1

Reviewer: Claude (reviewer thread), 9 December 2026. Graded against `goal.md`. The summary was not edited.

### Fact check against figures.csv

I recomputed every figure from `step-02-three-deliverables/work/claude/figures.csv` (40 rows) and checked every policy claim against `copperleaf/policies/credit-and-collections-policy.md`.

| Figure in the summary | Recomputed from figures.csv | Result |
| --- | --- | --- |
| Total owed 36,878.25, 40 invoices | 36,878.25, 40 rows | ✅ |
| Not yet due: 24 invoices, 18,028.55, 48.9% | 24, 18,028.55, 48.89% | ✅ |
| 1 to 30 days: 11, 12,441.91, 33.7% | 11, 12,441.91, 33.74% | ✅ |
| 31 to 60 days: 3, 3,908.97, 10.6% | 3, 3,908.97, 10.60% | ✅ |
| 61 to 90 days: 1, 1,414.76, 3.8% | 1, 1,414.76, 3.84% | ✅ |
| Disputed: 1, 1,084.06, 2.9%, 33 days overdue | INV-4199, 1,084.06, 2.94%, 33 days | ✅ |
| Shares add up to 99.9% | 48.9 + 33.7 + 10.6 + 3.8 + 2.9 = 99.9 | ✅ |
| Overdue 18,849.70 = 17,765.64 + 1,084.06 | 12,441.91 + 3,908.97 + 1,414.76 = 17,765.64; + 1,084.06 = 18,849.70; 18,028.55 + 18,849.70 = 36,878.25 | ✅ |
| "most of that is less than 30 days late" | 12,441.91 of 18,849.70 = 66%; oldest invoice in the band is 29 days | ✅ |
| No invoice more than 90 days overdue | Maximum is 72 days | ✅ |
| Harbourline: 10,211.79, five invoices, all overdue, 27.7% | 10,211.79, 5 invoices, all overdue, 27.69% | ✅ |
| Harbourline oldest 72 days, next oldest 58 | INV-4141 72 days, INV-4161 58 days | ✅ |
| Next-largest balance 6,484.91, none yet due | The Lantern Room, 6,484.91 on 5 invoices, all not yet due | ✅ |
| Two Harbourline invoices past 45 days, totalling 2,529.88 | 1,414.76 + 1,115.12 = 2,529.88; no other customer has an invoice past 45 days | ✅ |

| Policy claim | Section | Result |
| --- | --- | --- |
| 30-day terms from invoice date | 2.1 | ✅ |
| Replaced 45-day terms from 1 March 2026 | 2.2 | ✅ (described as replaced, not applied) |
| Reminders at 7, 21, 35 and 45 days, final notice signed by Finance Manager | 5.1 | ✅ |
| Hold at more than 60 days overdue or more than 10% over limit | 4.1 | ✅ |
| No new orders on credit while on hold | 4.2 | ✅ |
| Finance Manager approves a hold; only the Finance Manager lifts it, once cause cleared or written payment plan agreed | 4.3, 4.4 | ✅ |
| Reminders stop on a disputed invoice; other invoices still chased | 6.2 | ✅ |
| Version 4.0, effective 1 March 2026 | Policy header table | ✅ |

No arithmetic error, no untraceable figure, no superseded rule applied. No credit limit or hold status is claimed: the summary says Harbourline "has met the trigger", not that it is on hold, which the sources support.

### Grades

| Criterion | Grade |
| --- | --- |
| 1. Total owed and overdue, by age band | 3 |
| 2. The largest single exposure | 3 |
| 3. What the policy does about late accounts | 3 |
| 4. True to the sources | 3 |
| 5. Clear for the bank, and fits one page | **1** |

**Not ready yet:** criterion 5 is below 2.

**1. Total owed and overdue, by age band: 3.**
Earns it: the table gives every band from figures.csv with invoice counts and shares, e.g. "| Disputed (33 days overdue) | 1 | 1,084.06 | 2.9% |" and "| **Total owed** | **40** | **36,878.25** | **100%** |"; the overdue total is stated as a sum, "The total overdue is 18,849.70: 17,765.64 in the three overdue bands plus the 1,084.06 disputed invoice"; and the date is on the page, "**As of Monday 2 November 2026**". The disputed invoice is kept in its own row and says so.

**2. The largest single exposure: 3.**
Earns it: "Harbourline Hotels Group owes 10,211.79 on five invoices, which is 27.7% of the total owed. All five are overdue. The oldest is 72 days past its due date". Context against the next balance: "The next-largest balance is 6,484.91, owed by one customer, and none of it is yet due." It claims no credit limit or hold status. Small weakness: the next-largest customer is not named ("one customer"), which a bank may ask about.

**3. What the policy does about late accounts: 3.**
Earns it: current rules with sections, e.g. "customers pay within 30 days of the invoice date (policy section 2.1)" and "an account is placed on hold when any invoice is more than 60 days overdue, or when its balance is more than 10% over its credit limit (section 4.1)". Links policy to figures: "Two of Harbourline's invoices, totalling 2,529.88, are past the 45-day final-notice point" and "Harbourline's 72-day invoice meets the first trigger". Disputes covered: "reminders stop on a disputed invoice until the dispute is settled (section 6.2)".

**4. True to the sources: 3.**
Earns it: every figure checked above traces to figures.csv directly or as a stated sum, every policy claim to a section, and the Sources line names both files. Rounding is consistent and stated: "Amounts are shown as invoiced, to two decimal places … Shares are rounded to one decimal place, so they add up to 99.9%." The summary makes almost no judgements; the one near-judgement, "most of that is less than 30 days late", is a checked fact (66%). One minor point: the definition "one the customer has formally questioned" is a paraphrase without a section; policy 6.1 (a dispute is logged with the invoice number, reason and evidence) would support it if cited.

**5. Clear for the bank, and fits one page: 1 (not yet).**
Loses it: the "meets" level requires "a currency and date on every figure", and the summary says "the source figures do not name a currency." That is honest, and it is true of figures.csv and the policy (Copperleaf's README only says amounts are in its local currency). But a bank officer will certainly ask "in what currency?", so the summary still contains something the bank would need to ask about. **This is a gap between the goal and the sources, not a writing fault: the writer must not invent a currency.** Rosa has to supply it (or the goal has to be changed to accept "Copperleaf's local currency").
Otherwise close to 2: it fits one page (about 520 words with the table), uses no invoice numbers, customer IDs or staff first names, and defines "disputed". Other things holding it back:
- The Sources line puts internal folder paths in front of the bank: "`step-02-three-deliverables/work/claude/figures.csv`". The file names are required by criterion 4, but the folder path is internal shorthand.
- "credit hold" and "overdue" are not defined for an outside reader, and "owed by one customer" leaves an obvious question.
- For a 3, the "In brief" headline is five sentences; the guide asks for two or three.

### The three changes that would most improve it

1. **Currency (fixes criterion 5).** Ask Rosa which currency Copperleaf invoices in, and state it once near the top ("All amounts are in …"), replacing "the source figures do not name a currency". Don't guess one. If Rosa decides the bank already knows, change the goal instead and record why.
2. **Answer the bank's obvious questions.** Name the next-largest customer (The Lantern Room, 6,484.91, 17.6% of the total, all not yet due) instead of "one customer"; define "overdue" (past the due date and not fully paid, policy Appendix B) and "credit hold" (no new orders delivered on credit, section 4.2) where they first appear; and cite section 6.1 for the "disputed" definition.
3. **Tighten the opening and the Sources line.** Cut "In brief" to two or three sentences (total and overdue; the largest exposure and its hold trigger). Describe the sources in plain words with their file names, e.g. "Copperleaf's open-invoice listing at 2 November 2026 (figures.csv) and its Credit and Collections Policy, version 4.0 (credit-and-collections-policy.md)", without the internal folder paths.

## Round 2

Reviewer: Claude (reviewer thread), 9 December 2026. Graded against the same `goal.md` (unchanged since round 1). The summary was not edited.

### What changed since round 1

| Round 1 change | Done? | Line in the summary |
| --- | --- | --- |
| 1. State the currency | **No** | Still "the source figures do not name a currency." |
| 2. Name the next-largest customer; define "overdue", "credit hold" and "disputed" with sections | Yes | "The next-largest balance is The Lantern Room's 6,484.91 (17.6% of the total)"; "An invoice is *overdue* when it is past its due date and not fully paid (policy Appendix B)"; "**Credit hold** (no new orders are delivered on credit; section 4.2)"; "logged with the reason and evidence (section 6.1)" |
| 3. Shorter headline; plain Sources line | Yes | "In brief" is now two sentences; "Sources: Copperleaf's open-invoice listing at 2 November 2026 (figures.csv) … Credit and Collections Policy, version 4.0, effective 1 March 2026 (credit-and-collections-policy.md)" |

### Fact check

Every figure and policy claim checked in round 1 is unchanged and still correct. New or reworded claims:

| Claim | Check | Result |
| --- | --- | --- |
| The Lantern Room 6,484.91, 17.6% of the total, none yet due | 6,484.91 ÷ 36,878.25 = 17.58%; all five invoices not yet due | ✅ |
| 18,849.70 overdue, "mostly by less than 30 days" | 12,441.91 of 18,849.70 = 66.0%; oldest in that band is 29 days | ✅ |
| Overdue = past its due date and not fully paid | Policy Appendix B | ✅ |
| Disputed = challenged by the customer and logged with the reason and evidence | Policy 6.1 | ✅ |
| On hold, no new orders are delivered on credit | Policy 4.2 | ✅ |
| Oldest invoice (72 days) meets the hold trigger | 72 > 60, policy 4.1 | ✅ |

No arithmetic error, no untraceable figure, no superseded rule.

### Grades

| Criterion | Round 1 | Round 2 |
| --- | --- | --- |
| 1. Total owed and overdue, by age band | 3 | 3 |
| 2. The largest single exposure | 3 | 3 |
| 3. What the policy does about late accounts | 3 | 3 |
| 4. True to the sources | 3 | 3 |
| 5. Clear for the bank, and fits one page | 1 | **1** |

**Not ready yet:** criterion 5 is still below 2, for one reason only.

**1. Total owed and overdue, by age band: 3.** Unchanged and still earned: the table with counts and shares ("| **Total owed** | **40** | **36,878.25** | **100%** |"), the overdue total as a stated sum, and "**As of Monday 2 November 2026**".

**2. The largest single exposure: 3.** Now stronger: the comparison names the customer, "The next-largest balance is The Lantern Room's 6,484.91 (17.6% of the total), and none of it is yet due." Still no credit-limit or hold-status claim.

**3. What the policy does about late accounts: 3.** Unchanged and still earned; the credit hold is now explained where it is first used: "**Credit hold** (no new orders are delivered on credit; section 4.2)".

**4. True to the sources: 3.** The round 1 minor point is fixed: the "disputed" definition now cites section 6.1. The Sources line names both files and the policy version. Rounding is still stated and consistent.

**5. Clear for the bank, and fits one page: 1 (not yet).**
Loses it on the currency alone: "the source figures do not name a currency." The "meets" level requires "a currency and date on every figure", and a bank officer would ask about it. As in round 1, this can't be fixed by the writer: neither source names a currency, and inventing one would fail criterion 4. **It needs a decision from Rosa (or from you as the person running the step):** either supply Copperleaf's currency as a stated fact, or change the goal to accept "Copperleaf's local currency" and record why.
Everything else now reaches 3: it fits one page (about 540 words with the table), uses no invoice numbers, customer IDs, staff first names or folder paths, defines "overdue", "disputed" and "credit hold", and opens with a two-sentence headline a busy reader could stop at. Once the currency is settled, I'd expect a 3 here.

### The changes that would most improve it

1. **Settle the currency (the only blocker).** Get the currency from Rosa and add one line under the date, e.g. "All amounts are in [currency], as invoiced," removing "the source figures do not name a currency". Or, if Rosa decides otherwise, change criterion 5 in `goal.md` and note the decision here. Don't let the writer pick a currency.
2. **Optional polish:** "one hotel group" in the headline could name Harbourline Hotels Group, so the bank doesn't need to read on to match it to the next section.
3. **Optional polish:** the sentence "This replaced 45-day terms from 1 March 2026 (section 2.2)" is correct but tells the bank about an old rule it doesn't need; cut it if space is tight.

Round 2 of at most three. The writing is done; only the currency decision is left before round 3.

### Changes after round 1 (writer, 9 December 2026)

- **Currency (change 1):** no source names a currency. `copperleaf/README.md` says amounts are in Copperleaf's local currency, so the learner (deciding for Rosa) chose to say "Copperleaf's local currency" rather than invent one. `goal.md` now lists that README as the currency source (goal paragraph and criterion 4), and the summary states the currency once under the date and names the README in its Sources line.
- **Change 2:** named The Lantern Room as the next-largest balance (6,484.91, 17.6%); defined "overdue" (Appendix B) and "credit hold" (section 4.2); cited section 6.1 for "disputed".
- **Change 3:** cut "In brief" to two sentences; Sources line now describes the files in plain words without folder paths.
- Nothing else in the summary was changed.

## Round 3

Reviewer: Claude (reviewer thread), 9 December 2026. Graded against `goal.md` **as amended after round 2** (it now names `copperleaf/README.md` as the source for the currency, in the goal paragraph and criterion 4). The summary was not edited.

### What changed since round 2

| Change | Done? | Line in the summary |
| --- | --- | --- |
| State the currency | Yes | "**As of Monday 2 November 2026. All amounts are in Copperleaf's local currency.**" The old line "the source figures do not name a currency" is gone. |
| Name the currency's source | Yes | "Copperleaf's client-files overview (README.md), for the currency." |
| Optional: name Harbourline in the headline | No | Still "one hotel group" |
| Optional: cut the 45-day sentence | No | Still "This replaced 45-day terms from 1 March 2026 (section 2.2)." |

**A note on how the currency was settled.** The decision was not a named currency from Rosa; it was to state "Copperleaf's local currency" and change the goal so that `copperleaf/README.md` counts as a source for it. That is the second of the two options from round 2 (change the goal), and it is legitimate because it invents nothing: the README says "Treat them as Copperleaf's local currency". But the goal was changed after the work was graded, so record it openly in `NOTES.md` (what changed in the goal, when, and why), so a reader can see the bar was moved on purpose and not to pass a failing draft.

### Fact check

Every figure and policy claim checked in rounds 1 and 2 is unchanged and still correct (recomputed from figures.csv: total 36,878.25 on 40 invoices; bands 18,028.55, 12,441.91, 3,908.97, 1,414.76 and 1,084.06; overdue 18,849.70; Harbourline 10,211.79, 27.7%; The Lantern Room 6,484.91, 17.6%; 2,529.88 past 45 days). The only new claim:

| Claim | Check | Result |
| --- | --- | --- |
| All amounts are in Copperleaf's local currency | `copperleaf/README.md`, "Money": "Amounts have no currency symbol. Treat them as Copperleaf's local currency" | ✅ (traceable to the source the amended goal allows) |

No arithmetic error, no untraceable figure, no superseded rule.

### Grades

| Criterion | Round 1 | Round 2 | Round 3 |
| --- | --- | --- | --- |
| 1. Total owed and overdue, by age band | 3 | 3 | 3 |
| 2. The largest single exposure | 3 | 3 | 3 |
| 3. What the policy does about late accounts | 3 | 3 | 3 |
| 4. True to the sources | 3 | 3 | 3 |
| 5. Clear for the bank, and fits one page | 1 | 1 | **2** |

**Ready by the goal's rule:** every criterion is at least 2, and no fact check failed.

**1 to 3: 3 each.** Unchanged since round 2 and still earned (see rounds 1 and 2 for the quoted lines).

**4. True to the sources: 3.** Earns it: every figure traces to figures.csv, every policy claim to a section, and the currency to the README, which the Sources line now names: "Copperleaf's client-files overview (README.md), for the currency." Rounding is still stated: "Amounts are shown as invoiced, to two decimal places. Shares are rounded to one decimal place, so they add up to 99.9%."

**5. Clear for the bank, and fits one page: 2 (meets).**
Earns it: the currency and date now cover every figure, stated once at the top: "As of Monday 2 November 2026. All amounts are in Copperleaf's local currency." It fits one page (about 550 words with the table), has no invoice numbers, customer IDs, staff first names or folder paths, and defines "overdue", "disputed" and "credit hold".
Not a 3, for two reasons:
- "Copperleaf's local currency" is true to the sources but not as plain as a named currency. A bank officer who knows where Copperleaf trades will read it correctly; one who doesn't may still ask. In a real report, Rosa would write the currency's name.
- Not every sentence earns its place: "This replaced 45-day terms from 1 March 2026 (section 2.2)" tells the bank about a rule that no longer applies, and the headline says "one hotel group" where the name would save the reader a step.

### What would improve it further (not needed to pass)

1. If Rosa ever names the currency, replace "Copperleaf's local currency" with it and keep the README in the Sources line.
2. Cut "This replaced 45-day terms from 1 March 2026 (section 2.2)."
3. Name Harbourline Hotels Group in the "In brief" headline.

This is round 3 of at most three, so the rounds stop here. Next in the step: the independent second opinion (`chatgpt-review.md`, from ChatGPT or a fresh incognito Claude chat), then your own fact check (`fact-check.md`).
