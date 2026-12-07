# Coding Standards & Architectural Rules

> **Instructions for Maintainers:** Define your engineering team's naming conventions, ladder structure preferences, and forbidden practices here.

---

## 1. Symbol Naming Conventions

* **Max Symbol Length:** `[TO BE COMPLETED: e.g., 16 characters max for FANUC Ladder III compatibility]`
* **Prefixes / Suffixes:**
  * Physical Inputs (`X`): `[TO BE COMPLETED: e.g., I_ or X_]`
  * Physical Outputs (`Y`): `[TO BE COMPLETED: e.g., O_ or Y_]`
  * Internal Relays (`R`): `[TO BE COMPLETED: e.g., M_ or AUX_]`
  * Timers / Counters: `[TO BE COMPLETED: e.g., T_ / C_]`
  * Alarms / Messages: `[TO BE COMPLETED: e.g., AL_ / MSG_]`
* **Language for Symbols & Comments:** `[TO BE COMPLETED: e.g., English only, uppercase]`

---

## 2. `LEVEL 1` vs. `LEVEL 2` Placement Rules

* **Mandatory in `LEVEL 1`:**
  * `[TO BE COMPLETED: e.g., *ESP management, axis overtravel, safety relay feedback]`
* **Forbidden in `LEVEL 1`:**
  * `[TO BE COMPLETED: e.g., Heavy FB calls, HMI polling, non-critical timers]`

---

## 3. Ladder Style & Best Practices

* **Local Variables:** `[TO BE COMPLETED: e.g., Always use unaddressed ;<R > for internal rung helpers]`
* **One-Shots / Edge Detection:** `[TO BE COMPLETED: e.g., Prefer ANDPT/ANDNT over manual DIFU/DIFD where supported]`
* **Set/Reset Discipline:** `[TO BE COMPLETED: e.g., Every SET must have a clear RST condition including Emergency Stop or Machine Reset]`
* **Commenting Standard:** `[TO BE COMPLETED: e.g., Every rung must have a (* ... *) header explaining its functional purpose]`
