# Cameras, Visual Calibration & Auto-Verify

> [Back to README](../README.md) · [Real Hardware & Calibration](real-hardware.md) · [Emergency Stop](emergency-stop.md) · [Dashboard & Clients](dashboard-and-clients.md)

Cameras are **opt-in** on real hardware. When no cameras are declared in `.ahc/config.yaml`, none of this subsystem is active. When enabled, cameras provide visual evidence for human checks, live dashboard monitoring, structured physical-world coverage (`physical_world_context`), and optional opt-in auto-verification.

![Physical world context and auto-verify pipeline](assets/vision-auto-verify.png)

---

## 1. Camera Setup & Capture

Declare cameras in `.ahc/config.yaml` (or let the agent write them with `configure_devices(cameras=[...])`; omitting `cameras` keeps existing entries, `[]` removes them). Camera configuration is part of the confirmation digest — any change requires `confirm_config`.

```yaml
cameras:
  - {name: top, device: "USB Camera"}                                                # source defaults to mac
  - {name: side, device: "Intel(R) RealSense(TM) Depth Camera 435 with RGB Module RGB"}
  - {name: deck, source: robot, device: ot2}                                         # OT-2 built-in camera
```

### Supported camera sources

| Source | How it works | Requirements & notes |
|---|---|---|
| `mac` (default) | Captures from a camera attached to this Mac via AVFoundation (`ffmpeg -f avfoundation -list_devices true -i ""`). | Requires macOS + `ffmpeg` (`brew install ffmpeg`). Unknown names return `camera_not_found` with available devices; missing macOS/ffmpeg returns `camera_unavailable`. macOS prompts once for camera access on the terminal app running Claude Code. |
| `robot` | Requests a frame from a real OT-2's built-in camera (`GET /camera`, then `POST /camera/picture`, 640×480, ~3 s, 15 s timeout). | `device` must match a real OT-2 ID in config (`config_invalid` otherwise). Must be enabled in the Opentrons App (`camera_disabled` if off; AHC never modifies robot settings). Never captures during motion (waits up to 30 s, else `robot_busy`; frames crossing motion start are discarded). USB cameras plug into the Mac, not the robot. |

### Taking and storing captures

The agent calls `capture(label, plan_step=None, cameras=None, final=False)` to grab one frame per camera (returned inline at ≤ 1280 px wide, with full-size JPEGs saved next to the run log):

```text
.ahc/runs/<run id>.jsonl
.ahc/runs/<run id>/
├── 0_preset/                  # captures before any plan step
├── <k>_<step text>/           # captures during plan step k
└── <N+1>_results/             # final=true (N = plan step count)
    ├── <camera>_<HHMMSS>.jpg
    └── captures.jsonl         # one JSON line per image: time, camera, device, file, label, plan_step, final
```

![Real OT-2 overhead camera capture](assets/ot2-deck-camera.jpg)
*Overhead camera view of a real Opentrons OT-2 deck after a dye dilution run.*

Key rules for captures:
- **Evidence attachment:** `verify(..., images=[...])` stores capture paths under `evidence.camera` (also visible via `list_checks` and the run log). On real hardware, the person still judges unless auto-verify applies.
- **Real hardware only:** Refused in simulation (`camera_not_in_simulation`).
- **Works during emergency stop:** Capturing moves nothing, so the Claude Code stop hook (`hooks/estop-guard.sh`) allows `capture` while stopped.
- **Local privacy:** Images stay on your computer, unmasked and never uploaded by AHC (your MCP client displays them to its model).

---

## 2. Live Camera View

When cameras are configured on real hardware, the server's dashboard (`open_dashboard`, both control and view-only pages) adds a **Cameras** tab to the **Deck setup** card (`Top view (2D)` | `3D live` | `Cameras`):

