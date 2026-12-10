# Agentic Hardware Control (AHC)

**One agent-agnostic MCP server and Claude Code plugin for driving liquid-handling lab robots safely — built on [PyLabRobot](https://github.com/PyLabRobot/pylabrobot).**

AHC separates planning from enforcement: the AI agent asks for general liquid-handling operations (`pick_up_tips`, `aspirate`, `dispense`, `mix`, `drop_tips`), while the MCP server checks every call against device limits before anything moves, tracks tips and volumes in a digital twin, logs every action, and streams the run on a live dashboard. Because all safety rules live in the server, they hold for any MCP client.

**Status:** Simulation + first runs on real instruments (**Opentrons OT-2** and **Hamilton STARlet**, with a person on site). See [Supported Devices & Status](#supported-devices--status) and [Known Limits](#known-limits) for exactly what has and has not run on real hardware.

[Quickstart](#quickstart) · [Real-Hardware Example](#real-hardware-example) · [How It Works](#how-it-works) · [Hardware Calibration](#real-hardware-calibration--bring-up) · [Supported Devices](#supported-devices--status) · [Docs](#documentation)

![AHC architecture: skill advises, MCP server enforces, human verifies, compatible devices](docs/assets/architecture.png)

---

## Quickstart

Needs [`uv`](https://docs.astral.sh/uv/) on `PATH`.

### Option A — Run the simulated demo (2 minutes, no hardware)

Watch a paced 1.5-fold serial dilution on a simulated Hamilton STARlet with the live dashboard and 3D digital twin:

```bash
uvx --from git+https://github.com/xthomaswang/ahc ahc-demo --backend sim
```

### Option B — Install as a Claude Code plugin

```text
/plugin marketplace add xthomaswang/ahc
/plugin install ahc@agentic-hardware-control
```

The first session builds the server's Python environment in a few seconds; later starts take under a second. Open Claude Code in a folder for your task and ask in plain English:

- *"Add 50 uL of buffer to plate columns 2 to 4."*
- *"Normalize the samples in plate column 1 to 100 uL with water, using `.ahc/protocols/volumes.csv`."*
- *"Set up the standards and samples in triplicate as in `.ahc/protocols/plate-map.md`."*

### Option C — Use with any other MCP client (Codex, pi, etc.)

```bash
uvx --from git+https://github.com/xthomaswang/ahc ahc-mcp --backend sim
```

Omit `--backend sim` (or pass `--backend config`) to follow the task folder's `.ahc/config.yaml`. See [Dashboard & Clients](docs/dashboard-and-clients.md#4-other-mcp-clients-codex-pi-etc) for approval-dialog caveats in non-Claude clients.

---

## Real-Hardware Example

Starting from one natural-language prompt — *"Write CMU on a 96-well plate as a serial dilution"* — the agent inspected the Hamilton STARlet and earlier layouts through AHC, planned a two-plate strategy (2-fold dilution series with native post-dispense mixing + 8-channel stamping), previewed the deck for human setup and verification, recovered cleanly when the server caught a `piston_travel` limit violation, and executed the run on a real STARlet (`2026-11-17`, AHC `0.9.3`):

![End-to-end real Hamilton STARlet serial dilution example](docs/assets/starlet-cmu-demo.png)

Because every run's final deck state is saved in `.ahc/`, follow-up requests in the same task folder continue directly from the previous plate and tip racks (each with a fresh plan and human deck check):

![Follow-up iterative requests on a real Hamilton STARlet](docs/assets/starlet-followups.jpg)

---

## How It Works

![AHC four core principles: capability first, description files, digital twin, rules in the server](docs/assets/principles.png)

Every run follows the same server-enforced workflow (advised by `skills/lab-hardware/SKILL.md`, enforced by `src/ahc/server.py`):

```mermaid
flowchart LR
    A["1. Inspect & Configure<br/>lab_overview -> configure_devices<br/>-> confirm_config"] --> B["2. Plan & Preview<br/>report_decision(plan, layout)<br/>2D/3D Deck Setup Card"]
    B --> C["3. Load & Motion Gate<br/>load_layout<br/>-> verify(deck_matches_layout)"]
    C --> D["4. Checked Execution<br/>pick_up_tips / aspirate /<br/>dispense / mix / drop_tips"]
    D --> E["5. Verify & Log<br/>verify(volumes_match)<br/>report_decision(plan_done=true)"]
```

### Server-enforced safety rules

1. **Confirmed config & tighter-only task limits:** Real hardware runs only from a human-confirmed `.ahc/config.yaml` (`confirm_config`). Task limits can tighten a device's [`src/ahc/devices/<brand>/<model>.md`](src/ahc/devices/) limits, never loosen them.
2. **Per-session go-ahead:** Unless `AHC_BACKEND=sim` forces simulation, every new real-hardware session (including `--resume` and `/mcp` reconnect) requires human approval before `load_layout` or any motion.
3. **Plan-first & deck preview:** `load_layout` and all motion calls are refused until the agent reports concrete steps and a buildable deck layout (`report_decision`), rendered on the dashboard's **Deck setup** card (2D top view + 3D live twin).
4. **Mandatory deck & tip gates:** Nothing moves after `load_layout` until `deck_matches_layout` passes (judged by the simulator in sim, or by the person on real hardware — and by the person in sim too for any unseen deck placement). On real hardware, persistent `.ahc/tips-left.json` blocks `load_layout` whenever tips may still be mounted, and pending tip/liquid checks halt motion.
5. **Dual-layer emergency stop:** Pressing the dashboard button or running `ahc-estop` blocks further commands in both the MCP server and the Claude Code hook allowlist until a person releases it. *(On real robots, an in-flight command finishes first — the **power switch** is the immediate stop.)*
6. **Isolated task folders:** Config, layouts, protocols, run logs, captures, and simulator state all stay in `<task>/.ahc/`, so tasks never interfere with each other.

---

## Real-Hardware Calibration & Bring-Up

Unlike consumer electronics, lab robots are heavily customized per installation (extra heads, grippers, autoloaders, custom waste boxes, third-party carriers/plates). Running generic driver defaults without inspecting the actual physical instrument causes sluggish execution or collisions.

AHC grounds real hardware in **three layers**:

| Layer | When | What happens | Why it prevents failures |
|---|---|---|---|
| **1. Hardware & Vendor-Config Calibration** | Once per physical instrument (bring-up) | Zero-motion read-only discovery (`configure_devices`: `STARDriver.discover()` with bridge disarmed on STARlet; `/health` & mounts on OT-2) **plus** auditing vendor software files (e.g. **Hamilton VENUS** `.lay`, `.dck`, `.cfg`, traces) with Claude Code. | Catches lab-specific modules (`head96`, `iswap`, `autoload`), real waste-box geometry, true channel pitch, and carrier/labware travel-height clearance before first motion. |
| **2. Camera & Plate Calibration (`/calibration`)** | Per session (when cameras are enabled) | On the dashboard's `/calibration` page, confirm/drag slot bounding boxes (ORB/RANSAC alignment) and click 4 plate corner wells (`A1`, `A12`, `H1`, `H12`). | Blocks `load_layout` (`calibration_required`) until cameras are aligned; enables well-level optical verification. |
| **3. Physical Deck Check** | Every `load_layout` | Human inspects the real deck against the 2D/3D Deck Setup card (showing both AHC `site 0` and VENUS numbering) and approves `record_verdict`. | Keeps motion locked until physical labware matches the digital twin. |

**Real mismatches caught by Layer 1 on our Hamilton STARlet:**
- **96-head waste collision avoidance:** PyLabRobot's default eject location touched the left-extension waste box; inspecting **VENUS** gave the exact slide-waste XY (`-42.0, 120.3`) and led AHC to keep the 96-head at travel height.
- **7× speedup from true channel pitch:** Individual channels reported ~18 mm width (forcing 1-channel-at-a-time runs: **274 s**), whereas the master controller reported a **9 mm** minimum pitch (**40 s** with all 8 channels in parallel).
- **245 mm travel-height guard:** Tall deep-well / carrier stacks exceeding channel travel clearance are refused before loading (`labware_too_high`).

See [Real Hardware, Bring-Up & Calibration](docs/real-hardware.md) for the full OT-2 (`ahc-sim`, `ahc-smoke`, agent lockdown) and STARlet (USB host bridge, VENUS audit, `recover_tips`) procedures.

---

## Supported Devices & Status

| Device | Simulation Backend | Real Hardware Backend | Validated on Real Instrument (with person on site) | Not Yet Run on Real Instrument |
|---|---|---|---|---|
| **Hamilton STARlet** (`hamilton.starlet`) | PyLabRobot firmware-level `STARSimulationDriver` (`sim`) | Linux USB host + `star_bridge.py` over SSH (`usb`) | **`2026-11-11`:** read-only connect, init, 1-ch & 8-ch transfers, mid-pick-up stop, `recover_tips` back to rack.<br>**`2026-11-17` (`0.9.3`):** full 2-fold serial dilution ("CMU" plate) with native `post_mix_*`, 60 mL reagent carrier troughs, multi-request follow-ups, live `piston_travel` refusal & recovery. | Standalone `mix` op; automatic min-pitch without explicit `channel_spacing_mm: 9`; `tip_waste: true` (`discard` mode); stop with liquid in tips; power switch mid-command; untested labware beyond `PLT_CAR_L5_DWP`, `RGT_CAR_5R60_A00`, `TIP_CAR_480_A00`, `Cor_96_wellplate_360ul_Fb`, `hamilton_1_trough_60mL_Vb`, and 300 µL filter tips. |
| **Opentrons OT-2** (`opentrons.ot2`) | Opentrons `robot-server` + virtual motor controller via `ahc-sim ot2` (`sim`) | Robot's HTTP `robot-server` on lab network (`robot`) | **`2026-10-29`:** dye dilution (tips, aspirate, dispense, mix, return & discard tips), human deck/tip/liquid checks, camera captures, dashboard emergency stop. | Auto-verify on real hardware; stop during `load_layout` homing; Labware Position Check (LPC) offsets (not applied). |

---

## Task Workspace & Vision Auto-Verify

Everything about a task lives in `<task>/.ahc/`:

```text
.ahc/
├── config.yaml          # confirmed device, cameras, auto-verify, tighter task limits
├── layouts/             # saved and human-confirmed deck layouts
├── protocols/           # your plate maps, volume tables, and protocol notes
├── runs/                # per-run JSONL audit logs + step-indexed camera captures
├── sim/                 # per-task OT-2 simulator state
├── state/deck.json      # digital twin state after the last mutating call (for continuation)
└── tips-left.json       # real hardware: tips that may still be mounted across crashes/stops
```

![Task folder .ahc layout and JSONL run log with live server refusal](docs/assets/workspace-log.png)

**Opt-in Cameras & Auto-Verify:** When cameras (`mac` via AVFoundation/ffmpeg or `robot` for the OT-2 built-in camera) are configured on real hardware, AHC aligns captures to calibrated slot maps and plate grids, measures image quality directly, and builds `physical_world_context` without opaque numeric scores. After building an agreement streak in shadow mode (`propose_verdict`), opted-in check types can transition to `agent_verdict` — while any failure, low confidence, or recovery/go-ahead step always stays with the person. *(Auto-verify is implemented and tested in simulation; not yet run on a real robot.)*

![Physical world context and opt-in auto-verify flow](docs/assets/vision-auto-verify.png)

---

## Documentation

| Guide | What it covers |
|---|---|
| **[Real Hardware, Bring-Up & Calibration](docs/real-hardware.md)** | Hardware & VENUS calibration, shared real-robot rules, `confirm_config` & `AHC_BACKEND=sim`, OT-2 (`ahc-sim`, `ahc-smoke`, agent lockdown), STARlet (USB host bridge, `recover_tips`). |
| **[Cameras, Visual Calibration & Auto-Verify](docs/vision-and-calibration.md)** | Mac & OT-2 cameras, live dashboard camera tab, slot maps & quality thresholds, `/calibration` (slots + 4-corner plates), `physical_world_context`, shadow mode, auto-verify. |
| **[Emergency Stop & Recovery](docs/emergency-stop.md)** | Dual-layer stop architecture, `ahc-estop` CLI & ack files, per-device stop limits, Claude Code hook allowlist, safe release & tip recovery. |
| **[Dashboard, Demo & Other MCP Clients](docs/dashboard-and-clients.md)** | Live dashboard (2D/3D/Cameras/view-only), `ahc-demo`, operator CLI commands (`uv run` / `uvx`), Claude Code live feed, using AHC with Codex / other MCP clients. |

---

## Known Limits

- **First runs only — not a formal validation:** Real-instrument runs happened once or a few times with a person on site; volumes are **commanded** (digital twin), not physically measured.
- **Emergency stop does not interrupt a command in flight:** On both real OT-2 and real STARlet, the instrument finishes its active command before halting. **The power switch is the immediate stop.**
- **`load_layout` moves hardware before the deck check:** It homes the OT-2 and initializes the STARlet (channels, 96-head, iSWAP, autoload) before `deck_matches_layout`.
- **Plans and pending checks live in server memory:** A new server session (`--resume`, `/mcp` reconnect) forgets the active plan and pending checks and requires reloading/re-checking the deck. Config, layouts, run logs, and `.ahc/tips-left.json` persist on disk.
- **Digital twin ≠ physical ground truth:** After a stop or unknown outcome on real hardware, the person must inspect tips and wells before continuing.
- **No authentication on the OT-2 robot-server:** Lock down the agent's tools (`--permission-mode default --disallowedTools Bash WebFetch`) so it cannot bypass AHC.
- **Timeouts & single-device server:** Slow robot calls queue behind the active call (up to 10 s for AHC HTTP calls, 30 s+ for liquid moves/stops), while the emergency-stop watcher keeps running off-loop. Claude Code has a 30 s first-start MCP timeout while `uv` downloads (reconnect via `/mcp` if slow). One device per server; conflicting `AHC_DEVICE` reports `device_conflict`. Live agent chat text on the dashboard is Claude Code only.

---

## Development

```bash
uv sync
uv run pytest                    # real-OT-2 and real-STARlet paths run against local fakes
claude --plugin-dir .            # test this checkout as a Claude Code plugin
claude plugin validate .
```

Optional live-simulator test env vars:
- `AHC_TEST_OT2_PORT=<port>` — run tests against a live `ahc-sim ot2` (fails instead of skipping if unreachable).
- `AHC_TEST_OT2_CHECKOUT=<path>` — also run the multi-simulator startup test.

| Path | What it is |
|---|---|
| `src/ahc/server.py` | MCP server, tool definitions, session & lifecycle orchestration |
| `src/ahc/core/` | Capability layer, layouts, 2D deck map, digital twin state, errors |
| `src/ahc/devices/` | Adapter interface, device description files (`starlet.md`, `ot2.md`), brand adapters (`hamilton/`, `opentrons/`), USB bridge (`star_bridge.py`), `ahc-sim ot2` |
| `src/ahc/workspace/` | Task folders: config, limits, layouts, references, emergency stop (`ahc-estop`), per-robot `flock` |
| `src/ahc/verification/` | Verification checks, human prompts, motion gate |
| `src/ahc/cameras.py`, `livecam.py` | Mac (AVFoundation/ffmpeg) & OT-2 camera capture and live streaming |
| `src/ahc/vision.py`, `vision_context.py`, `vision_points.py`, `calibration.py` | ORB/RANSAC slot alignment, sharpness/resolution gates, `/calibration` state & 4-corner plate grids |
| `src/ahc/physical_world.py`, `instrument_context.py`, `auto_verify.py` | Multi-source physical-world confidence interface and opt-in auto-verify gate |
| `src/ahc/plan.py`, `timing.py`, `records.py`, `discovery.py` | Plan progress, step timing breakdown, JSONL run logs, mDNS robot discovery |
| `src/ahc/smoke.py`, `examples.py` | `ahc-smoke` (staged OT-2 bring-up) and `ahc-demo` fixed serial-dilution protocol |
| `src/ahc/viz/` | Live dashboard (`dashboard.py`, `calibration.py`, `stopbar.py`), 3D viewer embed, `ahc-demo` |
| `.claude-plugin/`, `skills/`, `hooks/` | Claude Code plugin manifest, `ahc:lab-hardware` skill & patterns, emergency-stop & agent-feed hooks |
| `docs/` | Detailed user/operator guides and README visuals (`docs/assets/`) |

---

## License

MIT; see [LICENSE](LICENSE).
