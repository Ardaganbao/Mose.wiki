# IT audit

The IT audit documents a client from nothing, for example a new client: its network and devices, Active Directory, the Windows servers and computers, Microsoft 365 and Internet domains, with what to fix first and a first network diagram. It is independent of the monthly report: no configuration, no vault, nothing to enter beforehand.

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
.\Start.ps1 -Audit                                   # update, then audit in a window (the default): the client and logins are entered there
.\Start.ps1 -Audit -Console                          # the same in the terminal instead of the window
.\Audit.ps1 -Client Contoso -Domain contoso.be       # the same without updating (Audit.ps1 is the terminal version; -Gui for the window)
.\Audit.ps1 -Client Contoso -Subnet 192.0.2.0/24 -ADServer 192.0.2.10 -Skip Microsoft365
.\Audit.ps1 -Client Contoso -AddSubnet 10.0.20.0/24, 10.0.30.0/24 -Skip SpeedTest
.\Start.ps1 -Audit -AddSubnet 10.0.20.0/24 -Skip SpeedTest   # the audit's options also work after -Audit
```

`.\Start.ps1 -Audit` opens the audit window; add `-Console` to run it in the terminal. The speed test runs unless `-Skip SpeedTest`: there is no option to turn it on.

Or click **IT audit** in the Script Manager, which opens the audit window. The first `-Audit` downloads the audit scripts; later runs of `Start.ps1` keep them up to date.

### In a window (the default)

```powershell
.\Start.ps1 -Audit
```

Like the Keeper window: every answer is entered first (client and folder, the parts to run, the networks and whether to scan the other networks seen, the SNMP community, the domain controller, a domain account and an administrator account, the Microsoft 365 tenant, the public domains, and on the **Devices** tab the logins to read iLO/iDRAC/NAS/ESXi... in depth), then **Run the audit**. The audit runs in the background and asks nothing more: its messages go to the window's log, its progress to the status line, **Stop** stops it, and once it is done **Open the audit**, **Open the diagram** and **Open the folder**. Options given with `-Audit` (e.g. `-Client Contoso -AddSubnet 10.0.20.0/24`) fill the window in. Nothing typed there is saved. Microsoft 365's sign-in window opens during the audit, perhaps behind the audit window; when the Graph module is missing, the window offers to install it first.

### Reading devices in depth

After the network scan, a device a MOSE report module knows (iLO, iDRAC, Lenovo BMC/XClarity, Synology NAS, VMware ESXi/vCenter, Veeam) is read in depth with that module, and its report section is added to the audit. In the terminal the audit asks for a login per such device found; in the window the **Devices** tab enters the logins before the run: one row per login, a module, an optional address (empty: every device of that type the scan finds; an address: one device, or a server given by hand), a user and a password. A mix is fine (one iLO login, one NAS login...). Hyper-V, SQL Server and a vCenter by name are added there with an address, since the scan does not surface them. Each module runs in a PowerShell of its own, so a missing component (PowerCLI, the Veeam module) or a crash loses only that device. `-Skip Devices` leaves it out. The logins stay in memory only, never written.

### The on-site checklist

The window's third tab, **On-site checklist**, shows the "To complete on site" list of an audit: the one just run, another one of the folder, or one found with **Browse...** (to come back to it on site, another day). Tick each item **Done** or **Skip** (not for this client), and write a **Note**. Each change is saved in the audit at once: a done item becomes `- [x]`, a skipped one is struck through with `(skipped)`, and its note goes on a line under it, so the audit you hand over says what was done. **Hide what is done or skipped** only hides them in the window; the counts say how many are done, skipped and left.

Close the audit in Notepad before ticking in the window: saving it in Notepad afterwards would write back the old list.

The audit asks only what it cannot find itself, in this order:

1. The client name: the title and file name of the audit.
2. The SNMP community of the client's switches, UPS and printers, from the password manager (typed hidden; Enter to try only `public`).
3. After the network scan, the other networks it saw (a server, camera or guest VLAN behind the firewall): their numbers in the list, `A` for all, other networks such as `10.0.40.0/24` or `10.0.50.10-50`, or Enter for none.
4. A domain account, when this computer is not in the client's domain: it offers the domain controllers the network scan found.
5. An administrator account to read the Windows servers and computers found: `DOMAIN\admin`, Enter for the Windows user running the audit (when this computer is in the domain), or `-` to skip.
6. For each device found that a module can read in depth (iLO, iDRAC, Lenovo BMC, Synology NAS, ESXi, vCenter, Veeam): a login (`DOMAIN\user` or `user`), or Enter to skip it.
7. Whether to sign in to Microsoft 365 now, with an administrator account of the client (Global Reader is enough), then its tenant: one of its domains, needed with a partner (CSP) account (Enter for the tenant of the account you sign in with).
8. Other public domains of the client: those of Active Directory and Microsoft 365 are already added.

## What it writes

| File | Holds |
|---|---|
| `<Client>_Audit_<yyyy-MM-dd>.md` | The findings first, from High (fix now) to Medium (plan it), Low (worth doing) and Info, each with a recommendation. Then what each part found. Then a checklist of what is left to complete on site: each item says what the audit already read, and where. Then what ran and what was skipped. |
| `<Client>_Audit_<yyyy-MM-dd>.json` | Everything read, for the client's documentation or to compare with the next audit. |
| `<Client>_Audit_<yyyy-MM-dd>.drawio` | A first network diagram, to complete on site in draw.io (diagrams.net, or the Draw.io Integration of VS Code): the Internet, the routers before it, the firewall, then each network scanned with its devices (computers and phones counted), and the links the switches told. |

They are written next to the scripts (or in `-OutputPath`), and the audit opens in Notepad (unless `-NoOpen`). They describe the client's network: git ignores them, keep them with the client's documentation. The audit never reads or writes a password: logins go to the password manager.

## What it reads

| Part | Script | Needs | Reads |
|---|---|---|---|
| Network | `AuditNetwork.ps1` | Nothing (an SNMP community makes devices tell more) | This computer's IP settings, DHCP and DNS servers, Wi-Fi (connected and in range). The Internet line: public address and provider (and whether its name says fixed or dynamic), the routers on the way to the Internet (a provider's router in front of the firewall, CGNAT), a speed test. Then every address of its networks (or of `-Subnet`), of `-AddSubnet` and of the networks picked after the scan: ping, ARP, 42 common TCP ports, DNS and NetBIOS names, MAC vendor, UPnP and WS-Discovery, SNMP, the title and certificate of web pages. From those, the type of each device (firewall, switch, access point, NAS, printer, UPS, camera, IP phone, iLO/iDRAC, hypervisor, Windows computer...) and the address of its management page; from SNMP and UPnP the models, serial numbers and firmware, a UPS's battery and replacement date, a printer's page count, a switch's VLANs and neighbours (LLDP, CDP), a router's own networks. |
| Active Directory | `AuditAD.ps1` | Any domain account | The domain and its controllers, functional level, password policy, privileged groups (with nested members), users (last logon, password age, risky flags), computers and the end of support of their Windows, LAPS, group policies, Recycle Bin, Entra Connect. |
| Device details | `AuditDevices.ps1` | A login per device | After the scan, reads each device a MOSE report module knows (iLO, iDRAC, Lenovo BMC/XClarity, Synology NAS, VMware ESXi/vCenter, Veeam; Hyper-V and SQL by hand) in depth with that module, in a PowerShell of its own, and adds its report section. See [Reading devices in depth](#reading-devices-in-depth). |
| Servers and computers | `AuditInventory.ps1` | An administrator account of the computers | The Windows computers Active Directory used in the last 90 days, and those of the scan it doesn't know: model and serial number, processor, memory, disks (and their health) and free space, Windows and its support, its licence (type, activation, last 5 characters of the key), server roles, last update installed and last restart, user logged on, other members of the Administrators group, antivirus (and Defender's signatures), BitLocker, and the remote access, RMM, backup, database and UPS software in the services. For servers also the software installed (not Microsoft's: the business applications are among it), the SQL Server instances and their end of support, and a UPS on USB. |
| Microsoft 365 | `AuditM365.ps1` | An administrator signs in, or a partner (CSP) account through GDAP | The tenant and its domains, licences (bought, assigned, free), users with their licences, MFA methods, last sign-in and roles, security defaults, Conditional Access, devices in Entra ID. |
| Domains and e-mail | `AuditDomain.ps1` | Nothing | The registrar (RDAP, or WHOIS for `.be` and `.eu`), name servers, mail provider, SPF, DKIM, DMARC, the Microsoft 365 tenant and how its users sign in, and the website's certificate, HTTPS redirect, hosting and WordPress version. |

Each part also runs alone and shows its Markdown and findings, e.g. `.\AuditDomain.ps1 -Domain contoso.be` or `.\AuditInventory.ps1 -Computer SRV01, SRV02`.

| Option | Does |
|---|---|
| `-Skip Network,Microsoft365` | Leaves parts out: `Network`, `SpeedTest` (only the speed test), `ActiveDirectory`, `Inventory` (the servers and computers), `Devices` (reading iLO/iDRAC/NAS... in depth), `Microsoft365`, `Domains`. |
| `-Subnet 192.0.2.0/24,192.0.2.10-50` | Scans these networks, ranges or addresses instead of this computer's. |
| `-AddSubnet 10.0.20.0/24` | Scans these networks as well; the question after the scan is then not asked. |
| `-SnmpCommunity <community>` | Tries this SNMP community after `public`, instead of asking for it. |
| `-ADServer`, `-ADCredential` | Reads Active Directory from this domain controller, with this account. |
| `-AdminCredential` | Reads the servers and computers with this administrator account, instead of asking for it. |
| `-Tenant contoso.be` | Signs in to this Microsoft 365 tenant (one of its domains, or its ID) instead of asking for it; needed with a partner (CSP) account. |
| `-NonInteractive` | Asks nothing: skips Microsoft 365, whose sign-in needs someone, and reads the computers as the Windows user running the audit. |
| `-ScanOtherNetworks` | After the scan, scans the other networks seen (those of at most 1024 addresses) instead of asking which ones. |
| `-Microsoft365` | Signs in to Microsoft 365 without asking first, also with `-NonInteractive`. |
| `-Gui` | Opens the audit window (the default with `-Audit`), filled in with the other options given. |
| `-Console` | Runs the audit in the terminal instead of the window (`.\Start.ps1 -Audit -Console`). |

## Before you run it

- **Agree on the network scan with the client.** It tries every address and 42 ports of each device: a firewall or intrusion detection may report it. A network of more than 1024 addresses is reduced to the /24 of this computer and of its gateway, unless `-Subnet` or `-AddSubnet` names it; at most a /16 at a time.
- **Other networks**: behind a router there is no ARP, so a device is found by ping or a common port, and shows no MAC vendor (SNMP and UPnP tell its maker instead). The networks offered after the scan come from this computer's routes, its DNS and DHCP servers elsewhere, a router's own networks over SNMP, and the routers on the way to the Internet.
- **SNMP community**: tried after `public`, kept in memory only and never written. The audit says only whether a device answered `public`, which is a finding.
- **Speed test**: LibreSpeed's open-source `librespeed-cli`, downloaded once into `audit-cache` and checked against its SHA-256 before each run (a changed copy is deleted, not run). It uses the Internet line for about 30 seconds and shares no result. It measures from this computer: over Wi-Fi or a 100 Mbit/s port it measures that link. `-Skip SpeedTest` leaves it out.
- **Servers and computers**: only those that are on are read; the others are listed as not read, with why. WinRM is used where it answers; TrustedHosts is not changed, so a computer given by its address, or read from a computer outside the domain, is read over DCOM (RPC through its firewall). Nothing is changed on them.
- **Microsoft 365**: the audit uses the module `Microsoft.Graph.Authentication` and offers to install it. The first time in a tenant, a Global Administrator of the client signs in and consents to the read permissions of Microsoft Graph Command Line Tools (**Consent on behalf of your organization**). The audit shows the tenant it signed in to.
- **With a partner (CSP) account**: give the client's tenant (the question, `-Tenant`, or **Tenant** in the window), or the audit reads the partner's own tenant. The GDAP relationship with the client must give Global Reader to a security group of the account. And the client must have consented once, as above: until then, Entra ID refuses the partner account (`AADSTS90099`, the app "has not been authorized in the tenant"), and a partner account cannot consent itself. A Global Administrator of the client can do it on site in the audit's sign-in window, or anywhere with `.\AuditM365.ps1 -Tenant <its domain>`; after that, the partner account works for every later audit.
- **When the sign-in is not completed**: in Windows PowerShell, Microsoft's Graph module ends the whole PowerShell when its sign-in page is closed or not completed within about 2 minutes. The audit runs Microsoft 365 in a PowerShell of its own, whose lines show in the audit's console or window log: then only Microsoft 365 is lost, and the audit says why. The sign-in stays in the audit's PowerShell process and ends with it, so the next client's audit cannot use it. Without Entra ID P1, the last sign-in and Conditional Access cannot be read, and the MFA methods are read user by user (the first 300 enabled users).
- **Wi-Fi in range**: Windows 11 hides it from the audit unless location services are allowed for desktop apps (Settings > Privacy & security > Location).
- **DNS** is asked of 1.1.1.1 for the public answers, or of this computer's DNS when port 53 is blocked.
- The MAC vendors (Wireshark's list), Microsoft's licence names and the speed test are downloaded once into `audit-cache` next to the scripts.

See also [[Troubleshooting]] and, to add a check or test the audit, the [[Developer guide]].
