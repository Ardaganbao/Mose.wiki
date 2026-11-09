# Updates and versions

Every run of `Start.ps1` checks GitHub and downloads only the files that changed, then runs. The version shown in the welcome text is the commit the folder was last updated to.

| Command | Does |
|---|---|
| `.\Start.ps1` | Update to the latest `main`, then run the report |
| `.\Start.ps1 -UpdateOnly` | Update only |
| `.\Start.ps1 -SkipUpdate` | Run without checking GitHub |
| `.\Start.ps1 -Version v1.0.0-rc.2` | Update to a tag, branch or commit instead of the latest |
| `.\Start.ps1 -SaveToken` | Replace the saved GitHub token |
| `.\Start.ps1 -Audit` | Update, then run the [[IT audit]] |

The audit scripts are only downloaded where audits are run: by the first `-Audit`, then kept up to date by every run.

`-Version` is another name for `-Branch`. It applies to that run only: the next run without it goes back to the latest `main`. Combine it with `-SkipUpdate` on later runs to stay on that version.

## Releases

Release candidates are git tags, e.g. `v1.0.0-rc.2`, listed under **Tags** on GitHub.

## Local changes are replaced

`Start.ps1` makes the folder identical to GitHub: a script edited on the computer is replaced by the GitHub version on the next run. To try a change before it is pushed, run with `-SkipUpdate`.

Except in a git clone of the repository (a folder with `.git`, such as a developer's): there `Start.ps1` only downloads the files that are missing, e.g. a module just added to the configuration, and git updates the others (`git pull`, or Sync in VS Code), so commits and changes not yet pushed stay.

Going back to an older version replaces the files that changed, but does not delete files that only newer versions have.

## When GitHub cannot be reached

The local scripts run and a warning is shown. On the first run in a folder there are no local scripts yet, so it stops instead.

## Private repository

If the repository is made private, GitHub needs a fine-grained token with **Repository access: only `Mose`** and **Contents: Read-only**. A first run asks for it, or:

```powershell
.\Start.ps1 -GitHubToken <token> -Gui
```

It is saved to `github-token.xml`, encrypted for this Windows user on this computer.
