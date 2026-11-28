---
title: "American Standard Heat Pump Flashing Light: Causes & Fixes"
code: "Flashing light"
description: "American Standard heat pump flashing light explained: pressure switch trips, sensor and communication faults, safe checks, and repair costs from $0 to $2,500+."
brand: american-standard
equipment: heat-pump
severity: pro
costRange: "$0 DIY – $150 to $650 for most switch, sensor or board repairs; $1,800 – $4,500+ if the compressor has failed"
appliesTo: "American Standard split-system heat pumps (Silver, Gold and Platinum series, including single-stage, two-stage and variable-speed AccuLink communicating models). LED location, colors and flash patterns differ between the conventional defrost control board and the communicating outdoor control. Always read the diagnostic label on your specific unit."
tags:
  - american-standard
  - heat-pump
  - flashing-light
  - diagnostic-led
  - pressure-switch
  - defrost-control
  - lockout
parts:
  - name: "Replacement HVAC air filter (size printed on current filter)"
    search: "american standard hvac air filter replacement"
  - name: "AA/AAA thermostat batteries"
    search: "AA alkaline batteries thermostat"
datePublished: 2026-11-28
dateModified: 2026-11-28
reviewedBy: ""
faq:
  - q: "Is a slow, steady blinking light on my American Standard heat pump a problem?"
    a: "Often not. On many American Standard control boards a steady, evenly paced blink means the board is powered and working normally. A trouble code is usually a specific pattern of grouped flashes, a fast blink, a different color, or a solid light where it normally blinks. Your unit's diagnostic label defines which is which."
  - q: "Will the flashing code clear on its own?"
    a: "Some faults, such as a single high- or low-pressure switch trip, typically auto-retry after a built-in delay. If the same fault repeats several times during one heating or cooling call, many boards go into a hard lockout that holds until power is cycled. The exact retry count and lockout behavior vary by model and board."
  - q: "Can I take the panel off the outdoor unit to read the code myself?"
    a: "We don't recommend it. The outdoor board sits beside live high-voltage components and the compressor capacitor, which can hold a charge after power is off. Note any codes your thermostat displays or any light that is visible without removing panels. Then let a technician open the cabinet."
  - q: "How many times should I reset a locked-out heat pump?"
    a: "Once. Turn the thermostat off, switch off the outdoor disconnect and the breaker for about five minutes, then restore power. If the light starts flashing a fault again, stop. Repeated resets can make the compressor restart against high pressure and damage it."
---

## What this code means

American Standard heat pumps don't have a single "flashing light" error. The flashing light is the board's diagnostic LED reporting status. What the flashes mean depends on which control your system uses:

- **Conventional (24 V) single- and two-stage heat pumps.** These have a defrost/control board inside the outdoor unit with one or more LEDs. A slow, regular blink usually means normal operation. Grouped flashes or a changed pattern point to a fault, such as a pressure switch trip, a defrost sensor problem, or a lockout.
- **Communicating AccuLink / Platinum variable-speed systems.** These have status and communication LEDs on the outdoor control. Fault details are usually also sent to the AccuLink thermostat as an alert or code number. That thermostat message is the easiest and safest way to identify the fault.

Patterns, colors and code numbers differ between board generations. Check the diagnostic label inside the service panel, the installer's literature, or the thermostat alert screen. Don't rely on a generic chart.

**Reset behavior:** Pressure-related trips generally auto-retry after a time delay. Repeated trips within one call commonly cause a lockout that stays until power is cycled. Severity is **pro** because almost every documented trigger involves refrigerant pressure, sensors or controls inside the cabinet.

## Common causes, ranked by probability

1. **High-pressure switch trip.** The outdoor coil can't reject heat in cooling, or the indoor coil can't in heating. Common reasons are a dirty filter or blocked indoor airflow (heating mode), a dirty or blocked outdoor coil, or an outdoor fan that isn't running.
2. **Low-pressure / loss-of-charge switch trip.** This usually points to low refrigerant from a leak. A severely iced coil or restricted airflow can also cause it.
3. **Repeated-trip lockout.** The board has seen the same pressure fault several times and has stopped the compressor until power is cycled.
4. **Defrost sensor (coil or ambient thermistor) fault.** The board reads an out-of-range sensor value. Defrost may be skipped or forced, and the fault code flashes.
5. **Communication fault (AccuLink systems).** The thermostat, indoor unit and outdoor unit have lost data communication. Likely culprits are wiring damage, loose terminals, or a failed control.
6. **Line voltage or compressor start problem.** Low supply voltage, a failing run capacitor, a bad contactor, or a compressor that won't start can all produce a flashed fault on boards that monitor these conditions.
7. **Failed control board.** This is diagnosed only after the inputs above check good.

## Safe checks before you call anyone

