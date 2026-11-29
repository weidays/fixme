---
title: "Bryant Heat Pump Flashing Light: Codes, Causes & Fixes"
code: "Flashing light"
description: "Bryant heat pump flashing light explained: what the status LED codes mean, common causes like pressure and sensor faults, safe checks, and repair costs."
brand: bryant
equipment: heat-pump
severity: pro
costRange: "$0 DIY – $2,500+ if a compressor or control board must be replaced"
appliesTo: "Bryant split-system heat pumps with an outdoor defrost/control board status LED, including Legacy, Preferred and Evolution series. Flash patterns, LED colors and code meanings vary by board generation. Evolution communicating units also show faults on the wall control. Always match the pattern to the fault label on the unit's access panel or the installation instructions."
tags: ["bryant", "heat-pump", "flashing-light", "status-led", "error-code", "lockout", "diagnostics"]
parts:
  - name: "Replacement air filter (match your filter size)"
    search: "16x25x1 MERV 8 air filter"
  - name: "Thermostat batteries"
    search: "AA lithium batteries thermostat"
datePublished: 2026-11-28
dateModified: 2026-11-28
reviewedBy: ""
faq:
  - q: "Is a flashing light on my Bryant heat pump always a problem?"
    a: "No. On many Bryant control boards, a slow steady flash means normal standby or normal operation. Only specific flash patterns signal faults. Examples are a set number of flashes followed by a pause, rapid flashing, or a solid amber or red LED on some boards. Check the fault label inside the access panel area before you assume something is wrong."
  - q: "Does the flashing code clear by itself?"
    a: "It depends on the fault and the board. Many Bryant boards clear soft faults automatically once conditions return to normal, such as a pressure switch trip after its timed delay. Repeated trips can cause a hard lockout. A lockout usually holds until power is cycled at the disconnect or breaker. Cycle power once only. If the code returns, call a technician."
  - q: "Can I read the flash code myself?"
    a: "Sometimes. On some models you can see the LED through a sight window without opening anything. Count the flashes before the pause and compare them to the label or the manual. Do not remove the electrical control cover to look. The cabinet contains high voltage, and capacitors can hold a charge even with power off."
  - q: "How much does it cost to fix a Bryant heat pump flash code?"
    a: "Costs range widely. A dirty filter or tripped breaker costs nothing. A pressure switch or sensor repair is often $150 to $450. A control board runs $350 to $900. Compressor work can exceed $2,500. The flash code helps the technician narrow down the problem quickly, which lowers diagnostic time."
---

## What this code means

Most Bryant heat pumps have a status LED on the outdoor control or defrost board. On Evolution systems, the fault also appears on the indoor wall control. The LED reports system status through flash patterns.

- **Slow, steady flash (roughly once per second or slower):** On many boards this is normal standby or operation, not a fault.
- **A counted pattern (for example, 2 flashes then a pause, or 3 then a pause):** This is a specific fault code. On some boards the fault code is shown as a two-digit sequence.
- **Rapid flash or solid on/off:** This can mean a board fault, a lockout, or a power problem, depending on the board.

The exact meaning varies by board generation and model series. The same flash count can mean different things on different units. Use the fault label on your unit or its installation instructions to read the pattern. If you can only see the LED by removing a cover, do not remove it. Note what you can observe and let a technician read the code.

**Reset behavior:**
- Many Bryant boards treat pressure-switch and temperature faults as soft lockouts that clear automatically after a timed delay, often around 15 minutes.
- Repeated trips within one call for heat or cool can cause a hard lockout. A hard lockout holds until power is cycled.
- Communicating Evolution units may also log the fault history at the wall control.

This page covers the outdoor status LED on ducted heat pumps. Indoor mini-split blinking lights are covered separately.

## Common causes, ranked by probability

These are the faults Bryant heat pump boards commonly report, listed roughly in the order they show up in service. Your board's label determines which ones it can actually display.

1. **Normal status flash misread as a fault.** A slow, regular blink often only means the board has power and is working. This is the most common false alarm.
2. **High-pressure switch trip.** Typical triggers are:
   - A dirty outdoor coil in cooling mode.
   - A clogged filter or restricted indoor airflow in heating mode.
   - An outdoor fan problem.
   - Refrigerant overcharge or a restriction.
3. **Low-pressure or loss-of-charge switch trip.** This usually points to a refrigerant leak, a low charge, or a restriction. On some models it can also come from very low outdoor temperatures.
4. **Anti-short-cycle timer active.** Some boards flash a pattern while the compressor waits out its built-in delay, typically about 5 minutes. This clears on its own.
5. **Thermistor (coil or outdoor air sensor) fault.** An open or shorted sensor affects defrost control. The board may fall back to timed defrost.
6. **Compressor protection faults.** These include:
   - Thermal protector trips caused by overheating.
   - Locked rotor.
   - Open start or run circuits, often tied to a failed capacitor or contactor.
7. **Low or incorrect voltage, or 24V control problems.** Possible sources are a brownout, a loose connection, or a wiring fault between the indoor and outdoor units.
8. **Control board failure.** No LED at all, an erratic LED, or a pattern that matches no fault on the label after other causes are ruled out.

## Safe checks before you call anyone

These checks are limited to things a homeowner can safely do. Stop if anything looks burned, smells hot, or the unit hums without starting.

1. **Note the pattern first.** Count the flashes and pauses, and note the LED color if it is visible without removing panels. Take a short phone video. This saves diagnostic time.
2. **Check the thermostat.**
   - Confirm the mode (Heat or Cool), the setpoint, and that the fan is set to Auto.
   - Replace the thermostat batteries if it has them.
   - On Evolution systems, read any fault message shown on the wall control.
