# Developer guide

## Rules

- **No client data in the repository**: no client name, IP address, host name, user name, password or token. Examples use the documentation addresses `192.0.2.x`.
- **No secrets**: a pre-commit hook blocks commits that look like they contain one. Enable it once per clone:

  ```powershell
  git config core.hooksPath .githooks
  ```

- **Keep files byte-identical**: `.gitattributes` (`* -text`) keeps line endings as they are, so the updater's hash check matches GitHub. Keep each file's line endings (most modules use CRLF).
- **Flat folder**: `Report.ps1` finds the modules next to it.
- Everything pushed to `main` reaches every computer on its next run.

## Files

| File | Role |
|---|---|
| `Start.ps1` | Entry point: updates from GitHub, then runs the report, the configuration or the Script Manager. |
| `Configure.ps1` | Client menu and report layout menu. |
| `Report.ps1` | Runs the modules in the layout order, normalizes their Markdown, writes the report; `-DryRun` uses sample data. |
| `helper.ps1` | Vault, client configuration, list of modules (`$MoseModules`), default layout, layout and title functions. |
| `Manager.ps1` | Script Manager window. |
| `updater.config.json` | `Files` every computer updates, `Modules` updated only where used, `Audit` updated only where audits are run, `Scripts` run by `Start.ps1`. |
| `Renew-CommvaultToken.ps1` | Weekly Commvault Cloud token renewal. |
| `Audit.ps1` | The [[IT audit]]: asks its questions, runs its parts, sorts their findings, writes the audit, its JSON and the checklist of what is left. |
| `AuditNetwork.ps1`, `AuditAD.ps1`, `AuditInventory.ps1`, `AuditM365.ps1`, `AuditDomain.ps1` | The parts of the audit. `AuditNetwork.ps1` also holds its SNMP client, UPnP and WS-Discovery, and the diagram writer. |
| `AuditDevices.ps1` | Reads a discovered device in depth with its MOSE report module: the type-to-module map, the parameters built from one login, and the runner that runs the module in a PowerShell of its own. `Audit.ps1` and `AuditWindow.ps1` dot-source it. |
| `AuditWindow.ps1` | The audit window (`Audit.ps1 -Gui`, the default with `-Audit`): its answers become the options of `Audit.ps1`, which runs in a runspace of the window with `-NonInteractive`; the window shows its Information, Warning, Error and Progress streams. Its **Devices** tab enters the logins to read devices in depth. |
| `AuditCommon.ps1` | Helpers of the parts: findings, tables, web page reader, download cache, checked tool download, TCP port test, end of Windows support. |
| `tests\Test-Audit.ps1`, `tests\FakeSnmpAgent.ps1`, `tests\Test-AuditDevices.ps1` | The tests of the audit and of the device-reading engine (see below). Not copied to the client computers. |

## Audit parts

A part of the [[IT audit]] is a script that dot-sources `AuditCommon.ps1` and writes:

- Markdown strings for its section, with `###` headings (`Audit.ps1` adds the `##` title of the part);
- findings: `New-AuditFinding -Severity High|Medium|Low|Info -Area <part> -Finding <what is wrong> -Recommendation <what to do>`;
- its data: `New-AuditData -Name <part> -Value <object>`, saved in the JSON.

To add a check, add a finding where the part has the data. A part that uses a module able to end PowerShell, as the Graph module does when its sign-in times out, runs with `Invoke-AuditPart -OwnProcess` in a PowerShell of its own: its lines are shown as they come, and its output comes back serialized; it must not ask questions there. To add a part, call it from `Audit.ps1` (`Invoke-AuditPart`) and add it to `Audit` in `updater.config.json`. A part must never read or write a password.

When Windows support ends is in `Get-WindowsSupportEnd` (`AuditCommon.ps1`): add each new Windows 11 version to `$windowsSupportEnds` when Microsoft publishes its dates. SQL Server's are in `$sqlVersions` (`AuditInventory.ps1`).

The speed test is a pinned version of `librespeed-cli`: to move to a new one, change the version and both SHA-256 in `$speedTest` (`AuditNetwork.ps1`); the zip's is in the release's `checksums.txt`, the program's is that of `librespeed-cli.exe` in the zip.

To read a new kind of device in depth, add it to `$auditDeviceModules` in `AuditDevices.ps1` (its module script, the device types `Get-DeviceType` gives it, whether it is found by the scan or only given by hand) and, if the module's parameters differ, to `ConvertTo-AuditModuleParameters`. The audit runs each device module in a PowerShell of its own (`Invoke-AuditDeviceModule`), with the login passed as a CLIXML file encrypted for this Windows user; a module that needs a component not present only fails that device.

Windows PowerShell 5.1 reads the scripts: keep them ASCII, and don't write `Key = if (...) { }` in a multi-line hashtable (5.1 cannot parse it when another key follows): write `Key = $(if (...) { })`, or set a variable first when the value can be an empty list, which `$(...)` turns into `$null`. Windows PowerShell also gives a JSON list from `ConvertFrom-Json` as one object: `| ForEach-Object { $_ }` takes its items out.

