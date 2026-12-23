# AffordAI privacy policy

_Last updated: 23 December 2026_

This policy covers AffordAI, a program that estimates whether a purchase is affordable, using files on your computer. It says what is collected, why, where it goes and how to delete it.

[Terms and conditions](TERMS_AND_CONDITIONS.md) · [User manual](USER_MANUAL.md) · [Back to the README](../README.md)

## At a glance

|  |  |
|---|---|
| **Account** | None |
| **Bank connection** | None |
| **Without an API key** | Nothing leaves your computer |
| **With an API key** | Messages and receipt images go to the AI provider |

## Contents

1. [Who this covers](#1-who-this-covers)
2. [What is handled, and why](#2-what-is-handled-and-why)
3. [Services that receive data](#3-services-that-receive-data)
4. [Cookies and tracking](#4-cookies-and-tracking)
5. [Real financial data](#5-real-financial-data)
6. [How to delete your data](#6-how-to-delete-your-data)
7. [Your rights](#7-your-rights)
8. [Security](#8-security)
9. [Children](#9-children)
10. [If you run your own copy](#10-if-you-run-your-own-copy)
11. [Changes to this policy](#11-changes-to-this-policy)
12. [Contact](#12-contact)

---

## 1. Who this covers

AffordAI is made by Priyanshu Sharan. It is a free, open-source project, not a company. “You” means anyone who uses it.

## 2. What is handled, and why

| What | Why | Where, and for how long |
|---|---|---|
| Profiles, transactions, messages and receipts in `dataset/` | To calculate an answer | Files on your computer. The included ones are made-up samples. |
| Predictions | To show you the result | `output.csv` on your computer |
| API keys | To call the provider | Your `.env` file or environment. Git ignores `.env`. |

Nothing else is collected on purpose. Data is never sold, and never used for advertising.

## 3. Services that receive data

| Service | What it does and receives | Its policy |
|---|---|---|
| Google (Gemini), only with a key | Receives messages and receipt images | [Read it](https://policies.google.com/privacy) |
| OpenAI, only with a key | Receives the same, if Gemini isn’t available | [Read it](https://openai.com/policies/privacy-policy) |

These companies follow their own policies and may process data in other countries. AffordAI doesn’t control how long they keep their logs.

## 4. Cookies and tracking

There are no advertising cookies, no analytics and no trackers.

## 5. Real financial data

Bank data says a lot about a person. Use the samples, or invented numbers. If you use real data, leave out the API keys, never commit the files, and delete them afterwards. On free plans, a provider may use what you send to improve its products.

## 6. How to delete your data

- Delete your files from `dataset/`, and `output.csv`.
- To remove data from a provider, use the controls in your account there.

## 7. Your rights

Depending on where you live, you can ask to see, correct, receive or delete your personal data, to limit its use, or to complain to a data protection authority. In India these rights come from the Digital Personal Data Protection Act, 2023, and in the European Union from the GDPR. Where AffordAI holds no personal data about you, there may be nothing to hand over or delete.

## 8. Security

Reasonable care is taken, such as encrypted connections to the hosted version and as little stored data as possible. No system is perfectly safe. If you find a weakness, please report it privately before you tell others.

## 9. Children

AffordAI is not aimed at children, and doesn’t knowingly collect their personal data. Anyone under 18 should use it with a parent, guardian or teacher.

## 10. If you run your own copy

AffordAI is open source. Whoever runs a copy is responsible for the data in it. This policy describes the original version, not copies run or changed by others.

## 11. Changes to this policy

When AffordAI starts to handle data differently, this page changes and gets a new date. Earlier versions stay in the [history of this file](https://github.com/priyanshusharan-cmd/afford-ai/commits/main/docs/PRIVACY_POLICY.md).

## 12. Contact

Open an issue at [github.com/priyanshusharan-cmd/afford-ai/issues](https://github.com/priyanshusharan-cmd/afford-ai/issues). Issues are public, so don’t include private information.
