# LineSlat REV C rework

REV C is a rework of the v2.0 PCB, applied on top of REV B. It stops the PWR and ARM toggle switches from
switching the inrush current of the bulk capacitors. Boards that have it are labelled **REV C**.

The parts are on a small daughter board, [CapBoard](CapBoard/README.md), that mounts in the C1–C3 holes.
`LineSlat.kicad_sch` shows C1–C3 as DNP, with a reference copy of the CapBoard circuit in an inset.

## Revisions

| Rev | Change | Why |
|---|---|---|
| v2.0 | As built from the schematic (2025-11-23) | |
| REV B | 10K across Q10 base–emitter. C1–C3 100 µF → 470 µF | Q10 off during reset. More hold-up on +18V (3V3) and on V_ARM for the far followers in a chain |
| REV C | 10 Ω + diode in series with C2/C3 (V_ARM) and with C1 (+18V) | Keep the REV B hold-up, but take the capacitor charging current off the switch contacts |

## The problem

C2 and C3 (940 µF together since REV B) sit directly on V_ARM, and C1 (470 µF) directly on +18V. When ARM
closes, it charges C2/C3 from the battery through D1 and PWR's second pole, with nothing in the path but the
battery's internal resistance, D1, the contacts and the capacitors' ESR (about 0.2–0.4 Ω in all):

- Peak current: roughly **50–100 A**, with a time constant of about 0.3 ms (estimated, not measured).
- Energy lost in the path: ½CV² ≈ **0.17 J** each time, about 4.7 times as much as with 100 µF.
- Toggle contacts bounce for 1–5 ms. With 940 µF the charge lasts long enough that the contacts re-make at
  tens of amps several times. That is how small contacts weld.

The switches are rated **5 A at 120 VAC** (resistive), with no DC rating and nothing for capacitive loads.

On LineOne (REV B) the ARM switch welded closed in the armed position: with ARM safe and PWR on, V_ARM stayed
at the battery voltage and the ARM LED stayed lit. Replacing the switch fixed it. PWR's first pole charges C1
through D2 in the same way.

Opening a switch is not the problem: it breaks only milliamps (the ARM LED, the INA219, the bleeders). The
steady fire current (about 5 A for 100 ms) is within the rating.

## The rework

Below, R1, R2, D1, D2 and C1–C3 are the parts on CapBoard. All other references are on LineSlat.

Each capacitor bank gets a series resistor to charge it slowly and a diode that bypasses the resistor so the
capacitor can still discharge into its rail at full current.

```
 ARM switch ──┬── V_ARM (Q9, R41, R28/LED12, R50/D7, TP4)
              │
              ├──[ R2 10 Ω ]─┐
              │              ├── C2 + C3, + side (940 µF)
              └──|◄ D2 ──────┘
                (anode on the capacitor side)

 PWR (pole A) ─┬── +18V (D3 → U5, R47, R42 when off, TP1)
               │
               ├──[ R1 10 Ω ]─┐
               │              ├── C1, + side (470 µF)
               └──|◄ D1 ──────┘
```

### How it behaves

| | Before (REV B) | After (REV C) |
|---|---|---|
| ARM closes | 50–100 A into C2/C3 through the contacts | V_ARM rises at once (little capacitance left on it). C2/C3 charge through R2: 1.9 A peak, τ ≈ 9.4 ms, full in about 50 ms |
| A fire on a far follower sags V_ARM | C2/C3 hold V_ARM up | C2/C3 hold V_ARM up through D2, one diode drop lower. Between cues (100 ms apart) they recharge through R2 |
| ARM goes safe | C2/C3 drain through R41 | C2/C3 drain through D2 into V_ARM and R41. Same time constant: about 2.3 s to drop below 10 V, about 4.8 s to `KEY OFF` (measured on LineOne: 1.2 V after 10 s) |
| PWR closes | 50–100 A into C1 through the contacts | C1 charges through R1: 1.9 A peak, τ ≈ 4.7 ms |
| +BAT sags during a fire | C1 holds +18V, and so U5's input through D3 | C1 holds +18V through D1, one diode drop lower |
| PWR off | C1 drains through R42 | C1 drains through D1 into +18V and R42 |

