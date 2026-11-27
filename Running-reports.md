# Running reports

```powershell
cd $HOME\Mose
.\Start.ps1              # update, then run the report
.\Start.ps1 -DryRun      # update, then preview the report with sample data
.\Start.ps1 -SkipUpdate  # run without checking GitHub
.\Start.ps1 -Gui         # open the Script Manager
```

The report asks for the vault password, collects every configured server in the order of the [[Report layout]], and writes `<Client>_Report_<yyyy-MM-dd>.md` next to the scripts. It opens in Notepad.

A server that cannot be reached does not stop the report: its section says `Collection failed: <reason>` and the next servers are collected.

Reports contain client data: they stay on the computer that made them and are never committed (`*_Report_*.md` is in `.gitignore`).

## Dry run

A dry run writes `<Client>_Report_<yyyy-MM-dd>_sample.md` with sample data, in a few seconds: no server, API or saved login is used. Use it to check the sections, titles, text and heading levels.

- `.\Start.ps1 -DryRun`
- **Sample report (dry run)** in the Script Manager
- `P` in the layout menu, which also previews a layout not saved yet

The sample data has the headings, tables and graphs of each module, so the preview nests the same way as the real report. With no server configured, it shows one sample server per module.

## Script Manager

`.\Start.ps1 -Gui` or `.\Manager.ps1` opens a window to:

- run the report, or turn it off on this computer,
- configure the client,
- build a sample report,
- run the [[IT audit]] of a client,
- check for updates.

The report and the configuration open in their own window to ask for the vault password, and the audit to ask for the client and its logins; their output also appears at the bottom of the Script Manager.

## Graphs

Some modules add graphs as ``` blocks with a name, e.g.:

````
```Volbarstacked
| Disk % | datastore1 |
|--------|------------|
| Free   |  34        |
```
````

| Block | Module | Shows |
|---|---|---|
| `Volbarstacked` | VMware, Hyper-V | Free space of each datastore or volume, and of the VM disks |
| `NasVolume` | Synology NAS | Free and used space of each volume |
| `CommVaultJob` | Commvault | Jobs per status and day |

They are drawn by the tool that displays the report; a plain Markdown viewer shows the table inside.

A section's text can also hold a Red/Orange/Green follow-up table — see [[Action tracker]].
