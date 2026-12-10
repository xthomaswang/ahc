# Dashboard, Demo, CLI Commands & Other MCP Clients

> [Back to README](../README.md) · [Real Hardware & Calibration](real-hardware.md) · [Vision & Camera Calibration](vision-and-calibration.md) · [Emergency Stop](emergency-stop.md)

---

## 1. Live Dashboard

You do not need to start the dashboard manually during an agent session: the agent calls `open_dashboard`, which serves the UI directly from the MCP server on `127.0.0.1:8770` (or the next free local port) and opens it in your browser. It stops automatically when the server exits, and its URL is listed in `lab_overview.dashboard`.

Each dashboard belongs to **one task folder** and displays its absolute path in both the page title and the stop bar. From top to bottom it shows:

1. **Emergency stop bar** — red stop button, release control, and (when engaged) one status line per AHC server in the task folder plus whether the robot confirmed its run stopped.
2. **Agent panel** — what the agent was asked, what it is currently doing, the plan checklist with step timing and progress, and any checks waiting for your verdict.
3. **Deck setup card** — pinned and highlighted at the top until the deck check passes, with up to three tabs:
   - **Top view (2D):** orientation as you stand in front of the robot (front at bottom, left on left) showing slots or tracks/carriers/sites, labware names/types, liquid volumes, tip states (`fresh` / `returned` / `empty`), and well `A1`. On a Hamilton STARlet, `site 0` is the front-most site and each site also shows its **VENUS position** (numbered from the back). Default tab until the deck check passes.
   - **3D live:** embeds PyLabRobot's live 3D viewer of the digital twin (not a camera image; clearly labeled as such on real hardware). Default tab after the deck check passes (your manual tab choice is preserved).
   - **Cameras:** shown when cameras are configured on real hardware (see [Live Camera View](vision-and-calibration.md#2-live-camera-view)).
4. **Run status & deck state** — task folder, config, layout, motion gate, last hardware event, plate/reservoir volumes, estimated concentrations (digital twin estimate assuming complete mixing with `stock = 1`, not physical measurements), and tip states (returned tips are never shown as fresh).
5. **Hardware call log** — every call, refusal, check, and duration, newest first.

![PyLabRobot 3D digital twin view of a Hamilton STARlet deck](assets/digital-twin-3d.jpg)
*PyLabRobot's 3D digital twin embedded inside the dashboard's **3D live** tab.*

### View-only dashboard (for audiences & demos)

Anyone with access to the control dashboard can click **Release** or **Pause auto**. To display a run safely to an audience, open a **view-only** dashboard alongside your control page:

- Ask the agent to call `open_dashboard(view_only=true)`, or
- Run `ahc-dashboard --view-only`.

It serves the same live view on the next free port with **no stop/release/pause buttons**, no release token, and rejects every `POST` request with `403`. Control and view-only dashboards reuse only their own kind. Captures are not rendered on the main run page.

### Standalone dashboard & 3D viewer options

```bash
uv run --project <repo> ahc-dashboard           # follows this folder's newest active run log
uv run --project <repo> ahc-dashboard --view-only
```

- When the MCP server opens the 3D viewer (`open_dashboard`), it writes `.ahc/state/view.json` (URL + server PID, removed on exit) so a standalone `ahc-dashboard` can also embed it. (Note: live camera streams and the `/calibration` page are served only by the MCP server's own dashboard.)
- Pass `--view` to `ahc-mcp` (or run `AHC_VIEW=1 claude`) to also open the 3D viewer in its own browser tab when a layout loads.

### Live agent text feed (Claude Code)

In Claude Code, AHC's plugin hooks copy the user's request, agent messages, tool names, and final answers into `.ahc/agent-feed.jsonl` inside the task folder (starting from the first AHC tool call) so the dashboard's agent panel updates live. For non-AHC tools, **only the tool name** is recorded — never shell commands or file contents. Set `AHC_FEED=0 claude` to disable it.

![Task workspace .ahc directory and JSONL run log](assets/workspace-log.png)
*Every task stays isolated in `.ahc/` with structured JSONL logs for every call, refusal, check, and agent decision.*

---

## 2. Scripted Demo (`ahc-demo`)

`ahc-demo` runs a fixed 1.5-fold serial dilution (`src/ahc/examples.py`) through the AHC server with the dashboard and 3D viewer. It demonstrates the server, safety checks, and visualization (not AI agent planning):

```bash
ahc-demo --backend sim                          # simulated Hamilton STARlet + dashboard + 3D view
ahc-demo --backend sim --device opentrons.ot2   # requires `ahc-sim ot2` running in this folder
```

---

## 3. Terminal Commands for the Person

AHC ships five operator CLI commands alongside `ahc-mcp`: `ahc-dashboard`, `ahc-estop`, `ahc-sim`, `ahc-smoke`, and `ahc-demo`.

When installed as a Claude Code plugin, these commands are not added to your shell `PATH`. Run them using any of:

```bash
# From the plugin install directory (server hints print the exact path to ahc-sim; others sit beside it)
uv run --project <plugin-checkout> <command>

# From a local git clone
uv run --project <clone> <command>

# Without a local clone
uvx --from git+https://github.com/xthomaswang/ahc <command>
```

---

## 4. Other MCP Clients (Codex, pi, etc.)

All device limits, motion gates, tip tracking, and run logging live inside the MCP server, so any MCP client works the same way — just start `ahc-mcp` in the task folder:

```bash
uvx --from git+https://github.com/xthomaswang/ahc ahc-mcp --backend sim
```

- Pass `--backend sim` (or set `AHC_BACKEND=sim`) to force simulation. Omit it (or pass `--backend config`) to follow `.ahc/config.yaml`, including real hardware.
- **Approval dialogs:** `confirm_config` and `record_verdict` carry a flag that causes Claude Code to prompt the person on every call. Other MCP clients ignore that flag — only the client's own tool-approval settings stand between the agent and those calls (including the session go-ahead). AHC's server instructions direct agents in non-dialog clients to ask in chat first.
- **Dashboard feed:** Non-Claude clients still display their plan, step progress, reported decisions, and hardware calls on the dashboard, but not live chat text. Steps tick off when the agent advances to the next step (a few seconds after a step completes).