- Displays one panel per camera with latest frame, frame age (`"3 s ago"`), status (live, paused during motion, or error), and a **slot boxes** overlay toggle.
- **On-demand streaming:** Frames are produced only while the tab is visible and the browser tab is active (~1 fps ≤ 1280 px for Mac cameras; 1 frame / 5 s for OT-2 camera, paused during motion). Cameras stop automatically ~30 s after the last poll.
- **No "device busy" conflicts:** Each active Mac camera runs one persistent `ffmpeg` process; `capture` and `map_camera` pull the next frame newer than the request (and newer than the last motion) from it instead of reopening the device. The OT-2 camera shares one in-flight HTTP request between live view and `capture`.
- **View-only memory:** Live frames stay in memory, are never saved under `.ahc/runs/`, and cannot be passed as check evidence (`verify`, `propose_verdict`, `agent_verdict` require capture files). Served on `127.0.0.1` with Host/Origin checks (including during emergency stop). Unavailable in simulation or standalone `ahc-dashboard`.

---

## 3. Slot Maps & Quality Gates

A camera can carry a `slot_map` in `.ahc/config.yaml`: a reference image at `.ahc/cameras/<name>/reference.jpg` plus bounding boxes per visible deck slot (included in the confirmation digest and summary, e.g., `"usb ... (sees slots 1-9)"`).

1. Run `map_camera(camera)` on a clear deck — returns the reference image inline with the deck guide.
2. The agent proposes slot boxes via `map_camera(camera, slots={"2": [x0, y0, x1, y1], ...})` (boxes may extend past the frame edge; pass `view="side"` for side cameras where resolution stops at `slot`, or `tips:<component>` for a close-up tip region). This writes the config as pending confirmation and draws boxes on the reference.
3. The person fine-tunes or confirms boxes on the `/calibration` page (Section 4).

On every capture of a mapped camera, AHC aligns the capture to the reference (**ORB features + RANSAC homography**), warps and crops each slot (`<camera>_<HHMMSS>_slot<N>.jpg`), and measures image quality directly (never self-reported by the model). Thresholds calibrated on 16 real OT-2 captures ([`src/ahc/vision.py`](../src/ahc/vision.py)):

| Metric | Threshold | Effect if below threshold |
|---|---|---|
| Frame sharpness | `>= 12.0` | Whole frame marked `unclear` (out of focus or obstructed) |
| Alignment inliers | `>= 40` (and `>= 25%` of matches) | Camera flagged `needs_new_map` |
| Slot box visibility | `>= 50%` inside frame | Slot marked `unclear` |
| Slot crop sharpness | `>= 6.0` | Slot marked `unclear` |
| Slot resolution | `>= 0.8 px/mm` (or `>= 60 px` short side for side view) | Slot marked `unclear` |
| Well-level resolution | `>= 20 px` per well pitch | Caps level at `slot` instead of `well` |
| Tip region size | `>= 60 px` short side | `tips:<component>` region marked `unclear` |

Resulting per-slot observation levels:
- `unclear` — fails quality gate;
- `slot` — labware presence, type, and liquid colour can be judged;
- `well` — individual wells can be resolved (note: a 640 px OT-2 built-in camera often tops out at `slot`);
- `tip` — close-up `tips:<component>` region.

---

## 4. Visual Calibration Page (`/calibration`)

When cameras are configured on a **real robot**, `load_layout` is refused (`calibration_required`) until the person handles every camera in the current server session: **Save boxes** (calibrated), **Still right** (confirmed), or **Skip**. (Not required without cameras or in simulation.)

- Served by the MCP server's own dashboard (`open_dashboard`) with Host/Origin checks, release token, and the **EMERGENCY STOP** bar.
- While any camera is pending, `/` on the control dashboard redirects to `/calibration` (`/?page=run` opens the run page directly). The view-only dashboard never redirects, and standalone `ahc-dashboard` has no calibration page.

### Camera slot-box calibration

