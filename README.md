# Task 2: Quarterly User Access Review

- **Organization:** Chhatrapati Coach Lines Pvt Ltd
- **Review Date:** 30 November 2026
- **Scope:** Former employees (`Left` status in `hr_roster.csv`) cross-checked against Directory, VPN, Finance, and Booking Console exports.

## Summary

- **Total `Left` employees reviewed:** 26
- **Flagged (`YES`):** 9
- **Immediate escalation:** Komal Salunkhe (`GCL-0060`), Harshad Shaikh (`GCL-0182`), and Aarti Deshpande (`GCL-0181`)

## Flagged Findings

| Employee ID | Person | Exit Date | System(s) Affected | Current Status | What to Do |
| :--- | :--- | :--- | :--- | :--- | :--- |
| GCL-0060 | Komal Salunkhe | 31-03-25 | Directory, VPN, Booking Console | Directory `TRUE`, VPN `yes (admin)`, Booking `Active` | Disable all accounts and revoke VPN admin access immediately |
| GCL-0182 | Harshad Shaikh | 16-10-26 | Directory, VPN, Finance | Directory `TRUE`, VPN `yes`, Finance `Y` | Disable Directory, VPN, and Finance access immediately |
| GCL-0181 | Aarti Deshpande | 14-11-26 | Directory, VPN | Directory `TRUE`, VPN `yes` | Disable Directory and VPN access immediately |
| GCL-0037 | Madhuri Gavade | 30-09-26 | VPN | VPN `yes (admin)` (Booking `Disabled`) | Revoke VPN admin access immediately |
| GCL-0049 | Pallavi Hiremath | 30-10-26 | Booking Console | `Locked` | Deprovision / disable the locked Booking Console account |
| GCL-0028 | Nikhil Ghorpade | 14-08-26 | Booking Console | `Active` | Disable Booking Console account |
| GCL-0138 | Ashwini Ghorpade | 31-10-26 | Booking Console | `Active` | Disable Booking Console account |
| GCL-0149 | Sameer Desai | 22-02-26 | Booking Console | `Active` | Disable Booking Console account |
| GCL-0204 | Amit Jadhav | 29-05-26 | Booking Console | `Active` | Disable Booking Console account |

## Message to IT Team

Subject: Urgent: Revoke Access for Former Employees (UAR as of 30 Nov 2026)

Hi IT Team,

During the Quarterly User Access Review as of 30 November 2026 for Chhatrapati Coach Lines Pvt Ltd, we identified 9 former employees whose accounts remain active, privileged, or locked across target systems.

Please prioritize revoking access for:
1. Komal Salunkhe (GCL-0060) — Directory, VPN admin, and Booking Console
2. Harshad Shaikh (GCL-0182) — Directory, VPN, and Finance
3. Aarti Deshpande (GCL-0181) — Directory and VPN

After that, please remove VPN admin access for Madhuri Gavade (GCL-0037) and disable/deprovision the remaining Booking Console accounts for Pallavi Hiremath (GCL-0049, Locked), Nikhil Ghorpade (GCL-0028), Ashwini Ghorpade (GCL-0138), Sameer Desai (GCL-0149), and Amit Jadhav (GCL-0204).

Thanks,  
Amit Vishwakarma
