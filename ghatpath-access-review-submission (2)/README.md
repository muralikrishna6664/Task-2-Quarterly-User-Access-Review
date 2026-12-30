# Task 2: Quarterly User Access Review

This folder contains the completed review for the fictional Ghatpath Coach Lines access-review exercise.

## Deliverables

- `findings.csv` — 48 findings with policy references, evidence, severity and action.
- `identity_map.csv` — all 261 exported accounts, each mapped once to an HR person or classified as `non_person` / `unmatched`.
- `ESCALATION.md` — post-exit activity memo with exact IST times and VPN session evidence.
- `ACCESS-REVIEW-REPORT.md` — review report, findings count table, top risks, matrix issues, data problems, method and limits.
- `QUICK-REVIEW.md` — starter-task findings table and friendly message to IT.
- `review_workings.xlsx` — working workbook with findings, identity map, source-data tabs, HR current records, data notes and post-exit/SoD evidence.
- `torodo-cyber-security-task-2/` — original supplied kit, including the policy and shape checker.

## Repeat the review check

From this folder, run:

```bash
python torodo-cyber-security-task-2/tools/check_findings.py findings.csv --kit torodo-cyber-security-task-2
```

The checker validates the format and account references. It does not independently prove that the findings are complete or correct.

## Full checker output

```text
PASS  file is UTF-8
PASS  header is exactly: finding_id,finding_type,rule_ref,system,account,person_id,evidence,severity,action
PASS  file has finding rows (48)
PASS  every row has 9 columns
PASS  every finding_id looks like F-001
PASS  finding_id values are unique
PASS  finding_type is one of the 9 codes
PASS  rule_ref matches the finding_type
PASS  severity matches the finding_type
PASS  system is one of the allowed names
PASS  SOD-4 rows use system booking_console+finance
PASS  every account exists in the export of that system (exact spelling)
PASS  every person_id exists in hr_roster.csv or contractors.csv
PASS  person_id is filled in where the policy needs it
PASS  no duplicate findings for the same rule and account
PASS  every row has evidence
PASS  every row has an action

Your counts by finding_type (for your report, not a score):
  LEAVER_ENABLED         9
  POST_EXIT_ACTIVITY     3
  CONTRACTOR_EXPIRED     3
  EXCESS_ROLE            8
  DORMANT                11
  UNMATCHED_ACCOUNT      4
  UNREGISTERED_SERVICE   3
  ORPHANED_OWNER         1
  SOD_CONFLICT           6

17 PASS, 0 FAIL
```

## Submission note

The files are prepared, but no public repository or Google Drive link has been created. To submit, place this folder in a GitHub repository or Google Drive folder, set view access as required by the task, verify the link in a private browser window, and paste that link into the Torodo Task 2 box. Do not publish the synthetic source exports beyond the location permitted by the task.
