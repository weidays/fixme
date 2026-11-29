---
title: "Amana Furnace Keeps Shutting Off: Causes, Fixes & Costs"
code: "Keeps shutting off"
description: "Why an Amana furnace keeps shutting off mid-cycle: limit trips, flame loss, venting faults. Safe checks, pro fixes and repair costs from $0 to $3,500+."
brand: amana
equipment: furnace
severity: pro
costRange: "$0 DIY filter or thermostat fix – $150–$450 typical repair – $400–$1,200 control board – $1,500–$3,500+ cracked heat exchanger, including labor"
appliesTo: "Amana gas furnaces with integrated ignition control boards, including AMS8, AMEC96, AMVC8/96, AMVM97 and AMH8/AMEH series. The LED flash code that accompanies the shutdown, its location, and lockout timing vary by board and model year. Check the diagnostic chart on the inside of the blower door."
tags:
  - amana
  - furnace
  - shutting-off
  - high-limit
  - flame-sensor
  - airflow
  - pressure-switch
parts:
  - name: "Furnace air filter (match size on existing filter)"
    search: "furnace air filter 16x25x1 MERV 8"
  - name: "AA/AAA thermostat batteries"
    search: "AA alkaline batteries 8 pack"
datePublished: 2026-01-15
dateModified: 2026-01-15
reviewedBy: ""
faq:
  - q: "Why does my Amana furnace start, run a few minutes, then shut off?"
    a: "The most common reason is overheating from restricted airflow, usually a dirty filter or closed vents. That opens the high-limit switch. The next most likely causes are the control board losing the flame signal or the pressure switch opening. The LED flash code tells a technician which one it is."
  - q: "Is it the same as short cycling?"
    a: "They overlap. Short cycling usually means complete, repeated on/off cycles. This page covers a furnace that drops out mid-cycle or goes dead until it is reset. If yours cycles normally but too often, see the short cycling page."
  - q: "Can I keep resetting it to get heat?"
    a: "No. One power reset is fine to see whether the fault clears. Repeated resets of a furnace that keeps shutting itself off can overheat the heat exchanger or mask a venting or rollout problem. Note the flash code and call a technician."
  - q: "Will it reset on its own?"
    a: "On most Amana boards, a high-limit trip auto-resets once the furnace cools. Ignition retries end in a lockout that typically clears automatically after about an hour, or right away when power is cycled. A manual-reset rollout switch will not reset by itself and needs a technician."
---

## What this code means

"Keeps shutting off" is not a single Amana code. It is a symptom: the furnace lights, runs for a while, then the burners drop out. Sometimes the blower keeps running for a few minutes afterward.

On Amana furnaces, the integrated control board shuts the burners down whenever one of its safety inputs drops out. Those inputs are:

- the high-limit switch
- the rollout switch
- the pressure switch
- the flame-sensing signal

When one opens, the board's LED usually flashes a code. The specific code tells you which input caused the shutdown:

| LED pattern | Fault |
|---|---|
| 1 flash | Lockout after repeated flame loss |
| 3 flashes | Pressure switch open |
| 4 flashes | Open limit |
| 6 flashes | Rollout (on some boards only; see note below) |
| 7 flashes | Low flame signal |

The 1-, 3- and 4-flash meanings are consistent across common Amana boards. Other patterns vary by board, so confirm against the label on your blower door. You can see the LED through the sight glass on the blower door without removing any panels.

**Rollout note:** The rollout code varies more than the others. On some boards the rollout switch shares the limit circuit, so a rollout trip shows as 4 flashes, the same as an open limit. A 4-flash code does not rule out rollout. If the furnace stays dead after cooling down, treat it as a possible rollout and call a technician.

**Reset behavior varies:**

- Limit trips generally auto-reset after the furnace cools, which produces a repeating run-trip-cool pattern.
- Ignition and flame-loss lockouts usually clear after about an hour, or when power is cycled.
- Rollout switches are typically manual-reset and stay open until a technician resets them.

## Common causes, ranked by probability

1. **Overheating from restricted airflow (high-limit trip).** The usual culprits are a clogged filter, closed or blocked supply registers or returns, or a dirty blower wheel or evaporator coil. The furnace overheats, the limit opens, the burners shut off, the furnace cools, and the cycle repeats. This is by far the most common cause.
2. **Weak flame signal from a dirty or poorly grounded flame sensor.** The burners light and then drop out within seconds to minutes. After several retries, the board goes into lockout.
3. **Pressure switch opening during the run.** Possible reasons include:
   - a partially blocked vent or intake (ice, snow, nests)
   - water in the condensate trap or tubing on 90%+ models
   - a weakening inducer motor
   - a cracked or kinked pressure hose
4. **Thermostat problems.** Weak batteries, a loose wire, poor placement near a heat source, or a failing thermostat can drop the call for heat mid-cycle.
5. **Failing high-limit switch or blower motor/capacitor.** The limit can open early, or a blower that runs slowly can cause genuine overheating.
6. **Flame rollout.** This comes from a blocked heat exchanger or flue, or from a cracked heat exchanger. It is less common, but it is serious.
7. **Control board or wiring faults.** Intermittent connections or a failing board can cause shutdowns. Technicians check this only after the inputs above test good.

## Safe checks before you call anyone

