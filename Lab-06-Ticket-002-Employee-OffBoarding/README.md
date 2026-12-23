# AllSafe Active Directory - Employee Offboarding

<img width="1536" height="1024" alt="ticket-AS-OFF-002-after-dashboard-illustration" src="https://github.com/user-attachments/assets/b42c98b3-285d-445d-87aa-127023fb439f" />


<!---
![Windows
Server](https://img.shields.io/badge/Windows_Server-Active_Directory-0078D4?style=for-the-badge&logo=windows)
![PowerShell](https://img.shields.io/badge/PowerShell-Administration-5391FE?style=for-the-badge&logo=powershell)
![VirtualBox](https://img.shields.io/badge/VirtualBox-Lab-183A61?style=for-the-badge&logo=virtualbox)
![IAM](https://img.shields.io/badge/Identity_Access_Management-Offboarding-005A9C?style=for-the-badge)
![Status](https://img.shields.io/badge/Ticket-Implementation_Completed-success?style=for-the-badge)
--->

## Ticket-002 | Employee Offboarding

 | Field   |     Details |
 |---------|------------|
 | Ticket ID |    `AS-OFF-002` |
 |  Employee  |    Sarah Johnson |
 | Department  |  Finance |
 | Priority   |   Normal |
 | Status    |    Implementation completed |
 | Category  |    Service Request - Identity and Access Management |
 | Date       |   13 November 2026 |
 | Domain     |   `allsafe.local` |
 | Environment |  Isolated Oracle VirtualBox lab |
 | Prepared by  | `te7mina1` |

## 1. Overview

This lab documents an employee offboarding workflow in an isolated
Active Directory environment. The objective was to disable the departing
employee's domain account, remove department-specific group access, and
move the disabled account into a dedicated organizational unit.

## 2. Objectives

-   Disable the departing employee's Active Directory account.
-   Remove the employee from the `Finance-Security` group.
-   Create a `Disabled Users` organizational unit.
-   Move the disabled account into the new OU.
-   Verify the resulting account state and group membership.

## 3. Environment and Tools

-   Windows Server domain controller for `allsafe.local`
-   Active Directory Users and Computers (ADUC)
-   PowerShell Active Directory module
-   `net user`
-   Oracle VirtualBox isolated lab network

## 4. Implementation Summary

1.  Reviewed the account using `net user sarah.johnson` and
    `Get-ADUser`.
2.  Disabled Sarah Johnson's account in ADUC.
3.  Removed the `Finance-Security` group membership.
4.  Created the `Disabled Users` OU.
5.  Moved the disabled account into the `Disabled Users` OU.
6.  Verified the disabled account state and resulting OU placement.

## 5. Verification

The supplied evidence shows:

-   `net user` reports `Account active: No`.
-   `Get-ADUser` reports `Enabled: False`.
-   The later `Get-ADUser` output shows an empty `MemberOf` result.
-   ADUC shows the account removed from `Finance-Security`.
-   ADUC shows the account under the `Disabled Users` OU.

**Authentication verification limitation:** A Windows sign-in screen was
captured, but the supplied image does not show a failed-login message or
an authentication event. It is therefore documented as an authentication
attempt, not conclusive proof of a rejected logon.

## 6. Security Notes

-   Disabling the account and removing group membership are distinct
    actions; both were performed.
-   The `Disabled Users` OU provides administrative organization but
    does not itself disable accounts or guarantee access restrictions.
-   This lab does not document mailbox/data retention, deletion,
    session/token revocation, or access removal from external
    applications.

## 7. Result

The Active Directory offboarding changes were implemented and verified
through the supplied command-line and ADUC evidence. The account is
disabled, its Finance-Security membership has been removed, and it has
been moved to the `Disabled Users` OU.

## 8. Evidence

I place the supplied screenshots in [Lab-06-Ticket-002-Employee-OffBoarding-Lab-Shots](./Lab-Shots) using these filenames:


 | Screenshot                 |                 Evidence |
 |------------------------------|-----------------------------|
 | `01-account-details-cli.png`  |              Initial account details |
 | `02-sarah-johnson-properties.png`       |    Initial group membership |
 | `03-disabling-account.png`              |    Disable account action |
 | `04-revoke-department-access.png`       |    Group membership removal confirmation |
 | `05-group-access-removed.png`            |   Post-removal membership view |
 | `06-finance-security-verification.png`    |  Finance-Security membership verification |
 | `07-user-offboard-verification-cli.png`   |  CLI verification |
 | `08-user-offboard-verification-2-cli.png` |   Enabled and MemberOf verification |
 | `09-new-OU-for-disabled-users.png`      |    Disabled Users OU creation |
 | `10-move-sarah-johnson-account.png`     |    Account move operation |
 | `11-account-moved-successfully.png`     |    Account under Disabled Users OU |
 | `12-windows-authentication-attempt.png` |    Authentication attempt screenshot |

<!---
### Ticket dashboard - before and after

The repository may include the generated dashboard illustrations as
visual summaries. They are illustrative graphics, not screenshots from a
live ticketing platform.

Suggested filenames: -
`ticket-AS-OFF-002-before-dashboard-illustration.png` -
`ticket-AS-OFF-002-after-dashboard-illustration.png`
--->

## 9. Lessons Learned

-   Account disablement and group access removal should be verified
    independently.
-   PowerShell and ADUC provide complementary verification methods.
-   A dedicated OU improves the administrative organization of disabled
    accounts.
-   A login screen alone is not evidence of an authentication denial;
    use a visible failure result or relevant domain security event for
    stronger verification.

## 10. Report

See
[`Ticket-002-Employee-Offboarding-Report.pdf`](./Ticket-002-Employee-Offboarding-Report.pdf)
for the technical report and embedded evidence.

------------------------------------------------------------------------

**AllSafe Active Directory Lab**\
*Secure. Monitor. Defend.*
