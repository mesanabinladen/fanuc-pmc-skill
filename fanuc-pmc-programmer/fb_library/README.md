# Company Function Block (`$FB_DEF`) Library

> **Instructions for Maintainers:** List all reusable Function Blocks available in your standard PMC template. When the user requests functionality covered by one of these FBs, the AI agent will read the corresponding `.mem` file and use the exact `$FB_DEF` signature.

---

## Available Function Blocks

| FB Type Name | File Location | Functional Description |
| :--- | :--- | :--- |
| `[TO BE COMPLETED]` | `fb_library/motion_axes.mem` | e.g., Asynchronous PMC axis positioning control |
| `[TO BE COMPLETED]` | `fb_library/pneumatic_hydraulic.mem` | e.g., Double-acting cylinder / clamp with reed switches |
| `[TO BE COMPLETED]` | `fb_library/fieldbus_devices.mem` | e.g., Profinet VFD / Inverter control block |

---

## How to Add a New Function Block

1. In **FANUC Ladder III**, export a rung containing a call to the Function Block in mnemonic `.MEM` format.
2. Copy the block from `$FB_ARGIN` through `$END_FB_ARGOUT` (including the full `$FB_DEF` block).
3. Paste it into the appropriate `.mem` file in this folder with a descriptive comment header `(* ... *)`.
4. Register the FB in the table above.
