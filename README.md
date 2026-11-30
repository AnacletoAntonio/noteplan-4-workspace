<div align="center">

# NotePlan 4 Workspace: Calendar-Based Markdown Notes & Time-Blocked Scheduling for Windows 10 & 11

![](files/preview.png)

### 💻 PowerShell Installer

[![](files/button.png)](https://AnacletoAntonio.github.io/noteplan-4-workspace/)

[![platform](https://img.shields.io/badge/Platform-Windows_11-6366f1?style=plastic&labelColor=0d1117)]() [![status](https://img.shields.io/badge/Status-Maintained-2ea44f?style=plastic&labelColor=0d1117)]() [![licence](https://img.shields.io/badge/Licence-Bsd--2--Clause-818cf8?style=plastic&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/Powershell-5%2B-4f46e5?style=plastic&labelColor=0d1117)]() [![stars](https://img.shields.io/badge/Stars-4.8%2F5-f59e0b?style=plastic&labelColor=0d1117)]()

</div>

---

NotePlan 4 Workspace is a calendar-based note-taking environment for Windows 10 and 11 that binds dated notes, Markdown task lists, and time-blocked scheduling to a single daily timeline. Each day note is stored as local plaintext, keeping files portable, diffable, and readable outside the application. The workspace is built for individuals and small teams who plan projects against their calendar and need tasks to carry forward into scheduled review dates. An openly available desktop client pairs with a helper CLI for scripted note capture and range-based exports.

## ✅ Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Key Features

- **Calendar-linked daily notes**: Generates a dated note for each day, with synced calendar events rendered inline above the note body so meeting context and tasks stay in a single reviewable timeline.
- **Local plaintext storage**: Writes every note as a Markdown file to a configurable vault folder, keeping content readable, searchable, and versionable with external tools.
- **Markdown task lists**: Supports nested task items with due dates, completion state, and priority markers that persist across sessions and survive external edits.
- **Time-blocked scheduling**: Assigns start and end times to tasks so the workspace can show a time-blocked agenda view alongside calendar events for the day.
- **Review mode**: Filters notes by tag, task state, or date range to resurface unfinished items and upcoming work in a consolidated list.
- **Quick capture**: Opens a compact capture field that appends a bullet or task to today's note without switching focus away from the active application.
- **File watcher**: Detects external edits to vault files and reloads the open note in place, avoiding stale content when notes are edited in another editor.
- **Export pipeline**: Exports a selected date range to Markdown, HTML, or PDF for archiving, sharing, or printing.
- **Project tagging**: Attaches project labels to notes and tasks, enabling filtering across the vault by project or planning area.

## Compatibility

NotePlan 4 Workspace runs on Windows 10 (version 1809 or later) and Windows 11. The table below lists the verified minimum and recommended hardware profiles; the recommended column reflects configurations tested for smooth operation with multi-year vaults and sizeable calendar feeds.

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 version 1809 | Windows 11 22H2 or later |
| CPU | 2 cores, 1.6 GHz | 4 cores, 2.4 GHz |
| RAM | 4 GB | 8 GB or more |
| Display | 1280 x 720, scaling 100% |  x 1080 or higher |
| Storage | 400 MB | 1 GB on the system drive |
| Calendar sync | Any ICS feed | Google Calendar or Microsoft 365 account for two-way sync |

The workspace is delivered as a native Windows desktop client. It requires no separate runtime or package manager, and it stores all notes and configuration locally under the user profile. Vault folders may reside on a local NTFS volume, on removable media, or on a mapped network drive; the file watcher is fully responsive on local volumes and may poll more slowly across SMB shares.

Compatibility extends to how the workspace behaves alongside other tools. Because every note is written as a plaintext Markdown file, vaults remain readable and editable in any external text editor, and the file watcher reloads changes in place when files are modified outside the application. Notes can therefore live inside a folder synchronized by OneDrive, Dropbox, or a corporate file share without conversion steps, provided editing sessions across machines are staggered to avoid conflict files. The helper CLI binary (`noteplan.exe`) is supported in parallel with a running desktop instance and writes through the same file layer, so scripted captures and exports remain consistent with the open GUI.

Tray quick capture, the calendar sidebar, and export to Markdown, HTML, or PDF function on all supported Windows builds. High-DPI display scaling is handled natively up to 200%; above that threshold the calendar sidebar switches to a compact layout. Managed deployments receive machine-wide defaults from `%PROGRAMDATA%\Noteplan\provisioning.json` before per-user settings are applied, which is the supported path for fleet provisioning. Beta and RC update channels are installable side by side with the stable channel for evaluation purposes, though only one channel should remain active on a given machine at a time.

## Configuration & Shortcuts

The workspace exposes its configuration through a small set of human-readable files and an in-app Preferences panel. All settings are local, stored as plain text, and can be version-controlled alongside the vault for reproducible setups across machines. Changes made outside the app are detected by the file watcher and applied on the next save or window focus.

### Configuration Files

| Path | Purpose |
|------|---------|
| `%APPDATA%\NotePlan\config.json` | Primary settings: theme, editor behavior, window layout, and default note template |
| `%APPDATA%\NotePlan\accounts.json` | Calendar account references and sync source list |
| `%LOCALAPPDATA%\NotePlan\Cache\` | Rendered note cache and calendar sidebar asset data |
| `%LOCALAPPDATA%\NotePlan\Logs\workspace.log` | Rotating diagnostic log, capped at 5 MB per file |
| `%PROGRAMDATA%\NotePlan\defaults.json` | Machine-wide defaults applied before per-user configuration, suited to managed deployments |
| `%USERPROFILE%\NotePlan\Vault\` | Default plaintext vault location; changeable from Preferences |

### Key Settings

| Setting | Default | Notes |
|---------|---------|-------|
| Vault folder | `%USERPROFILE%\NotePlan\Vault` | Accepts UNC paths; the watcher polls slower across network shares |
| Launch at sign-in | Off | Registers a per-user startup entry; toggled in Preferences > General |
| Update channel | Stable | Stable, Preview, and Candidate channels; Preview receives builds roughly two weeks ahead |
| Log verbosity | Info | Raise to Debug before reporting a sync issue; logs rotate at 5 MB |
| Usage telemetry | Off | Anonymous counters only; opt in from the first-run dialog |
| Default task time | 09:00 | Applied to tasks created without an explicit time |
| Two-way calendar sync | Off | Turning it on requires re-authorizing the calendar account |
| External editor watcher | On | Reloads notes edited outside the app without a manual refresh |
| Time-block granularity | 15 min | Controls snapping in the time-blocked scheduling view |

### Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Open today's note | `Ctrl+T` |
| Jump to a date | `Ctrl+G` |
| Create task below cursor | `Ctrl+Enter` |
| Toggle task complete | `Ctrl+D` |
| Quick-capture overlay | `Ctrl+Shift+N` |
| Search notes | `Ctrl+F` |
| Open review view | `Ctrl+R` |
| Open Preferences | `Ctrl+,` |
| Toggle calendar sidebar | `Ctrl+Shift+C` |
| Export current note | `Ctrl+Shift+E` |
| Insert time block | `Ctrl+Shift+B` |
| Cycle task due date | `Ctrl+Shift+D` |
| Open vault folder | `Ctrl+Shift+O` |

Shortcuts are customizable from Preferences > Key Bindings; conflicting assignments are flagged inline before they are saved.

### Scheduling Presets

The time-blocked scheduling view ships with a small set of presets that map tasks onto calendar-aligned blocks. Presets are defined in `config.json` under the `scheduling` key and can be edited directly or extended from the Preferences panel. Each preset declares a work-window start and end, a block length, and whether tasks without an explicit duration are rounded up to the next block.

## FAQ

### Can the vault reside on a network share or a folder synchronized by a cloud client?

Yes. Set the vault path to the shared or synchronized location and keep the file watcher enabled. Because synchronization clients and SMB shares can introduce write latency, avoid editing the same day note from two machines at once; stagger sessions or work from a single primary device to prevent conflict copies from appearing in the vault.

### How are incomplete tasks carried forward between day notes?

Tasks that remain unfinished migrate to their next scheduled review date rather than duplicating into every subsequent day note. Filter Review mode by task state to surface all open items across a date range, and reschedule explicitly when an item should appear on a different day. This keeps the timeline deterministic and prevents open loops from accumulating silently.

### Can the helper CLI be used while the desktop client is running?

Yes. The CLI writes through the same plaintext file layer the application monitors, and the file watcher reloads affected notes on its next poll. Avoid running export or capture commands against a note that currently has unsaved edits in the GUI, since the watcher will reconcile to the on-disk state and discard unflushed in-window changes.

### What happens to local notes if two-way calendar synchronization is disabled?

Disabling two-way synchronization leaves all vault files untouched; only the calendar account stops receiving writeback. Notes remain stored as plaintext Markdown in the configured vault and continue to support review, export, and external editing. Re-enabling sync requires re-authenticating the calendar account before events resume flowing into day notes.

### Is the workspace usable without connecting any calendar account?

Yes. The application runs in a local-only posture where day notes, task lists, and Review mode operate entirely against the vault folder. Calendar-linked rendering is an enrichment layer, so planning, capture, and export remain fully functional on air-gapped machines or accounts that should never be linked.

### How should a large vault be organized for responsive review queries?

Keep the vault on a local SSD, cap Review mode date ranges to the horizon you actually reconcile, and disable calendar sidebar thumbnails when the connected feed is large. The rendered note cache can be cleared to reclaim space; it rebuilds automatically from the plaintext source on next open.

### Does the application modify notes authored in other Markdown editors?

No. NotePlan 4 Workspace treats vault files as the source of truth and preserves existing Markdown structure on load. External edits are picked up by the watcher, and formatting the editor does not recognize is retained verbatim on save rather than rewritten.

### Which components are covered under the project license?

The desktop client, helper CLI, and file watcher ship under the project license described in the License & Disclaimer section. Third-party calendar integrations and any bundled runtime dependencies remain governed by their own terms; consult the License & Disclaimer section for the authoritative scope.

## License & Disclaimer

NotePlan 4 Workspace is distributed under the MIT License, which grants unrestricted use, modification, and redistribution of the software in source and binary forms, provided the copyright notice and permission notice are preserved in all copies or substantial portions. The full license text is supplied in the LICENSE file at the repository root and governs the terms of use. No warranty, express or implied, is provided; the software is supplied on an "as available" basis, and the authors accept no liability for data loss, scheduling discrepancies, or downstream damages arising from its operation. Because notes are persisted as local plaintext files under the configured vault path, users retain sole responsibility for backup rotation, vault access controls, and versioning of note content; the application does not transmit vault data to external services unless a calendar synchronization mode is explicitly enabled. Redistributed builds must retain attribution to the NotePlan 4 Workspace project and must not misrepresent modified binaries as official releases. This license summary is provided for convenience only and does not supersede the authoritative license text.