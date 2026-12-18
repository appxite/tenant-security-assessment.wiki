For a run without questions, use the script in PowerShell 7 from the extracted folder. It opens the same Microsoft sign-in.

```powershell
$tenantId = '<tenant GUID>'

# One Microsoft Entra tenant
./app/Invoke-CspSecurityAssessment.ps1 -GraphOnly -TenantId $tenantId `
    -StartDate 2026-12-10 -EndDate 2026-12-14 -OutputPath $HOME/TenantAssessments

# CSP partner tenant
./app/Invoke-CspSecurityAssessment.ps1 -TenantId $tenantId `
    -StartDate 2026-12-10 -EndDate 2026-12-14 -OutputPath $HOME/TenantAssessments
```

If PowerShell refuses to run the script because it is not digitally signed, unblock the zip before extracting it, or run `Get-ChildItem -Recurse | Unblock-File` in the extracted folder.

## Options

| Option | Effect |
|---|---|
| `-GraphOnly` | Assess one tenant, without Partner Center, GDAP and customer scoring. |
| `-TenantId` | Tenant GUID. The sign-in is bound to it. Required for a new run. |
| `-StartDate`, `-EndDate` | Inclusive local dates in `yyyy-MM-dd` format. |
| `-OutputPath` | Folder for the run. A unique subfolder is created. |
| `-TimeZone` | Time zone for the dates. Defaults to the time zone of the computer. |
| `-BrowserSignIn` | Sign in through the web browser instead of the Windows account window. |
| `-IncludePreviewSignIns` | Also read non-interactive, service principal and managed identity sign-ins through Microsoft Graph beta. |
| `-SkipEntraLogs` | Leave out the Entra sign-in and audit logs. The report shows the gap. |
| `-IncludeRawData` | Keep the sanitized API responses with the run. |
| `-ResumeFrom` | Continue an interrupted run from its run folder. |

## Continue an interrupted run

The script prints the run folder before it collects. Give that folder to `-ResumeFrom` and keep the other options as they were. The sign-in opens again, and the run continues from its checkpoint.

```powershell
./app/Invoke-CspSecurityAssessment.ps1 -TenantId $tenantId `
    -StartDate 2026-12-10 -EndDate 2026-12-14 -OutputPath $HOME/TenantAssessments `
    -ResumeFrom $runDirectory
```

Reference: [Every option](https://github.com/appxite/tenant-security-assessment/blob/main/docs/REFERENCE.md#options) and [Resume or recover](https://github.com/appxite/tenant-security-assessment/blob/main/docs/REFERENCE.md#resume-or-recover)
