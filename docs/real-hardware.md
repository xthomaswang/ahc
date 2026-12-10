# Real Hardware, Bring-Up & Calibration

> [Back to README](../README.md) · [Vision & Camera Calibration](vision-and-calibration.md) · [Emergency Stop](emergency-stop.md) · [Dashboard & Clients](dashboard-and-clients.md)

This guide covers everything needed to move safely from simulation to a physical **Opentrons OT-2** or **Hamilton STARlet**: pre-motion hardware calibration, shared safety rules, staged bring-up, and per-instrument setup.

---

## 1. Hardware Calibration & Vendor-Config Bring-Up (Before First Motion)

Lab robots are rarely identical out of the box. Individual instruments often carry lab-specific modules (a CO-RE 96-head, an iSWAP gripper, a 1D autoloader, custom waste chutes, or third-party carriers/plates) and geometry that differs from generic driver defaults. Running default driver assumptions without inspecting the real instrument first leads to slow runs or physical collisions.

Before any physical motion, AHC combines **read-only live hardware discovery** with a **one-time vendor configuration audit**:

```mermaid
flowchart TD
    A["1. Read-only Hardware Probe<br/>configure_devices (zero motion)"] --> B{"Inspect Vendor Config?<br/>(First bring-up on a robot)"}
    B -- "Hamilton STARlet" --> C["Inspect VENUS files (.lay, .dck, .cfg) & ComTrace<br/>Verify fitted modules, waste coordinates, custom carriers"]
    B -- "Opentrons OT-2" --> D["Verify mounted pipettes via /health & mounts<br/>Check physical deck & tip racks"]
    C --> E["Reconcile with AHC description file & adapter limits<br/>(e.g. 96-head waste height, channel pitch, 245 mm travel clearance)"]
    D --> E
    E --> F["2. Human Confirms Config & Limits<br/>confirm_config dialog"]
    F --> G["3. Safe Initialization & Deck Check<br/>load_layout (hands clear, hand on power switch)<br/>-> Camera/Plate Calibration (if cameras configured)<br/>-> verify(check='deck_matches_layout')"]
```

### What AHC inspects automatically (zero motion)

- **Hamilton STARlet (`backend: usb`):** `configure_devices` opens a guarded read-only link (`star_bridge.py` stays **disarmed**, only read/query firmware commands pass) and runs PyLabRobot's `STARDriver.discover()`. It reads the instrument's serial number, firmware version, number of channels, master minimum channel pitch, and **fitted modules** (`head96`, `iswap`, `autoload`), plus tip-sensor and initialization state.
- **Opentrons OT-2 (`backend: robot`):** `configure_devices` queries the robot's HTTP server (`GET /health` and mounts — no run created, no motion) to pin `options.robot_name` and the exact GEN2 pipettes on `ot2.left` and `ot2.right`.

### Auditing vendor software configs (Hamilton VENUS) during first bring-up

Firmware queries alone do not describe every lab customization — such as where a lab's waste box sits in the left extension, or the exact heights of third-party plates and carriers. When onboarding a new physical STARlet, inspect the instrument's **Hamilton VENUS** configuration files (`.lay`, `.dck`, `.cfg`) and communication traces (`.trc`) alongside the read-only firmware readout (you can ask Claude Code in your bring-up session to inspect these files and cross-check them against `src/ahc/devices/hamilton/starlet.md` and the adapter) **before** sending the first motion command.

Concrete mismatches caught by this calibration step on our lab's STARlet:

| What differed on the real instrument | What would happen without calibration | How AHC handles it now |
|---|---|---|
| **CO-RE 96-head slide-waste position** | PyLabRobot's default eject position (`X -46.5, Y 178.8, Z 216.4`) lowered the 96-head into the edge of the left-extension waste box during initialization. | VENUS configuration (`C0EI`) gave the real waste coordinates (`X -42.0, Y 120.3`). AHC moves the 96-head there at its **travel height** and never lowers it (`head96_unreadable` if travel height cannot be read). |
| **Channel width vs. master pitch** | Individual channels reported ~18 mm width, causing an 8-well column to run 1 channel at a time (**274 s** for pick-up + 50 µL transfer + return). | Master controller reports a **9 mm** minimum pitch (8 channels at once: **40 s**). AHC plans at the master's minimum pitch (≥ 9 mm), with optional person-confirmed `channel_spacing_mm` override. |
| **Tall labware & custom carriers** | A deep-well plate or non-standard reservoir stack could exceed the channels' vertical clearance. | AHC checks carrier + labware height against the channels' **245 mm** travel height before loading (`labware_too_high`). |
| **Site numbering direction** | Easy for a human to load carriers backwards: PyLabRobot/AHC counts `site 0` at the front, while VENUS counts position `1` at the back. | The dashboard's **Deck setup (2D)** card displays **both** AHC site numbers and VENUS positions side by side. |