- Cameras without a slot map need `map_camera` from the agent first (or the person can skip them).
- The page takes a fresh snapshot (`Lab.snapshot`, not a capture or evidence) and runs ORB alignment against the reference image, reporting `"camera has not moved"`, `"camera moved about N px"` (drawing warped boxes where the deck sits now), or `"could not compare"` (warning only).
- Click **Still right** if accurate, or drag/resize boxes and **Save**:
  - **Save** replaces `reference.jpg` with the fresh frame and updates `.ahc/config.yaml` (requiring `confirm_config`), while **carrying over** the agent's `vision_record.json` agreement streak to the new maps digest.
  - **Still right** and **Skip** are per-session only (no config digest change, no confirmation dialog). A skipped camera still captures photos, but receives no vision analysis and contributes no coverage to `physical_world_context`.
- Any calibration change invalidates the previous `physical_world_context` and turns auto-verify off until `physical_world_context` runs again.

### Per-plate well-grid calibration (`request_plate_calibration`)

After `load_layout`, the agent can request well-level calibration for a plate or rack inside a calibrated camera's coverage:

```python
request_plate_calibration(labware="plate", camera="top", why="Verify individual well volumes", plan_step=3)
```

- Refused with `no_layout`, `unknown_labware`, `labware_not_in_slot`, `not_a_plate`, `not_covered_by_camera`, `no_slot_map`, `calibration_required`, or `camera_skipped` (also blocked during emergency stop; does not hold motion).
- On `/calibration`, the person clicks **four corner wells in order**: `A1` → `A12` → `H1` → `H12` on a 96-well plate (generally `A1`, last col of row A, first col of last row, last well). A perspective transform (`cv2.getPerspectiveTransform`) projects every well centre and radius onto the image (corners remain draggable; rotated plates work; mirrored order is refused).
- Well-level verification points (`liquid_present` at level `well`) use the calibrated grid and the `20 px/well` threshold; until calibrated, they stay uncovered.
- Plate calibration belongs to the loaded layout (stored in `.ahc/state/plate_calibration.json` and logged as `type: calibration`), resets on the next successful `load_layout`, and offers one-click **Still right** over earlier corners on reload. Session camera state lives in `.ahc/state/calibration.json` (never part of config digest).

---

## 5. Physical World Context & Shadow Mode

`physical_world_context()` aggregates independent observation sources and reports, per verification point, whether it is `covered`, `uncovered`, or `unclear` (no opaque numeric confidence score):

- **`vision_context`:** Calibrated cameras (slot maps, ORB alignment, sharpness & resolution gates).
- **`instrument_context`:** Built-in device sensors (`Adapter.sensor_report`). Currently OT-2 GEN2 reports none (`"OT-2: no tip or liquid sensors"`), and STARlet tip/LLD/pressure sensors are not yet wired as verification evidence.
- **Extensible interface:** Future sources (balances, plate readers, room sensors) implement the same interface in [`src/ahc/physical_world.py`](../src/ahc/physical_world.py).
- **Digital twin is never a source:** Tracked volumes and tip states represent *expectations*, not physical observations.

Verification points are derived automatically from the plan and layout:
- Every layout slot at level `slot` for `deck_matches_layout`;
- Targets declared via `report_decision(vision_points=[...])` at level `well` for `liquid_present` (requires plate calibration);
- `tips:<pipette>` at level `tip` for `tips_mounted`.

<details>
<summary>Example <code>physical_world_context()</code> JSON response</summary>

