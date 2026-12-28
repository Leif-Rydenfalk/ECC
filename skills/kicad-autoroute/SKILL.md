---
name: kicad-autoroute
description: One-command full-board KiCad 10 PCB autorouting, ERC closure, zone refill, DRC verification, and Gerber/BOM/CPL export using KiCad pcbnew + FreeRouting (-mt 1). Use whenever a PCB has unrouted/open connections, connectors need routing, or a board must go from placement to 0-open / 0-DRC / 0-ERC fast.
license: MIT
metadata:
  version: 1.1.0
  origin: ECC-ce-net
---

# One-Command KiCad PCB Autorouting & Closure

Automates full-board PCB routing and verification using KiCad 10 (`pcbnew` + `kicad-cli`) and FreeRouting 1.9.0 single-threaded (`-mt 1`), replacing slow manual net-by-net routing.

## When to Activate

- A KiCad PCB has unrouted/open connections (e.g. 50 to 1,000+ opens) or unrouted connectors
- Schematic ERC errors or warnings need clean closure to `0/0`
- A placed board needs full routing, zone refill, DRC verification, and internal Gerber/BOM/CPL generation

## Core Workflow

### 1. Close Schematic ERC to 0/0 First
Place explicit `PWR_FLAG` symbols on real supply-entry nets and explicit `no_connect` markers on intentional unused pins, then verify zero violations and 100% netlist preservation:

```bash
kicad-cli sch erc --severity-all --format json -o erc.json board.kicad_sch
```

### 2. Run 1-Command Autoroute (`ce-autoroute-pcb`)
```bash
ce-autoroute-pcb /path/to/board.kicad_pcb --passes 50 --track-mm 0.20 --clearance-mm 0.21
```
What `ce-autoroute-pcb` executes automatically:
1. Locks all verified existing tracks and vias (`tr.SetLocked(True)`) to preserve critical power/analog loops.
2. Temporarily strips copper zones before Specctra DSN export so planes do not block the router.
3. Adds `0.32 mm` keepout rings around all internal board cutouts (`SetDoNotAllowZoneFills(False)`).
4. Runs FreeRouting 1.9.0 **single-threaded (`-mt 1`)** with bounded heap (`-Xmx1536m` on shared hosts to prevent OOM):
   ```bash
   xvfb-run -a java -Xmx1536m -jar "$HOME/.cache/ct-swap/freerouting-1.9.0.jar" \
     -de board.dsn -do board.ses -mp 50 -mt 1 -oit 2
   ```
5. Imports `.ses`, restores & refills copper zones, and runs `kicad-cli pcb drc --severity-all --refill-zones`.

### 3. Export Internal Fab Package (After 0 ERC / 0 DRC / 0 Opens)
```bash
kicad-cli pcb export gerbers -o fab/gerbers/ board.routed.kicad_pcb
kicad-cli pcb export drill   -o fab/gerbers/ board.routed.kicad_pcb
kicad-cli pcb export pos     --format csv --units mm -o fab/cpl.csv board.routed.kicad_pcb
kicad-cli sch export bom     -o fab/bom.csv board.kicad_sch
```

## Anti-Patterns

- Hand-routing 10 nets at a time when automated DSN -> FreeRouting -> SES routes the whole board in one pass
- Passing `-mt > 1` to FreeRouting 1.9.0 (known bug that creates clearance violations — always use `-mt 1`)
- Using `-Xmx4096m` on memory-constrained shared nodes (triggers OOM kill; prefer `-Xmx1536m`)
- Relaxing DRC clearance or board-edge rules to fake a clean report
- Exporting or sending Gerbers/BOM externally without explicit authorization and passkey approval

## Verification Checklist

- [ ] `kicad-cli sch erc --severity-all` reports `0` errors and `0` warnings
- [ ] FreeRouting ran with `-mt 1` and locked critical pre-routed tracks/vias
- [ ] `kicad-cli pcb drc --severity-all --refill-zones` reports `0` violations and `0` unconnected items with zero rule relaxation
- [ ] Exported XML netlist matches 100% of baseline nets
- [ ] Temporary scratch files cleaned up after verification
