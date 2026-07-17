# Task 8 - Receipts, Refunds & Reconciliation

Phase 2, Week 3

## What this is

This adds a spend-quality guardrail on top of the pay-per-application flow. Before a student pays ₹100 to apply for a job, the system checks how good the match actually is and warns them if it's a weak fit - so they don't spend money on an application that was never likely to work out.

## Why this matters

Once real money is involved, a bad match isn't just a missed opportunity anymore, it's money spent for nothing. This guardrail catches that before the payment goes through, instead of after. It protects students from wasting money and keeps low-fit applications from piling up on the company side too.

## What's inside

- Sample student and job data, same setup as earlier tasks
- A match score function comparing student skills to job requirements
- A spend-quality check that flags any match under 50% as low-fit and returns a clear warning message
- The check run across all 100 sample student-job pairs, not just one example
- Precision and recall calculated to confirm the guardrail is flagging the right pairs and not missing any
- A full walkthrough: student tries to apply, gets warned about the low match, and the flow shows what happens if they still choose to proceed

## What it found

Out of 100 student-job pairs tested, 48 were flagged as low-fit. The guardrail caught every genuinely low-fit pair with no false warnings and no missed ones, which is exactly what a guardrail like this needs to do to be trusted.

## How to run it

Open the notebook and run every cell in order. The data is generated inside the notebook, no external files needed.

## Requirements

- pandas
- numpy

## Where it stands

The spend-quality guardrail is built, tested on the full sample dataset, and demoed live with both a low-fit case and a good-fit case, backed by real precision/recall numbers.
