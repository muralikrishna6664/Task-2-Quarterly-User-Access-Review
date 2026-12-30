# Task 2: Quarterly User Access Review

## Project Overview

This project performs a quarterly user access review for Ghatpath Coach Lines to identify accounts that should no longer have access to company systems.

The review focuses on former employees, expired contractors, directory accounts and VPN accounts to identify potential access-control issues and security risks.

## Objectives

- Identify employees who have left the organization.
- Check whether former employees still have enabled directory accounts.
- Review VPN accounts using employee usernames.
- Identify contractors whose access-end dates have passed.
- Document security findings and recommend remediation actions.
- Prioritize urgent access-related security risks.

## Review Scope

The review covers:

1. HR employee roster.
2. Contractor records.
3. Main directory account exports.
4. VPN account exports.
5. Access control policies.

## Key Findings

The completed analysis identified **48 findings** across different severity levels.

| Severity | Findings |
|---|---:|
| Critical | 3 |
| High | 22 |
| Medium | 12 |
| Low | 11 |
| **Total** | **48** |

The findings include access-control issues involving former employees, contractor access and account status.

## Deliverables

| File | Description |
|---|---|
| `findings.csv` | Detailed security findings and recommended actions |
| `identity_map.csv` | Mapping of exported accounts to HR identities |
| `ACCESS-REVIEW-REPORT.md` | Complete access review report |
| `ESCALATION.md` | Urgent security issues and IT escalation message |
| `QUICK-REVIEW.md` | Summary of the initial review |
| `review_workings.xlsx` | Working spreadsheet containing review data |
 
## Recommended Remediation

- Disable accounts belonging to former employees.
- Review and disable expired contractor accounts.
- Investigate post-exit account activity.
- Review VPN access and remove unauthorized access.
- Maintain periodic access reviews.
- Document all remediation actions for audit purposes.

## Validation

The completed review was checked using the supplied validation script.

**Validation result: 17 PASS, 0 FAIL.**

## Conclusion

This project demonstrates a practical approach to user access reviews, identity mapping, account lifecycle management and defensive security.

It highlights the importance of removing unnecessary access promptly to reduce unauthorized access risks and strengthen an organization's security posture.

---

**Project:** Task 2 – Quarterly User Access Review  
**Organization:** Ghatpath Coach Lines (Fictional Case Study)  
**Category:** Cybersecurity | Identity and Access Management (IAM) | Access Control
