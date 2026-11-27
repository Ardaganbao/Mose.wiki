# Report layout

The report title is `#`. By default the report has these `##` sections, each server in `###` titled `<Module> <server>`:

| Section | Servers |
|---|---|
| Hardware | iLO, iDRAC, BMC |
| Operating systems | Windows system, Linux system |
| Virtualization and storage | VMware vCenter, Hyper-V, StorMagic |
| Backup | Synology NAS, Veeam, Commvault |
| Databases | SQL Server maintenance plans |

A section with no server and no text is left out.

## Changing it

`L` in the [[client configuration|Configuring a client]] opens the layout menu. It shows the heading level of each line:

```
Report layout for Acme
      # Acme report 2026-11-02
   1. ##  Hardware  (text: Servers checked on {Date}.)
   2.   ### HPE iLO 10.0.0.1
   3.   ### Primary server 10.0.0.2  (HPE iLO 10.0.0.2)
   4. ##  Virtualization and storage
   5.   ### VMware vCenter vc (Paris)
```

| Key | What it does |
|---|---|
| `N` | New section, or a subsection inside a section, with the servers you put in it (`2,3,4` or `2-4`). |
| `A` | Attach servers or subsections to a section. |
| `M` | Move a section or a server before another one, or to the end. |
| `T` | Change the title of a server or a section. Shows the current and default titles; Enter keeps it, `-` goes back to the default. |
| `W` | Write the text of a section, shown under its title before its servers. Type it (a line with only `.` ends it) or edit it in Notepad. A section with text is shown even without servers, e.g. a Summary or an [[Action tracker]]. |
| `H` | Hide or show a server. |
| `X` | Remove a section; its servers stay, in its place. |
| `R` | Report title. |
| `P` | Preview the report with sample data, before saving. |
| `J` | Edit the layout as JSON in Notepad. |
| `D` | Back to the default layout. |
| `B` | Back to the client menu, then `S` to save. |

Placeholders in titles and text: `{Client}`, `{Date}`, and for a server `{Label}` (module name), `{Server}`, `{Site}`.

A server added later goes into its default section with the default layout, or at the end of the report once the layout is changed.

## Heading levels

Each module's own headings are moved one level below its server, however deep the server is in subsections, and a heading that only repeated the server title is removed. Markdown stops at `######`, so a deeper heading becomes a bold line.

## The JSON

`J` shows the layout as JSON, for what the menu does not do (wildcards, several modules per entry):

```json
{
    "Title": "{Client} monthly report {Date}",
    "Sections": [
        { "Title": "Summary", "Text": "All backups completed.", "Sections": [] },
        { "Title": "Backup", "Sections": [
            { "Module": "Veeam" },
            { "Module": "Commvault*", "Title": "{Label}" }
        ] },
        { "Title": "Hardware", "Sections": [
            { "Module": "iLO", "Server": "192.0.2.10", "Hide": true },
            { "Module": ["iLO", "iDRAC", "BMC"], "Title": "Server {Server}" }
        ] }
    ],
    "Unlisted": "End"
}
```

- An entry with `Module` adds one server heading per configured server of that module: a name, a wildcard like `Commvault*`, or a list. `Server` keeps only the matching servers (wildcards allowed).
- A server goes under the first entry that matches it. `"Hide": true` leaves it out.
- An entry with `Title` and `Sections` is a section; `Text` adds Markdown under its heading. Sections can be nested.
- `Unlisted`: servers no entry matches go at the end (`End`, the default) or are left out (`Hide`).