> **Safety first:** If you smell gas or see scorching around the furnace, stop. Leave the house and call your gas utility's emergency line or 911 from outside. Do not run the furnace or try any of the checks below.

- **Thermostat:** Make sure it is set to HEAT with the setpoint a few degrees above room temperature. Replace the batteries if it has them. Check that it is not mounted near a lamp, a sunny window, or a supply register.
- **Air filter:** Pull it and hold it up to a light. If you can't see light through it, replace it with the same size. The arrow on the filter points toward the furnace.
- **Vents and returns:** Open all supply registers and make sure furniture or rugs aren't covering the return grilles. Don't close off more than a couple of rooms.
- **Exterior vent pipes (high-efficiency models):** Look at the PVC intake and exhaust where they leave the house. Clear any snow, ice, or leaves you can reach safely from the ground. Do not take the pipes apart.
- **Condensate line:** On 90%+ models, check that the drain tube isn't kinked and that the floor drain or condensate pump isn't overflowing.
- **Panels:** Confirm the blower door is fully seated. The furnace will not run reliably if the door switch isn't held closed.
- **Breaker or switch:** Make sure the furnace service switch is ON and the breaker hasn't tripped.
- **One reset:** Note the LED flash pattern first. Then turn the furnace switch off for 30 seconds and back on, once.
  - If it shuts off again, stop and call a technician. Tell them the flash code.

## How a technician will diagnose it

A technician will typically:

1. **Read the LED code and fault history.** This tells them whether the shutdown is a limit, pressure, rollout, or flame issue.
2. **For limit trips:** Measure the temperature rise across the furnace and compare it to the rise range on the rating plate. They will also check static pressure, blower speed tap, blower motor amps and capacitor, and the cleanliness of the blower wheel and A-coil. Finally, they confirm the limit switch opens at its rated temperature.
3. **For flame loss:** Measure the flame signal in microamps, then clean the flame sensor and check its ground and polarity.
4. **For pressure switch faults:** Measure inducer draft with a manometer. They will also inspect the hoses, ports, condensate trap and drains, and the vent and intake for blockage.
5. **For rollout:** Inspect the heat exchanger and flue. They will often use a camera and check combustion before resetting the switch.
6. **Check gas pressure and burner condition** as part of a full combustion check.
7. **Replace the control board only after confirming it has failed.** All inputs should test good while the board still drops the burners.

Be cautious about any quote that jumps to a board or heat exchanger replacement without readings to back it up.

## Symptom, cause and what to do

| Symptom | Likely cause | DIY action | Technician job |
|---|---|---|---|
| Runs 3–10 min, burners off, blower keeps running; repeats | High-limit trip from poor airflow | Replace filter, open vents and returns | Temperature rise and static pressure test; clean blower or coil; replace limit or blower capacitor |
| Lights, then flame drops within seconds; eventually locks out | Weak flame signal | One reset only | Clean or replace flame sensor, check ground, verify microamps |
| Shuts off mid-cycle, often in cold or windy weather (90%+ models) | Pressure switch opening from vent/intake or condensate issue | Clear snow or ice from exterior pipes, check condensate drain | Manometer test, clear trap and hoses, inspect inducer |
| Stops before the house is warm, no flash code | Thermostat losing call or misreading temperature | Replace batteries, check settings and location | Check thermostat wiring, replace thermostat |
| Furnace dead after a shutdown, won't restart | Rollout switch tripped (manual reset) | Do not reset internal switches; call | Inspect heat exchanger and flue, find the cause, then reset |
| Random shutdowns, inputs test good | Loose wiring or failing control board | None | Wiring inspection; replace board |

## Repair costs

Typical US ranges including labor. Part-replacement ranges assume the part is not covered by warranty. If your furnace is registered and still within Amana's parts warranty, a covered part can substantially lower the cost, often leaving mainly labor and the service call. This applies to items such as the inducer motor, blower motor, control board and heat exchanger. Check your registration and warranty status before approving a repair.

| Repair | Typical cost |
|---|---|
| Air filter | $10–$40 (DIY) |
| Thermostat batteries / new thermostat | $5 DIY / $150–$400 installed |
| Service call and diagnosis | $90–$200 |
| Flame sensor cleaning or replacement | $90–$250 |
| High-limit or rollout switch replacement | $150–$350 |
| Pressure switch replacement | $150–$400 |
| Condensate trap, drain or vent clearing | $100–$300 |
| Blower capacitor | $120–$300 |
| Blower motor | $450–$1,800 (high end for ECM/variable-speed) |
| Inducer motor | $400–$1,200 |
| Control board | $400–$1,200 |
| Heat exchanger replacement | $1,500–$3,500+ (may be covered by Amana's heat exchanger warranty; check registration) |

## Related codes

Amana Furnace Short Cycling: Causes, Fixes & Costs
Amana Furnace 4 Flashes: Open High-Limit Switch Fix
Amana Furnace 7 Flashes: Low Flame Signal Fix
Amana Furnace 3 Flashes: Pressure Switch Stuck Open Fix
Amana Furnace 6 Flashes: Flame Rollout Switch Open Fix
Amana Furnace Code 1 Flashes: Ignition Lockout Fixes
Amana Furnace Ignition Lockout: Causes, Fixes & Costs
Amana Furnace Blowing Cold Air: Causes, Fixes & Costs
