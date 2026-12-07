# FANUC PMC Programmer — Agentic AI Skill Template

An open-source, modular Agentic AI Skill template designed to teach LLM agents (such as Claude Code, Cursor, Windsurf, or custom file-based agents) how to write, modify, and debug **FANUC PMC Ladder logic** for **Series 30i / 31i / 32i-B** CNCs using the mnemonic export/import format (`.MEM`) compatible with **FANUC Ladder III**.

## Architecture (Progressive Disclosure)

To keep the main context lightweight while allowing companies or individual engineers to add extensive machine-specific standards, this skill uses a **Progressive Disclosure** layout:

```text
fanuc-pmc-programmer/
├── SKILL.md                            # Core agent instructions, .MEM syntax rules, and routing index
├── references/                         # On-demand technical documentation & company standards
│   ├── 01_memory_map.md                # R, D, E, K memory allocation, free ranges, 
│   ├── 02_coding_standards.md          # Naming conventions, LEVEL 1 vs LEVEL 2 rules, edge/stack style
│   ├── 03_alarms_and_hmi.md            # Standard/custom alarms, diagnostics, reset/re-arm & HMI/MMI interface
│   ├── 04_safety_and_interlocks.md     # safety doors, axes/spindles interlocks
│   └── 05_sub_instructions.md          # Quick reference for FANUC functional instructions (SUB)
├── fb_library/                         # Catalog of reusable company Function Blocks ($FB_DEF)
│   ├── README.md                       # Index of available FBs and usage guidelines
│   ├── motion_axes.mem                 # $FB_DEF interfaces and call examples for axes/spindles
│   ├── pneumatic_hydraulic.mem         # $FB_DEF interfaces and call examples for valves, clamps, cylinders
│   └── fieldbus_devices.mem            # $FB_DEF interfaces and call examples for drives, encoders, remote I/O
└── templates/                          # Boilerplate .MEM files ready to be cloned and populated
    ├── template_subprogram.mem         # Clean subprogram (SP) skeleton with %@3-D header and SPE footer
    └── template_m_code.mem             # Standard M-code decoding and FIN handshake pattern
```

## Recommended Workflow with FANUC Ladder III

*FANUC Ladder III* requires the complete ladder structure (`LEVEL1`, `LEVEL2`, and subprograms) when converting mnemonics back into a project (`Tool -> Source Program Convert...`). Importing a standalone `SP` file will trigger warning `W-4122` and will not register the subprogram in the project tree.

1. **Export the Full PLC:** In *FANUC Ladder III*, go to **Tool -> Mnemonic Convert...** and export the complete ladder program to a `.MEM` file.
2. **Provide the `.MEM` to the Agent:** Attach the exported `.MEM` file (or reference its path) and describe the logic you want to add or modify.
3. **Review & Re-import:** The agent will inspect existing `P` numbers, registers, and `LEVEL2` calls, insert the new logic in the exact position, and return the updated `.MEM` file ready for **Tool -> Source Program Convert...** (make sure *Initialize source programs before conversion* is unchecked if merging).

## How to Customize & Use

1. **Install the Skill:** Copy the `fanuc-pmc-programmer/` folder into your AI agent's skills directory (e.g., `.claude/skills/fanuc-pmc-programmer/`).
2. **Fill in `[TO BE COMPLETED]` Sections:** Populate the markdown files inside `references/` with your project's memory maps, naming conventions, and alarm rules.
3. **Add Your Function Blocks:** Export your standard Function Blocks from *FANUC Ladder III* in mnemonic format and paste their `$FB_DEF` blocks into `fb_library/`.
4. **Prompt the Agent:** Ask the agent to generate or edit a specific subprogram (e.g., *"Create a new subprogram P4993 in LEVEL 2 to manage a pneumatic clamp with open/close timeout alarms, using auto-allocated local variables"*).

## License

MIT License — Free to use, modify, and distribute for personal or commercial automation projects.
