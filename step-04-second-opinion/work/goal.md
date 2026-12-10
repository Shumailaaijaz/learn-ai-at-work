# Step 04 goal: Copperleaf's receivables summary for the bank

## The goal

A one-page summary for Copperleaf Supply's bank of what its customers owe as of
Monday 2 November 2026. A bank officer should be able to read it once and
understand three things: how much is owed, how much of it is late and by how
long, and what Copperleaf does about late accounts. Every figure must come from
`step-02-three-deliverables/work/claude/figures.csv` and every policy statement
from `copperleaf/policies/credit-and-collections-policy.md`. The currency is
Copperleaf's local currency, as `copperleaf/README.md` states (the two files
above name none; added after round 1). Rosa (Finance
Manager) must be able to sign it without changing a fact.

## Who reads it

A bank's relationship or credit officer. They know finance but nothing about
Copperleaf's internal files, staff or abbreviations.

## Grading guide

Each criterion is graded 1 (not yet), 2 (meets) or 3 (exceeds). A summary is
ready only when every criterion is at least 2. A failed fact check makes
criterion 4 a 1, whatever the other grades are.

### 1. Total owed and overdue, by age band

- **1 (not yet):** The total owed or the overdue total is missing or wrong, the
  age bands are missing or don't add up to the total, or the disputed invoice is
  mixed into a band without saying so.
- **2 (meets):** States the total owed and the total overdue. Shows the amount in
  each age band from figures.csv (not yet due, 1-30, 31-60, 61-90 days overdue,
  disputed). The bands add up exactly to the total, and the date the figures
  are as of is stated.
- **3 (exceeds):** Also gives each band as a share of the total and the number of
  invoices in it, in one clear table, so the bank can see at a glance where the
  risk sits.

### 2. The largest single exposure

- **1 (not yet):** No largest exposure is named, the wrong customer is named, or
  a single invoice is given when the customer's whole balance is larger.
- **2 (meets):** Names the customer with the largest total open balance, with
  its total, and says how much of it is overdue and the age of its oldest
  invoice.
- **3 (exceeds):** Also puts that exposure in context: its share of the total
  owed and how it compares with the next-largest balance. It does so without
  claiming anything (such as a credit limit or hold status) that the two
  source files don't support.

### 3. What the policy does about late accounts

- **1 (not yet):** Leaves out the policy, misstates it, or uses a superseded rule
  (45-day terms, a 90-day hold) from Appendix A.
- **2 (meets):** States the current rules correctly: 30-day terms, the reminder
  steps (7, 21, 35 and 45 days overdue), and a credit hold at more than 60 days
  overdue or more than 10 percent over the limit. Each rule cites its policy
  section.
- **3 (exceeds):** Also links the policy to the figures, saying which part of
  the balance has reached a hold trigger or the final-notice stage, and adds
  that disputed invoices are not chased while the dispute is open. Every claim
  stays traceable to a section.

### 4. True to the sources

- **1 (not yet):** Contains any figure, name, date or policy claim that can't be
  traced to figures.csv, the policy or (for the currency only) Copperleaf's
  README, or any arithmetic error.
- **2 (meets):** Every figure can be traced to figures.csv, either directly or as
  a stated sum, every policy claim to a section, and the currency to
  Copperleaf's README. A short "Sources" line names all three files.
- **3 (exceeds):** Also labels any judgement or assumption as such (for example,
  "in our view"), so the bank can tell fact from opinion, and rounding is
  consistent and stated.

### 5. Clear for the bank, and fits one page

- **1 (not yet):** Runs past one page, or uses internal shorthand the bank
  wouldn't know: invoice numbers without context, customer IDs, staff first
  names, file names in the body, or undefined terms.
- **2 (meets):** Fits on one page. Uses plain business English with a currency
  and date on every figure, defines any term a bank might query (such as
  "disputed"), and contains nothing the bank would need to ask about.
- **3 (exceeds):** Also opens with a two- or three-sentence headline a busy
  reader could stop at, and every sentence earns its place.
