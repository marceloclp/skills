---
name: print-it
description: Start a 3D print on a Bambu Lab printer, including Marcelo's P2S. Use for requests like "print this", "send it to the printer using A4", or "retry the print". Select the requested AMS spool, use Bambu Studio when needed, and verify startup on the printer.
---

# Print It

Start one copy of the requested plate unless the user specifies otherwise. A request to prepare a profile, estimate a print, or upload only ends at that step. A request to write or test this skill never starts a printer.

## Identify the plate and spool

- Resolve "it" from the latest approved design and variant. In `oh-my-printer`, check the model's README and `models/<model_name>/profiles/pr_<profile_name>_<model_name>.3mf`. Match the geometry, revision and selected plate. A similarly named older profile may have a different footprint or tilt.
- Use the Bambu printer MCP tools for live information. Read `counterpart_printer_info`, `get_printer_status` and `get_printer_filaments`. Record the previous job name and state for comparison. Check the printer, installed nozzle, plate and current job. Inspect a fresh `camera_snapshot` for a clear bed. Resolve uncertainty about a part left on the plate before starting. Never interrupt an existing print to make room.
- Match the user's AMS label to the **live** tray entry. On this P2S, A4 was `ams_id=0`, `tray_id=3`, `slot=3`. Use the reported mapping on each run. A4 can contain a different material next time. Check loaded state, material, color and available quantity against the estimate. Preserve the requested slot even if an automatic match prefers another spool.
- A print request authorizes that job. Ask only for a missing decision, unresolved physical condition or required human confirmation. Never substitute a different plate, printer or spool silently.

## Prepare and check the file

1. Inspect a sliced file with `inspect_print_file` using the actual printer model, nozzle and bed. Check the selected plate, job preview, material profile, filament positions and estimates. MCP plate indices start at zero. Use `list_3mf_plates` when needed.
2. If the file needs slicing or has a different material profile, use `slice_stl` on the source mesh or project with the matching process template and the tray's resolved filament profile. PLA Basic and PLA Matte use different profiles. Preserve orientation, scale, walls, infill, supports and layer height. For an OpenSCAD source, render the selected variant to a temporary STL first. Keep the original file intact.
3. Review the slice and warnings using `design_guidance` with `name="fdm_after_slice"`. Verify critical features such as open Gridfinity magnet pockets. Check filament usage and time, then run `resolve_3mf_ams_slots` on the actual file to send. Verify every used filament position. If the user specified one slot for a multicolor job, resolve any missing mappings first.

## Send once

Use the user's preferred method. Otherwise prefer the printer MCP when available. Read `counterpart_print_route` and use the configured connection. For `print_3mf`, supply the sliced file, actual model, plate index, bed, nozzle and explicit AMS slots. For a single filament confirmed in A4 at slot 3, use `use_ams=true`, `ams_slots=[3]`, `auto_match_ams=false`. For upload only, use `upload_file` with `print=false`.

### Bambu Studio on Windows

Use the `computer-use` skill for the installed app when requested or when MCP cannot dispatch. Use MCP for read-only telemetry alongside Studio.

- If MCP reports an unexplained HMS code, inspect **Device → Status**, **Assistant (HMS)**, the live camera and printer telemetry. On this P2S, MCP previously blocked on `0500-0600-0002-0070` while Studio showed no actionable alert and accepted the job. Reassess the current state each time. Respect hardware faults, required inspections and safety prompts. Do not clear errors or claim a human inspection just to get past a check.
- Open the requested 3MF with **Ctrl+O**. A short, unique job name helps distinguish it from the previous print. A temporary copy can preserve the original project. Confirm the file name, visible geometry, P2S nozzle, plate and filament. If Studio opens **Prepare** with **Print plate** disabled, choose **Slice plate**. Review the new preview and estimates since Studio can re-slice even a file named `.gcode.3mf`.
- Choose **Print plate**. Let the printer list populate, select the intended P2S and check the visible **A4** label or other requested tray in the filament selector. Confirm the selected plate and calibration options. Leave suitable existing settings in place. Click **Send** once. Studio may use its cloud service. Honor any local-only constraint.
- If Studio reports a failure, expand **Check the reason**. For a confirmed timeout such as `-3010` with curl 28, first check for acceptance as described below. If the transfer failed and the printer still shows the old finished job with no pending copy, use **Cancel** in the failed transfer dialog, wait for reconnection, verify the tray again and retry once. Never cancel a printer job as part of this recovery.

## Verify the outcome

Check `get_printer_status` or `counterpart_print_progress` after sending, after any ambiguous response and before switching methods. Match the new job name or ID, plate and AMS mapping. For A4 on the first AMS, the observed mapping was `ams_mapping=[3]` or `ams_mapping2=[{"ams_id":0,"slot_id":3}]`.

- **PREPARE** means the printer accepted the job. Continue checking without resending. An old layer count can persist during this stage.
- **RUNNING** or **printing** for the matching job confirms startup. Report the job, confirmed tray, current phase and remaining time. Heating at layer zero counts as startup. Only claim first-layer deposition after visual verification. Follow any requested camera assessment steps if monitoring.
- A timeout, an upload receipt or a progress bar alone cannot establish startup. If acceptance is uncertain, check Studio's queue and live status before any retry. If the job is pending or active, never send a duplicate. If a fault persists or the outcome cannot be resolved, report the exact blocker and whether the file was sent.
