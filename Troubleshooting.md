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
| Audit: `A parameter cannot be found that matches parameter name 'Audit'` | This `Start.ps1` is older than the audit: `.\Start.ps1 -UpdateOnly` first (with `-Version audit` while the audit is on its branch). |
| Audit: Active Directory `could not be read: The server is not operational` | The domain controller cannot be reached over LDAP (port 389), or its name does not resolve: give its IP address with `-ADServer`. |
| Audit: Microsoft 365 sign-in asks for admin approval | The first time in a tenant, a Global Administrator signs in and consents for the organisation; after that, a Global Reader is enough. |
| Audit: no Wi-Fi networks in range | Allow location services for desktop apps (Settings > Privacy & security > Location), then run the audit again. |
| Audit: few devices found | Devices that answer neither ping, ARP nor a common port are not seen, e.g. on another VLAN: add their network with `-Subnet`. |

## Checking the layout without the servers

`.\Start.ps1 -DryRun` builds the report with sample data, see [[Running reports]].
