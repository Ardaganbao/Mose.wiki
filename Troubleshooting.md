# Troubleshooting

| Problem | What to do |
|---|---|
| A menu option or a change is missing after `.\Start.ps1` | `Start.ps1` replaced a local change with the GitHub version. Push the change, or run with `-SkipUpdate`. See [[Updates and versions]]. In a git clone, a `Start.ps1` of 2026-11-09 or later replaces nothing; with an older one, `git restore <file>` brings back what was committed. |
| Scripts are blocked from running | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` |
| `Could not unlock SecretStore vault` | Wrong vault password. Without it, the logins cannot be read: reset the vault and configure the client again. |
| `Secret '...' is not a saved login` | Run `.\Start.ps1 -Configure`, remove the server and add it again. |
| A section says `Collection failed: ...` | That server could not be reached or refused the login; the rest of the report is still built. Check the address, the account and the firewall (ports on [[Modules]]). |
| Hyper-V: `WinRM` or `TrustedHosts` error | On the host: `Enable-PSRemoting`. On this computer, for an IP address or a host outside the domain: `Set-Item WSMan:\localhost\Client\TrustedHosts -Value <host> -Concatenate` (as administrator). |
| Commvault Cloud: token refused | The token chain expired (not renewed within 14 days). Enter new tokens in the configuration, then register the weekly renewal: `.\Renew-CommvaultToken.ps1 -Register`. |
| `A parameter cannot be found that matches parameter name 'MultiClientMode'` | This `Start.ps1` is older than the client vaults: `.\Start.ps1 -UpdateOnly` first. |
| `-MultiClientMode goes with the report ... and with -Configure` | It picks the client vault of a report or a configuration: not with `-Gui`, `-Keeper` or `-UpdateOnly`. The Script Manager uses the default client vault. |
| `Module script was not found` | `.\Start.ps1 -UpdateOnly` downloads the modules of the client. |
| A table shows as plain text in the report | Report it with the module name: the report repairs table headers and spacing, so it is probably a new case. |
| Audit: `A parameter cannot be found that matches parameter name 'Audit'` | This `Start.ps1` is older than the audit: `.\Start.ps1 -UpdateOnly` first (with `-Version audit` while the audit is on its branch). |
| Audit: `A parameter cannot be found that matches parameter name 'AddSubnet'` (or `Skip`, `Client`...) with `.\Start.ps1 -Audit` | This `Start.ps1` is older than the audit's options: `.\Start.ps1 -UpdateOnly` first (with `-Version audit` while the audit is on its branch), or run `.\Audit.ps1` with the same options. |
| `-AddSubnet is an option of the IT audit: add -Audit` | The audit's options only go with `-Audit`: `.\Start.ps1 -Audit -AddSubnet ...`. |
| Audit window: Microsoft 365 seems to wait | Its sign-in window may have opened behind the audit window, or behind the PowerShell window: look in the taskbar. |
| Audit: Active Directory `could not be read: The server is not operational` | The domain controller cannot be reached over LDAP (port 389), or its name does not resolve: give its IP address with `-ADServer`. |
| Audit: Microsoft 365 sign-in asks for admin approval | The first time in a tenant, a Global Administrator signs in and consents for the organisation; after that, a Global Reader is enough. |
| Audit: Microsoft 365 refuses a partner (CSP) account: `AADSTS90099`, the application "has not been authorized in the tenant" | The client has not consented to Microsoft Graph Command Line Tools yet, and a partner account cannot consent. A Global Administrator of the client signs in once with `.\AuditM365.ps1 -Tenant <its domain>` and ticks **Consent on behalf of your organization**; after that, the partner account works (with Global Reader through GDAP). |
| Audit: Microsoft 365 `This account is not in the tenant` with a partner account | The GDAP relationship with the client is not active, or gives no role to a security group of the account: give it Global Reader in Partner Center, or sign in with an account of the client. |
| Audit: PowerShell closes during the Microsoft 365 sign-in (`[process exited with code ...]`), the audit lost | The Graph module ends Windows PowerShell when its sign-in page is closed or not completed within about 2 minutes. Update the audit (`.\Start.ps1 -Version audit -UpdateOnly`): it now runs Microsoft 365 in a PowerShell of its own, so that only that part is lost. |
| Audit: Microsoft 365 `Not read: its PowerShell ended without finishing` | Its sign-in page was closed, showed an error, or was not completed within about 2 minutes. With a partner (CSP) account, see `AADSTS90099` above; otherwise run the audit again and complete the sign-in, or read Microsoft 365 alone: `.\AuditM365.ps1 -Tenant <its domain>`. |
| Audit: Microsoft 365 `The sign-in window found no PowerShell window to open over` | The audit runs where Windows' sign-in window (WAM) finds no console window, e.g. a hidden one: run it in a PowerShell window, or `.\AuditM365.ps1 -Tenant <its domain>` there. |
| Audit: Microsoft 365 read the partner's own tenant | A partner (CSP) account signs in to its own tenant unless the client's is given: answer the tenant question with one of the client's domains, or give `-Tenant`, or fill in **Tenant** in the window. |
| Audit: no Wi-Fi networks in range | Allow location services for desktop apps (Settings > Privacy & security > Location), then run the audit again. |
| Audit: few devices found | Devices that answer neither ping, ARP nor a common port are not seen, e.g. on another VLAN: pick their network when the audit asks after the scan, or give it with `-AddSubnet`. |
| Audit: switches, UPS or printers without a model | They don't answer SNMP with `public`: give the client's community when the audit asks (or `-SnmpCommunity`), or SNMP is off on them. |
| Audit: a computer `not read: access denied for this account` | The account is not an administrator of that computer: use one that is (a domain administrator, or its local administrator). |
| Audit: a computer `not read: no answer on WinRM (5985) or RPC (135)` | It is off, or its firewall blocks both. On a server, `Enable-PSRemoting` opens WinRM; on a computer, the "Windows Management Instrumentation" firewall rule opens DCOM. |
| Audit: a computer `not read: DCOM blocked by its firewall` | RPC answered but not the ports after it: allow the "Windows Management Instrumentation" firewall rule, or read it over WinRM by its name from a computer in the domain. |
| Audit: `librespeed-cli-... could not be used` | The download failed, or the antivirus removed or changed the program: allow `audit-cache\librespeed-cli-<version>\librespeed-cli.exe`, or leave the speed test out with `-Skip SpeedTest`. |

## Checking the layout without the servers

`.\Start.ps1 -DryRun` builds the report with sample data, see [[Running reports]].
