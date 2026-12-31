# Client docs

Six pieces for taking the close system to a client, a CFO or a board. Each comes as a PDF to send; the memos and the guide also have a Markdown copy that reads on GitHub, and the two decks come as editable PowerPoint in Arial.

| # | Document | For | Files |
|---|---|---|---|
| 1 | Executive memo | A CFO: November results against budget, what the close agents found, cash, and the decisions needed before sign-off | [Markdown](01-executive-memo.md) · [PDF](01-executive-memo.pdf) |
| 2 | Controls and risk memo | The Controller, CFO and internal audit: where the agents sit in the close, control matrix, segregation of duties, data handling, AI risks, gaps to close before a pilot | [Markdown](02-controls-and-risk-memo.md) · [PDF](02-controls-and-risk-memo.pdf) |
| 3 | Board presentation, 9 slides | A board: summary, results, revenue, operating income drivers, close exceptions, the two blocking items, cash and decisions | [PowerPoint](03-board-presentation.pptx) · [PDF](03-board-presentation.pdf) |
| 4 | Close dashboard, 2 pages | A one-glance view: headline figures, revenue, operating income bridge, flagged income statement lines, exceptions, bank rec, intercompany, JE review, schedule tie-outs and calendar status | [PDF](04-close-dashboard.pdf) |
| 5 | Client pitch deck, 11 slides | A first meeting with a prospective client: problem, the five agents, what they find, how the close runs, human control, what is fixed first, a 4-week pilot and pass marks | [PowerPoint](05-client-pitch-deck.pptx) · [PDF](05-client-pitch-deck.pdf) |
| 6 | Overview and instructions | The close team that runs it each month: inputs, how to run, outputs, thresholds, how to review and limits | [Markdown](06-overview-and-instructions.md) · [PDF](06-overview-and-instructions.pdf) |

Documents 1, 3 and 4 are written as if for the fictional Lumina Streaming Co. at Nov 30, 2026, before the proposed adjustments are approved. The bank reconciliation figures come from a fresh run of [`build_bank_rec_workpaper.py`](../build_bank_rec_workpaper.py) on [`data/synthetic/lumina_close_dataset.xlsx`](../data/synthetic/lumina_close_dataset.xlsx); its output matches the committed workpaper except for wording, run timestamps and the dataset hash. The other four agents exist only as instructions, so every other figure was recomputed from the same dataset by applying the methods in the agent and skill files with the thresholds in [`config/materiality.yaml`](../config/materiality.yaml). `scripts/validate.py` passes. The repository has no other tests.

The sample close package elsewhere in the repository (executive memos, KPI dashboard, board snippets, flux file, reconciliation memo) is kept as it is. Where it disagrees with the data, these documents follow the data:

- **Intercompany class.** The reconciliation memo says no item exceeds the $9.0M performance materiality. The LuminaUS and LuminaEMEA difference is $12.4M, so under `materiality.yaml` it is Escalate (CFO and Controller), and these documents class it that way.
- **Close status.** Executive memo v2 is marked final and approved by the CFO, says the close is clean and that the JE review found no exceptions, but its sign-off table is empty. The JE log flags JE-2026-11-0042 (Saturday, round $1.5M, no support), the flux commentary treats it as blocking, and the KPI dashboard and board snippets are labelled draft. These documents show the close as pending, with JE-0042 open.
- **FX sign.** The flux file and commentary call November FX a $0.45M gain. Under the repository's sign convention, and with JE-2026-11-0046 debiting FX Gain/Loss, it reads as a $0.45M loss against a $0.2M gain in October. These documents use the loss reading.
- **Operating income basis.** The KPI dashboard and board snippets show LuminaUS operating income of $2.6M (before the $850K accrual reversal); the executive memos show $3.45M (after it). Both are right on their own basis; these documents show both, labelled.
- **Drivers not in the data.** The sample memo and deck say three original titles launched Nov 8 to 15, CDN unit costs are in range, CDN was over budget for a second month and three Engineering roles are open. None of this is in the dataset, and the flux commentary calls CDN a new development with attribution pending. These documents treat drivers as unconfirmed.
- **Audit-trail zip.** The memos in `close-cycles/2026-11/06-audit-trail/2026-11_LuminaUS_AuditTrail.zip` describe a different dataset (47 journal entries, JE-0042 dated Nov 29 and coded to Marketing - Brand, other AR, AP and prepaid balances, no Vertex Media flag). They were not used.

The sample schedules do not all tie to the trial balance. The first three were left undecided in the Dec 30 figure fixes; the rest were found while recomputing:

| Schedule | Schedule total | Trial balance | Difference |
|---|---|---|---|
| Accruals mapped to 210500 Other Accruals | $10.95M | $8.90M | $2.05M (equal to the sales commission accrual line) |
| Prepaid content licenses, 120100 | $79.0M | $215.0M | -$136.0M |
| Prepaid content amortization in November | $20.0M on the schedule | $17.0M in the JE log | No Skylark entry in the log |
| Prepaid software, 120200 | $0 | $8.4M | -$8.4M |
| Prepaid insurance, 120300, and other, 120400 | $3.0M and $2.0M | $3.2M and $1.8M | -$0.2M and +$0.2M |
| US advertising receivables, 110200 | $26.7M | $31.5M | -$4.8M |
| US trade payables, 200100 | $28.7M | $38.5M | -$9.8M (equal to the APAC trade block) |
| EMEA advertising receivables and EMEA and APAC trade payables | $2.9M and $27.8M | no trial balance line | |

Several prepaid assets also reach zero at Nov 30 although their terms run to Dec 31 (Pinnacle Tier 1 slate, Salesforce, Workday). These documents report the ties as found and do not use the schedules for any headline figure.

Smaller points: the main README says the dataset has six embedded findings, its README sheet lists seven; stale accruals are 45 days in `materiality.yaml` and 90 days in `config.py` and the reconciliation skill; the bank workpaper's audit trail quotes the dataset hash from before the dataset was last edited; `SECURITY.md` is the GitHub template. Two issues raised earlier are already fixed on main: `config.py` now uses the same $9M performance materiality as `materiality.yaml`, and the executive memos now give revenue as $3.0M over budget, which matches the trial balance.

Client names, decision dates and pilot pass-mark targets in [brackets] in the controls memo, the board deck and the pitch deck are placeholders to fill in per client.

Nothing here is accounting, audit or legal advice. The company, its people and its figures are made up, and no firm has reviewed or endorsed these documents.
