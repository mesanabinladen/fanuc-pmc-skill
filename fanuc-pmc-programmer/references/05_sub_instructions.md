# Functional Instructions (`SUB`) Quick Reference

> **Instructions for Maintainers:** Add any company-specific `SUB` instruction patterns (e.g., `COMPB`, `MOVB`, `ROT`, `DSCH`, `CODB`, `TMR`, `CTR`) that the agent should follow.

---

## 1. Common FANUC `SUB` Instructions

| Mnemonic | Code | Description | Key Parameters |
| :--- | :--- | :--- | :--- |
| `TMR` / `TMRB` | `SUB 3` / `SUB 24` | On-delay timer | Timer No., Preset value |
| `CTR` / `CTRB` | `SUB 5` / `SUB 55` | Counter | Preset, Current value |
| `MOVB` / `MOVW` | `SUB 43` / `SUB 44` | Move byte / word | Source, Destination |
| `NUMEB` / `NUMEW` | `SUB 41` / `SUB 42` | Constant definition (Byte/Word) | Constant, Destination |
| `COMPB` / `COMPW` | `SUB 32` / `SUB 33` | Compare (Byte/Word) | Format, Value A, Value B |
| `ADD` / `SUB` / `MUL` / `DIV` | Various | Binary / BCD arithmetic | Operand 1, Operand 2, Result |

---

## 2. Project-Specific `SUB` Examples

```text
(*
[TO BE COMPLETED: Paste real .MEM examples of SUB instructions used in your projects, e.g., COMPB, MOVB, DSCH]
*)
```
