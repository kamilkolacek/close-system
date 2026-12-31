# Overview and Instructions: Month-End Close Agents

Dec 30, 2026 · Kamil Kolacek

*For the Controller, close team and FP&A staff who run the agents each month. Every example uses the synthetic sample dataset for the fictional Lumina Streaming Co.*

## What it is

Five agents that run the month-end close as a managed process: one coordinator and four specialists that do the analytical work and hand each finding to a person.

| Agent | Question it answers | Output | Built as |
| --- | --- | --- | --- |
| Close Orchestrator | What is done, what is late and who owns each open item? | Daily status memo, exception routing, final attestation | Instructions |
| Reconciliation | Does every balance sheet account tie to its support? | Workpapers, exception list, proposed entries | Bank rec in code; the rest instructions |
| JE Reviewer | Is any journal entry unsupported, unusual or approved at the wrong level? | JE review memo, exception list, posting recommendation | Instructions |
| Flux and Variance | Which income statement lines moved enough to need an explanation? | Flux file, first-pass commentary, anomaly flags | Instructions |
| Close Reporting | What does the CFO need to see? | Executive memo, KPI dashboard, board slides | Instructions |

Each agent is defined in `agents/<name>/AGENT.md` and loads method files called skills (`skills/<name>/SKILL.md`). They run in Claude Code or in a Claude project. They never post to a ledger.

## Who does what

| Role | Task |
| --- | --- |
| Assistant Controller | Prepares the inputs, runs the agents, clears flagged journal entries |
| Account owners | Review and sign their reconciliations; resolve exceptions routed to them |
| Controller | Approves proposed entries, gates each business day, locks the trial balance |
| FP&A Manager | Signs off the variance commentary and assembles the package |
| CFO | Approves the close package and signs the close |

## When to run it

Follow the five-day calendar in `config/close-calendar.yaml`: reconciliations on BD2, amortization and JE review on BD3, flux on BD4, the package on BD5. The Orchestrator does not start a phase until the Controller confirms the one before.

## What to prepare

One workbook with ten sheets. `data/synthetic/lumina_close_dataset.xlsx` shows the layout.

| Sheet | Contents | Source system |
| --- | --- | --- |
| TrialBalance | Account, entity, current actual, prior month, budget | General ledger, planning tool |
| AR_Aging | Receivables by customer and aging bucket | Billing or AR sub-ledger |
| AP_Aging | Payables by vendor and aging bucket | AP sub-ledger |
| PrepaidSchedule | Each prepaid asset with term, monthly amortization and balances | Prepaid schedule |
| AccrualSchedule | Each accrual with origin, reversal status and balances | Accrual schedule |
| BankRec | Bank statement balance, deposits in transit, outstanding checks, book-side items | Bank statement, cash ledger |
| IntercoMatrix | Each entity's intercompany balance against each counterparty | Each entity's ledger |
| CloseCalendar | Tasks, owners, business day, dependencies, status | Close checklist |
| JE_Log | Every journal entry for the month: date, preparer, accounts, amount, support reference | General ledger |
| README | Period, currency, entities | Close team |

Before running, check three things: every schedule total ties to its trial balance account, the JE log covers the whole month, and every entity's intercompany balances are loaded.

## How to run it

```bash
# 1. Get the code and check the configuration
git clone https://github.com/kamilkolacek/close-system.git
cd close-system
pip install openpyxl pyyaml
python scripts/validate.py          # dataset, configs, agent and skill files

# 2. Build the bank reconciliation workpaper (the one agent step that is code)
python build_bank_rec_workpaper.py \
    --src data/synthetic/lumina_close_dataset.xlsx \
    --out close-cycles/2026-11/02-reconciliations/2026-11_LuminaUS_BankRec_v1.xlsx \
    --period 2026-11

# 3. Start Claude Code in the repository
claude
```

Then ask for each step in the order of the calendar:

