# Alarms, Diagnostics, Operator Messages & HMI Interface

> **Instructions for Maintainers:** Customize this file for the specific PLC/PMC project being analyzed. Document the actual alarm/diagnostic mapping, how alarms and messages are displayed, and all project-specific reset or re-arm signals. Do not assume that the project uses the FANUC standard `A` alarm area.

## 1. Alarm / Diagnostic Area Mapping

Identify how the project requests and displays alarms. FANUC's standard PMC alarm interface uses the `A` area, but a machine may instead use a custom area, a custom HMI interface, or a combination of standard and custom signals. Verify the mapping in the project source and machine documentation before generating or changing logic.

| Purpose | Area / Address Range | Trigger / Encoding | Display or Machine Behavior |
| :--- | :--- | :--- | :--- |
| Standard FANUC PMC alarms, if used | `[TO BE COMPLETED]` | `[TO BE COMPLETED: e.g., one bit per alarm]` | `[TO BE COMPLETED]` |
| Custom alarms / diagnostics | `[TO BE COMPLETED: area and range]` | `[TO BE COMPLETED: bit, word, code, or other format]` | `[TO BE COMPLETED: CNC screen, HMI, cycle stop, etc.]` |
| Warnings / messages without cycle stop | `[TO BE COMPLETED]` | `[TO BE COMPLETED]` | `[TO BE COMPLETED]` |
| Alarm text or code lookup source | `[TO BE COMPLETED: table, HMI, CNC configuration, etc.]` | `[TO BE COMPLETED]` | `[TO BE COMPLETED]` |

If the project does not use the standard `A` alarm area, document the actual custom diagnostic area and explain how its signals are interpreted. If both standard and custom mechanisms are used, document each separately and state which alarm types use each mechanism.

## 2. Alarm Latching, Reset, and Re-arm Behavior

Describe the complete lifecycle of an alarm. Distinguish clearing the fault condition, acknowledging/resetting the alarm, and re-arming the machine for operation; these may be separate actions or signals.

* **Set / latch condition:** `[TO BE COMPLETED: what sets the alarm and whether it is latched]`
* **Fault-clear condition:** `[TO BE COMPLETED: what must become healthy before reset is accepted]`
* **Reset / acknowledge signal:** `[TO BE COMPLETED: symbolic name, address, source, and behavior]`
* **Re-arm / enable signal:** `[TO BE COMPLETED: symbolic name, address, source, and behavior, if applicable]`
* **Reset style:** `[TO BE COMPLETED: momentary pulse, rising edge, maintained level, or other]`
* **Reset prerequisites and scope:** `[TO BE COMPLETED: mode, stopped state, safety conditions, per-alarm or global]`
* **Restart behavior:** `[TO BE COMPLETED: whether reset permits automatic restart or requires a separate start command]`

Document all project-specific reset or re-arm signals here. Do not substitute a generic FANUC reset, HMI reset, or start signal unless the project logic explicitly uses it for that purpose. Include relevant interlocks and state whether reset clears only the alarm indication or also changes machine state.

## 3. HMI / MMI Exchange Interface

* **Operator panel buttons / selectors:** `[TO BE COMPLETED: memory range and signal direction]`
* **Status LEDs / lamps:** `[TO BE COMPLETED: memory range and signal direction]`
* **Custom HMI data words (counters, timers, states):** `[TO BE COMPLETED: memory range, format, and meaning]`
* **Alarm text / code exchange:** `[TO BE COMPLETED: interface and lookup mechanism]`

## 4. Project `.MEM` Examples

Replace the placeholders with representative rungs from the actual project. Include alarm trigger/latch and reset or re-arm logic, especially when it uses custom signals or differs from the standard `A`-area pattern.

```text
(*
[TO BE COMPLETED: Paste the actual .MEM rung(s) for alarm set/latch,
fault-clear, reset/acknowledge, and re-arm. Preserve signal names and
addresses from the project, and explain any non-obvious sequencing.]
*)
```

## 5. Verification Notes

* Confirm whether the standard FANUC `A` alarm area is used, unused, or used alongside a custom diagnostic area.
* Record actual addresses, signal direction/source, display behavior, and cycle-stop behavior; do not infer missing mappings.
* Verify reset and re-arm semantics from the logic, including edge/level behavior, prerequisites, and whether a separate start command is required.
