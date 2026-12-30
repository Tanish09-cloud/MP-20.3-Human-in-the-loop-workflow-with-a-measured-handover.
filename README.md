# MP-20.3-Human-in-the-loop-workflow-with-a-measured-handover.
# MP-20.3: Human-in-the-Loop Workflow with a Measured Handover

**Formal title:** System-Level Evaluation of Human-in-the-Loop Workflows with Automation-Bias Measurement

**Status:** Project setup. Nothing has been built or measured yet.

## Problem
An AI system drafts, a human reviews. We measure the whole system, not only the model.

## Proposed task
Support ticket triage using an open dataset (dataset to be selected).

## Workflow
1. The model predicts a ticket category with a confidence score.
2. Low-confidence items go to a human reviewer.
3. High-confidence items are accepted automatically, with a sample audited.
4. Every prediction, decision and review time is logged.

## Automation-bias experiment
Plant a few wrong, high-confidence predictions among the items shown to reviewers
and count how many are approved. Reviewers give consent first and are told
about the planted errors afterwards.

## Tech stack (planned)
Python, scikit-learn, FastAPI, Streamlit, Postgres, pandas

## Results

| Metric | Manual only | AI + human |
|---|---|---|
| End-to-end accuracy | Not yet measured | Not yet measured |
| Review time per item | Not yet measured | Not yet measured |
| Items per hour | Not yet measured | Not yet measured |
| Automation rate at target quality | Not applicable | Not yet measured |
| Planted errors approved | Not applicable | Not yet measured |

## How to run
Instructions will be added once the code is ready.

## Team
Tanish Jain 
