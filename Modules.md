# Modules

Each module is a script that checks one kind of server and returns Markdown. A computer only downloads the modules its client uses.

| Module | Script | Connects to | Reports |
|---|---|---|---|
| HPE iLO | `iloreport.ps1` | iLO Redfish API, HTTPS 443 | Health, system and firmware, subsystems, storage controllers, disks, volumes |
| Dell iDRAC | `IDRAC.ps1` | iDRAC Redfish API, HTTPS 443 | Health, system, temperatures, fans, power supplies, processors, memory, storage |
| Lenovo BMC | `BMCreport.ps1` | XClarity Controller Redfish API, HTTPS 443 | Health, system and firmware, subsystems |
| Synology NAS | `nas2.ps1` | DSM web API, HTTPS 5001 | Disks and SMART status, DSM version, volumes |
| StorMagic SvSAN | `stormagicHealth.ps1` | SvSAN web interface, HTTPS 443 | Licence, system, targets and their state |
| VMware vCenter | `vmwarereport.ps1` | vCenter with VMware PowerCLI | ESXi hosts, datastores, VMs, VM disks, snapshots |
| Microsoft Hyper-V | `hypervreport.ps1` | PowerShell remoting (WinRM 5985) | Hosts, volumes or Cluster Shared Volumes, VMs, virtual disks, checkpoints, Replica |
| Veeam | `VeeamReport.ps1` | Veeam PowerShell, locally or over remoting | Licence, backup jobs, backup copy jobs, SureBackup |
| Commvault Cloud / on-premises | `CommvaultCloud report.ps1` | Commvault REST API | Licences, protected items and SLA, job history |
| Windows system | `windowsreport.ps1` | PowerShell remoting (WinRM 5985) | OS and build, update status (last KB, pending updates, reboot), disks, antivirus and firewall, last logons and local admins, installed software |
| Linux system | `linuxreport.ps1` | SSH (TCP 22), Posh-SSH module | Distribution and kernel, update status (pending, last update, reboot), disks, firewall and security services, last logins and sudoers, installed packages |

## Notes per module

**iLO, iDRAC, BMC**: the account only reads the system and health information, so prefer one without configuration rights. Self-signed certificates are accepted.

**Synology NAS**: by default the certificate must be trusted. For a self-signed one, give its SHA-1 thumbprint in the configuration rather than accepting any certificate.

**VMware vCenter**: VMware PowerCLI is installed for the current user if missing. The account only reads the inventory and performance data.

**Microsoft Hyper-V**: give a host, or a failover cluster name to report every node; each node is reached directly, so the login never needs a second hop. On the hosts, PowerShell remoting must be enabled (`Enable-PSRemoting`), and an IP address or a host outside the domain must be in this computer's TrustedHosts. The account must be an administrator of the hosts. Hyper-V cannot see the free space inside a VM, so the VM disks show how full each virtual disk file is; only dynamic disks are in the graph. Checkpoints older than 7 days are flagged.

**Veeam**: runs where the Veeam PowerShell module is; when it is missing locally, the report runs on the backup server over PowerShell remoting.

**Commvault Cloud**: register the weekly token renewal, see [[Configuring a client]].

**Windows system**: the operating-system report of a Windows computer, read from inside Windows over PowerShell remoting, like Hyper-V. It runs as the account running the report unless another Windows account is given; an IP address (or a host outside the domain) needs a login and the address in this computer's TrustedHosts. On the target, PowerShell remoting must be enabled (`Enable-PSRemoting`). It only reads: no administrator rights beyond what the queries use, though the pending-update list and local-administrators list are fuller for an administrator. The login is kept in this computer's vault.

**Linux system**: the operating-system report of a Linux host over SSH. It always needs an SSH login — a user name and password, or a user name and a private key file (the key path is asked in the configuration). The `Posh-SSH` module is installed for the current user if missing. It runs read-only commands; a few details (the firewall state, the full package list) need root or passwordless `sudo` and otherwise show "n/a". The login (and the key path, if any) is kept in this computer's vault.

## Heading titles

In the report each module is under its server heading, `<Module> <server>` by default (`<Module> <server> (<site>)` for vCenter and Hyper-V). The title can be changed in the [[Report layout]].
