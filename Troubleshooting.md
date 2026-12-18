## Starting

| What you see | What to do |
|---|---|
| `PowerShell 7 is required and was not found` | Install PowerShell 7 and start again. |
| `MISSING  Azure CLI` | Install Azure CLI, close the window and start again. |
| `The package is incomplete` or `This copy of the package is incomplete or was changed` | Extract the whole zip again. Do not start the file from inside the zip. |
| PowerShell says that scripts are disabled or not digitally signed | Unblock the zip in its Properties and extract it again. If your organization allows signed scripts only, you need a signed package. |
| `PowerShell is restricted on this computer` | Use another computer, or ask your IT administrator to allow the package. |

## Signing in

| What you see | What to do |
|---|---|
| No sign-in window | Look behind the console window. Press **Esc**, then choose **B**. |
| `This computer could not open a sign-in window, and device-code sign-in is not permitted` | Run the assessment on a workstation with a web browser. |
| `That account does not belong to tenant ...` | Choose **R** and sign in with an account of the tenant that you typed. |
| `A Conditional Access policy blocked the sign-in` | Use a device and network that your organization allows. |
| `Azure CLI sign-in is restricted in this tenant` | Ask an administrator to allow the Microsoft Azure CLI application for your account. |
| `Azure CLI could not obtain the Partner Center token` | The account has no Partner Center access or no MFA. Use another account, or choose **T** to assess the tenant alone. |

## During and after the run

| What you see | What to do |
|---|---|
| `The assessment did not finish` | Choose **R**. What was collected is kept, and the run continues there. |
| The file name ends in `PARTIAL` | Normal for a CSP assessment and for a tenant without Entra ID P1 or P2. See [[The report]]. |
| `The temporary sign-in folder could not be removed` | Start the assessment once more, or delete the folder that the message names. |
| A proxy or firewall blocks the run | Allow the hosts listed on [[Sign-in]]. |

## Exit codes of the launcher

| Code | Meaning |
|---|---|
| 0 | A report was written. |
| 1 | No report was written. |
| 2 | PowerShell 7 was not found. |
| 3 | The package is incomplete or a file was changed. |
| 4 | PowerShell is restricted on this computer. |

Reference: [Troubleshooting](https://github.com/appxite/tenant-security-assessment/blob/main/docs/REFERENCE.md#troubleshooting)
