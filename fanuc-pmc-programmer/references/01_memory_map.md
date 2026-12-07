# Memory Map & Address Allocation

> **Instructions for Maintainers:** Fill in your company or machine-family standard memory ranges below. The AI agent will strictly respect these boundaries when allocating global signals.

---

## 1. Free & Reserved Ranges (`R`, `D`, `E`, `K`)

| Area | Start Address | End Address | Usage / Scope | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **`R` (Volatile)** | `[TO BE COMPLETED]` | `[TO BE COMPLETED]` | Custom / Project-specific logic | e.g., `R8000.0 - R8099.7` |
| **`R` (System/Std)** | `[TO BE COMPLETED]` | `[TO BE COMPLETED]` | Standard machine template (Do Not Touch) | `[TO BE COMPLETED]` |
| **`D` (Retentive)** | `[TO BE COMPLETED]` | `[TO BE COMPLETED]` | Custom parameters / counters / states | e.g., `D15000 - D15999` |
| **`E` (Extended)** | `[TO BE COMPLETED]` | `[TO BE COMPLETED]` | M-code flags / auxiliary buffers | `[TO BE COMPLETED]` |
| **`K` (Keep Relays)** | `[TO BE COMPLETED]` | `[TO BE COMPLETED]` | Machine option configuration bits | `[TO BE COMPLETED]` |

---

## 2. Subprogram (`P`) Numbering Convention

| `P` Range | Execution Task | Purpose / Category |
| :--- | :--- | :--- |
| `[TO BE COMPLETED]` | `LEVEL 1` | Emergency, safety, high-speed I/O |
| `[TO BE COMPLETED]` | `LEVEL 2` | Standard machine sequences |
| `[TO BE COMPLETED]` | `LEVEL 2` | Custom / Customer-specific options (e.g., `P4900 - P4999`) |

---

## 3. Hardware I/O (`X` / `Y`) & Fieldbus Mapping

* **Onboard / I/O Link Rack:** `[TO BE COMPLETED: e.g., X0-X127, Y0-Y127]`
* **Profinet / EtherNet/IP / Fieldbus Area:** `[TO BE COMPLETED: e.g., X500-X699, Y500-Y699, R..., D...]`
* **Analog Modules:** `[TO BE COMPLETED: e.g., %X200-%X215, %Y200-%Y215]`

---

## 4. Multi-Path / Multi-CNC Offsets

* **Number of Paths:** `[TO BE COMPLETED: e.g., Single-Path or Multi-Path #1..#N, up to 15]`
* **Multi-CNC / Robot Exchange Area:** `[TO BE COMPLETED: if applicable]`
