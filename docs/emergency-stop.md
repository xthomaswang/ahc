# Emergency Stop & Recovery

> [Back to README](../README.md) · [Real Hardware & Calibration](real-hardware.md) · [Vision & Camera Calibration](vision-and-calibration.md) · [Dashboard & Clients](dashboard-and-clients.md)

AHC enforces emergency stops across **both** the MCP server (and robot/bridge link) and the Claude Code hook layer.

> [!CAUTION]
> **The instrument's physical power switch is the only immediate motion stop.**
> On both a real Opentrons OT-2 and a real Hamilton STARlet, engaging AHC's emergency stop prevents any further commands from being sent, but a command already executing on the instrument finishes first. Keep a person within reach of the power switch during real-hardware runs.

---

## How the Emergency Stop Works

```mermaid
flowchart TD
    T["Person presses red Dashboard button<br/>or runs ahc-estop"] --> S["MCP Server watcher latches stop<br/>Refuses all motion, config & checks"]
    T --> H["Claude Code Hook (estop-guard.sh)<br/>Denies non-read-only tools & ends turn"]
    S --> D{"Connected backend?"}
    D -- "Real OT-2" --> OT["Sends stop on dedicated HTTP link<br/>(in-flight run command finishes)"]
    D -- "Real STARlet" --> ST["Disarms USB host star_bridge.py<br/>(in-flight firmware command finishes)"]
    D -- "Simulator" --> SM["Halts simulated call immediately"]
    OT --> R["Recovery:<br/>1. Inspect tips & wells<br/>2. Person releases stop<br/>3. Confirm tips_mounted = none (or recover_tips)<br/>4. Reload layout & pass deck check"]
    ST --> R
```

---

## Triggering and Checking a Stop

Press the red **EMERGENCY STOP** button on the dashboard (`open_dashboard`), or run `ahc-estop` at a terminal in the task folder (add `--workspace <folder>` from anywhere; `lab_overview.emergency_stop.how` gives the exact command and path):

```bash
uv run --project <repo> ahc-estop               # engage stop and wait for server acknowledgements (--wait N, default 3 s)
uv run --project <repo> ahc-estop --status      # show status for an engaged stop (--json for scripts)
uv run --project <repo> ahc-estop --release     # release stop (terminal + person only)
```

Example terminal output (the dashboard displays the same per-server lines):

```text
EMERGENCY STOP engaged for /labs/dilution at 2026-10-29T14:03:11.
Servers that took the stop (3):
  pid 4242 (up since 13:40:02): ot2 opentrons.ot2/robot 'OT2CEP20210324', run active: the robot reports its run stopped
  pid 4301 (up since 13:52:40): no device bound: nothing to stop
  pid 4177 (up since 12:10:09, STALE: that process is gone, this is the last it wrote): no device bound: nothing to stop
Verdict: the robot reports its run stopped.
```

If confirmation fails (the robot did not answer, another client's run replaced AHC's, a server is still stopping or died, or no server replied), the verdict prints:
`NOT confirmed: <why>; the power switch is the immediate stop`.

### Acknowledgement records (`.ahc/estop-acks/`)

Each server writes `.ahc/estop-acks/<stop id>/<pid>-<server>.json` containing the stop ID, press time, PID, server start time, bound device/robot name, whether a run was active, and `halt`:
`stopped` | `no_run` | `no_stop` | `not_confirmed` (with reason) | `other_run_active` | `pending` | `no_device`.
Files whose PID is no longer alive are displayed as `STALE`.

---

## Per-Device Behavior

| Backend | What AHC's stop does | Immediate halt |
|---|---|---|
| **Real OT-2** | Sends stop to AHC's run on a dedicated HTTP connection (so it reaches runs still being set up). In-flight run commands (move, aspirate, dispense, tip pick-up) finish first. Homing at the start of `load_layout` is not a run command; Opentrons' code indicates a stop halts it immediately (untested on hardware). Only stops runs AHC started — if the Opentrons App replaced AHC's run, logs `device_halt_failed` (`other_run_active`). Door switch and front button do not affect AHC's run. | **Robot power switch** |
| **Real STARlet** | Sends nothing more and disarms `star_bridge.py` over the open SSH link. No firmware abort exists, so the command in flight finishes. The dashboard stop bar reminds the operator under the button. | **Instrument power switch** |
| **Simulated STARlet** | Ends the call directly in the simulator. | Dashboard / `ahc-estop` |

---

## Claude Code Hook Allowlist

While a stop is engaged, the MCP server refuses every motion call, config change, and verdict, while still allowing state reads and `report_decision`. In Claude Code, [`hooks/estop-guard.sh`](../hooks/estop-guard.sh) also blocks the agent at its next tool call and ends the turn for any tool **not** in [`hooks/estop-allowed-tools.txt`](../hooks/estop-allowed-tools.txt) (read by both hooks; if `python3` is missing, every call is denied):

- **Claude Code read/coordination tools:** `Read`, `Grep`, `Glob`, `ToolSearch`, `TodoWrite`, `SendMessage`, `ListAgents`
- **AHC read-only / status tools:** `lab_overview`, `get_state`, `get_run`, `list_checks`, `describe_device`, `get_params`, `find_layout_references`, `find_robots`, `capture`, `physical_world_context`, `open_dashboard`, `report_decision`

Everything else is denied: `Bash`, file edits, web tools, subagents, AHC motion/config/verdict tools (including `agent_verdict` and `map_camera`), other MCP servers, and any unlisted tool.

---

## Releasing and Recovering

Only a person can release a stop:
- Click **Release** on the control dashboard (requires confirmation; the view-only dashboard has no release button and returns `403` on POST), or
- Run `uv run --project <repo> ahc-estop --release` at a terminal (refuses to run under `CLAUDECODE` / `AI_AGENT` or without a TTY).

Safety rules during recovery:
1. **Exact stop-ID match:** Only a release matching the stop ID the server holds clears it. If the stop file is overwritten by a release for another stop, the server restores its stop and requires another release.
2. **Unknown outcome after interruption:** Any real-hardware call cut short by a stop has an unknown outcome — inspect the tips and wells physically.
3. **Tips check before reload:** Because a new run does not know about tips left on pipettes, `load_layout` is refused (`tips_unconfirmed`) until the person clears any tips (by hand on OT-2, or via [`recover_tips`](real-hardware.md#recovering-tips-left-on-channels-recover_tips) on an initialized STARlet) and passes `verify(check="tips_mounted", expect="none")`.
4. **Deck re-verification:** After release, reload the layout and pass `verify(check="deck_matches_layout")` before any further motion.
