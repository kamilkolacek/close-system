# Human-in-the-Loop Policy: Close System

## Purpose

This document says where a person must review or approve work in Close System, and what the agent must never do on its own.

## Scope

The Close Orchestrator and its four specialist agents (Reconciliation, JE Reviewer, Flux & Variance, Close Reporting).

## Decision authority

| Decision | Agent alone? | Human required |
|---|---|---|
| Prepare workpapers, flux files and draft commentary | Yes | Reviewer sign-off on each output |
| Post a journal entry | No | Controller approval |
| Send an email or message externally | No | Close owner |
| Declare the close complete | No | Controller / CFO attestation |
| Change thresholds or account mapping | No | Controller |

## What the agent must never do autonomously

1. Post a journal entry to any ledger.
2. Send any external communication.
3. Declare a close complete without explicit human approval.
4. Change materiality thresholds or account mappings.

## Human review checkpoints

- [ ] Before any JE is posted
- [ ] Before any external email or message
- [ ] Before the close package is released
- [ ] After any config change

## Data note

All data in this repo is synthetic. Before pointing this agent at real data, review `SECURITY.md` or `PRIVACY.md` where present, and confirm who owns approval for each decision above.

## Review

Review this policy whenever the agent gains a new capability, connects to an external system, or is scheduled to run unattended.
