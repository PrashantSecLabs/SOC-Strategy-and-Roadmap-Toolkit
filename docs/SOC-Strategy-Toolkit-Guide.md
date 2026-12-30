# SOC Strategy and Roadmap Toolkit: Guide

By Prashant Pahwa, CISM. Licensed under CC BY 4.0.

## Contents

1. [Who this is for and the workflow](#1-who-this-is-for-and-the-workflow)
2. [Decision Matrix](#2-decision-matrix)
3. [Cost Model](#3-cost-model)
4. [Business Case](#4-business-case)
5. [Risk to Detection](#5-risk-to-detection)
6. [Roadmap](#6-roadmap)
7. [Worked example](#7-worked-example)
8. [Limits](#8-limits)
9. [References](#9-references)

## 1. Who this is for and the workflow

For SOC leaders, MSSP/MDR delivery managers and consultants who need to make and defend a decision about how monitoring and response will be run, with a small team and little time.

Colour code in the workbook: **yellow = you type**, **grey = formula (do not overwrite)**, dark blue = headers. The workbook ships with example data so formulas show results. Replace all of it.

Suggested order: run the [SOC Maturity Self-Assessment](https://github.com/PrashantSecLabs/SOC-Maturity-Self-Assessment) first, then Sections 2 to 6 here. Allow two to three workshops: one for the matrix and gates, one for cost and business case, one for risks and roadmap.

## 2. Decision Matrix

1. Set a **weight from 1 to 5** for each of the 12 criteria. Agree weights with stakeholders before scoring any option, so the weights are not tuned to a favourite.
2. Score each option from **1 (poor fit) to 5 (strong fit)**. Write the evidence in the Notes column.
3. Complete the **must-have gates** (Pass/Fail). Any Fail excludes that option, whatever its score.
4. Read the recommendation. The weighted score is the sum of weight x score divided by total weight, so it stays between 1 and 5.

Margin bands (under 0.25 = close call, under 0.5 = moderate lead) are rules of thumb chosen for this tool, not validated thresholds. For a close call, change two or three weights by one point and see whether the winner changes. If it does, the decision depends on judgement, so discuss it openly.

## 3. Cost Model

Enter shared assumptions (growth, contingency, loaded cost per analyst, training), then per-option FTE, tooling, external fees and one-off setup. The sheet gives Year 1 to Year 3, 3-year total, average per year and rank.

- The **FTE per 24x7 seat** figure is an estimate: hours to cover (168) divided by productive hours per FTE per week (default 34, an assumption), rounded up. With the defaults that is 5. Change the productive hours to match your working-time rules.
- All amounts in the file are placeholders. Replace them with vendor quotes and HR data. No market prices are given in this toolkit.
- Costs in later years grow by the growth rate; contingency applies to all years including setup.

## 4. Business Case

For up to five risk scenarios, enter the chance per year **now** and **after** the investment, and the impact. Expected loss = chance x impact. The reduction is the annual benefit.

The sheet then picks the option you chose, subtracts your current monitoring spend (baseline), and shows extra 3-year investment, net benefit, return and simple payback. It also builds a one-paragraph summary for a budget paper.

Be honest about the method: it is **undiscounted**, assumes a flat benefit, and the chances are judgement estimates. Record who agreed each estimate and why. A negative or small return is a valid result: it may mean a cheaper option, or the benefit is mostly qualitative (the sheet lists examples).

## 5. Risk to Detection

1. Keep, edit or replace the 12 generic scenarios. Rate likelihood and impact from 1 to 5. Risk score = likelihood x impact (maximum 25).
2. Rating bands default to High at 15 or more and Medium at 8 or more. Change them on the **Lists** sheet.
3. Set **Detection in place?** to Yes, Partial or No. Count Yes only when the detection is tested and working.
4. Gap score = risk score x coverage factor (Yes 0, Partial 0.5, No 1). The gap rank shows where to start, and the suggested action is generated from rating and coverage.
5. The summary shows High risks without full coverage and the risk-weighted coverage percentage.

ATT&CK tactic names are for orientation. Map individual techniques using the current matrix at attack.mitre.org.

## 6. Roadmap

1. Copy High-priority gaps from the maturity assessment: area, the question or action, current score and target score. Paste into the yellow columns (up to 20 rows).
2. Choose business impact (High/Medium/Low) and effort (S/M/L). **Priority score = gap x impact multiplier / effort divisor.**
3. The sheet ranks items. Rank 1 to 3 start in month 1, 4 to 6 in month 4, 7 to 9 in month 7, the rest in month 10. Type a start month or duration to override.
4. The month chart shades active months. The **capacity row** turns red when active initiatives exceed the limit set on the Lists sheet (default 4). Set it to what your team can really do.

## 7. Worked example

With the shipped example data: the Hybrid and Outsourced options are eligible, Build fails the "start in the required time" gate, and Outsourced scores slightly higher (3.85 vs 3.59), a **moderate lead** of about 0.26. The business case for Hybrid shows roughly 582,000 extra over 3 years against 222,000 per year expected-loss reduction, about 14% return and about 31 months of benefit to cover the extra spend. These are fictional numbers to show how the sheets connect.

## 8. Limits

- A structured decision aid, not a substitute for professional judgement. Results depend on your inputs, so validate them against your own environment before acting.
- Scores and probabilities are subjective. Have someone independent challenge them.
- Cost figures are placeholders and not market data.
- Not legal, financial, audit or compliance advice. Data location and contract questions need your own advisers.
- Provided as-is under CC BY 4.0 (see LICENSE), without warranty.

## 9. References

- NIST SP 800-61 Rev. 3, April 2025: https://csrc.nist.gov/pubs/sp/800/61/r3/final
- MITRE ATT&CK: https://attack.mitre.org/
- SOC-CMM: https://www.soc-cmm.com/ (independent and far more detailed; this toolkit is not derived from it)
