# ESCALATION — Post-exit account activity

**To:** Security Lead, Ghatpath Coach Lines (fictional)  
**Review date:** 30 November 2026  
**Priority:** Critical — investigate today

The review found post-exit activity for two former employees across three systems. These are possible security incidents; the logs do not establish who performed the activity or why.

## Evidence

| Person | System / account | Last working day | Activity in IST | Evidence |
|---|---|---:|---|---|
| Aarti Deshpande (GCL-0181) | Directory / `aarti.deshpande` | 14 Nov 2026 | 21 Nov 2026, 22:11:07 | Directory `last_logon_utc` was `2026-11-21T16:41:07Z`. Account is enabled. |
| Ashwini Ghorpade (GCL-0138) | Booking Console / `ashwini.ghorpade@ghatpath.example` | 31 Oct 2026 | 02 Nov 2026, 10:12:00 | Booking Console `last_login_ist` was `02/11/2026 10:12` (DD/MM/YYYY HH:MM, IST). Account status is Active. |

| Aarti Deshpande (GCL-0181) | VPN / `aarti.deshpande` | 14 Nov 2026 | Session start times | `vpn_sessions.csv` records the following post-exit sessions: |

| Session ID | Start (IST) | End (IST) | Client IP | Bytes in | Bytes out |
|---|---|---|---|---:|---:|
| VS100227 | 15 Nov 2026 00:35:33 | 15 Nov 2026 03:18:02 | 192.0.2.201 | 2,118,004 | 389,551,210 |
| VS100247 | 21 Nov 2026 22:10:12 | 21 Nov 2026 23:32:40 | 192.0.2.201 | 1,004,877 | 612,904,335 |

## Immediate actions

1. Escalate to the security lead today and treat this as a possible incident.
2. Disable all accounts belonging to Aarti Deshpande and Ashwini Ghorpade across the reviewed systems, after preserving the evidence required by the incident process.
3. Preserve directory, Booking Console and VPN logs, including the VPN session IDs, timestamps, client IP and byte counts above.
4. Do not contact either former employee. Do not infer intent from the available logs.

The review is based on the supplied synthetic exports only; no live systems were accessed and no accounts were changed.