> [!IMPORTANT]
> If your lab's STARlet has a different waste-box placement, additional modules (wash station, 384-head, pump station), or unmodeled third-party labware, audit its VENUS deck/config files and update the device description/adapter before running `load_layout` for the first time. Always watch the first initialization after power-on with a hand on the power switch.

---

## 2. Simulation vs. Real Robot & Shared Real-Hardware Rules

### Config confirmation and per-session go-ahead

The MCP server follows the task folder's `.ahc/config.yaml`. Without a confirmed config, nothing moves:

1. In a new task folder, the agent asks whether to simulate or use a real robot and which model, writes the choice with `configure_devices`, and shows `config.confirm_summary` (one line naming the device, host/serial, OT-2 mounts, cameras/auto-verify if configured, and any task limits).
2. The agent calls `confirm_config` with that exact summary. In Claude Code, your approval of the dialog **is** the confirmation (denying does not confirm; a mismatched summary is refused).
3. Task limits in `.ahc/config.yaml` (e.g. `starlet.pip: {volume_ul: {max: 200}}`) can only tighten a device's description-file limits, never loosen them.

Where required, you also give **each server session** a go-ahead before anything moves (Claude Code starts a fresh server per session, on `--resume`, and on `/mcp` reconnect):

| Mode | Session go-ahead needed? | Notes |
|---|---|---|
| **Real robot** (`robot` or `usb`) | **Every session** | `load_layout` homes/initializes the instrument. |
| **Simulation** (`sim`) | First experiment in the folder only | Not required once a layout has loaded in that folder. |
| **Forced simulation** (`AHC_BACKEND=sim` or `--backend sim`) | Never | For headless runs, evals (`claude -p`), and CI. Auto-creates a STARlet sim config if absent; simulates any robot named in config. |

Until the go-ahead is given, `load_layout` and every motion call are refused (`session_unconfirmed`). Without `AHC_BACKEND=sim`, `claude -p` moves nothing in a folder that needs a go-ahead because Claude Code refuses `confirm_config` when no person can answer.