3. **Replace or check the air filter.** A clogged filter is a leading cause of high-pressure trips in heating mode.
4. **Open the vents.** Make sure supply registers and return grilles are open and not blocked by furniture or rugs.
5. **Clear around the outdoor unit.**
   - Remove leaves, snow, and debris from around the unit.
   - Keep about 2 feet of clearance.
   - Do not hose or clean inside the cabinet, and do not chip ice off the coil.
6. **Check breakers and the disconnect.** Check both the indoor (air handler) and outdoor breakers. If a breaker has tripped, reset it once. If it trips again, stop and see the Breaker keeps tripping page.
7. **Wait out the delay.** Give the unit 15–20 minutes after a fault. Many soft lockouts and short-cycle timers clear on their own.
8. **Do one power-cycle reset.**
   - Turn the thermostat off.
   - Switch off the outdoor disconnect or breaker for about 5 minutes, then restore power.
   - If the same fault pattern returns, do not keep resetting. Repeated resets can damage the compressor.
9. **Check the condensate drain.** Look for a full condensate pan or a float-switch shutoff at the indoor unit, which can cut the 24V control signal.
10. **Check the panels.** Make sure exterior access panels on the indoor unit are fully seated.

## How a technician will diagnose it

A competent technician will typically work through these steps:

1. **Read and cross-reference the code.** They read the LED pattern and match it to the board's fault label or the service literature. On Evolution systems, they pull the fault history from the wall control.
2. **Verify voltage.** They check line voltage at the contactor and 24V control voltage at the board.
3. **Check airflow.** They inspect the filter, blower operation, and indoor coil condition, especially for high-pressure faults in heating.
4. **Connect gauges or probes.** They measure operating pressures, superheat, and subcooling. They should only add refrigerant after finding the cause of any low charge, and a leak search may be needed.
5. **Test the safety switches.** They check the high- and low-pressure switches for continuity and confirm whether a trip was real.
6. **Measure the sensors.** They measure the coil and outdoor air thermistors and compare the readings to the resistance-versus-temperature chart.
7. **Test the compressor circuit.** This includes:
   - The run capacitor (measured in microfarads).
   - The contactor.
   - Compressor winding resistance.
   - Amp draw on startup.
8. **Condemn the board last.** They replace the control board only after the inputs, sensors, and power check out.

**Be cautious about these quotes:**
- A board replacement quoted without any voltage or sensor checks.
- Refrigerant "top-offs" with no leak diagnosis.

## Symptom, cause and what to do

| Symptom | Likely cause | DIY action | Technician job |
|---|---|---|---|
| Slow, regular blink; system heats and cools normally | Normal status indication | None; confirm against the unit's label | None needed |
| Flash code shown; unit restarts on its own after a few minutes | Anti-short-cycle timer or soft lockout | Wait 15–20 minutes; check thermostat settings | Investigate if it recurs frequently |
| High-pressure code in heating mode | Clogged filter or blocked returns | Replace filter; open all vents | Check blower and indoor coil; test switch |
| High-pressure code in cooling mode | Dirty outdoor coil or fan problem | Clear debris around the unit | Clean coil; test fan motor and capacitor |
| Low-pressure or loss-of-charge code | Refrigerant leak or restriction | Turn off the system; do not keep resetting | Leak search, repair, evacuate, recharge |
| Sensor or thermistor code; defrost erratic | Failed coil or outdoor air sensor | None beyond one reset | Measure and replace thermistor |
| Code returns right after reset; outdoor unit hums | Compressor or start-component fault | Shut off at the breaker; call for service | Test capacitor, contactor, and windings |
| No LED, or LED erratic; unit dead | No power, 24V fault, or failed board | Check breakers, disconnect, and float switch | Trace voltage; replace transformer or board |

## Repair costs

These are typical US ranges, including parts and labor, and they vary by region and model.

| Repair | Typical cost |
|---|---|
| Filter, thermostat settings or batteries, breaker reset | $0–$40 DIY |
| Service call and diagnostic | $90–$250 |
| Outdoor coil cleaning | $100–$300 |
| Run capacitor | $150–$400 |
| Contactor | $150–$350 |
| High- or low-pressure switch | $150–$450 |
| Thermistor (coil or outdoor air sensor) | $150–$400 |
| Outdoor fan motor | $350–$800 |
| Leak search and repair plus recharge | $400–$1,500+ (depends on leak location and refrigerant type) |
| Defrost or control board | $350–$900 (Evolution boards trend higher) |
| Compressor replacement | $1,800–$3,500+ |

Units still under Bryant's parts warranty, often 10 years with registration, may only incur labor charges.

## Related codes

- Bryant Heat Pump Short Cycling: Causes, Checks & Fixes
- Bryant Heat Pump Compressor Not Running: Causes & Fixes
- Bryant Heat Pump Frozen, Not Defrosting: Causes & Fixes
- Bryant Heat Pump Stuck in Defrost Mode: Causes & Fixes
- Bryant Heat Pump Breaker Keeps Tripping: Causes & Fixes
- Bryant Heat Pump Won't Turn On: Causes, Checks & Fixes
- Bryant Heat Pump Not Heating: Causes, Checks & Fixes
- Bryant Heat Pump Outdoor Fan Not Spinning: Causes & Fixes
- Bryant Mini-Split Blinking Light Error: Causes & Fixes
