# Installation

Install MOSE once on each computer that runs a client's reports, as the Windows user that will run them: the client's logins are saved in that user's vault.

## Requirements

- Windows PowerShell 5.1 (included in Windows 10, 11 and Windows Server).
- Access to GitHub (`github.com`, `api.github.com`, `raw.githubusercontent.com`).
- Network access to the client's servers (see [[Modules]] for the ports).
- If scripts are blocked: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.

The PowerShell modules MOSE needs (SecretManagement, SecretStore, and VMware PowerCLI for vCenter) are installed for the current user on first use.

## Install

```powershell
irm https://raw.githubusercontent.com/Ardaganbao/Mose/main/Start.ps1 | iex
```

This installs to `$HOME\Mose`, downloads the scripts and opens the Script Manager.

To install to another folder:

```powershell
& ([scriptblock]::Create((irm https://raw.githubusercontent.com/Ardaganbao/Mose/main/Start.ps1))) -InstallPath C:\script
```

To install a specific version, e.g. a release candidate:

```powershell
& ([scriptblock]::Create((irm https://raw.githubusercontent.com/Ardaganbao/Mose/v1.0.0-rc.2/Start.ps1))) -Version v1.0.0-rc.2
```

You can also copy `Start.ps1` alone into any folder and run it: the first run there downloads every file.

## The vault

The first configuration creates the SecretStore vault `SecretStore1` and asks for its password. Every report and configuration asks for it again. Keep it with the client's documentation: without it, the saved logins cannot be read and the client must be configured again.

## Next

[[Configuring a client]]
