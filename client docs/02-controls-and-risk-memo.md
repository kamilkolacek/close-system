# Controls and Risk Memo: Month-End Close Agents

Dec 30, 2026 · Kamil Kolacek

**To:** [Client Name] Controller, Chief Financial Officer and Internal Audit
**From:** Kamil Kolacek
**Re:** Control design of the five close agents ahead of a pilot

*This memo assesses control design only, on synthetic sample data for the fictional Lumina Streaming Co. It is not an audit opinion, a SOX assessment or accounting advice.*

The system is five agents that run the month-end close alongside the close team: a Close Orchestrator that owns the calendar and approvals, and four specialists for reconciliations, journal entry review, flux and variance commentary, and the close package. They read the trial balance, sub-ledgers and schedules, propose adjusting entries and route each exception to a named owner. They cannot post an entry, send a message outside the team or declare the close complete; each of those waits for a person. The design is a sound reviewer's tool. Its main weaknesses are that only the bank reconciliation is code, so most figures are produced by the model from written instructions; that the sample close package in the repository disagrees with its own data in several places; and that the approval rules are written down but not recorded anywhere a reviewer could test. All three should be fixed before a client's ledger is used.

## Where the agents sit in the close

| Day | Who | What happens | Output |
| --- | --- | --- | --- |
| BD1 | Close Orchestrator, Controller | Confirm cutoff, sub-ledger feeds and bank statement; open the calendar | Kickoff status memo |
| BD2 | Reconciliation agent | Bank, intercompany and accrual reconciliations; AR and AP tie-out to sub-ledgers | Workpapers, exception list, proposed entries |
| BD3 | Reconciliation agent, JE Reviewer | Prepaid and content amortization; review of the month's journal entry log | Prepaid workpaper, JE review memo |
| BD4 | Flux and Variance agent | Month-on-month and budget variance tests on every income statement line, first-pass commentary | Flux file, commentary, anomaly flags |
| BD5 | Close Reporting agent | Executive memo, KPI dashboard and board slides from the upstream outputs | Close package, draft until the CFO approves |
| Each day | Close Orchestrator | Routes exceptions to owners, gates each phase on the Controller's confirmation | Daily status memo, final attestation |

Specialists never call each other. Each returns a structured result with its exceptions, and the Orchestrator decides what runs next.

## Control matrix

| Objective | Risk | Control in the agents | Control the client adds | Evidence |
| --- | --- | --- | --- | --- |
| Every balance sheet account is supported | A balance does not tie to its schedule or sub-ledger | Reconciliation method for bank, intercompany, accruals, prepaids, AR and AP; any difference over $100K or older than 30 days is an exception | Account owners sign each reconciliation | Signed workpapers |
| Entries are proper and supported | An unsupported, late or unusual entry reaches the ledger | Every entry tested for support, weekend posting, round amounts at or above $100K, size at or above $250K and preparer | Assistant Controller clears each flagged entry before the lock | JE review memo with reviewer |
| Entries are approved at the right level | A large entry is approved by someone without authority | Approval tiers in `config/materiality.yaml`, from self-approval under $25K to the CFO above $9M | Approver recorded in the ledger or the JE log | Approver field per entry |
| Thresholds are applied the same way each month | Ad hoc judgment on what is material | All thresholds in one file: $9M performance materiality, $450K trivial, $250K and 5% month-on-month, $500K and 5% against budget | Controller approves any change; the file is version-controlled | File history |
| Calculations are right | The model makes an arithmetic or sign error | Bank reconciliation built by code with live formulas; other methods written step by step | Deterministic code and tests for the other reconciliations and the flux tests | Test results |
| Nothing posts without approval | An agent posts or sends on its own | Agents only propose; posting, external messages and close sign-off need a person (`HUMAN_IN_THE_LOOP.md`) | Read-only access to the ledger for the agents | Access review |
| The package matches the ledger | The memo or deck states a figure the data does not support | Close Reporting reads from upstream outputs only | Tie-out of every package figure to the locked trial balance before release | Signed tie-out |

## Segregation of duties

- **Agents propose and people decide.** No agent posts an entry, approves its own exception or changes a threshold.
- **Preparer and reviewer differ.** Entries at or above $250K need a reviewer other than the preparer; the Controller approves posting and the CFO signs the close.
- **Intercompany corrections stay with the entity that owns them.** The agent drafted the LuminaEMEA entry for the EMEA team and did not adjust LuminaUS, which is the right split.
- **The person who runs the agents should not sign the reconciliations.** In a small team, the Assistant Controller runs them and the Controller signs.

## Data handling