```
Read CLAUDE.md, then reconcile cash, intercompany and accruals for LuminaUS,
period Nov-26, using the synthetic dataset. Produce the workpapers and memo.

Run the JE Reviewer on the November 2026 JE log. List every exception with
severity and a posting recommendation.

Run the Flux & Variance Agent on the November trial balance. Apply the
thresholds in config/materiality.yaml and draft first-pass commentary.

Run the Close Reporting Agent and assemble the November close package from
the upstream outputs. Mark it draft until the CFO approves.
```

The `prompts/` folder has more test prompts for each agent, from basic to edge cases. To run an agent in a Claude project instead, paste its `AGENT.md` into the project instructions, add its skills and upload the workbook.

## What it found in the sample

| Finding | Agent | Sample result |
| --- | --- | --- |
| One-sided intercompany balance | Reconciliation | LuminaUS receivable from LuminaEMEA $12.4M; EMEA payable $0; above the $9M performance materiality |
| Stale accrual | Reconciliation | October Meta retargeting accrual of $850K never reversed |
| Old outstanding check | Reconciliation | Check #4521, $45K, 67 days against a 60-day limit |
| Unbooked bank items | Reconciliation | Wire fees $2,500 and interest $8,200; bank rec then ties at $142,505,700 |
| Unsupported weekend entry | JE Reviewer | JE-2026-11-0042, $1.5M round reclass, Saturday Nov 28, no support |
| Budget variances | Flux and Variance | Performance Marketing $3.0M over (20%); CDN $0.8M over (9.8%); APAC advertising $0.7M under (17.5%) |
| Past-due receivable | Reconciliation | Vertex Media $2.3M, 108 days past due |

Seven of 25 income statement lines meet the month-on-month trigger; three also meet the budget trigger.

## Thresholds

All thresholds live in `config/materiality.yaml`. Change them there, with the Controller's approval.

| Trigger | Sample value | Used by |
| --- | --- | --- |
| Performance materiality | $9,000,000 (about 50 basis points of revenue) | All; above it, escalate to the CFO and Controller |
| Trivial | $450,000 (5% of performance materiality) | All; below it, workpaper only |
| Month-on-month flux | Over $250,000 and over 5% (lower dollar bar for EMEA and APAC) | Flux and Variance |
| Budget flux | Over $500,000 and over 5% ($250,000 for Performance Marketing; $1M and 3% for subscription revenue) | Flux and Variance |
| Balance sheet exception | Over $100,000 or older than 30 days; any item over $250,000 is investigated | Reconciliation |
| JE enhanced review | $250,000 and above, weekend posting, round amounts at or above $100,000, missing support | JE Reviewer |

Every exception is classed Escalate, Investigate, Note or Trivial, and the class decides who it goes to.

## How to review

1. **Tie out first.** Confirm each schedule and sub-ledger ties to the trial balance. Stop if one does not; a reconciliation built on a schedule that does not tie proves nothing.
2. **Clear every high-severity journal entry before the lock.** Get the support or reverse the entry.
3. **Check each Investigate and Escalate item against its source sheet.** Every finding names where it came from.
4. **Challenge the drivers.** A variance explanation is a hypothesis until someone outside Finance confirms it.
5. **Sign the output.** Complete the reviewer field before any memo, workpaper or package leaves the close team.

## Setting it up for a new client

- Replace the Lumina entities, intercompany pairs and close calendar in `config/`.
- Recalibrate the thresholds to the client's revenue; the comments in `materiality.yaml` explain how.
- Map the ten sheets to the client's ledger and sub-ledger exports. Connectors to the ERP are a later phase.
- Make the repository private and keep client data in `data/client/`, which is never committed.

## Limits

- **Most of the arithmetic is the model's.** Only the bank reconciliation is code, so every other figure needs a reviewer's check until code is built.
- **The sample schedules do not all tie.** Prepaids, the "other" accruals line, advertising receivables and trade payables differ from the trial balance; see the folder README.
- **The sample package is not a reference answer.** The memos, deck and audit-trail files in the repository disagree with the data in places; these documents use the data.
- **LuminaUS costs only.** The trial balance carries costs for LuminaUS alone, so margins are not consolidated.
- **Not a posting system.** It proposes entries and drafts messages. A person approves, posts and sends.
