The sign-in is interactive, and that is the only way in. A run cannot be scheduled or left unattended.

## What happens

1. The tool creates an empty, private Azure CLI profile for the run. An Azure CLI session that you already have is neither used nor changed.
2. It starts `az login` for the tenant you named. Azure CLI opens the Windows account window or your web browser. You choose the account and complete MFA.
3. It checks that you signed in as a user of that tenant, in the commercial Microsoft cloud.
4. Access tokens stay in memory. They are never written to the report, the logs or the checkpoints.
5. When the run ends, the profile is deleted. That holds for a finished, failed and cancelled run.

## Good to know

- If Windows offers to use the account for all apps on the device, choose **No, sign in to this app only**.
- No window? Look behind the console window. Press **Esc** to stop waiting, then choose **B** to sign in through the web browser.
- The tool waits up to 10 minutes for the sign-in.
- Windows and the web browser keep their own sign-in state. The tool cannot remove that.
- Service principals, managed identities, device codes and national clouds are not supported.

## Hosts for a proxy or firewall

| Host | Used for |
|---|---|
| `login.microsoftonline.com` | The sign-in, and the tenant lookup of the guided start |
| `graph.microsoft.com` | Microsoft Graph |
| `api.partnercenter.microsoft.com` | Partner Center, in a CSP assessment |
| `management.azure.com` | Contacted by Azure CLI during the sign-in |
| `raw.githubusercontent.com` | Version lookup of Azure CLI. The assessment does not depend on it. |

Reference: [Sign-in](https://github.com/appxite/tenant-security-assessment/blob/main/docs/REFERENCE.md#sign-in) and [API permissions and roles](https://github.com/appxite/tenant-security-assessment/blob/main/docs/API.md)
