# SOC Strategy and Roadmap Toolkit

Free SOC strategy toolkit: build vs hybrid vs MDR decision matrix, 3-year cost model, business case, risk-to-detection mapping and 12-month roadmap for small SOCs, MSSP/MDR teams and consultants.

**Created by [Prashant Pahwa](https://www.linkedin.com/in/prashant-pahwa-cism/), CISM** | Security operations and governance practitioner

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

## What's inside

| File | What it is |
| --- | --- |
| [SOC-Strategy-and-Roadmap-Toolkit.xlsx](SOC-Strategy-and-Roadmap-Toolkit.xlsx) | Five linked worksheets with working formulas: decision matrix, cost model, business case, risk-to-detection, 12-month roadmap |
| [docs/SOC-Strategy-Toolkit-Guide.md](docs/SOC-Strategy-Toolkit-Guide.md) | Step-by-step guide, worked example, how to read results, limits |
| [csv/decision-criteria.csv](csv/decision-criteria.csv) | The 12 decision criteria and the question to ask for each |
| [csv/risk-to-detection-scenarios.csv](csv/risk-to-detection-scenarios.csv) | 12 generic risk scenarios with ATT&CK tactics and log sources |
| [csv/roadmap-template.csv](csv/roadmap-template.csv) | Roadmap columns with example rows, viewable on GitHub |

## The five worksheets

| Sheet | Use it to |
| --- | --- |
| Decision Matrix | Score Build, Hybrid and Outsourced options on 12 weighted criteria and 5 pass/fail gates |
| Cost Model | Compare 3-year cost per option, including an estimate of staff needed for one 24x7 seat |
| Business Case | Turn the chosen option into a budget request using expected loss reduction |
| Risk to Detection | Rate top risk scenarios and see which have no tested detection |
| Roadmap | Paste High-priority gaps from the [SOC Maturity Self-Assessment](https://github.com/PrashantSecLabs/SOC-Maturity-Self-Assessment); get ranked initiatives and a 12-month chart |

## Quick start

1. Open the workbook in Excel or a compatible app. Yellow cells are inputs, grey cells are formulas.
2. Work through the sheets in order. Replace the example data with your own.
3. Read the guide for scoring rules, a worked example and the limits of the method.

## Important

- Every number shipped in the workbook is an **illustrative placeholder**, not a market rate or benchmark. Use your own quotes and HR figures.
- Likelihoods and impacts in the business case are judgement estimates, not measurements.
- Designed as a structured starting point for SOC decisions. Results depend on the inputs you provide, so validate them against your own environment before acting.
- Provided as-is under CC BY 4.0 (see [LICENSE](LICENSE)). Not legal, financial or compliance advice.

## References

- NIST SP 800-61 Rev. 3 (April 2025), incident response within the NIST Cybersecurity Framework 2.0: https://csrc.nist.gov/pubs/sp/800/61/r3/final
- MITRE ATT&CK: https://attack.mitre.org/ (tactic names only; check the current matrix)
- SOC-CMM, a free and far more detailed SOC maturity model: https://www.soc-cmm.com/ . This toolkit is not derived from it or affiliated with it.

## Related projects

- [SOC Maturity Self-Assessment](https://github.com/PrashantSecLabs/SOC-Maturity-Self-Assessment)
- [Incident Response 8 Playbooks Pack](https://github.com/PrashantSecLabs/Incident-Response-8-Playbooks-Pack)
- [AI Security Governance starter kit](https://github.com/PrashantSecLabs/AI-Security-Governance-starter-kit)
- [SOC Copilot](https://github.com/PrashantSecLabs/soc-copilot)

## License and attribution

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may share and adapt this work, including commercially, if you credit **Prashant Pahwa** (link to this repository or his LinkedIn profile), link to the license and indicate any changes.

Suggested credit: *"SOC Strategy and Roadmap Toolkit by Prashant Pahwa, licensed under CC BY 4.0."*

## Feedback

Issues and pull requests are welcome. Connect on [LinkedIn](https://www.linkedin.com/in/prashant-pahwa-cism/).
