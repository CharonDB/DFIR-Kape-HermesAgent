# DFIR-KAPE-HermesAgent

A forensic collection target and analysis module for [Hermes Agent](https://hermesagent.com/) activity on Windows.

The project provides:

- a KAPE target that collects Hermes' Local and Roaming AppData trees;
- a KAPE module that runs the SQLECmd map against collected `state.db` databases; and
- a SQLECmd map that exports enriched chat and tool-call transcripts to CSV.

Hermes stores session prompts, assistant responses, tool calls and tool results in SQLite databases under the Windows user profile. The observed database layout is documented in [docs/research/2026-12-13.md](docs/research/2026-12-13.md).

> [!IMPORTANT]
> Use a copy or forensic export of the evidence. Do not open the evidence database in place or with an application that may modify it. Preserve SQLite WAL and SHM sidecars with their corresponding `state.db` file.

## Repository layout

| Path | Purpose |
| --- | --- |
| [Targets/Apps/HermesAgent.tkape](Targets/Apps/HermesAgent.tkape) | KAPE collection target for Local and Roaming AppData |
| [Modules/Apps/HermesAgent.mkape](Modules/Apps/HermesAgent.mkape) | KAPE module for transcript export |
| [Modules/bin/SQLECmd/HermesAgent.smap](Modules/bin/SQLECmd/HermesAgent.smap) | SQLECmd identification query and transcript export map |
| [launch.ps1](launch.ps1) | Development helper for copying the files into a KAPE installation |
| [docs/research/2026-12-13.md](docs/research/2026-12-13.md) | Observed artifact layout and field descriptions |

## Collected artifacts

The target currently recursively collects:

- `%LOCALAPPDATA%\Hermes\`
- `%APPDATA%\Hermes\`

This scope includes profile-specific and named-agent databases, plus their SQLite sidecars and configuration data. KAPE should retain the source path in the output so a `state.db` can be attributed to a Windows user, Hermes profile and named agent.

### SQLite files

The primary forensic artifact is `state.db`. When a live database is acquired, collect all three files as a set:

- `state.db`
- `state.db-wal`
- `state.db-shm`

For a forensic copy, acquire the database together with any matching WAL and SHM files. Do not assume that the main database contains every recent transaction.

## Requirements

- Windows
- [KAPE](https://ericzimmerman.github.io/KapeDocs/), for collection and module execution
- Administrator access when collecting other users or protected locations
- KAPE's bundled SQLECmd executable

## Installation

Run this PowerShell block from the repository root. Set `$kapeRoot` to the actual KAPE installation directory:

```powershell
$kapeRoot = "C:\KAPE"

New-Item -ItemType Directory -Force `
    -Path "$kapeRoot\Targets\Apps",
          "$kapeRoot\Modules\!Local",
          "$kapeRoot\Modules\bin\SQLECmd" | Out-Null

Copy-Item -LiteralPath ".\Targets\Apps\HermesAgent.tkape" `
    -Destination "$kapeRoot\Targets\Apps\HermesAgent.tkape" -Force

Copy-Item -LiteralPath ".\Modules\Apps\HermesAgent.mkape" `
    -Destination "$kapeRoot\Modules\!Local\HermesAgent.mkape" -Force

Copy-Item -LiteralPath ".\Modules\bin\SQLECmd\HermesAgent.smap" `
    -Destination "$kapeRoot\Modules\bin\SQLECmd\HermesAgent.smap" -Force
```

The exact KAPE root may differ. Substitute its actual installation directory for `C:\KAPE`.

## Collection

Run KAPE with the Hermes target and do not deduplicate by file hash, since identical files may exist at multiple source paths.

```powershell
$kapeRoot = "C:\KAPE"

& "$kapeRoot\kape.exe" `
  --tsource "C:" `
  --tdest "C:\Evidence\KAPE" `
  --target HermesAgent `
  --tdd false
```

`--tdd false` is intentional. It prevents KAPE from deduplicating multiple copies that have the same content but occur at distinct forensic paths.

## Transcript export

After collection, run the `HermesAgent` module against the evidence set:

```powershell
$kapeRoot = "C:\KAPE"

& "$kapeRoot\kape.exe" `
  --msource "C:\Evidence\KAPE" `
  --mdest "C:\Evidence\Hermes-Exports" `
  --module HermesAgent
```

The module executes:

```text
SQLECmd.exe -d "<sourceDirectory>"
  --maps "<kapeDirectory>\Modules\bin\SQLECmd"
  --csv "<destinationDirectory>"
  --hunt false
  --dedupe false
```

The map:

1. identifies SQLite databases with the observed Hermes `sessions` and `messages` schemas;
2. joins messages to sessions;
3. resolves subagent parent sessions when present; and
4. exports an `Enriched message transcript` as a CSV file named with the `HermesAgent` prefix.

The export includes UTC timestamps, session and parent-session metadata, working directory, model and source, message roles, tool names and identifiers, effects, token counts, message content, tool calls and reasoning fields.

## Forensic notes

- Unix timestamps in `messages.timestamp` are converted to UTC ISO 8601 timestamps in the export.
- `sessions`, `messages`, `system_prompts` and `session_model_usage` contain the highest-value session and model activity fields.
- A session's `tool_names` value can be resolved through `system_prompts.hash`; the map does not currently produce a separate system-prompt or model-usage export.
- `sqlite_sequence` may help identify deleted or previously retained records, but sequence values alone do not prove deletion.
- Named-agent and profile-specific database paths should be preserved and attributed to their source directory.
- Analysis copies should remain separate from the evidence source.

## To-do

- [ ] Support transcripts for named Hermes agents.
- [ ] Add system prompts to the transcript.

See [docs/research/](docs/research/) for the current research and field observations.

## License

MIT. See [LICENSE](LICENSE).