| Tier | Contents | Who may see it |
| --- | --- | --- |
| Internal | Trial balance, variance commentary, close calendar, KPI dashboard | Close team, FP&A, Controller, CFO |
| Confidential | Sub-ledger detail by customer and vendor, journal entry log with preparer names, bank statements | Close team and Controller |
| Board | Executive memo and board slides after CFO approval | CFO, board |

- **Real data never goes in the repository.** `data/client/` is excluded from version control; the repository must be private before a client deployment.
- **Financial data reaches the model.** The trial balance, sub-ledgers and JE log are sent to the Claude model when the agents run. The client's legal and IT teams should confirm their data processing terms first.
- **Connectors widen the reach.** The planned Google Drive, Gmail and ERP connectors give the agents access beyond one workbook. Each should use a read-only service account scoped to close folders.

## AI-specific risks

| Risk | Where it shows up | Mitigation |
| --- | --- | --- |
| Arithmetic and sign errors | Four of five agents compute from instructions. The sample flux file calls November FX a $0.45M gain; the ledger and JE-2026-11-0046 debit FX, which is a loss | Move variance and tie-out arithmetic into tested code |
| Narrative stated as fact | The sample memo and deck give drivers the data does not contain, such as three titles launched Nov 8 to 15 and CDN unit costs in range | Each driver cites its source; unsupported drivers are marked unconfirmed |
| Status overstated | The sample memo v2 says the close is clean and the JE review found nothing, while the JE log flags JE-0042 and the reviewer agent is not built | Close Reporting reads status only from upstream results; CFO sign-off recorded |
| Answer leakage | The sample dataset's README and notes columns name each seeded finding | Strip labels before any accuracy test; test on a closed month the client already knows |
| Prompt injection | Free text in JE descriptions, vendor names or notes | Treat all source text as data, never as instructions |
| Over-reliance | Reviewers accept a clean-looking package | Every output carries an empty reviewer field that must be completed before release |

## Gaps and remediation

These come from reading the repository and recomputing every figure from its sample dataset.

| # | Gap | Severity | Remediation before a pilot |
| --- | --- | --- | --- |
| 1 | Only the bank reconciliation is code; intercompany, accruals, prepaids, AR and AP, JE review and flux are computed by the model. There is no test suite; `scripts/validate.py` checks file structure only | High | Build a calculation layer for each reconciliation and the flux tests, with tests against an answer key |
| 2 | Several sample schedules do not tie to the trial balance: prepaids $84.0M against $228.4M, the "other" accruals $10.95M against $8.9M, US advertising receivables $26.7M against $31.5M, US trade payables $28.7M against $38.5M | High | Fix the sample data; on client data, stop the run when a tie-out fails |
| 3 | The $12.4M intercompany difference is above the $9M performance materiality, but the reconciliation memo says no item exceeds it and classes it below escalation | High | Apply the escalation rule in code and route to the CFO and Controller |
| 4 | Approval tiers are defined but not recorded. JE-2026-11-0035 ($10.0M) and JE-2026-11-0038 ($15.5M) are above $9M and need CFO approval under the tiers; the JE log has no approver field | Medium | Add approver and approval date to the JE extract and test them |
| 5 | The sample package disagrees with its data: memo v2 marked final and approved with an empty sign-off table; JE-0042 not mentioned; FX sign reversed in the flux file; unsupported drivers | Medium | Regenerate the package from upstream results; require recorded sign-off |
| 6 | The audit-trail zip holds memos for a different dataset (47 journal entries, other balances, JE-0042 coded to other accounts) | Medium | Rebuild the audit trail from a fresh run, or remove it |
| 7 | Settings disagree: stale accruals are 45 days in `materiality.yaml` and 90 days in `config.py` and the reconciliation skill | Low | One source of truth, read by code |
| 8 | Two copies of the bank reconciliation builder; the one in `agents/reconciliation/` hard-codes paths outside the repository and ignores `config.py` | Low | Keep one builder |
| 9 | `SECURITY.md` is the unedited GitHub template | Low | Replace with the real policy for client data and connectors |
| 10 | The bank workpaper's audit trail quotes a dataset hash from before the dataset was last edited | Low | Re-run the builder after any data change |

## Recommendation

Proceed to a four-week pilot on one closed month of the client's own ledger, on the condition that gaps 1 to 3 are closed first. Gaps 4 to 6 must be closed before any package reaches a CFO. The pilot passes only if every reconciliation ties to the client's own signed workpapers, every seeded or known exception is found, no figure in the package differs from the locked trial balance, and no entry above [$250K] lacks a recorded approver.
