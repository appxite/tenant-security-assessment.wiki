## What you need

| Requirement | Notes |
|---|---|
| Windows | Tested on Windows 11. |
| PowerShell 7, 64-bit | `winget install --id Microsoft.PowerShell` |
| Azure CLI | `winget install --id Microsoft.AzureCLI`. It performs the sign-in. |
| Microsoft Excel | To read the report. Not needed to create it. |
| A work account of the tenant | With a role that can read sign-in and audit logs, for example Security Reader, Reports Reader or Global Reader. |
| For a CSP assessment | The account also needs Partner Center access and multi-factor authentication (MFA). |

The launcher checks the software when it starts and says what is missing.

## Steps

1. Download `TenantSecurityAssessment-<version>.zip` from [Releases](https://github.com/appxite/tenant-security-assessment/releases).
2. Right-click the zip, choose **Properties**, tick **Unblock** if that box is shown, and choose **OK**. Then right-click the zip and choose **Extract All**.
3. Open the extracted folder and double-click `Start-Assessment.cmd`.
4. Answer the four questions below.
5. Type `S` to start, and sign in with your work account in the Microsoft window that opens.
6. Wait for `Finished.` The tool shows where the report is and offers to open it.

## The four questions

| Step | Question | Notes |
|---|---|---|
| 1 | What to assess | One Microsoft Entra tenant, or a CSP partner tenant with Partner Center, GDAP and a review of each customer. |
| 2 | Which tenant | The tenant ID, a domain of the tenant or your work e-mail address. Only the domain is used, to look up the tenant ID at Microsoft. |
| 3 | Which period | The last 7 or 30 days, 90 days for a CSP assessment, or your own dates. |
| 4 | Where to save | The default is `TenantAssessments` in your user folder. Use a private folder that is not shared or synchronized. |

**Enter** accepts the value in brackets. Before starting, **O** opens the options and **Q** quits.

Next: [[The report]]
