One Excel file in a new subfolder of the folder you chose. It needs no sign-in, PowerShell or linked files to read.

## Where to start

- **One tenant:** start on `01_ExecutiveSummary`.
- **CSP partner:** start on `02_CustomerRisk`. Operational Priority and Risk Score rank the observed activity. Evidence Confidence says how much customer evidence was available.
- **Both:** the directory review on sheets 21–27 shows who changed what, with links to the source audit.

## Sheets

| Sheets | Content | One tenant | CSP |
|---|---|---|---|
| 01 | Executive summary with charts and links to the other sheets | Yes | Yes |
| 02–09 | Customer risk, GDAP relationships and assignments, AdminAgents, privileged members, application consents, subscription changes, Partner Center audit | – | Yes |
| 10–13 | Entra sign-ins, directory audit, activity by IP address and by application | Yes | Yes |
| 14–15 | Customer timeline and correlations | – | Yes |
| 16–18 | Evidence coverage, collection errors, methodology | Yes | Yes |
| 19, 28–29 | New app registrations, new enterprise apps and their access | Yes | Yes |
| 21–27 | Directory review: app credential changes, user lifecycle, group changes, privileged roles, app permissions, Conditional Access, suspicious sequences | Yes | Yes |

## PARTIAL in the file name

This is normal.

- Sign-in logs need Microsoft Entra ID P1 or P2. Without that license the sign-in sheets stay empty. The audit sheets are still filled.
- A CSP report is always partial, because Microsoft offers no way to read the complete consent history of customers.

Sheets `16_EvidenceCoverage` and `17_CollectionErrors` list what was read and what was not. A score of zero does not establish that a customer was safe.

## Handle with care

The report and the other files of its run folder contain names, e-mail addresses, IP addresses and activity. Keep them in a private folder, share them with authorized reviewers only, and delete what you no longer need.

Reference: [Investigation and workbook guide](https://github.com/appxite/tenant-security-assessment/blob/main/docs/METHODOLOGY.md) and [Evidence handling](https://github.com/appxite/tenant-security-assessment/blob/main/docs/REFERENCE.md#evidence-handling)
