---
title: "Amana Heat Pump Flashing Light: Causes, Fixes & Costs"
code: "Flashing light"
description: "Amana heat pump flashing light explained: pressure-switch lockouts, sensor faults and board issues, safe checks, and repair costs from $0 to $1,500+."
brand: amana
equipment: heat-pump
severity: pro
costRange: "$0 DIY – $600 for a board or sensor; $1,500+ if a refrigerant leak must be found and repaired"
appliesTo: "Amana split heat pumps with a defrost control board (e.g. ASZ, DSZ and similar series). Flash patterns and meanings vary by board revision. Communicating ComfortBridge and ComfortNet models (e.g. ASZC, AVXC) show codes on a status display or the thermostat instead. Always use the code label inside your unit's control panel cover."
tags:
  - amana
  - heat-pump
  - flashing-light
  - defrost-control-board
  - pressure-switch
  - lockout
parts:
  - name: "Replacement HVAC air filter (match your size)"
    search: "HVAC air filter MERV 8 16x25x1"
  - name: "AA alkaline batteries for thermostat"
    search: "AA alkaline batteries 8 pack"
faq:
  - q: "Why is the light on my Amana heat pump flashing?"
    a: "The outdoor unit's control board is reporting a status or fault. On most Amana heat pumps a steady or slow blink means normal operation. A specific number of flashes points to a fault such as a high- or low-pressure switch trip, a defrost sensor problem or a lockout. The meaning depends on your board, so check the code label inside the control panel cover."
  - q: "Can I reset a flashing Amana heat pump myself?"
    a: "Yes, but only once. Turn the thermostat off, switch off the outdoor disconnect and the breaker for about five minutes, then restore power. Many Amana boards also enforce a built-in delay of about 3 to 5 minutes before the compressor restarts. If the same flash pattern comes back, stop resetting and call a technician. Repeated resets can damage the compressor."
  - q: "Does the flashing code clear on its own?"
    a: "It depends on the fault and the board. A single pressure-switch trip is usually a soft lockout that retries after a delay. Repeated trips during the same call for heat or cooling commonly cause a hard lockout. A hard lockout holds until the thermostat call or power is cycled. Exact retry counts vary by board revision, so check your unit's label or installation manual."
  - q: "Is the flashing light on my indoor unit the same thing?"
    a: "No. An Amana furnace or air handler has its own control board and its own flash codes. Those cover issues like ignition, pressure switches and limits. Count which unit is flashing before you look up a code, because indoor furnace codes mean something different."
datePublished: 2026-11-28
dateModified: 2026-11-28
reviewedBy: ""
---

## What this code means

The flashing light comes from a diagnostic LED on the control board inside the outdoor unit. On most Amana heat pumps this is the defrost control board. On communicating models it is a status display. The board blinks to report its state.

- **Normal operation:** A steady glow or a slow, regular heartbeat blink usually means the board is powered and working.
- **Fault codes:** A set number of flashes, followed by a pause and then a repeat, signals a fault.

**Faults this board typically reports:**
- High-pressure switch trip
- Low-pressure switch trip
- Soft or hard lockout after repeated pressure trips
- Defrost or coil sensor (thermistor) fault
- Board or internal fault

**Model differences matter.** Amana has used several defrost board revisions, and the flash-count meanings are **not identical across all of them**.
- **Communicating units** (ComfortBridge and ComfortNet, such as ASZC and AVXC series) show alphanumeric codes on a display or the thermostat, not a simple flash count.
- **The code label** is printed on the inside of the outdoor unit's control panel cover or in the installation manual. That label is the authority for your unit.

**Resets and lockouts:**
- A single pressure-switch trip is generally a **soft lockout**. The unit waits out its delay and retries.
- Repeated trips during the same thermostat call typically trigger a **hard lockout**. A hard lockout holds until power or the thermostat call is cycled.
- The exact trip count varies by board.

**First, make sure it's the outdoor unit.** If the flashing light is on your *indoor* furnace or air handler, that's a different board and different codes. See the Amana furnace flash-code pages listed in Related codes.

## Common causes, ranked by probability

1. **High-pressure switch trip from restricted airflow.** In **heat mode**, the indoor coil works as the condenser. A clogged filter, closed registers or a weak indoor blower drives head pressure up and trips the high-pressure switch. In **cooling mode**, a dirty or blocked outdoor coil or a failing outdoor fan does the same. This is the most common flash-code trigger.
2. **Low-pressure switch trip.** The usual cause is a low refrigerant charge from a leak. It can also come from a restriction in the system, a failed defrost cycle that leaves the outdoor coil iced, or very low indoor airflow in cooling.
3. **Repeated pressure trips leading to a hard lockout.** The unit keeps tripping on the same underlying problem from cause 1 or 2 until the board stops retrying and holds the lockout.
4. **Defrost or coil temperature sensor fault.** An open, shorted or out-of-range thermistor causes a sensor fault code. It often also causes poor or missing defrost.
5. **Control board or low-voltage problem.** This includes a failing defrost board, low 24V supply, loose control wiring, or a communication fault on communicating models.

## Safe checks before you call anyone

