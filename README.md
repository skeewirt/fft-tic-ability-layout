# FFT: The Ivalice Chronicles — Ability NXD Layout

Binary-verified column map for the Ability NXD table in **Final Fantasy Tactics: The Ivalice Chronicles** (Steam remaster).

Built on top of [Nenkai's fftivc-nex-layouts](https://github.com/Nenkai/fftivc-nex-layouts), but significantly expanded with static analysis, full caller chain tracing, and data distribution analysis across all 512 ability rows.

## Files

- **`Ability.layout.md`** — Human-readable documentation with full audit trails, decompiled pseudocode, data flow diagrams, and player experience descriptions
- **`Ability.layout`** — Raw layout file (compatible with FF16Tools) with inline binary verification notes

## Coverage

| Offset | Name | Status |
|--------|------|--------|
| `0x00` | DLCFlags | ✅ Verified |
| `0x04` | IconId | ✅ Verified |
| `0x08` | Name | ✅ Verified |
| `0x0C` | Description | ✅ Verified |
| `0x10` | UnusedString10 | ✅ Verified (empty all rows) |
| `0x14` | UnusedShort14 | ✅ Verified (zero all rows) |
| `0x16–0x19` | NounFormBytes | ✅ Verified |
| `0x1A` | Padding | ✅ Verified |
| `0x1C` | Comment | ✅ Verified (NULL all rows) |
| `0x20` | UiId | ✅ Verified |
| `0x24` | BattleVoiceIds | ✅ Verified |
| `0x2C` | UiId2 | ✅ Verified |
| `0x30` | SlotColorTint | ✅ Verified |
| `0x34` | PassiveSortOrder | ✅ Verified |
| `0x38` | AbilityReactionVoiceTypeId | ✅ Verified |
| `0x3C` | AbilityAnimType | ✅ Verified |
| `0x40` | JpCost (uint16) | ✅ Verified |
| `0x42` | IsRandomDamage | ✅ Verified |
| `0x43` | IsRandomStatus | ✅ Verified |

## Help Wanted 🔍

### `0x40` — JpCost — RESOLVED ✅

Originally listed as two separate byte columns (`JpCost1` at 0x40, `JpCost2` at 0x41). **Community correction by Talcall**: these are a single little-endian uint16. Combined value = `byte[0x41] × 256 + byte[0x40]`. Matches known PSX JP costs exactly (Cure=50, Holy=600, Zodiark=9999). Nenkai's layout definition incorrectly split it into two byte columns.

### `0x30` — SlotColorTint (visual confirmation needed)

Binary trace complete — value 2 plays a "Good" timeline (cyan tint), everything else plays "Bad" (salmon tint) — but only visible on the **Job Detail panel for non-standard units** (monsters, special story units with Job ID ≥ 8). Only one ability uses value 2: "Cannot Enter Water" (Key 497). Would love a screenshot confirming the color difference in-game.

## Methodology

Every field was audited using a 6-step protocol:
1. **NXD Data Dump** — Full value distribution across all 512 rows
2. **Forward Trace** — Thunk callers + table global xrefs + binary-wide ASM scan
3. **Decompile** — Full pseudocode of every consumer function
4. **Backward Trace** — Caller chain to UI screen, dispatch tables, RTTI class identification
5. **Binary Data Cross-Reference** — Hardcoded tables, PE section dumps
6. **Player Experience** — Concrete in-game behavior description

## Tools Used

- [FF16Tools](https://github.com/Nenkai/FF16Tools) (NXD ↔ SQLite conversion)
- Static analysis / decompiler
- Binary: `FFT_enhanced.exe` v1.0.0.0 (Steam)

## Credits

- **Nenkai** — Original NXD layout schema and FF16Tools
- **FFHacktics community** — PSX-era formula documentation
