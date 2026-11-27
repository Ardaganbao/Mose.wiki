# MOSE

MOSE builds the monthly infrastructure report of a client: the health of its servers, virtualization, storage and backups, in one Markdown file.

It also audits a client from nothing, for example a new client: its network, Active Directory, servers and computers, Microsoft 365 and domains, with what to fix first and a first network diagram ([[IT audit]]).

The same scripts serve every client. Each computer that runs reports is configured once for its client, and everything about that client (name, servers, logins, API tokens, report layout) stays in the Windows user's SecretStore vault on that computer, never in this repository.

## Start here

| I want to... | Page |
|---|---|
| Install MOSE on a computer | [[Installation]] |
| Enter the client, its servers and logins | [[Configuring a client]] |
| Change the sections and titles of the report | [[Report layout]] |
| Add a Red/Orange/Green action tracker to a report | [[Action tracker]] |
| Run the report, or a quick sample of it | [[Running reports]] |
| Know what each module checks and needs | [[Modules]] |
| Audit a new client from nothing | [[IT audit]] |
| Update, or go to a specific version | [[Updates and versions]] |
| Fix a problem | [[Troubleshooting]] |
| Change the scripts or add a module | [[Developer guide]] |

## In short

```powershell
irm https://raw.githubusercontent.com/Ardaganbao/Mose/main/Start.ps1 | iex   # install
cd $HOME\Mose
.\Start.ps1 -Configure   # enter the client
.\Start.ps1 -DryRun      # preview the report with sample data
.\Start.ps1              # update, then build the real report
.\Start.ps1 -Audit       # update, then audit a client from nothing
```

The report is written next to the scripts as `<Client>_Report_<yyyy-MM-dd>.md`, the audit as `<Client>_Audit_<yyyy-MM-dd>.md`.
