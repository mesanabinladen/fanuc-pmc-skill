# FANUC PMC Programmer — Agentic AI Skill Template

An open-source, modular skill that helps AI agents such as Claude Code, Cursor, Windsurf, and custom file-based agents write, modify, and debug **FANUC PMC ladder logic** for **Series 30i / 31i / 32i-B** CNCs. It works with the mnemonic export/import format (`.MEM`) used by **FANUC Ladder III**.

## What's Included

The skill uses **progressive disclosure**: core instructions live in `SKILL.md`, while project-specific references and examples are read only when needed.

```text
fanuc-pmc-programmer/
├── SKILL.md
├── references/
│   ├── 01_memory_map.md
│   ├── 02_coding_standards.md
│   ├── 03_alarms_and_hmi.md
│   ├── 04_safety_and_interlocks.md
│   └── 05_sub_instructions.md
├── fb_library/
│   ├── README.md
│   ├── motion_axes.mem
│   ├── pneumatic_hydraulic.mem
│   └── fieldbus_devices.mem
└── templates/
    ├── template_subprogram.mem
    ├── template_m_code.mem
    ├── export_subprogram.bat
    └── import_subprogram.bat
```

## Choose a Workflow

Use the **full `.MEM` workflow** when a change affects `LEVEL1`, `LEVEL2`, multiple subprograms, or their call order. Use the **single-subprogram CLI workflow** when changing one subprogram without changing the surrounding call structure.

### Full `.MEM` Workflow

FANUC Ladder III's GUI source conversion expects the complete ladder structure (`LEVEL1`, `LEVEL2`, and subprograms). Importing an isolated `SP` file through this GUI workflow may produce warning `W-4122` and fail to register the subprogram in the project tree.

1. In *FANUC Ladder III*, select **Tool -> Mnemonic Convert...** and export the complete ladder to a `.MEM` file.
2. Provide the `.MEM` file to the agent and describe the requested change.
3. Review the updated file, then use **Tool -> Source Program Convert...** to import it. If merging into the existing project, leave *Initialize source programs before conversion* unchecked.

### Single-Subprogram CLI Workflow

The batch scripts in `templates/` use *FANUC Ladder III*'s `Fladder.exe` command mode to export or import a single subprogram directly in a `.LAD` project. This is separate from the GUI source-conversion workflow above.

**Requirements:** Windows, *FANUC Ladder III* installed, and `Fladder.exe` available in `PATH` or a standard installation folder. Close the Ladder III GUI before running either script.

1. **Export the existing subprogram** for the agent:
   ```bat
   templates\export_subprogram.bat "C:\Projects\MyProject.LAD" P123
   ```
   The script writes the mnemonic file to `exported_mem\` beside the `.LAD` file (for example, `C:\Projects\exported_mem\P123P123`). Use `ALL` instead of `P123` to export the full ladder. You can also drag a `.LAD` file onto the script; it will prompt for the subprogram or `ALL`.
2. **Have the agent modify the exported mnemonic file.** For a single program, the file is named using the `PnPn` convention (for example, `P123P123`). The export log is saved beside the `.LAD` file; the temporary `temp_cli\` folder is removed after you dismiss the log.
3. **Import the updated subprogram** into the project:
   ```bat
   templates\import_subprogram.bat "C:\Projects\exported_mem\P123P123" "C:\Projects\MyProject.LAD"
   ```
   The importer stages the mnemonic in the project's temporary `temp_cli\` folder and creates a timestamped backup in `backup_lad\` beside the `.LAD` file before conversion. You can also drag the mnemonic file onto the script; if it cannot find the target `.LAD` automatically, it prompts for its path.
4. **Review the conversion log and verify the result** in FANUC Ladder III before using the project. The import log is saved beside the `.LAD` file; the temporary folder is removed after you dismiss the log.

#### Manual CLI Import (Optional)

To import without the batch helper, save the mnemonic block as `P123P123` and create `import_cmd.txt`:

```text
FlOpen "YourProject.LAD"
MnemonicToSrc /warning=1 /file=.\P123P123
FlClose
End
```

With *FANUC Ladder III* closed, run the command from a working directory where `import_cmd.txt`, the `.LAD` project, and the mnemonic file paths in the script resolve correctly. Make a backup of the `.LAD` file first:

```bat
START /WAIT Fladder.exe /cmdfile=import_cmd.txt /cmdlog=import_log.txt
```

## Customize and Use the Skill

1. Copy the `fanuc-pmc-programmer/` folder into your agent's skills directory (for example, `.claude/skills/fanuc-pmc-programmer/`).
2. Complete the `[TO BE COMPLETED]` sections in `references/` with your machine or project's memory maps, naming conventions, and alarm rules.
3. Add your standard Function Blocks to `fb_library/` in mnemonic format, and register them in `fb_library/README.md`.
4. Ask the agent to create or modify a specific routine, providing the relevant `.MEM` or `.LAD` context. For example: *"Create subprogram P4993 in LEVEL 2 to manage a pneumatic clamp with open/close timeout alarms, using auto-allocated local variables."*

## License

MIT License — free to use, modify, and distribute for personal or commercial automation projects.
