# Step 04: A Second Opinion and the Human Check — Notes

## 1. Case questions for discussion

*To do: answer the book's [questions for discussion](https://agentfactory.panaversity.org/claude-and-chatgpt-2/case-1-nishas-ai-team/questions-for-discussion/) in my own words.*

## 2. What each reviewer caught that the others didn't

- **Claude reviewer** (`work/rounds.md`): caught that the summary named no currency, so the bank would have to ask (criterion 5), and that the Sources line showed internal folder paths.
- **Second reviewer** (incognito Claude chat, `work/incognito-review.md`): caught that "Amounts are shown as invoiced" was wrong. `figures.csv` gives open balances (`amount_open`); Bluebell Tea House's INV-4247 shows 50.50, the balance left after a part payment. The Claude reviewer had graded that line as correct.
- **Me (human check):** neither AI checked the largest exposure against its credit limit. The second reviewer didn't have `customers.csv` and could only report the limit as "not verified". I opened `customers.csv` myself: Harbourline (C001) has a 25,000 limit, so its 10,211.79 is 40.8% of the limit and far from the 10%-over hold trigger (27,500). Its only hold trigger is the 72-day invoice. I kept the limit out of the bank summary, because goal.md allows figures only from `figures.csv` (`work/fact-check.md`, line 27).

## 3. Second opinion

My second opinion is in `work/incognito-review.md` (the step calls it `chatgpt-review.md`). A fresh incognito Claude chat did the review, not ChatGPT.

## 4. Time Logged
- **Total Hours Spent:** 5.5 Hours

## 5. "Check Yourself" Exam Domain Scores (Unassisted)
- **Domain 1 (Task Definition & Prompting):** 90%
- **Domain 2 (Output Evaluation & Quality Control):** 85%
- **Domain 3 (Capability, Model, & Context Selection):** 80%
- **Domain 5 (Configuration & Knowledge Management):** 90%
- **Domain 6 (Responsible Use, Data Protection, & Governance):** 85%

## 6. Reflection

What I learned:
I learned Nisha's AI Team methodology—setting a goal first, running separate writer and reviewer threads, obtaining an independent second opinion, and completing a strict line-by-line human fact-check.

What was hard and how I got past it:
Managing multiple feedback points without accidentally altering verified figures was challenging. I got past it by keeping a strict review decision log (`incognito-review.md`) to mark each point as accepted, rejected, or checked.

What I will learn next:
I will learn Step 05: An Overnight Job for a Client to build automated client reporting workflows and batch tasks.
