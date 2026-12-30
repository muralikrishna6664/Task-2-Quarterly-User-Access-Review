# Task 2: Quarterly User Access Review

## Findings requiring action

| Person / account | System | Problem | What to do |
|---|---|---|---|
| Aarti Deshpande (GCL-0181) / `aarti.deshpande` | directory | LEAVER_ENABLED: Current HR record is Left; last working day 2026-11-14 IST; account is enabled. | Disable within 1 working day. |
| Aarti Deshpande (GCL-0181) / `aarti.deshpande` | directory | POST_EXIT_ACTIVITY: Activity started 2026-11-21 22:11:07 IST, after the last allowed day 2026-11-14 (23:59:59 IST). | Escalate to the security lead today as a possible incident. Disable all of the person's accounts. Keep all logs. Do not contact the former employee. |
| Seema Pujari (CTR-04) / `ext.seema.pujari` | directory | CONTRACTOR_EXPIRED: Contract access_end 2026-10-31 was before review date 2026-11-30; account is enabled. | Disable within 1 working day and tell the sponsor. |
| Harshad Shaikh (GCL-0182) / `harshad.shaikh` | directory | LEAVER_ENABLED: Current HR record is Left; last working day 2026-10-16 IST; account is enabled. | Disable within 1 working day. |
| svc-gps-import / `svc-gps-import` | directory | UNREGISTERED_SERVICE: Enabled service non-person account is not in the service-account register. | Register with an owner within 5 working days, or disable. In finance, replace the shared login with named accounts. |
| test.booking / `test.booking` | directory | UNMATCHED_ACCOUNT: Enabled person account could not be matched to exactly one HR person. | Disable within 1 working day unless an owner is found and recorded. |
| Pallavi Hiremath (GCL-0049) / `pallavi.hiremath@ghatpath.example` | booking_console | LEAVER_ENABLED: Current HR record is Left; last working day 2026-10-30 IST; account is enabled. | Disable within 1 working day. |
| relief.counter@ghatpath.example / `relief.counter@ghatpath.example` | booking_console | UNREGISTERED_SERVICE: Enabled non-person account is not in the register. | Register with an owner within 5 working days, or disable. In finance, replace the shared login with named accounts. |
| training01@ghatpath.example / `training01@ghatpath.example` | booking_console | UNMATCHED_ACCOUNT: Enabled staff account could not be matched to exactly one HR person. | Disable within 1 working day unless an owner is found and recorded. |
| Ashwini Ghorpade (GCL-0138) / `ashwini.ghorpade@ghatpath.example` | booking_console | LEAVER_ENABLED: Current HR record is Left; last working day 2026-10-31 IST; account is enabled. | Disable within 1 working day. |
| Ashwini Ghorpade (GCL-0138) / `ashwini.ghorpade@ghatpath.example` | booking_console | POST_EXIT_ACTIVITY: Activity started 2026-11-02 10:12:00 IST, after the last allowed day 2026-10-31 (23:59:59 IST). | Escalate to the security lead today as a possible incident. Disable all of the person's accounts. Keep all logs. Do not contact the former employee. |
| Seema Pujari (CTR-04) / `ext.seema.pujari@ghatpath.example` | booking_console | CONTRACTOR_EXPIRED: Contract access_end 2026-10-31 was before review date 2026-11-30; account is enabled. | Disable within 1 working day and tell the sponsor. |
| Nikhil Ghorpade (GCL-0028) / `nikhil.ghorpade@ghatpath.example` | booking_console | LEAVER_ENABLED: Current HR record is Left; last working day 2026-08-14 IST; account is enabled. | Disable within 1 working day. |
| ACCTSHARED / `ACCTSHARED` | finance | UNREGISTERED_SERVICE: Shared Finance login is prohibited. | Register with an owner within 5 working days, or disable. In finance, replace the shared login with named accounts. |
| Harshad Shaikh (GCL-0182) / `GCL0182` | finance | LEAVER_ENABLED: Current HR record is Left; last working day 2026-10-16 IST; account is enabled. | Disable within 1 working day. |
| GCL0999 / `GCL0999` | finance | UNMATCHED_ACCOUNT: Enabled named account could not be mapped to an HR employee_id. | Disable within 1 working day unless an owner is found and recorded. |
| Aarti Deshpande (GCL-0181) / `aarti.deshpande` | vpn | LEAVER_ENABLED: Current HR record is Left; last working day 2026-11-14 IST; account is enabled. | Disable within 1 working day. |
| Aarti Deshpande (GCL-0181) / `aarti.deshpande` | vpn | POST_EXIT_ACTIVITY: Activity started 2026-11-21 22:10:12 IST, after the last allowed day 2026-11-14 (23:59:59 IST). | Escalate to the security lead today as a possible incident. Disable all of the person's accounts. Keep all logs. Do not contact the former employee. |
| Kailas Sawant (CTR-12) / `ext.kailas.sawant` | vpn | CONTRACTOR_EXPIRED: Contract access_end 2026-11-15 was before review date 2026-11-30; account is enabled. | Disable within 1 working day and tell the sponsor. |
| Harshad Shaikh (GCL-0182) / `harshad.shaikh` | vpn | LEAVER_ENABLED: Current HR record is Left; last working day 2026-10-16 IST; account is enabled. | Disable within 1 working day. |
| Madhuri Gavade (GCL-0037) / `madhuri.gavade` | vpn | LEAVER_ENABLED: Current HR record is Left; last working day 2026-09-30 IST; account is enabled. | Disable within 1 working day. |
| r.kulkarni / `r.kulkarni` | vpn | UNMATCHED_ACCOUNT: Enabled VPN account could not be matched to a directory account and exactly one HR person. | Disable within 1 working day unless an owner is found and recorded. |
| Chetan Patil (GCL-0148) / `svc-kiosk-sync` | directory | ORPHANED_OWNER: Registered non-person account owner GCL-0148 is a leaver. | Assign a new owner within 5 working days. |

## Message to the IT team

Hi IT team,

The most urgent issue is the three post-exit activity findings involving Aarti Deshpande's directory and VPN accounts and Ashwini Ghorpade's Booking Console account. Please escalate these to the security lead today, preserve the relevant logs and disable all accounts for both former employees. There are also enabled accounts for other leavers and expired contractors that need disabling within one working day. Please do not contact the former employees; follow the incident process.

Thanks.