The arm check and the continuity test read V_ARM after Q9 (on ECOMMON), so the firmware needs no change.

### Parts (per board)

One CapBoard (50.0 x 15.3 mm, Gerbers in `CapBoard/v1.0/`) with:

| Qty | Ref | Part | Notes |
|---|---|---|---|
| 2 | R1, R2 | 10 Ω, 2 W: TE EP2WSS10RJ | Takes 0.085 J (R1) or 0.17 J (R2) each time its switch closes |
| 2 | D1, D2 | Schottky, 40 V, 5 A: Panjit SB54AFC | The low forward drop keeps more of the hold-up |
| 3 | C1–C3 | 470 µF, 35 V: Würth 860010575013 | Replace the capacitors on LineSlat |

Reverse voltage on each diode is at most the battery voltage (21 V), while its capacitor charges.

### Fitting

CapBoard's J1, J2 and J3 are pairs of 0.8 mm holes that line up with the C1, C2 and C3 holes on LineSlat. Pad 1 is
the rail (+) and pad 2 is GND. The "+" marks on CapBoard are next to the pad 1 holes.

1. Pack off, USB out, PWR and ARM off. Wait for the ARM and PWR LEDs to go out, then check C1, C2 and C3 with a
   meter: under 1 V.
2. Remove C1, C2 and C3 from LineSlat and clear the six holes.
3. Assemble CapBoard. Check the diode bands and the capacitor polarity against `CapBoard.kicad_sch`, and trim the
   leads short on the underside.
4. Join J1–J3 to the LineSlat holes with six short pieces of stiff wire that fit the 0.8 mm holes. The parts face up
   and the board lies over the C1–C3 area, towards the OLED.
5. Leave a gap (about 2 mm in the 3D model) so that nothing under CapBoard touches LineSlat or its parts.
   Solder all six joints on both boards.
6. Mark the board **REV C**.

### Checks after the rework

Pack off. Set PWR and ARM, then connect the pack, as for REV B (below), for the first power-up only.

- [ ] DMM, unpowered: across R1 and R2 about 10 Ω; D1 and D2 forward about 0.2–0.5 V (meter diode mode) from the
      capacitor side to the rail, open the other way.
- [ ] PWR on, ARM safe: PWR LED on, ARM LED off. Then ARM on: ARM LED on, `KEY ON` within 2 s.
- [ ] Flip ARM a few times with the pack on: the ARM LED follows the switch every time.
- [ ] ARM safe: the ARM LED goes out and the OLED shows `KEY OFF` after about 5 s.
- [ ] Optional, scope V_ARM at TP4 while switching ARM on: a step to the battery voltage with no bounce steps,
      and the capacitor side (C2 + on CapBoard) ramping up over about 50 ms. On a REV B board the same capture shows the inrush:
      peak current ≈ 940 µF × the steepest slope.
- [ ] Firing: `UNIT_TEST_LINESLAT.md` §7 (pyro repo), `last_fire_mv` about 9 V on each cue.
- [ ] In a chain, the far-follower +BAT test of `BENCH_TEST.md` §5 (pyro repo), to check the hold-up still does its job.

## Until a board has REV C

- Only switch PWR or ARM **on** with the pack disconnected (or a follower's cable unplugged), then connect the
  pack. The inrush then goes through the pack connector, not the switch. Switching **off** is fine at any time.
- Don't plug a cable into a follower whose PWR or ARM is already on: the RJ45 contacts would take its inrush.
- Each time you switch on, check that the ARM LED follows the ARM switch. A welded ARM switch shows as the ARM
  LED lit with ARM safe and PWR on. Treat that board as live until the pack is off and the LED has faded.

## Next PCB

See `SUGGESTIONS.md` §2.6: the full fire current goes through PWR and ARM. A switch that drives a MOSFET gate
(a soft-start P-FET) would carry only signal current and need no series resistor.
