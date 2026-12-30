# Quarterly User Access Review

> **Task 2 · Q3 2026–27 · Ghatpath Coach Lines (fictional case study)**  
> Review date: **30 November 2026**

## Project overview

This project documents a quarterly access review across the directory, Booking Console, Finance and VPN using the supplied HR records, system exports and access policy. It identifies account-lifecycle, role-assignment and segregation-of-duties concerns from the provided synthetic data. No live systems were accessed and no accounts were changed.

## Objectives

- Map exported accounts to the applicable employee or contractor records.
- Identify enabled access for leavers and expired contractors, post-exit activity, dormant or unmatched accounts, unregistered services, excess roles and SoD conflicts.
- Preserve evidence, apply the policy severity and action requirements, and provide prioritized remediation guidance.
- Retain the source kit and the complete review working papers for repeatability.

## Review methodology and workflow

1. Reviewed the supplied access standard and used its **30 November 2026** review date and account-enabled definitions.
2. Mapped accounts by the policy-defined order: directory employee ID / contractor email / unique normalized name; Booking Console email and legacy-domain mapping; Finance user code; then VPN username.
3. Normalized the documented date and timestamp formats, compared UTC activity after conversion to IST, and applied the policy’s precedence rules, role matrix and four SoD rules.
4. Recorded evidence, severity and action in the findings register; documented the urgent post-exit activity separately; and retained a working workbook and source exports.
5. Ran the supplied shape checker. It validates finding format and export references; it does not independently establish completeness or correctness.

The review covers **261 exported accounts**: 243 person accounts matched to HR records, 6 unmatched person accounts and 12 accounts classified as non-person, as reported in the review report.

## Technologies and tools

| Tool / format | Use |
|---|---|
| CSV | Findings, identity mapping, source exports, policy matrices and registers |
| Python 3.9+ (standard library) | Supplied findings shape/reference checker |
| Excel-compatible workbook (`.xlsx`) | Review workings and supporting analysis |
| GitHub Markdown | Review reports, escalation memo and project documentation |

## Severity classification

| Severity | Policy application | Findings |
|---|---|---:|
| Critical | Post-exit activity (AR-2) | 3 |
| High | Leaver access, expired contractors, unmatched accounts and SoD conflicts | 22 |
| Medium | Excess roles, unregistered services and orphaned owners | 12 |
| Low | Dormant accounts | 11 |
| **Total** |  | **48** |

## Key findings summary

| Finding type | Count |
|---|---:|
| Post-exit activity | 3 |
| Enabled leaver accounts | 9 |
| Expired contractor accounts | 3 |
| Excess roles | 8 |
| Dormant accounts | 11 |
| Unmatched accounts | 4 |
| Unregistered service accounts | 3 |
| Orphaned service-account owner | 1 |
| Segregation-of-duties conflicts | 6 |
| **Total** | **48** |

The three Critical findings concern post-exit activity across directory and VPN accounts for one former employee and a Booking Console account for another. The report also identifies 12 High findings involving enabled leaver/expired-contractor access and six High SoD conflicts. The escalation memo preserves the observed evidence and immediate response recommendations without inferring intent.

## Deliverables

| Deliverable | Description |
|---|---|
| [Access review report](reports/ACCESS-REVIEW-REPORT.md) | Scope, findings analysis, risks, data issues, method and limitations |
| [Escalation memo](reports/ESCALATION.md) | Post-exit activity evidence and immediate response actions |
| [Quick review](reports/QUICK-REVIEW.md) | Action-focused review summary and IT message |
| [Findings register](data/findings.csv) | 48 policy-referenced findings with evidence, severity and action |
| [Identity map](data/identity_map.csv) | Account-to-person mapping for the exported accounts |
| [Review workbook](workbook/review_workings.xlsx) | Working analysis workbook |
| [Original task kit](source-data/torodo-cyber-security-task-2/README.md) | Supplied instructions, policies, exports, templates and checker |
| [Previous repository README](source-data/original-root-README.md) | Preserved copy of the pre-reorganization landing page |
| [Original submission notes](source-data/submission-notes/README.md) | Preserved copy of the submission-folder README |

## Recommended remediation

- Escalate the three post-exit activity findings today; preserve relevant directory, Booking Console and VPN logs, and disable all accounts for the two affected former employees through the organization’s incident process.
- Disable enabled leaver and expired-contractor accounts within the policy’s one-working-day window; notify contractor sponsors.
- Resolve the six SoD conflicts by removing one conflicting role or recording the policy-required signed exception and compensating control; revise role-matrix combinations identified in the report.
- Remove excess roles, resolve unmatched identities, register or disable unregistered services, assign a new owner to the orphaned service account, and review dormant accounts within the timeframes in the findings register.

These are recommendations from synthetic exports only; no remediation was performed as part of this review.

## Validation results

- Supplied findings checker: **17 PASS, 0 FAIL** (result recorded with the original submission). It checks file shape, allowed codes/severities, account and person references, duplicates, evidence and actions; it is not a completeness or correctness audit.
- Review workbook: verified as a valid OOXML ZIP archive with `xl/workbook.xml` and 16 worksheet XML files.
- Repository links and expected deliverables: verified as part of this reorganization.
- GitHub secret scanning: **no open alerts** were returned for this repository. This is not a substitute for protecting any real credentials; the case-study data is documented as synthetic.

To repeat the supplied shape check from the repository root:

```bash
python source-data/torodo-cyber-security-task-2/tools/check_findings.py \
  data/findings.csv \
  --kit source-data/torodo-cyber-security-task-2
```

## Conclusion

The review provides an auditable, policy-based view of access risks across the four in-scope systems and preserves its findings, evidence, working materials and original source kit. It highlights the need for timely account deprovisioning, investigation of post-exit activity, and stronger role/SoD governance. All organization, identities and records in this case study are fictional and the exports are synthetic.
