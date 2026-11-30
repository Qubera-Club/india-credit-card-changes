# India credit card changes (2025 to 2026)

Every change Indian banks made to their credit cards since January 2025: fee hikes, reward rate cuts and caps, lounge access rules, milestone changes, new spend exclusions, discontinued cards, and the occasional improvement.

**70 changes from 12 banks, 1 Jan 2025 to 15 Nov 2026. 60 are worse for cardholders, 6 better, 4 neutral.**

Live, searchable version: **[Qubera credit card changes tracker](https://qubera.club/credit-cards/changes)**

## Why this exists

Card changes are announced in bank PDFs, SMS notices and "important updates" pages that move around. News articles often repeat them without a source. This dataset keeps one row per change, each linked to the bank's own notice.

## Files

| File | What it has |
| :- | :- |
| [`data/changes.csv`](data/changes.csv) | One row per change: effective date, bank, cards, type, direction, title, before, after, source URL |
| [`data/changes.json`](data/changes.json) | Same data with more fields: summary, announced date, source page title, date we checked it |

## Columns

| Column | Meaning |
| :- | :- |
| `effective_date` | Date the change takes effect (YYYY-MM-DD) |
| `bank` | Issuing bank |
| `cards` | Cards affected, separated by `;` (or "All cards") |
| `type` | `fee`, `rewards`, `lounge`, `milestone`, `exclusion`, `discontinued`, `improvement`, `other` |
| `direction` | `worse`, `better` or `neutral` for the cardholder |
| `before` | The old rule, only where the bank's own page prints it |
| `after` | The new rule |
| `source_url` | The bank's official notice or PDF |

## How rows are checked

- A change is added only when the bank has published it on its own website (including the new `.bank.in` domains). News reports help find changes but are never the source.
- We read the notice and record the effective date and numbers as the bank states them.
- `before` is left empty when the official page shows only the new rule.
- `direction` is our judgement where the bank does not show the old number. Check the source if it matters to you.

Spotted a change we missed, or a mistake? Open an issue with the bank's official link.

## Licence and citation

Data is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You can use it for anything, including commercial work, with credit.

Please cite as:

> Qubera credit card changes tracker, https://qubera.club/credit-cards/changes

## About

Maintained by [Qubera](https://qubera.club), Qubera Technologies Private Limited, Bengaluru. Qubera also publishes [82 free financial calculators](https://qubera.club/tools) and [data on 680 Indian credit cards](https://qubera.club/credit-cards).

This dataset is information about published bank terms, not financial advice. Qubera is not a SEBI-registered investment adviser.
