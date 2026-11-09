# Configuring a client

```powershell
.\Start.ps1 -Configure
```

Or **Configure client** in the Script Manager (`.\Start.ps1 -Gui`). The first report on a computer with no client starts it by itself.

## The menu

```
Modules for Acme
   1. HPE iLO                      10.0.0.1, 10.0.0.2
   2. Dell iDRAC                   -
   ...
   7. Microsoft Hyper-V            hv-cluster
   ...
   L. Report layout (default): the report sections and the servers in each
   C. Client name: Acme
```

| Key | What it does |
|---|---|
| A number | Add servers of that module: how many, then for each its IP address or host name and its login. |
| `R` | Remove a server. Its saved login stays in the vault, so adding it again can reuse it. |
| `L` | [[Report layout]]: sections, titles, text. |
| `C` | Change the client name: the report title and file name. Asked only on the first run. |
| `S` | Save everything to the vault. |
| `Q` | Quit without saving. |

Servers of the same module can share one login ("Same user and password as ...?").

## What is asked per module

| Module | Asked |
|---|---|
| iLO, iDRAC, BMC | Address and login of the management card. |
| Synology NAS | Address and login; optionally a trusted certificate thumbprint, or accepting any certificate (insecure, trusted network only). |
| StorMagic | Address and login of the SvSAN web interface. |
| VMware vCenter | vCenter address and login, and a site name shown in the report. |
| Microsoft Hyper-V | Host or failover cluster name, an optional other Windows account for remoting, and a site name. |
| Veeam | Backup server (default `localhost`), and an optional other Windows account for remoting. |
| Commvault Cloud | Access and refresh tokens and the ring ID (e.g. `m108`). Tokens already in the vault are offered for reuse. |
| Commvault on-premises | Access token and Command Center URL. |

## Where it is saved

In the vault `SecretStore1` of the Windows user:

- `MOSE:Config`: the client name, the servers and the report layout.
- `MOSE:<module>:<server>`: one login per server.
- The Commvault token secrets.

`modules.local.json` lists the module scripts the client uses (file names only), so `Start.ps1` downloads only those without opening the vault.

## Several clients on one computer

A technician's laptop can keep several clients, each in a client vault of its own. Add `-MultiClientMode`:

```powershell
.\Start.ps1 -MultiClientMode              # pick a client vault, then its report
.\Start.ps1 -MultiClientMode -Configure   # pick a client vault, then its configuration
.\Start.ps1 -MultiClientMode -DryRun      # also with -DebugLog, -Only and -Choose
```

After the vault password, it lists the client vaults found, with their client, and `N` for a new empty one (named for example after the client: letters, digits, spaces, `.`, `_`, `-`). A new one is empty until its configuration is saved; its report starts with its configuration. The choice holds for that run only.

- `(default)` is the client vault of a computer with one client: `MOSE:Config` and `MOSE:<module>:<server>`, used without `-MultiClientMode` and by the Script Manager.
- A named one keeps `MOSE:<name>:Config` and `MOSE:<name>:<module>:<server>`. `P` in the menu lists only the logins and tokens of the client vault in use.
- All are in `SecretStore1` and share its password: SecretStore keeps one store per Windows user.
- The modules of every client vault are kept up to date, and the weekly Commvault renewal renews the tokens of all of them.

## Commvault Cloud tokens

Commvault Cloud deletes a token chain that is not renewed for 14 days. Register the weekly renewal once, from the install folder:

```powershell
.\Renew-CommvaultToken.ps1 -Register
```
