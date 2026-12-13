# CapBoard - capacitor daughter board for LineSlat REV C

CapBoard replaces the bulk capacitors C1–C3 on a [LineSlat](../README.md) v2.0 board. It mounts in their holes.

Each capacitor bank has a 10 Ω resistor and a Schottky diode in parallel:
* The resistor limits the charging current, so the PWR and ARM switches no longer carry the capacitor inrush.
* The diode bypasses the resistor when the capacitors discharge, so they can still hold up the rail at full current.

[REVC.md](../REVC.md) explains the problem, and has the fitting steps and the checks to do afterwards.

![PCB](v1.0/CapBoard.png)

![Schematic](v1.0/CapBoard.svg)

[Schematic pdf](v1.0/CapBoard.pdf)

## Parts

| Ref | Part | Mouser |
|---|---|---|
| C1 (+18V), C2, C3 (V_ARM) | 470 µF, 35 V: Würth 860010575013 | 710-860010575013 |
| R1 (+18V), R2 (V_ARM) | 10 Ω, 2 W: TE EP2WSS10RJ | 279-EP2WSS10RJ |
| D1 (+18V), D2 (V_ARM) | Schottky, 40 V, 5 A: Panjit SB54AFC | 241-SB54AFC_R1_00601 |

J1, J2 and J3 are not parts. They are pairs of 0.8 mm holes that line up with the C1, C2 and C3 holes on LineSlat.
The square pad, marked "+", is the rail. The round pad is GND.

## Files

* PCB: 50.0 x 15.3 mm, KiCad 10
* [Gerbers](v1.0/GERBER-CapBoard.zip) (v1.0)
* [STEP model](CapBoard.step)