```json
{
  "vision_context": {
    "cameras": {
      "usb": {"status": "ok", "fresh": true, "frame_sharpness": 41.2, "alignment": {"ok": true, "inliers": 1109}}
    }
  },
  "instrument_context": {"device": "ot2", "observes": {}, "note": "OT-2: no tip or liquid sensors"},
  "points": [
    {
      "what": "slot:2", "level": "slot", "check": "deck_matches_layout", "declared_by": "derived",
      "status": "covered",
      "sources": [{"source": "vision:usb", "level": "well", "fresh": true, "covers": true}]
    },
    {
      "what": "tips:ot2.right", "level": "tip", "check": "tips_mounted", "declared_by": "derived",
      "status": "uncovered", "sources": [], "why": "no source observes it"
    }
  ],
  "physical_world_confidence": {
    "by_check": {
      "deck_matches_layout": {"status": "covered", "points": {"covered": 4, "uncovered": 0, "unclear": 0}, "sources": [{"source": "vision:usb", "level": "well"}]},
      "tips_mounted": {"status": "uncovered", "points": {"covered": 0, "uncovered": 2, "unclear": 0}, "sources": []}
    },
    "by_source": {"vision:usb": {"observes": 4, "covers": 4}},
    "all_confident": false
  },
  "suggestions": ["a camera with a 'tips:ot2.right' region (map_camera) close enough to see the tip: at least 60 px across, or an instrument with a tip sensor"],
  "checked_at": "2026-10-29T19:12:00"
}
```

</details>

### Shadow mode (`propose_verdict`)

Before trusting auto-verify, the agent builds a track record in **shadow mode**: while a check waits for the person, the agent calls `propose_verdict(check_id, verdict, images, per_point)` (passes nothing). When the person's verdict arrives, AHC updates `.ahc/state/vision_record.json` per check type (`agree_streak`, `total`, `disagreements`):
- Any disagreement or `unclear` judgment resets `agree_streak` to 0.
- Any agent `map_camera` change resets all streaks (the person's own `/calibration` save preserves them).

---

## 6. Auto-Verify (Opt-In, Per Check Type)

```mermaid
flowchart LR
    A["verify() called"] --> B{"All 7 server-side<br/>gates satisfied?"}
    B -- "Yes" --> C["verify returns auto: true + crops<br/>Agent calls agent_verdict()"]
    C -- "verdict = pass" --> D["Check passes<br/>(judged_by: agent (auto, cameras))"]
    C -- "fail / unclear / gate lost" --> E["Handed back to person<br/>Motion remains held"]
    B -- "No (auto_off reason)" --> E
```

Enable auto-verify in `.ahc/config.yaml` (or via `configure_devices(auto_verify={...})`; `{}` disables it). It is part of the confirmed config and persists across sessions:

```yaml
auto_verify:
  checks: [deck_matches_layout, liquid_present]   # allowed: deck_matches_layout, liquid_present, tips_mounted
  min_streak: 5                                   # integer >= 1 (default 5)
```

A check is eligible for `agent_verdict` **only when every single condition holds** (all measured by AHC, never self-reported):
1. Check type is listed in `auto_verify.checks`.
2. Auto-verify is not paused (dashboard **Pause auto** writes `.ahc/auto-pause.json`; control page only — view-only returns `403`).
3. No emergency stop is engaged (`physical_world_context` is allowed while stopped; `agent_verdict` is denied).
4. It is **not** a post-stop/restart recovery check of all pipettes.
5. Every verification point of every check type listed in `auto_verify.checks` is `covered` in `physical_world_confidence` by sharp, aligned captures **newer than the last motion** (one uncovered/unclear point of a listed type disables auto for all checks with `auto_off: "low vision confidence: ..."`).
6. The check has verification points of its own.
7. The agent's shadow-mode `propose_verdict` streak for that check type has reached `min_streak` consecutive agreements with the person (auto verdicts themselves do not increment the streak).

If `agent_verdict` passes, the check passes (`judged_by: agent (auto, cameras)`), images are archived, and the motion gate opens. Any fail, unclear judgment, or lost condition hands the check back to the person with motion still held (an auto-fail is never recorded).

### Always reserved for the person

Even with auto-verify enabled, these actions **never** become automatic:
- Config confirmation and per-session go-ahead (`confirm_config`);
- Homing / initialization go-ahead;
- Recovery checks after an emergency stop, unknown outcome, or restart;
- Releasing an emergency stop.

The dashboard displays run-level auto status, an `AUTO` badge per authorized check type (or why it is off), the **Pause auto** button, and a full review log of every auto verdict with timestamps, images, and notes.