To switch between simulation and a real robot, tell the agent: it writes the other entry with `configure_devices` (re-reading the robot's identity when switching back to hardware) and asks you to confirm it.

In MCP clients that do not show a per-call approval dialog, the agent asks in chat first and calls the tool with your answer; AHC cannot tell the difference, so that client's own approval settings are all that guard those calls.

### Rules enforced on every real instrument

- **Homing / initialization clearance:** `load_layout` homes an OT-2 or initializes a STARlet **before** the deck check. Because `load_layout` has no approval dialog of its own, the agent tells you in chat — right before the preceding dialog (`confirm_config` or the tips check) — that approving also means hands and deck are clear.
- **Persistent tip tracking (`.ahc/tips-left.json`):** A new run does not know about tips left on pipettes from an earlier run, and picking up over mounted tips crashes into the rack. AHC records mounted tips in `.ahc/tips-left.json` from every pick-up until dropped (and marks doubt after any stop, crash, disconnect, or unknown outcome).
  - `load_layout` is refused (`tips_unconfirmed`) while tips may still be on.
  - Tips still held by the current run are dropped with `drop_tips` first.
  - Otherwise, remove any tips (on OT-2 by hand; on STARlet see [`recover_tips`](#recovering-tips-left-on-channels-recover_tips) below) and pass one check covering all pipettes: `verify(check="tips_mounted", expect="none")` without a device.
- **Clean `disconnect` and server exit:** `disconnect` ends the run (`run_ended_confirmed` reports the robot's actual reply), closes the link without an emergency stop, logs any tips still mounted, and keeps the session/dashboard/run log open. Motion is then refused (`disconnected`) until you confirm again and reload the layout. `SIGTERM` / `SIGINT` (when a Claude Code session ends) performs the same graceful stop for up to 10 s before exiting.
- **One server per robot:** `load_layout` acquires an exclusive `flock` at `<AHC_HOME>/locks/<robot name>.lock` (recording PID, task folder, start time, and Claude session ID). It releases on `disconnect`, exit, or config change, and frees automatically if the process dies. A second server's `load_layout` is refused (`robot_in_use`) naming the holder. Reads and simulators take no lock.
- **Human verification checks (`verify` → `record_verdict`):** Every deck check, tip check, and liquid check waits for your verdict; nothing moves while a tip or liquid check is pending (`check_pending`).
  - `verify` returns `ask_person` (one sentence describing exactly what to confirm), and the agent passes it as `note` to `record_verdict(verdict="pass")`.
  - In Claude Code, approving that dialog passes the check; denying does not (the agent then asks what you see and records a `fail` with your words).
  - After a failed tip check, only `drop_tips` moves until dropped or a later tip check passes; after a failed liquid check, only `drop_tips` and `load_layout` move (`check_failed`).
  - `volumes_match` is the exception: it compares expected volumes against the digital twin (what was commanded, not physically measured).

---

## 3. Opentrons OT-2

### OT-2 Simulator (`ahc-sim ot2`)

The OT-2 simulator runs Opentrons' real `robot-server` with a virtual motor controller — installed once for all tasks, started per task folder:

```bash
ahc-sim ot2 --setup --dry-run   # preview downloads (~270 MB into ~/.ahc; AHC_HOME moves it)
ahc-sim ot2 --setup             # install once
ahc-sim ot2                     # run in the task folder (keeps running)
ahc-sim ot2 --status
```

By default it starts with a P300 8-channel on `ot2.right` and a P20 single-channel on `ot2.left`. To rehearse with a real robot's pipettes, copy its `options.mounts` into the `sim` entry and restart `ahc-sim ot2`.

### Connecting a real OT-2 (`backend: robot`)

The `robot` backend talks to the OT-2's built-in HTTP robot-server on the lab network (the same API as the simulator):

```yaml
devices:
  - id: ot2
    model: opentrons.ot2
    backend: robot
    options:
      host: 192.168.1.20
      port: 31950
      robot_name: <reported by /health>
```

- **Discovery:** The agent can browse mDNS and run read-only `GET /health` probes using `find_robots` (usable even without a shell). You pick which robot to configure.
- **Identity & mount checks:** `configure_devices` pins `options.robot_name` and `options.mounts`. An unsupported pipette stays unused; a robot with no supported pipette is refused (`no_usable_pipette`). Another robot answering at that IP is refused (`wrong_robot`); changed pipettes refuse `load_layout` (`mount_mismatch`) until re-configured and re-confirmed.
- **USB link-local IP drift:** If a robot's USB link-local address changes between days and `backend_unreachable` occurs, AHC searches for `robot_name` with `find_robots` (~3 s) and reports the new address in the refusal. AHC never switches the IP automatically — the agent updates it via `configure_devices` and you confirm.
- **Liquid height & labware offsets:** Omitted `liquid_height` defaults to `1 mm` above cavity bottom (aspirate/mix above the liquid surface is refused). Labware Position Check (LPC) offsets are not applied.
- **Exclusive control:** Do not run the Opentrons App against the robot during an AHC run; AHC only stops runs it started.

### Staged bring-up with `ahc-smoke`

Run `ahc-smoke` at a terminal before letting an AI agent drive a real OT-2. It executes a fixed protocol one stage at a time through the exact same AHC server, refuses to run under an agent (`CLAUDECODE` or `AI_AGENT` set) or without a TTY, pre-checks limits before homing, and prompts at every confirmation:

```bash
ahc-smoke --host <robot address> --stage connect   # read identity & confirm config (zero motion)
ahc-smoke --stage init                             # + plan, layout (homes after asking), deck check
ahc-smoke --stage tips                             # + pick up tip col 1, person checks, return
ahc-smoke --stage water                            # + 100 uL water -> plate col 12 (tip col 2)
ahc-smoke --stage dilution                         # + 3-column dye dilution -> plate cols 1-3 (tip cols 3-5)
```

- **Deck:** slot 1 = Opentrons 300 µL tip rack; slot 2 = Corning 2 mL deep-well plate (dye in col 1, water in col 2, ~1 mL/well); slot 3 = empty Corning 360 µL flat-bottom plate; slot 12 = trash.
- **Pipettes:** `connect` and `init` work with any pipettes; `tips`, `water`, and `dilution` require a P300 8-channel on the right mount (other mounts stop before moving).
- **Rehearse in simulation first:** start `ahc-sim ot2` in another folder, then run `ahc-smoke --host 127.0.0.1 --port <port> --stage dilution` in the task folder.

### Locking down an agent on a real OT-2

Because the OT-2 robot-server has **no authentication**, any shell or web tool could bypass AHC and talk directly to the robot. Always start Claude Code in a real-robot task folder with:

```bash
claude --permission-mode default --disallowedTools Bash WebFetch
```

- **`--permission-mode default` (Manual):** Never use auto, bypass, or accept-edits mode on real hardware. Claude Code asks for your approval on `confirm_config` and `record_verdict` on every call regardless of allow rules.
- **`--disallowedTools Bash WebFetch`** (plus deny rules `"mcp__<server>__*"` for any browser, computer-use, or code-execution MCP servers — run `/mcp` to list names). **Never** deny `"mcp__*"`, which removes AHC's own tools.
- The person runs `ahc-smoke`, `ahc-estop`, and `ahc-sim` at a separate terminal — never the agent.
- Other MCP clients connect with `ahc-mcp` (without `--backend sim`, or with `--backend config`).

---

## 4. Hamilton STARlet (through a USB Host)

macOS cannot enumerate a Hamilton STARlet over USB. Plug the instrument's USB cable into a Linux USB host (e.g., a Raspberry Pi) reachable from your Mac over SSH with key login. AHC spawns `star_bridge.py` there per session and never opens the instrument directly from macOS.

### One-time USB host setup

1. Install Python 3.9+ and PyLabRobot at the commit pinned in [`pyproject.toml`](../pyproject.toml) with its `usb` extra (e.g., in `~/ahc/.venv`).
2. Add a `udev` rule granting the bridge user USB access to Hamilton vendor `08af`, product `8000`.
3. Copy [`src/ahc/devices/hamilton/star_bridge.py`](../src/ahc/devices/hamilton/star_bridge.py) to `~/ahc/star_bridge.py` (single file, stdlib-only until USB opens). Custom paths can be set via `options.bridge_python` and `options.bridge_script`.

Check whether a bridge is currently serving on the host:

```bash
~/ahc/.venv/bin/python ~/ahc/star_bridge.py status
```

### Task folder configuration

```yaml
devices:
  - id: starlet
    model: hamilton.starlet
    backend: usb
    options:
      bridge: usb-host          # SSH host alias or user@host (always provided by the person)
      # serial: T0001           # populated read-only by configure_devices; confirmed by person
      # tip_waste: true         # set only if a physical tip waste is fitted (otherwise tips return to rack)
      # channel_spacing_mm: 9   # optional override >= master's min pitch (omitted: uses master's min pitch)
```

### Runtime behavior & safety

- **Initialization:** The first `load_layout` of a session (and the first after a stop, error, or disconnect) initializes the instrument — channels, 96-head, iSWAP, and autoload all move. Hands and deck must be clear, and a person must be within reach of the instrument's power switch. Any tip sensed on a channel refuses the load (`tips_on_channels`).
- **96-head waste height:** Initialization moves the 96-head to its VENUS slide-waste XY (`-42.0, 120.3`) at its travel height without lowering it.
- **Channel spacing:** AHC plans channels at the minimum pitch reported by the master controller (≥ 9 mm), enabling full 8-channel parallel column operations without manual config. `channel_spacing_mm` overrides it if stated and confirmed, refusing values below the master's minimum pitch.
- **Tip handling:** Tips return to their rack (`mode="return"`) unless the confirmed config sets `tip_waste: true`.
- **Stopping motion:** AHC's emergency stop (dashboard button or `ahc-estop`) disarms the bridge and sends nothing more, but **cannot abort a firmware command already in flight**. The instrument's **power switch** is the only immediate stop. After a power-off, the link is lost and the outcome is unknown: inspect channels for tips, clear them, and confirm `tips_mounted` = `none` before reloading.

### Recovering tips left on channels (`recover_tips`)

On our lab's STARlet, CO-RE tips could not be pulled off by hand. If AHC's emergency stop is pressed during a pick-up, the in-flight pick-up finishes and leaves tips mounted while the instrument still reports itself initialized.

`recover_tips` (real STARlet only) safely removes those tips without re-initializing the instrument:

- **Ask first:** The agent asks whether to return tips to their original rack spots (`mode="return"`) or drop them into the tip waste (`mode="discard"`, allowed only when `tip_waste: true` is confirmed). Approving the tool call is your go-ahead for the move.
- **No initialization:** It opens a link of its own, checks the tip sensor, requires the instrument to still report itself initialized, raises channels to Z safety, retracts the 96-head, executes one return or discard, and closes the link. (Full initialization would eject tips at the waste position.)
- **Known layout required:** The deck layout passed to `recover_tips` must be one this task folder previously saved or ran (`layout_unknown` otherwise), because no deck check runs first.
- **Still requires human check:** `recover_tips` clears no doubt — your `verify(check="tips_mounted", expect="none")` check and `load_layout` (with returned spots marked as `tips_returned`) still follow.
- **After a power-off:** Because the instrument is no longer initialized (`recovery_needs_initialized`), `recover_tips` cannot run; remove tips outside AHC (for example, via Hamilton VENUS).