## Test the audit

After a change, run from the repository:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\tests\Test-Audit.ps1              # about 4 minutes
powershell -NoProfile -ExecutionPolicy Bypass -File .\tests\Test-Audit.ps1 -RunSpeedTest  # and the speed test
powershell -NoProfile -ExecutionPolicy Bypass -File .\tests\Test-AuditDevices.ps1          # the device-reading engine (seconds)
```

`tests\Test-AuditDevices.ps1` checks `AuditDevices.ps1` with stand-in modules: the type-to-module map, the devices chosen (scanned and manual) and the login picked for each, the parameters built per module, and the runner reading a device in a PowerShell of its own (the login arrives intact; a module that fails or ends its process loses only that device). No real device is contacted.

It scans no other device of the network. `tests\FakeSnmpAgent.ps1` is a fake SNMP device on 127.0.0.1 (an APC UPS with VLANs and an LLDP neighbour); a UPnP description and a WS-Discovery camera are faked on 127.0.0.1 too; the scans cover this computer's own address and 127.0.0.1, and the inventory reads this computer. It checks:

- the SNMP encoding against known bytes, what each part reads from the fakes, the device types, the other networks offered, the diagram and the speed test's checked download;
- why a computer was not read, from the errors of English, French, Dutch and German Windows;
- why the Microsoft 365 sign-in failed, from the AADSTS codes of Entra ID (`Format-SignInError` in `AuditM365.ps1`); then, in the PowerShell of its own where the audit runs that part, a sign-in refusing a partner account (the tenant asked, the refusal explained) and one ending that PowerShell (the audit still written, saying why). A stand-in of the Graph module (`$env:MOSE_TEST_SIGN_IN` picks how it fails), first in the module path of every PowerShell the tests start, keeps any test from signing in to a tenant: the tests stop if a PowerShell they start loads another one;
- that `Start.ps1` gives the audit its options, and refuses them without `-Audit`; that `-Audit` opens the window by default and `-Audit -Console` runs in the terminal;
- the update from GitHub into a new folder (`-Branch`, by default the branch of the repository; `-SkipGitHub` leaves it out): the files of every computer, then the audit scripts with `-Audit`;
- the **IT audit** button of the Script Manager, its window opened out of sight: the script it starts, in its own window;
- the audit window, opened out of sight and filled in by the test: what it refuses, the options it gives a stand-in `Audit.ps1` (the Devices tab's logins among them, as `DeviceLogin`), its log, status and buttons; its on-site checklist ticked, skipped, noted and hidden, what that writes in the audit (`Write-AuditChecklist`) and reads back (`Read-AuditChecklist`); then the real audit run from it (the network part, of this computer's address), with its 16 on-site items;
- the other networks seen, scanned without a question (`-ScanOtherNetworks`);
- the findings of made-up servers and computers (no antivirus, old updates and signatures, a full or failing disk, a laptop without BitLocker, Windows not activated, a user as local administrator, two remote access tools, no backup, old SQL Server), and of made-up routes to the Internet (double NAT, CGNAT, no answer);
- then the full audit, twice, in a PowerShell of its own, in strict mode as `Start.ps1` runs it, answering each of its questions: an unexpected question fails the test, and no Microsoft 365 sign-in is ever tried. The second run has a stand-in Active Directory whose computer the inventory is asked to read.

It ends with the checks passed and failed; `-Keep` keeps the audits it wrote. The tests that need a script changed (the made-up computers, the routes, the Script Manager) patch a copy of it, and stop if the script no longer has the text they replace: update the test with the script.

When you add a question to the audit, add its answer to the two runs in `Test-Audit.ps1`. What fakes cannot show (real switches and UPS, WinRM to servers, a tenant) is listed in `TESTING.md` of the repository, to check on a real client network.

## Add a module

1. Write the script: it takes the server and login as parameters and returns Markdown (a string).
2. Add it to `Modules` in `updater.config.json`.
3. Add it to `$MoseModules` in `helper.ps1` (label, script). Set `DropTitle = $true` if its Markdown starts with a heading that only names the module or server.
4. Add it to a section of `$MoseDefaultLayout` in `helper.ps1`.
5. In `Configure.ps1` (`Read-Target`), ask for anything it needs besides the server and login.
6. In `Report.ps1`, call it in `Invoke-Target` and add its sample Markdown in `Get-SampleMarkdown`, with the same headings and tables.
7. Check with `.\Report.ps1 -DryRun -NoOpen`.

## Markdown from a module

`Report.ps1` takes care of the levels and spacing, so a module can stay simple:

- Use headings in the order you mean them (`###`, then `####` below); the report moves them under the server heading and closes level gaps.
- Blank lines around headings, tables and ``` blocks are added when missing.
- A table's `|---|` row is given as many columns as its header.
- The content of ``` blocks (the graphs) is never changed.

Still, write each table's separator with the right number of columns: the module is also used on its own.