- **Read the thermostat.** Write down any alert, code number or message. On AccuLink thermostats, look in the alerts or service menu.
- **Note the light pattern, but only if it's visible without removing any panel.** Count the flashes per group, note the color, and note whether it's slow and even (often normal) or patterned.
- **Replace the air filter** if it's dirty. A clogged filter is a top cause of high-pressure trips in heat mode.
- **Open supply registers and return grilles** and clear furniture away from them.
- **Clear the outdoor unit's surroundings.** Remove leaves, snow, debris or covers, and keep about 2 ft of clearance. Don't hose ice off or chip at it.
- **Check the thermostat batteries** and confirm the mode (Heat/Cool) and setpoint are correct.
- **Check the breakers and outdoor disconnect.** If a breaker has tripped, reset it once. If it trips again, stop.
- **Do one reset.** Set the thermostat to Off, turn off the outdoor disconnect and breaker for about 5 minutes, restore power, and call for heat or cool. If the fault light returns, call a technician and don't reset again.
- **Make sure the outdoor and indoor access panels are seated properly.** Seat any loose exterior panel, but don't remove panels.

## How a technician will diagnose it

A competent tech should:

1. Read the fault on the board and thermostat, then match it to the diagnostic label for **your exact model**.
2. Check line voltage and 24 V control voltage at the outdoor unit.
3. Connect gauges or probes and measure operating pressures, superheat and subcooling. This confirms or rules out low charge, overcharge or a restriction.
4. Inspect airflow, including the indoor blower, coil condition and static pressure, as well as the outdoor fan and coil.
5. Test the high- and low-pressure switches for continuity, and check the coil and ambient thermistors against the manufacturer's resistance/temperature chart.
6. On communicating systems, check the communication wiring and terminals, and review the stored fault history.
7. Test the capacitor, contactor and compressor windings if a start fault is indicated.
8. Condemn the board only after the inputs test good.

Ask what the code was and what reading confirmed the diagnosis. A "low refrigerant" finding should come with a leak search, not just a top-off.

## Symptom, cause and what to do

| Symptom | Likely cause | DIY action | Technician job |
|---|---|---|---|
| Slow, steady blink and system heats/cools fine | Normal status indication | None | None |
| Flashing fault and no heat in mild/cold weather, filter dirty | High-pressure trip from poor indoor airflow | Replace filter, open registers, one reset | Check blower, coil and static pressure; test pressure switch |
| Flashing fault in cooling, outdoor unit hot or blocked | High-pressure trip from outdoor coil or fan problem | Clear debris around unit | Clean coil; diagnose fan motor or capacitor |
| Flashing fault, poor heating, possible oily spots on lines | Low-pressure trip / low charge | One reset only | Leak search, repair, evacuate and recharge |
| Fault returns immediately after reset | Repeated-trip lockout | Stop resetting, call | Find the root pressure or electrical fault |
| Heavy ice buildup with fault light | Defrost sensor fault | Clear snow from around the unit; don't chip ice | Test thermistors; replace sensor or board |
| AccuLink thermostat shows communication alert | Comm wiring or control fault | Check thermostat power and batteries, one reset | Check comm wiring and terminals; replace control if needed |
| Outdoor unit hums, compressor doesn't start, fault light on | Capacitor, contactor, voltage or compressor fault | Turn off at thermostat | Electrical testing; replace capacitor/contactor or compressor |

## Repair costs

Typical US ranges, parts and labor:

| Repair | Typical cost |
|---|---|
| Diagnostic visit | $90 – $200 |
| Filter replacement (DIY) | $10 – $40 |
| Outdoor coil cleaning | $100 – $250 |
| Pressure switch replacement (refrigerant work may be required) | $150 – $450 |
| Defrost / coil or ambient thermistor | $120 – $300 |
| Run capacitor | $120 – $300 |
| Contactor | $150 – $350 |
| Outdoor fan motor | $350 – $750 |
| Leak search and repair plus recharge | $300 – $1,500+ (depends on leak location and refrigerant type) |
| Defrost or outdoor control board | $300 – $650 (communicating boards can exceed $800) |
| Communication wiring repair | $100 – $400 |
| Compressor replacement | $1,800 – $4,500+ |

Check your warranty before you pay. Registered American Standard units often carry 10-year parts coverage, but labor is usually extra.

## Related codes

American Standard Heat Pump Won't Turn On: Causes & Fixes
American Standard Heat Pump Compressor Not Running: Fixes
American Standard Heat Pump Frozen, Not Defrosting: Fixes
American Standard Heat Pump Stuck in Defrost Mode: Fixes
American Standard Heat Pump Not Heating: Causes & Fixes
American Standard Heat Pump Short Cycling: Causes & Fixes
American Standard Heat Pump Outdoor Fan Not Spinning: Fixes
American Standard Heat Pump Breaker Keeps Tripping: Fixes
American Standard Mini-Split Blinking Light: Causes & Fixes
