# Functional Instructions (`SUB`) Quick Reference

> **Instructions for Maintainers:** Add any company-specific `SUB` instruction patterns (e.g., `COMPB`, `MOVB`, `ROT`, `DSCH`, `CODB`, `TMR`, `CTR`) that the agent should follow.

---

## 1. Standard FANUC `SUB` Instructions

| Instruction | SUB No. | Description / Function | Main Parameters |
| :--- | :--- | :--- | :--- |
| **Timers** | | | |
| `TMR` / `TMRB` / `TMRC` | `SUB 3` / `SUB 24` / `SUB 54` | On-delay timer (variable, fixed, with address) | Timer No. / Accuracy, Preset time / Address, Register address |
| `TMRBF` | `SUB 77` | Fixed off-delay timer | Timer No., Preset time (ms) |
| `TMRST` / `TMRSS` | `SUB 221` / `SUB 222` | Stop watch timer (1ms / 1s accuracy) | Setting time, Integration time address, Timer register address |
| **Counters** | | | |
| `CTR` / `CTRB` / `CTRC` | `SUB 5` / `SUB 56` / `SUB 55` | Counter (BCD/Binary, fixed, with address) | Counter No. / Preset value address, Counter register address |
| `CTRD` | `SUB 223` | Counter (4-byte signed binary) | Counter preset value address, Counter register address |
| **Data Transfer and Exchange** | | | |
| `MOVB` / `MOVW` / `MOVD` / `MOVN` | `SUB 43` / `SUB 44` / `SUB 47` / `SUB 45` | Move (1, 2, 4 bytes or arbitrary N bytes) | Number of bytes (for MOVN), Source, Destination |
| `MOVE` / `MOVOR` | `SUB 8` / `SUB 28` | Transfer with logical product (AND) / logical sum (OR) | Mask / Logical sum data, Input data address, Output address |
| `MOVBT` | `SUB 224` | Bit transfer (transfers successive bits) | Number of bits, Source address, Source bit, Dest. address, Dest. bit |
| `SWAPW` / `SWAPD` / `SWAPQ` | `SUB 231` / `SUB 232` / `SUB 454` | Data swap (swaps high/low bytes 2, 4, 8 bytes) | Number of data, Source data top address, Result output top address |
| **Constant Definition and Data Setting** | | | |
| `NUME` / `NUMEB` | `SUB 23` / `SUB 40` | Constant definition (BCD / Binary 1, 2, 4 bytes) | Format (for NUMEB), Constant, Constant output address |
| `SETB` / `SETW` / `SETD` | `SUB 455` / `456` / `457` | Data setting (1, 2, 4 bytes) | Setting data, Data setting address |
| `SETNB` / `SETNW` / `SETND` | `SUB 225` / `226` / `227` | Plural data setting (sets same value in multiple addresses) | Number of setting data, Setting data, Setting destination address |
| **Comparison** | | | |
| `COMP` / `COMPB` | `SUB 15` / `SUB 32` | Compare (BCD / Binary 1, 2, 4 bytes) | Format, Input data, Comparison data address |
| `EQB` / `EQW` / `EQD` | `SUB 200` / `201` / `202` | Signed Binary Comparison (`=`) | Data 1, Data 2 |
| `NEB` / `NEW` / `NED` | `SUB 203` / `204` / `205` | Signed Binary Comparison (`≠`) | Data 1, Data 2 |
| `GTB` / `GTW` / `GTD` | `SUB 206` / `207` / `208` | Signed Binary Comparison (`>`) | Data 1, Data 2 |
| `LTB` / `LTW` / `LTD` | `SUB 209` / `210` / `211` | Signed Binary Comparison (`<`) | Data 1, Data 2 |
| `GEB` / `GEW` / `GED` | `SUB 212` / `213` / `214` | Signed Binary Comparison (`>=`) | Data 1, Data 2 |
| `LEB` / `LEW` / `LED` | `SUB 215` / `216` / `217` | Signed Binary Comparison (`<=`) | Data 1, Data 2 |
| `RNGB` / `RNGW` / `RNGD` | `SUB 218` / `219` / `220` | Signed Binary Comparison (Range) | Data 1, Data 2, Input Data |
| **Arithmetic (BCD and Binary)** | | | |
| `ADD` / `ADDB` | `SUB 19` / `SUB 36` | Addition (BCD / Binary 1, 2, 4 bytes) | Format, Summand/Augend, Addend, Result |
| `ADDSB` / `ADDSW` / `ADDSD` | `SUB 319` / `320` / `321` | Signed Binary Addition (1, 2, 4 bytes) | Augend data, Addend data, Result output address |
| `SUB` / `SUBB` | `SUB 20` / `SUB 37` | Subtraction (BCD / Binary 1, 2, 4 bytes) | Format, Minuend, Subtrahend, Result |
| `SUBSB` / `SUBSW` / `SUBSD` | `SUB 322` / `323` / `324` | Signed Binary Subtraction (1, 2, 4 bytes) | Minuend, Subtrahend, Result output address |
| `MUL` / `MULB` | `SUB 21` / `SUB 38` | Multiplication (BCD / Binary 1, 2, 4 bytes) | Format, Multiplicand, Multiplier, Result |
| `MULSB` / `MULSW` / `MULSD` | `SUB 325` / `326` / `327` | Signed Binary Multiplication (1, 2, 4 bytes) | Multiplicand, Multiplier, Result output address |
| `DIV` / `DIVB` | `SUB 22` / `SUB 39` | Division (BCD / Binary 1, 2, 4 bytes) | Format, Dividend, Divisor, Result |
| `DIVSB` / `DIVSW` / `DIVSD` | `SUB 328` / `329` / `330` | Signed Binary Division (1, 2, 4 bytes) | Dividend, Divisor, Result output address |
| `MODSB` / `MODSW` / `MODSD` | `SUB 331` / `332` / `333` | Signed Binary Remainder / Modulo (1, 2, 4 bytes) | Dividend, Divisor, Result output address |
| `INCSB` / `INCSW` / `INCSD` | `SUB 334` / `335` / `336` | Increment (+1 on 1, 2, 4-byte signed binary) | Data address |
| `DECSB` / `DECSW` / `DECSD` | `SUB 337` / `338` / `339` | Decrement (-1 on 1, 2, 4-byte signed binary) | Data address |
| `ABSSB` / `ABSSW` / `ABSSD` | `SUB 340` / `341` / `342` | Absolute value (1, 2, 4-byte signed binary) | Source data, Result output address |
| `NEGSB` / `NEGSW` / `NEGSD` | `SUB 343` / `344` / `345` | Sign inversion (1, 2, 4-byte signed binary) | Source data, Result output address |
| **Logical Operations (Bitwise)** | | | |
| `AND` | `SUB 60` | Logical AND (1, 2, 4 bytes) | Format specification, Address A, Constant/Address B, Address C |
| `ANDB` / `ANDW` / `ANDD` | `SUB 268` / `269` / `270` | Logical AND (1, 2, 4 bytes) | Data A, Data B, Address C |
| `OR` | `SUB 61` | Logical OR (1, 2, 4 bytes) | Format specification, Address A, Constant/Address B, Address C |
| `ORB` / `ORW` / `ORD` | `SUB 271` / `272` / `273` | Logical OR (1, 2, 4 bytes) | Data A, Data B, Address C |
| `EOR` | `SUB 59` | Exclusive OR (1, 2, 4 bytes) | Format specification, Address A, Constant/Address B, Address C |
| `EORB` / `EORW` / `EORD` | `SUB 265` / `266` / `267` | Exclusive OR (1, 2, 4 bytes) | Data A, Data B, Address C |
| `NOT` | `SUB 62` | Logical NOT (bit inversion 1, 2, 4 bytes) | Format specification, Address A, Address B |
| `NOTB` / `NOTW` / `NOTD` | `SUB 274` / `275` / `276` | Logical NOT (1, 2, 4 bytes) | Data A, Address B |
| **Bit Manipulation (Set, Reset, Test, Count, Search)** | | | |
| `BSETB` / `BSETW` / `BSETD` | `SUB 293` / `294` / `295` | Bit set (sets specified bit to 1 on 1, 2, 4 bytes) | Data address, Bit position |
| `BSETN` | `SUB 296` | Bit set on arbitrary byte length (1–256 bytes) | Data size, Data top address, Bit position |
| `BRSTB` / `BRSTW` / `BRSTD` | `SUB 297` / `298` / `299` | Bit reset (sets specified bit to 0 on 1, 2, 4 bytes) | Data address, Bit position |
| `BRSTN` | `SUB 300` | Bit reset on arbitrary byte length (1–256 bytes) | Data size, Data top address, Bit position |
| `BTSTB` / `BTSTW` / `BTSTD` | `SUB 301` / `302` / `303` | Bit test (reads state of specified bit on 1, 2, 4 bytes) | Data address, Bit position |
| `BTSTN` | `SUB 304` | Bit test on arbitrary byte length (1–256 bytes) | Data size, Data top address, Bit position |
| `BPOSB` / `BPOSW` / `BPOSD` | `SUB 305` / `306` / `307` | Bit search (finds position of first ON bit on 1, 2, 4 bytes) | Data address, Bit position output address |
| `BPOSN` | `SUB 308` | Bit search on arbitrary byte length (1–256 bytes) | Data size, Data top address, Bit position output address |
| `BCNTB` / `BCNTW` / `BCNTD` | `SUB 309` / `310` / `311` | Bit count (counts ON bits on 1, 2, 4 bytes) | Data address, ON-Bit count output address |
| `BCNTN` | `SUB 312` | Bit count on arbitrary byte length (1–256 bytes) | Data size, Data top address, ON-Bit count output address |
| **Bit Shift and Rotation** | | | |
| `SFT` | `SUB 33` | Shift register (2 bytes left or right) | Shift data addresses |
| `SHLB` / `SHLW` / `SHLD` | `SUB 277` / `278` / `279` | Bit shift left (1, 2, 4 bytes) | Shifting source data, Number of shift bits, Shift result output |
| `SHLN` | `SUB 280` | Bit shift left on arbitrary byte length (1–256 bytes) | Data size, Source top address, Number of shift bits, Result output |
| `SHRB` / `SHRW` / `SHRD` | `SUB 281` / `282` / `283` | Bit shift right (1, 2, 4 bytes) | Shifting source data, Number of shift bits, Shift result output |
| `SHRN` | `SUB 284` | Bit shift right on arbitrary byte length (1–256 bytes) | Data size, Source top address, Number of shift bits, Result output |
| `ROLB` / `ROLW` / `ROLD` | `SUB 285` / `286` / `287` | Bit rotation left (1, 2, 4 bytes) | Rotation source data, Number of rotation bits, Result output |
| `ROLN` | `SUB 288` | Bit rotation left on arbitrary byte length (1–256 bytes) | Data size, Source top address, Number of rotation bits, Result output |
| `RORB` / `RORW` / `RORD` | `SUB 289` / `290` / `291` | Bit rotation right (1, 2, 4 bytes) | Rotation source data, Number of rotation bits, Result output |
| `RORN` | `SUB 292` | Bit rotation right on arbitrary byte length (1–256 bytes) | Data size, Source top address, Number of rotation bits, Result output |
| **Conversions and Decoding** | | | |
| `DEC` / `DECB` | `SUB 4` / `SUB 25` | Decode (BCD / Binary decoding) | Format, Code data address, Decode number, Decode result address |
| `COD` / `CODB` | `SUB 7` / `SUB 27` | Code conversion (BCD / Binary lookup table conversion) | Format, Table size, Input data address, Output data address |
| `BTOW` / `BTOD` / `WTOB` / `WTOD` / `DTOB` / `DTOW` | `SUB 388`–`393` | Signed Binary Conversion (1, 2, 4-byte length conversion) | Source data, Output address of conversion result |
| **Data Tables Management** | | | |
| `DSCH` / `DSCHB` | `SUB 17` / `SUB 34` | Data search (BCD / Binary) | Format, Table capacity, Table head address, Search data, Result output |
| `DSEQB/W/D`, `DSNEB/W/D`, `DSGTB/W/D`, `DSLTB/W/D`, `DSGEB/W/D`, `DSLEB/W/D` | `SUB 241`–`258` | Searching data from table with condition (`=`, `<>`, `>`, `<`, `>=`, `<=`) | Number of data, Table top, Search start pos., Search data, Find pos. output |
| `DMAXB` / `DMAXW` / `DMAXD` | `SUB 259` / `260` / `261` | Maximum data (finds max value in table) | Number of data, Table top, Search data count, Max data out, Find pos. out |
| `DMINB` / `DMINW` / `DMIND` | `SUB 262` / `263` / `264` | Minimum data (finds min value in table) | Number of data, Table top, Search data count, Min data out, Find pos. out |
| `TBLRB` / `TBLRW` / `TBLRD` / `TBLRN` | `SUB 233`–`236` | Reading data from table (1, 2, 4 bytes or arbitrary length) | Number of data, Data size (TBLRN), Table top, Reading pos., Dest. address |
| `TBLWB` / `TBLWW` / `TBLWD` / `TBLWN` | `SUB 237`–`240` | Writing data to table (1, 2, 4 bytes or arbitrary length) | Number of data, Data size (TBLWN), Table top, Writing pos., Transfer data |
| `XMOV` / `XMOVB` | `SUB 18` / `SUB 35` | Indexed data transfer (BCD / Binary indexed read/write) | Format, Table capacity, Table head, I/O data address, Index address |
| **Program Control, Jumps, and Subprograms** | | | |
| `END` / `END1` / `END2` | `SUB 64` / `SUB 1` / `SUB 2` | End of ladder program / 1st, 2nd level sequence | None |
| `JMP` / `JMPE` | `SUB 10` / `SUB 30` | Jump / Jump end | `0` (for JMP), None (for JMPE) |
| `JMPB` / `JMPC` / `LBL` | `SUB 68` / `SUB 73` / `SUB 69` | Label jump (local / return from subprogram) and Label definition | Label specification (`L1`–`L9999`) |
| `CALL` / `CALLU` | `SUB 65` / `SUB 66` | Conditional / Unconditional subprogram call | Subprogram number (`P1`–`P512`) |
| `SP` / `SPE` | `SUB 71` / `SUB 72` | Subprogram start and end definition | Subprogram number (`P1`–`P512` for SP) |
| **Edges, Parity, and Axis/Spindle Control** | | | |
| `DIFU` / `DIFD` | `SUB 57` / `SUB 58` | Rising / Falling edge detection | Rising / Falling edge number |
| **CNC data access** | | | |
| `WINDR` / `WINDW` | `SUB 51` / `SUB 52` | Reading / Writing CNC window data | Control data address |


---

## 2. Project-Specific `SUB` Examples

```text
(*
[TO BE COMPLETED: Paste real .MEM examples of SUB instructions used in your projects, e.g., COMPB, MOVB, DSCH]
*)
```
