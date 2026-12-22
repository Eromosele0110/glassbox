# VS Code Extension — Editor Integration

The Glassbox VS Code extension (`glassbox-vscode`) brings trace debugging for
Soroban smart contracts directly into the editor. It connects to a running
Glassbox daemon over JSON-RPC, populates a **Traces** tree view, and lets you
export sessions as standalone HTML or JSON.

**Requirements:**

- VS Code 1.90 or later
- Glassbox CLI on your `PATH` (see [Debug Command Reference](./debug-command.md))
- Node.js 20+ and `npm` (to build the extension from source)

---

## Installing the Extension

The extension ships as source inside `vscode-extension/`. Build and install it
with the VS Code Extension Manager (`vsce`) or run it in the Extension
Development Host.

```bash
# Build the extension (from the repo root)
cd vscode-extension
npm install
npm run compile
```

To launch a development instance of VS Code with the extension loaded:

1. Open the `vscode-extension/` folder in VS Code.
2. Press **F5** to start the Extension Development Host.

> **Note:** `npm run compile` calls `tsc -p ./` and writes output to
> `vscode-extension/out/`. The `vscode:prepublish` script runs the same
> command before packaging.

---

## Command Walkthrough

All commands are registered under the `glassbox` category and are reachable
from the Command Palette (**Ctrl+Shift+P** / **Cmd+Shift+P**).

### GLASSBOX: Trigger Debug

**Command ID:** `glassbox.triggerDebug`

Prompts for a transaction hash, connects to the Glassbox daemon at
`127.0.0.1:8080` via JSON-RPC, runs `DebugTransaction` followed by `GetTrace`,
and populates the **Traces** tree view.

```
1. Open Command Palette → "GLASSBOX: Trigger Debug"
2. Enter the transaction hash when prompted
   (e.g. a-tx-hash-on-testnet)
3. A progress notification appears while the daemon fetches and
   simulates the transaction.
4. On success: "Trace loaded for <hash>" appears and the Traces
   panel refreshes.
```

If the daemon is unreachable the error message surfaced is
`Glassbox Error: <reason>`. Start the daemon before invoking this command:

```bash
glassbox debug <transaction-hash> --network testnet
```

See [Debug Command Reference](./debug-command.md) for the full set of `debug`
flags, including `--network`, `--dry-run`, and `--trace-verbosity`.

---

### GLASSBOX: Set Trace Search Query

**Command ID:** `glassbox.setTraceSearchQuery`

Sets a search string that filters and highlights matching nodes in the trace
tree. Matching is case-insensitive and covers step labels, contract IDs,
function names, and descriptions.

```
1. Open Command Palette → "GLASSBOX: Set Trace Search Query"
2. Type a query (e.g. "transfer" or a contract ID prefix).
3. The Traces panel immediately highlights matching steps with a
   search icon and a yellow background marker.
4. Clear the query (empty input) to remove all highlights.
```

The current query is pre-filled in the input box so you can refine it without
retyping.

---

### GLASSBOX: Export Trace Tree (JSON/HTML)

**Command ID:** `glassbox.exportTraceTree`  
**Keyboard shortcut:** `e` (when the **Traces** tree view is focused)

Exports the loaded trace as a **standalone HTML file** and a matching **JSON
file**. Both are written to the same directory; the JSON path is derived from
the HTML path by replacing the `.html` extension.

```
1. Load a trace with "GLASSBOX: Trigger Debug".
2. Optionally set a search query to annotate matched nodes in the
   export.
3. Open Command Palette → "GLASSBOX: Export Trace Tree (JSON/HTML)"
   — or press e in the Traces panel.
4. A save dialog opens, defaulting to
   <workspace-root>/<tx-hash>-trace-tree.html
5. After saving, a notification confirms both file paths.
```

The HTML export is self-contained: no external resources are loaded. It
includes the full trace JSON as a `<pre>` block alongside the interactive tree.

The JSON export follows the `TraceTreeExport` schema:

```json
{
  "version": "1.0.0",
  "exportedAt": "<ISO-8601 timestamp>",
  "transactionHash": "<hash>",
  "searchQuery": "<current query or empty string>",
  "totalMatches": 0,
  "matchedNodeIds": [],
  "tree": [ ... ]
}
```

