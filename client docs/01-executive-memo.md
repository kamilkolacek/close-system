# Executive Memo: November 2026 Close

Dec 30, 2026 · Kamil Kolacek

**To:** Chief Financial Officer, Lumina Streaming Co.
**From:** Kamil Kolacek
**Re:** Where the November 2026 close stands, what the close agents found, and the decisions needed before sign-off

*Illustrative memo. Lumina Streaming Co. and every figure below come from the synthetic sample dataset in this repository. Figures were recomputed from that dataset with the repository's own thresholds; see the data note at the end.*

November revenue was $152.0M, $3.0M (2.0%) ahead of budget and $7.1M ahead of October. Below revenue the picture is weaker: LuminaUS operating income was $2.6M against a $3.4M budget, because Performance Marketing ran $3.0M over plan. Two items need your decision before the close can be signed. The first is a $12.4M intercompany balance that LuminaUS carries and LuminaEMEA does not; at more than the $9M performance materiality, it should go to you and the Controller, not stay with the account owner. The second is a $1.5M Saturday journal entry with no support that moves cost out of Performance Marketing. How it is resolved changes the Marketing variance by $1.5M.

## Results against budget

| Measure | November actual | Budget | Variance | October |
| --- | --- | --- | --- | --- |
| Revenue, consolidated | $152.0M | $149.0M | +$3.0M (+2.0%) | $144.9M |
| Subscription revenue | $106.0M | $104.0M | +$2.0M | $104.4M |
| Advertising revenue | $44.0M | $43.0M | +$1.0M | $38.6M |
| Gross profit, LuminaUS | $62.6M (57.6%) | $60.7M (57.5%) | +$1.9M | $59.0M (56.9%) |
| Operating expenses, LuminaUS | $60.0M | $57.3M | $2.7M over | $55.7M |
| Operating income, LuminaUS | $2.6M | $3.4M | $0.8M under | $3.3M |
| Operating income, LuminaUS, after the proposed $850K accrual reversal | $3.45M | $3.4M | in line | |

Revenue is consolidated across the three entities. Costs and margins are LuminaUS only, because the trial balance carries costs for LuminaUS alone.

- **Advertising drove the month.** Advertising revenue rose $5.4M from October, $4.3M of it in the US. APAC advertising was the exception, $0.7M (17.5%) below budget, and no driver has been found yet.
- **Performance Marketing is the main overrun.** It was $18.0M against $15.0M, 20% over. The sample commentary puts this down to the Q4 acquisition campaign starting about two weeks early; that explanation rests on the campaign brief and has not been checked against platform invoices.
- **Streaming delivery (CDN) ran $0.8M (9.8%) over budget.** The flux agent has not yet split this between volume and rate.

## What the close agents found

| # | Finding | Amount | Classification | Status |
| --- | --- | --- | --- | --- |
| 1 | LuminaUS shows a receivable from LuminaEMEA; LuminaEMEA shows no payable. In October both sides showed $11.8M | $12.4M | Escalate: above $9M performance materiality | Correction drafted for the EMEA team; not posted |
| 2 | JE-2026-11-0042 posted on Saturday, Nov 28, a round amount, no support reference. It debits Content Amortization and credits Performance Marketing | $1.5M | High: blocks the trial balance lock | Open with the JE reviewer |
| 3 | October Meta retargeting accrual never reversed, so the cost is in November twice | $850K | Investigate | Reversal proposed, awaiting Controller |
| 4 | Vertex Media receivable 108 days past due | $2.3M | Watch: 2.1% of receivables, under the 5% trigger | Collection update requested |
| 5 | Check #4521 to Greenway Productions outstanding 67 days, past the 60-day policy | $45K | Investigate | Void proposed after vendor confirms |
| 6 | Bank wire fees and interest credit not yet in the ledger | $10.7K gross, $5.7K net | Below trivial; book them | Two entries proposed |

The bank reconciliation for the main operating account closes to zero once the two bank items in row 6 are booked: $142,505,700 on both sides. Of 25 income statement lines, seven meet the month-on-month trigger and three of those also meet the budget trigger (Performance Marketing, CDN and APAC advertising).

- **The Marketing variance depends on two open items.** At $3.0M today, it falls to $2.15M (14.3%) if the accrual reversal is approved and rises to $3.65M (24.3%) if JE-0042 is also reversed. Commentary should not be final until both are decided.
- **The intercompany gap is one-sided, not a loss.** In November the US receivable rose $0.6M while the EMEA payable fell from $11.8M to zero. Neither movement is explained in the data, so the agent drafted the EMEA correction and did not adjust LuminaUS.

## Cash

LuminaUS held $427.5M at Nov 30 ($142.5M operating, $285.0M money market), up $8.6M from October. Across all three entities cash was $487.8M, $4.3M above budget and $10.6M above October. Long-term debt is unchanged at $750.0M.

## Decisions needed

1. **Intercompany (CFO and Controller).** Treat the $12.4M LuminaUS and LuminaEMEA difference as an escalated item. Ask the EMEA controller why the $11.8M payable was cleared and book the missing side before the consolidated close is declared complete.
2. **JE-2026-11-0042 (Controller).** Obtain support for the $1.5M reclassification or reverse it. Do not lock the trial balance until it is settled.
3. **Accrual reversal (Controller).** Approve the $850K reversal. It is high confidence: the invoice is already in accounts payable.
4. **Performance Marketing (CFO and CMO).** Confirm the campaign pull-forward and the expected December underspend before the variance goes into board materials.
5. **APAC advertising and CDN (FP&A).** Get a revenue bridge from the APAC team and a volume and rate split from Infrastructure before the package is assembled.
6. **Smaller items (AP and AR managers).** Confirm check #4521 with the vendor before it is voided, and get a collection plan for Vertex Media.

## Data note

Only the bank reconciliation is produced by code in this repository; the other four agents are written instructions. Every other figure was recomputed by applying those instructions to the sample dataset with the thresholds in `config/materiality.yaml`. Several of the sample schedules do not tie to the trial balance (prepaid assets, the "other" accruals line, advertising receivables and trade payables), and the sample package in the repository describes some items differently from the data. The folder README lists each difference. In a client engagement these tie-outs would be the first check of the pilot.
