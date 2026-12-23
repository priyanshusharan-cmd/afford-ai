<div align="center">

<img src="../assets/banner.svg" alt="AffordAI" width="100%"/>

# AffordAI user manual

Run it, read its answers, and try it on your own numbers.

[Back to the README](../README.md) · [Problem statement](../problem_statement.md) · [Privacy](PRIVACY_POLICY.md) · [Terms](TERMS_AND_CONDITIONS.md)

</div>

> [!IMPORTANT]
> AffordAI is a hackathon project that runs on sample data. It isn't financial advice. Don't use it to decide about real money.

## Contents

1. [The question it answers](#1-the-question-it-answers)
2. [Install](#2-install)
3. [Your first run](#3-your-first-run)
4. [With or without an AI model](#4-with-or-without-an-ai-model)
5. [Reading an answer](#5-reading-an-answer)
6. [Four worked examples](#6-four-worked-examples)
7. [How it decides](#7-how-it-decides)
8. [The input files](#8-the-input-files)
9. [Try your own numbers](#9-try-your-own-numbers)
10. [Checking the results](#10-checking-the-results)
11. [Cost and usage](#11-cost-and-usage)
12. [Changing the code](#12-changing-the-code)
13. [Troubleshooting](#13-troubleshooting)
14. [Limits](#14-limits)
15. [Glossary](#15-glossary)
16. [Questions and answers](#16-questions-and-answers)

---

## 1. The question it answers

*Can I pay for this without ever falling below the balance I promised myself?*

A balance tells you about today. AffordAI looks at every one of the next 90 days: rent, salary, pending
charges, subscriptions, and what your messages and receipts say about them. If one day dips below your
minimum, the plan is rejected and it looks for another.

## 2. Install

You need Python 3.10 or newer.

```bash
git clone https://github.com/priyanshusharan-cmd/afford-ai.git
cd afford-ai
python3 -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## 3. Your first run

```bash
python3 code/main.py --mode=sample
```

This answers the sample requests and writes `dataset/sample_predictions.csv`. Then run all 251 requests:

```bash
python3 code/main.py
```

| It writes | What's inside |
|---|---|
| `output.csv` | One row per request |
| `evaluation/usage_report.md` | How often a model was called and what it cost |

A full run replaces both files. Copy them first if you want to compare.

## 4. With or without an AI model

You don't need one. Without a key, fixed rules read the messages.

With a key, Gemini reads receipts and messages, and OpenAI steps in if Gemini fails. Put the keys in a file
called `.env` in the project folder. Git ignores it.

```bash
GEMINI_API_KEY=your_key
OPENAI_API_KEY=your_key
GEMINI_MODEL=gemini-3.7-flash
```

| | Without a key | With a key |
|---|---|---|
| Cost | Nothing | Whatever your provider charges |
| Data | Stays on your computer | Messages and images go to the provider |
| Receipts | Amounts missing from the data may stay unknown | Amounts are read from the picture |
| Unusual wording, other languages | Often missed | Usually understood |
| The decision itself | The same rules | The same rules |

**The model only reads.** It can report a fact, such as "the salary moves to the 15th". It never decides
whether you can afford something. Text in a message that tries to give orders has no effect on the rules.

## 5. Reading an answer

| Column | Meaning |
|---|---|
| `amount_safe_to_pay` | The most you could pay **today** and stay above your minimum for 90 days |
| `affordability_status` | The verdict |
| `recommended_payment_method` | How to pay |
| `payment_plan` | Dates and amounts, such as `2026-07-05:6670`, separated by `\|` |
| `earliest_date_for_full_payment` | The first day a single full payment is safe |
| `spending_changes_needed` | Up to three habits to stop or reduce, or `none` |
| `decision_explanation` | The reason in a sentence |

| Verdict | In plain words |
|---|---|
| `affordable_now` | Pay it today. |
| `affordable_with_plan` | Split it, or cut something small first. |
| `affordable_later` | Wait until the date it gives you. |
| `not_affordable` | There is no safe way before your deadline. |

`amount_safe_to_pay` can be lower than the price even when the verdict is positive. That is when it suggests
splitting or waiting.

## 6. Four worked examples

These are simplified to show the reasoning.

**Pay now.** Balance 60,000, minimum 20,500, price 6,670. The lowest point in 90 days, after paying, is still
above 20,500. → `affordable_now`

**Wait.** Balance 25,000, minimum 20,000, price 8,000, salary in six days. Paying today breaks the promise.
Paying on salary day doesn't. → `affordable_later`

**Split.** The seller offers three payments, and each month has room for one. → `affordable_with_plan`

**No.** The deadline is before the next salary, and there is no offer that fits. → `not_affordable`

## 7. How it decides

1. **Load.** Read all files and convert everything to the person's home currency, using the rate of that date.
2. **Read the evidence.** Messages and images can correct, delay, confirm or cancel an event.
3. **Rebuild today.** Reserve pending charges. If two records disagree, a cancellation wins, then the newer
   record, then the settled one, then the more careful reading.
4. **Find patterns.** Rent and salary that repeat are expected to continue. Ones that stopped aren't. A bonus or
   refund is never counted before it arrives.
5. **Simulate 90 days.** After every payment, compare the balance with the minimum.
6. **Try every plan.** In full, later, in part, in the seller's installments, or with small cuts in spending.
7. **Rank what survives.** No cuts first, then the lowest total cost, the earliest start and the fewest payments.

Your own rules always hold: payment methods you accept, the longest installment plan, and spending you want
to protect.

## 8. The input files

All of them are in `dataset/`.

| File | One row is |
|---|---|
| `financial_profiles.csv` | A person: currency, balance, minimum, priorities, protected and flexible spending |
| `financial_events.csv` | Money in or out, with its date, status and whether it's fixed |
| `requests.csv` | A question: amount, deadline, whether part payment is allowed |
| `request_payment_options.csv` | An offer from the seller |
| `messages.csv` | A message that may change a fact |
| `images.csv`, `media/` | A receipt or screenshot and what it belongs to |
| `exchange_rates.csv` | A rate on a date |

Lists inside a cell are separated by `|`. Dates look like `2026-07-05`.

## 9. Try your own numbers

Work on a copy, and use invented or rounded numbers.

1. Copy the `dataset` folder somewhere safe.
2. In `financial_profiles.csv`, add a person with a new `user_id`.
3. In `financial_events.csv`, add at least three months of their rent, salary and bills, so that patterns can
   be recognised.
4. In `requests.csv`, add a question for that `user_id`.
5. Run `python3 code/main.py` and find your row in `output.csv`.
6. Put the original `dataset` back.

A minimum person needs a currency, a balance, a minimum and one accepted payment method. Leave out keys while
you do this, so that nothing leaves your computer.

## 10. Checking the results

```bash
cd code
python3 sample_scorer.py
```

This compares the sample predictions with the expected answers. Run the sample mode first.

## 11. Cost and usage

After a full run, `evaluation/usage_report.md` shows calls, tokens and an estimated cost. With no key, or when
the provider's limit is reached, it falls back to rules and the numbers stay at zero.

## 12. Changing the code

| To change | Look in |
|---|---|
| How far ahead it looks, how it simulates | `code/simulator.py` |
| Which plans it considers and how they rank | `code/decision_engine.py` |
| How conflicts are settled, how patterns are found | `code/state_builder.py` |
| What the model is asked | `code/ai_parser.py` |
| How files are read | `code/data_loader.py` |

Run the sample scorer before and after. A small change to a pattern can move many answers.

## 13. Troubleshooting

| You see | Do this |
|---|---|
| `No module named pandas` | Activate the environment and install the requirements |
| `No such file` for a dataset | Run commands from the project folder |
| No model calls in the report | The key is missing, or `.env` is in the wrong folder |
| Rate limit messages | Nothing. It falls back to rules and finishes. |
| A person's salary is ignored | It isn't confirmed, or there isn't enough history |
| Everything is "not affordable" | Check the minimum balance and the currency |

## 14. Limits

- It knows only what is in the files.
- 90 days is the horizon. A yearly bill in month four is invisible.
- It doesn't know taxes, credit scores, interest on debts, or emergencies.
- It is careful by design, so it sometimes says no when you would manage.

## 15. Glossary

| Term | Meaning |
|---|---|
| **Minimum balance** | The amount you never want to go below |
| **Pending** | Announced but not taken from the account yet |
| **Settled** | Finished |
| **Recurring** | Happens regularly |
| **Flexible** | Spending you are willing to change |
| **Financing fee** | What installments cost on top |

## 16. Questions and answers

**Does it connect to my bank?** No. It reads files.

**Can it pay for me?** No. It only answers.

**Is the sample data real?** No. It's the challenge's data set.

**Where do I report a mistake?** [Open an issue](https://github.com/priyanshusharan-cmd/afford-ai/issues) with the
`request_id`. Don't post your real financial details.
