# AI Marketing Campaign Optimization Agent

An AI-assisted marketing campaign optimization project developed for the **HackerRank Orchestrate – December 2026 Challenge**.

## Project Overview

This project analyzes marketing campaign data and generates structured recommendations for campaign budget allocation, performance evaluation, creative recommendations, and A/B test comparisons.

The solution processes 500 campaign requests and generates a structured CSV output.

## Technologies Used

- Python
- Pandas
- SQLite
- JSON

## Submission Package

The uploaded file `hackerrank-orchestrate-december26-main.zip` contains the following three official submission files:

| File | Description |
|---|---|
| `code.zip` | Source code, evaluation scripts, README, and requirements |
| `output.csv` | Generated predictions for 500 campaign requests |
| `chat_transcript.zip` | Chat transcript and agent execution traces |

## Output Details

The generated `output.csv` contains 500 records and 8 columns:

- `case_id`
- `allocations_json`
- `unallocated_budget_usd`
- `decision_metrics_json`
- `creative_recommendations_json`
- `comparisons_json`
- `evidence_refs_json`
- `rationale`

## Local Testing

The project was tested using the provided local evaluation script.

- Total cases: 500
- Passed: 500
- Failed: 0

These results represent local structural evaluation and do not guarantee the official HackerRank score.

## Project Objective

To build a data-driven marketing campaign optimization agent that uses available campaign evidence to support budget allocation and marketing decisions.

---

**Challenge:** HackerRank Orchestrate – December 2026  
**Repository:** hackerrank-orchestrate-december-2026
