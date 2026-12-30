# Q3 2026-27 User Access Review — Ghatpath Coach Lines (fictional)

**Prepared by:** [Your name] · **Date:** 30 December 2026 · **Review date:** 30 November 2026

## 1. Summary

Reviewed 261 accounts across directory, Booking Console, Finance and VPN against HR employee and contractor records and the access standard. Raised **48 findings**: 3 Critical, 22 High, 12 Medium and 11 Low. The security lead must investigate the three post-exit activity findings today, preserve logs and arrange disabling of all accounts for the two affected former employees. This is a review of synthetic exports only; no live access was changed.

## 2. Findings by type and system

| finding_type | directory | booking_console | finance | vpn | booking_console+finance | Total |
|---|---:|---:|---:|---:|---:|---:|
| POST_EXIT_ACTIVITY | 1 | 1 | 0 | 1 | 0 | 3 |
| LEAVER_ENABLED | 2 | 3 | 1 | 3 | 0 | 9 |
| CONTRACTOR_EXPIRED | 1 | 1 | 0 | 1 | 0 | 3 |
| EXCESS_ROLE | 0 | 4 | 3 | 1 | 0 | 8 |
| DORMANT | 6 | 2 | 1 | 2 | 0 | 11 |
| UNMATCHED_ACCOUNT | 1 | 1 | 1 | 1 | 0 | 4 |
| UNREGISTERED_SERVICE | 1 | 1 | 1 | 0 | 0 | 3 |
| ORPHANED_OWNER | 1 | 0 | 0 | 0 | 0 | 1 |
| SOD_CONFLICT | 0 | 2 | 2 | 0 | 2 | 6 |
| **Total** | 13 | 15 | 9 | 9 | 2 | 48 |

## 3. Top three risks

1. **Post-exit activity (3 Critical findings).** Aarti Deshpande (GCL-0181) has directory and VPN activity after her 14 November last working day; Ashwini Ghorpade (GCL-0138) has a Booking Console login after her 31 October last working day. For a coach operator, former access could expose staff/customer information or operational systems. Escalate today, preserve logs and disable all their accounts. See `ESCALATION.md` for exact IST times and VPN session evidence.
2. **Enabled access for leavers and expired contractors (12 High findings: 9 LEAVER_ENABLED and 3 CONTRACTOR_EXPIRED).** Accounts remain enabled after employment or contract access ended. This creates unnecessary access to email, booking, finance or remote systems. Disable within one working day; notify sponsors for expired contractors.
3. **Segregation-of-duties conflicts (6 High findings).** Some users can combine payment creation and approval, vendor maintenance and payment approval, or refund initiation and approval. This could enable improper payments or refunds. Remove one conflicting role or document a signed exception with a compensating control.

## 4. Problems in the role matrix itself

Two SoD conflicts are permitted by the role matrix itself:
- **SOD-2:** `Finance Manager` is allowed both `vendor_master` and `payment_approver` in Finance.
- **SOD-4:** `Refunds Officer` is allowed `refund_approver` in Booking Console and `payment_creator` in Finance.

The matrix should be changed so these combinations are not granted together by default. Split the duties across separate job roles or require an approved, time-bound exception with a documented compensating control. The observed SOD-1 and SOD-3 conflicts are not allowed together by one job-title row in the matrix; they indicate actual account-role assignments beyond the matrix.

## 5. Problems in the data

- **Mixed HR date formats:** `hr/hr_roster.csv` contains `01-03-2015` and `2021-05-08`. Parsed both explicitly before comparing dates.
- **Duplicate employee ID:** `GCL-0060` appears twice: join dates `01-07-2021` (Left) and `2026-02-02` (Active). Used the later join date, as required by policy; the current record is Active.
- **Blank directory employee IDs:** `exports/directory_accounts.csv` has blank `employee_id` values, for example `ankita.chougule`. Used contractor email or exact normalized full-name matching only where the policy produced one unique person; otherwise marked unmatched.
- **Legacy and mixed-case email addresses:** `exports/booking_console_users.csv` includes addresses such as `anand.lokhande@ghatpathcoaches.example` and uppercase variants. Normalized case and treated the legacy domain as the same mailbox as `@ghatpath.example`.
- **Different timestamp conventions:** Directory, Finance and VPN timestamps are UTC while Booking Console timestamps are IST in day/month/year order. Converted UTC values to IST (UTC+05:30); interpreted `02/11/2026 10:12` as 2 November 2026, 10:12 IST.
- **Status semantics differ:** Booking Console `Locked` is still enabled under the policy. Treated it as enabled rather than as disabled.

## 6. Method

Used the policy matching order: directory employee ID, contractor email or unique normalized name; Booking Console email through the directory/legacy-domain mapping; Finance user code to employee ID; and VPN username to directory username. The identity map contains **261 rows**, one per exported account. Match-method counts: employee_id 99; directory_email 90; vpn_username 29; user_code 13; name 11; contractor_email 1; non_person 12; unmatched 6. Thus 243 person accounts were matched and 6 person accounts could not be matched; 12 accounts were classified as non-person.

Applied the review date of 30 November 2026, last-working-day cutoff of 23:59:59 IST, the 90-day activity boundary of 1 September 2026 00:00 IST, account enabled definitions, role matrix, service-account register, precedence rules and all four SoD rules. The deliverables were generated from the supplied CSV and policy files. The workbook `review_workings.xlsx` contains source tabs and analysis outputs. To repeat the shape check, run:

```bash
python tools/check_findings.py findings.csv --kit torodo-cyber-security-task-2
```

## 7. Limits

This review can only establish what is present in the supplied exports and policy files. It cannot verify live account state after the 09:00 IST export, determine who actually performed a recorded login, inspect MFA or conditional-access settings, validate business need with managers, or confirm whether remediation has occurred. The source exports do not provide full application audit trails for every role action. Next review should include current exports, complete authentication/audit logs, manager attestations, MFA status and documented exception approvals.
