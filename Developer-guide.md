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
| `updater.config.json` | `Files` every computer updates, `Modules` updated only where used, `Scripts` run by `Start.ps1`. |
| `Renew-CommvaultToken.ps1` | Weekly Commvault Cloud token renewal. |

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