For export format details and validation rules shared with the CLI `trace`
command, see [Trace Export Validation](./trace-export-validation.md) and
[Trace Export Annotations](./trace-export-annotations.md).

---

### Navigating Trace Steps

Two commands let you step forward and backward through a loaded trace
programmatically (for example, via keybindings you define in `keybindings.json`):

| Command ID | Action |
|---|---|
| `Glassbox.nextTraceStep` | Advance to the next step |
| `Glassbox.prevTraceStep` | Go back one step |

The current step is marked with a `▶` prefix and a blue `debug-start` icon in
the tree. Clicking any step in the tree opens its JSON representation in a
side-by-side editor panel.

---

### Inspecting State Changes

Steps with operation type `StateUpdate` or `LedgerState` are collapsible in
the tree. Expanding them shows:

- **Before State** — XDR snapshot before the step
- **After State** — XDR snapshot after the step
- **Visual Diff** — opens a VS Code diff editor comparing both snapshots

Click any **Before State** or **After State** item to open the raw XDR in a
read-only editor panel.

---

## VS Code Configuration Precedence

The extension reads settings from VS Code's standard configuration layers,
applied in this order (highest to lowest priority):

1. **Workspace folder settings** — `.vscode/settings.json` inside the open
   folder. Applied only to that workspace.
2. **Workspace settings** — the `.code-workspace` file (multi-root workspaces).
3. **User settings** — `settings.json` in your user profile directory.

A value set at a higher-priority layer overrides the same key at every lower
layer. Workspace settings therefore override user settings for any project
where they are defined.

### Daemon connection

The extension connects to `127.0.0.1:8080` by default. Override this in
`.vscode/settings.json` to point at a daemon running on a different host or
port:

```jsonc
// .vscode/settings.json
{
  "glassbox.daemon.host": "127.0.0.1",
  "glassbox.daemon.port": 8080
}
```

> **Assumption:** these keys are read at activation time. If you change them
> while VS Code is running, reload the window (**Ctrl+Shift+P** →
> "Developer: Reload Window") to apply them.

### Verifying active settings

Open the Settings UI (**Ctrl+,**) and search for `glassbox` to see which layer
each value comes from (workspace or user). The **Settings** editor marks
workspace-overridden values with a folder icon.

Alternatively, run from the terminal:

```bash
# Show effective workspace settings (requires jq)
cat .vscode/settings.json | jq '.["glassbox.daemon.host"], .["glassbox.daemon.port"]'
```

### Common precedence scenarios

| Scenario | Recommended layer |
|---|---|
| Team-wide daemon address (checked into repo) | Workspace (`.vscode/settings.json`) |
| Personal port override for local dev | User settings |
| CI or container environment | Environment variable (see below) |

In CI or container environments the daemon address is typically fixed by the
container network. Set `GLASSBOX_DAEMON_HOST` and `GLASSBOX_DAEMON_PORT`
environment variables before launching VS Code Server or any headless test run;
these override both user and workspace settings when the extension is built to
read them.

---

## Troubleshooting

### "Glassbox Error: connect ECONNREFUSED 127.0.0.1:8080"

The extension cannot reach the Glassbox daemon. Start it before triggering a
debug session:

```bash
glassbox debug <transaction-hash> --network testnet
```

Confirm the daemon is listening:

```bash
# Linux / macOS
ss -tlnp | grep 8080
# or
lsof -iTCP:8080 -sTCP:LISTEN
```

### Export file dialog does not appear

A trace must be loaded before exporting. Run **GLASSBOX: Trigger Debug** first.
The command checks `traceDataProvider.getCurrentTrace()` and shows a warning if
no trace is present.

### Trace tree is empty after debug

The daemon returned a trace with no steps. Refer to the
[Trace Export Validation — "Trace contains no steps"](./trace-export-validation.md#trace-contains-no-steps)
section for diagnosis steps.

### Search highlights not clearing

Pass an empty string to **GLASSBOX: Set Trace Search Query**. The input box
pre-fills the last query; delete it and confirm to clear all highlights.

---

## See Also

- [Debug Command Reference](./debug-command.md)
- [Trace Export Validation](./trace-export-validation.md)
- [Trace Export Annotations](./trace-export-annotations.md)
- [Trace Profiling and Performance](./trace-profiling.md)
- [Source Mapping](./source-mapping.md)
- [JSON Output Format](./json-output.md)
