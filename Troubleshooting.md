# Troubleshooting

| Problem | What to do |
|---|---|
| A menu option or a change is missing after `.\Start.ps1` | `Start.ps1` replaced a local change with the GitHub version. Push the change, or run with `-SkipUpdate`. See [[Updates and versions]]. |
| Scripts are blocked from running | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` |
| `Could not unlock SecretStore vault` | Wrong vault password. Without it, the logins cannot be read: reset the vault and configure the client again. |
| `Secret '...' is not a saved login` | Run `.\Start.ps1 -Configure`, remove the server and add it again. |
| A section says `Collection failed: ...` | That server could not be reached or refused the login; the rest of the report is still built. Check the address, the account and the firewall (ports on [[Modules]]). |
| Hyper-V: `WinRM` or `TrustedHosts` error | On the host: `Enable-PSRemoting`. On this computer, for an IP address or a host outside the domain: `Set-Item WSMan:\localhost\Client\TrustedHosts -Value <host> -Concatenate` (as administrator). |
| Commvault Cloud: token refused | The token chain expired (not renewed within 14 days). Enter new tokens in the configuration, then register the weekly renewal: `.\Renew-CommvaultToken.ps1 -Register`. |
| `Module script was not found` | `.\Start.ps1 -UpdateOnly` downloads the modules of the client. |
| A table shows as plain text in the report | Report it with the module name: the report repairs table headers and spacing, so it is probably a new case. |

## Checking the layout without the servers

`.\Start.ps1 -DryRun` builds the report with sample data, see [[Running reports]].
