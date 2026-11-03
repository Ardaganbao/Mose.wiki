# IT audit

The IT audit documents a client from nothing, for example a new client: its network and devices, Active Directory, Microsoft 365 and Internet domains, with what to fix first. It is independent of the monthly report: no configuration, no vault, nothing to enter beforehand.

> The audit is on the `audit` branch until it is merged into `main`. To try it from there:
>
> ```powershell
> .\Start.ps1 -Version audit -UpdateOnly   # gets the Start.ps1 that knows -Audit
> .\Start.ps1 -Version audit -Audit        # downloads the audit scripts and runs the audit
> ```

## Run it

Plug a computer with MOSE into the client's network, then:

```powershell
cd $HOME\Mose
.\Start.ps1 -Audit                                   # update, then audit: asks for the client and the logins
.\Audit.ps1 -Client Contoso -Domain contoso.be       # the same without updating
.\Audit.ps1 -Client Contoso -Subnet 192.0.2.0/24 -ADServer 192.0.2.10 -Skip Microsoft365
```

Or click **IT audit** in the Script Manager. The first `-Audit` downloads the audit scripts; later runs of `Start.ps1` keep them up to date.

The audit asks only what it cannot find itself:

1. The client name: the title and file name of the audit.
2. A domain account, when this computer is not in the client's domain: it offers the domain controllers the network scan found.
3. Whether to sign in to Microsoft 365 now, with an administrator account of the client (Global Reader is enough).
4. Other public domains of the client: those of Active Directory and Microsoft 365 are already added.

## What it writes

| File | Holds |
|---|---|
| `<Client>_Audit_<yyyy-MM-dd>.md` | The findings first, from High (fix now) to Medium (plan it), Low (worth doing) and Info, each with a recommendation. Then what each part found. Then a checklist of what to complete on site: network diagram, Internet line, UPS, servers, backup, business applications, licences, remote access tools, contacts. Then what ran and what was skipped. |
| `<Client>_Audit_<yyyy-MM-dd>.json` | Everything read, for the client's documentation or to compare with the next audit. |

Both are written next to the scripts (or in `-OutputPath`) and opened in Notepad (unless `-NoOpen`). They describe the client's network: git ignores them, keep them with the client's documentation. The audit never reads or writes a password: logins go to the password manager.

## What it reads

| Part | Script | Needs | Reads |
|---|---|---|---|
| Network | `AuditNetwork.ps1` | Nothing | This computer's IP settings, DHCP and DNS servers, Wi-Fi (connected and in range), the public address and its provider. Then every address of its networks, or of `-Subnet`: ping, ARP, 37 common TCP ports, DNS and NetBIOS names, MAC vendor, SNMP with the community `public`, the title and certificate of web pages. From those, the type of each device: firewall, switch, access point, NAS, printer, UPS, iLO/iDRAC, hypervisor, Windows computer... and the address of its management page. |
| Active Directory | `AuditAD.ps1` | Any domain account | The domain and its controllers, functional level, password policy, privileged groups (with nested members), users (last logon, password age, risky flags), computers and the end of support of their Windows, LAPS, group policies, Recycle Bin, Entra Connect. |
| Microsoft 365 | `AuditM365.ps1` | An administrator signs in | The tenant and its domains, licences (bought, assigned, free), users with their licences, MFA methods, last sign-in and roles, security defaults, Conditional Access, devices in Entra ID. |
| Domains and e-mail | `AuditDomain.ps1` | Nothing | The registrar (RDAP, or WHOIS for `.be` and `.eu`), name servers, mail provider, SPF, DKIM, DMARC, the Microsoft 365 tenant and how its users sign in, and the website's certificate, HTTPS redirect, hosting and WordPress version. |

Each part also runs alone and shows its Markdown and findings, e.g. `.\AuditDomain.ps1 -Domain contoso.be`.

| Option | Does |
|---|---|
| `-Skip Network,Microsoft365` | Leaves parts out: `Network`, `ActiveDirectory`, `Microsoft365`, `Domains`. |
| `-Subnet 192.0.2.0/24,192.0.2.10-50` | Scans these networks, ranges or addresses instead of this computer's. |
| `-ADServer`, `-ADCredential` | Reads Active Directory from this domain controller, with this account. |
| `-Tenant contoso.be` | Signs in to this Microsoft 365 tenant. |
| `-NonInteractive` | Asks nothing, and skips Microsoft 365, whose sign-in needs someone. |

## Before you run it

- **Agree on the network scan with the client.** It tries every address and 37 ports of each device: a firewall or intrusion detection may report it. A network of more than 1024 addresses is reduced to the /24 of this computer and of its gateway, unless `-Subnet` names it.
- **Microsoft 365**: the audit uses the module `Microsoft.Graph.Authentication` and offers to install it. The first time in a tenant, a Global Administrator consents to the read permissions of Microsoft Graph Command Line Tools. The sign-in stays in the audit's PowerShell process and ends with it, so the next client's audit cannot use it. Without Entra ID P1, the last sign-in and Conditional Access cannot be read, and the MFA methods are read user by user (the first 300 enabled users).
- **Wi-Fi in range**: Windows 11 hides it from the audit unless location services are allowed for desktop apps (Settings > Privacy & security > Location).
- **DNS** is asked of 1.1.1.1 for the public answers, or of this computer's DNS when port 53 is blocked.
- The MAC vendors (Wireshark's list) and Microsoft's licence names are downloaded once into `audit-cache` next to the scripts.

See also [[Troubleshooting]] and, to add a check, the [[Developer guide]].