**First, record the code.** Count the flashes (for example, "3 flashes, pause, repeat") and photograph the label inside the panel only if it is already visible. Do not remove the panel to look. Note whether the unit was heating or cooling when it happened.

Then work through these checks:

1. **Air filter.** Replace the filter if it's dirty. In heat mode, a clogged filter is a leading cause of high-pressure trips.
2. **Registers and returns.** Open all supply registers and clear furniture, rugs and drapes away from return grilles.
3. **Thermostat.** Confirm it's set to the correct mode and the setpoint is reasonable. Replace the batteries if the display is weak or blank.
4. **Outdoor unit surroundings.** Look without touching. Clear leaves, snow, ice buildup around the base, and debris against the coil, keeping about 2 ft clear. Don't chip ice off the coil or bend the fins.
5. **Breaker and disconnect.** Confirm the outdoor unit breaker and the disconnect near the unit are on. If a breaker has tripped, reset it once only.
6. **Condensate line.** At the indoor unit, check that the condensate drain isn't overflowing or backed up.
7. **Exterior panels.** Make sure the outdoor and indoor access panels are seated and secure.
8. **One reset.** Turn the thermostat off. Switch off the disconnect and breaker for about five minutes. Restore power and turn the thermostat back on. Allow several minutes for the built-in compressor delay.
   - If the same flash pattern returns, **stop**.
   - Do not keep resetting. Call a technician and give them the flash count.

## How a technician will diagnose it

Use this list to sanity-check what a technician tells you:

1. **Read the code** from the board against the unit's code label, or from the display or thermostat on communicating models.
2. **Check airflow.** The technician checks the filter, blower operation, static pressure, and the indoor and outdoor coil condition. Airflow is the cheapest cause to rule out.
3. **Connect refrigerant gauges or probes** to measure operating pressures, superheat and subcooling. This shows whether a pressure-switch trip comes from airflow, overcharge, undercharge or a restriction.
4. **Test the pressure switches.** The technician checks continuity and confirms each switch opens and closes at its rated pressure.
5. **Check the defrost sensor.** The thermistor's resistance is compared against the temperature chart for that board. The technician also confirms that defrost actually starts and ends.
6. **Measure control voltage.** This means checking 24V supply and wiring connections, and communication on communicating models.
7. **Leak search, if the charge is low.** An electronic detector, bubbles or nitrogen pressure testing is used before adding refrigerant.

**Be wary** of a quote that adds refrigerant without a leak search. Also question one that replaces the board before ruling out airflow and the sensors.

## Symptom, cause and what to do

| Symptom | Likely cause | DIY action | Technician job |
|---|---|---|---|
| Flash code in heat mode, unit stops and restarts | High-pressure trip from low indoor airflow | Replace filter, open registers, one reset | Check blower, static pressure, indoor coil and charge |
| Flash code in cooling, outdoor unit hot or coil dirty | High-pressure trip from outdoor coil or fan | Clear debris from around the unit | Clean outdoor coil, test fan motor and capacitor |
| Flash code with ice on outdoor coil, weak heat | Low-pressure trip, poor defrost or low charge | Clear snow and ice from around the base only | Test defrost sensor and board, check charge, leak search |
| Unit stays off until power is cycled | Hard lockout after repeated pressure trips | One reset, then call | Find and fix the root cause of the trips |
| Sensor fault code, no defrost | Open or shorted defrost thermistor | None beyond one reset | Test resistance and replace the sensor |
| Erratic codes, dim or no LED, or display or communication error | Low 24V, loose wiring or failed board | Check thermostat batteries and breaker | Measure voltage, repair wiring, replace board |

## Repair costs

| Repair | Typical US cost |
|---|---|
| Filter, batteries, clearing vents and debris | $0 – $40 DIY |
| Diagnostic service call | $90 – $250 (often credited toward the repair) |
| Outdoor coil cleaning | $100 – $300 |
| Defrost or coil sensor (thermistor) replacement | $150 – $350 |
| High- or low-pressure switch replacement | $175 – $450 |
| Outdoor fan capacitor | $120 – $300 |
| Outdoor fan motor | $350 – $800 |
| Defrost control board | $250 – $600; communicating boards can run higher |
| Refrigerant leak search and repair, plus recharge | $300 – $1,500+, depending on leak location and refrigerant type |

**Warranty:** Parts are often covered under Amana's limited warranty if the unit is registered, so ask before paying for parts.

## Related codes

- Amana Heat Pump Short Cycling: Causes, Fixes & Costs
- Amana Heat Pump Frozen, Not Defrosting: Causes & Fixes
- Amana Heat Pump Stuck in Defrost Mode: Causes & Fixes
- Amana Heat Pump Ice on Outdoor Unit: Causes & Fixes
- Amana Heat Pump Not Heating: Causes, Fixes & Costs
- Amana Heat Pump Compressor Not Running: Causes & Fixes
- Amana Heat Pump Outdoor Fan Not Spinning: Causes & Fixes
- Amana Heat Pump Won't Turn On: Causes, Fixes & Costs
- Amana Furnace Code 1 Flashes: Ignition Lockout Fixes (for flashing lights on an indoor furnace)
