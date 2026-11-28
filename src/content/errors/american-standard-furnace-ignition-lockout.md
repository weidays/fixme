---
title: "American Standard Furnace Ignition Lockout: Causes & Fixes"
code: "Ignition lockout"
description: "American Standard furnace in ignition lockout? Learn the causes (flame sensor, igniter, gas supply), what's safe to check, the fixes, and the repair costs."
brand: american-standard
equipment: furnace
severity: pro
costRange: "$0 for a reset – $150–$400 for a sensor or igniter – $350–$900+ for a gas valve or control board"
appliesTo: "Gas furnaces with American Standard / Trane integrated furnace controls (e.g. Silver, Gold and Platinum series, S8/S9-family and older 80%/90%+ models). Lockout is shown as a flashing LED code, commonly 2 flashes. The retry count, lockout duration and flash pattern vary by board, so check the label on the blower door."
tags:
  - american-standard
  - furnace
  - ignition-lockout
  - no-heat
  - flame-sensor
  - hot-surface-igniter
parts:
  - name: "Furnace air filter (match the size printed on your current filter)"
    search: "furnace air filter 16x25x1 MERV 8"
  - name: "AA or AAA thermostat batteries"
    search: "AA alkaline batteries thermostat"
datePublished: 2026-11-28
dateModified: 2026-11-28
reviewedBy: ""
faq:
  - q: "Will my American Standard furnace reset itself after an ignition lockout?"
    a: "On most American Standard and Trane integrated controls, a soft lockout clears automatically after about one hour, and the furnace then tries to light again. Cutting power or turning the thermostat off and back on also clears it. If the furnace locks out again, a component is failing and needs a technician."
  - q: "How many times does the furnace try to light before it locks out?"
    a: "It depends on the board. Many American Standard controls make three or four ignition attempts per call for heat before they lock out. The exact number is printed on the wiring diagram inside the blower door."
  - q: "Is it safe to keep resetting the furnace to get heat?"
    a: "No. Reset it once. If it locks out again, stop and call a technician. Repeated resets can send unburned gas into the heat exchanger during failed ignition attempts. They also hide a problem that will get worse."
  - q: "Is ignition lockout the same as the 2-flash code?"
    a: "On many American Standard boards, yes. Two flashes is the usual lockout indicator for failed ignition or lost flame. Some boards use a different pattern, so always read the code chart on your unit's door."
---

## What this code means

"Ignition lockout" is a safety state, not a single failed part. Each time the thermostat calls for heat, the control board runs a fixed sequence:

1. The inducer motor starts.
2. The pressure switch proves the venting is working.
3. The hot surface igniter heats up.
4. The gas valve opens.
5. The flame sensor must confirm flame within a few seconds.

If no flame is proven, the board shuts the gas valve, purges the heat exchanger and tries again. After a set number of failed tries, it stops trying and locks out. On many boards that is three or four tries. It also locks out if the flame lights and then keeps dropping out.

On most American Standard and Trane controls, the LED shows the lockout code. This is commonly 2 flashes, but the pattern varies by board. The flash-code meaning is covered in detail on the 2 flashes page. This page focuses on the lockout behavior itself and what typically causes it.

**Reset behavior:** Most American Standard boards use a soft lockout that clears automatically after about one hour. You can also clear it by cutting power or cycling the thermostat. The furnace then tries the whole sequence again. Some older or communicating models behave differently, so check the label inside your blower door.

A furnace that locks out repeatedly has a real fault. Treat it as a technician job.

## Common causes, ranked by probability

1. **Dirty or oxidized flame sensor.** This is the most common cause. The burner lights for a few seconds and then shuts off, because the sensor can't prove flame. The board retries and eventually locks out. A low-flame-sense warning (often 8 flashes) may come before full lockouts.
2. **Failed or cracked hot surface igniter.** The igniter doesn't glow, or doesn't glow hot enough, so the gas never lights. Igniter circuit faults may show their own code (often 9 flashes) on boards that monitor the igniter.
3. **Gas supply problem.** The gas valve to the furnace may be off, the meter may be shut off, or utility or propane tank pressure may be low. You may hear the furnace try, but no flame appears.
4. **Weak flame or poor flame-sensing ground.** This can come from dirty burners, incorrect manifold gas pressure, or a loose or corroded ground connection between the board and the burner assembly. The flame may be present but read weakly.
5. **Gas valve not opening.** The board sends 24 volts to the valve, but the valve doesn't open. When the board detects a valve circuit fault, it may show a separate code (often 7 flashes).
6. **Reversed line polarity or a missing neutral/ground.** Flame sensing depends on correct polarity. Many boards flag this separately (often 6 flashes), but it can also show up as repeated ignition failures.
7. **Failing control board.** This is less common. Technicians confirm it only after every other component tests good.

Venting and pressure-switch faults usually produce their own code (often 3 flashes) instead of an ignition lockout. Overheating produces an open-limit code (often 4 flashes).

## Safe checks before you call anyone

- **Thermostat:** Confirm it is set to HEAT and the setpoint is several degrees above room temperature. Replace the batteries if the display is dim or blank.
- **Breaker and furnace switch:** Make sure the furnace breaker is on and the service switch near the furnace (it looks like a light switch) is ON.
- **Check other gas appliances:** If your gas stove or water heater also won't light, call your gas utility or propane supplier. Do not try to adjust the furnace's gas valve yourself.
- **Air filter:** Replace it if it's dirty. A clogged filter usually doesn't cause ignition lockout, but it's an easy fix that rules out overheating.
- **Exterior vents (90%+ furnaces):** Look outside for snow, ice, leaves or nests blocking the PVC intake and exhaust pipes. Clear anything you can reach by hand from outside.
- **Condensate drain (90%+ furnaces):** Check that the drain line isn't visibly kinked and isn't backed up into the condensate pump.
- **Blower door:** Make sure the lower panel is fully seated. A loose panel can keep the furnace from running at all.
- **ONE reset:** Turn the furnace switch off for 30 seconds, then back on, and call for heat. If it locks out again, stop and call a technician.

**If you smell gas:** do not reset anything or operate switches. Leave the house and call your gas utility's emergency line or 911 from outside.

## How a technician will diagnose it

A competent technician will typically do the following:

- Read the LED code and the fault history, if the board stores it. They will also ask you how the failure looks: no glow, no flame, or flame that drops out.
- Watch a full ignition sequence with the burner door off: inducer, pressure switch, igniter glow, valve opening, flame and flame hold.
- Measure flame-sensor microamps. American Standard boards typically want a steady reading in the low single-digit microamp range or higher. Then clean or replace the sensor.
- Check igniter resistance with an ohmmeter and inspect it for cracks.
- Measure inlet and manifold gas pressure with a manometer and compare them to the rating plate.
- Confirm 24 volts at the gas valve during the trial for ignition.
- Verify line polarity and the burner and board ground.
- Inspect the burners for rust, debris or misalignment.
- Replace the board only after every other component tests good.

A quote for a new control board without any flame-sense or igniter testing deserves a second opinion.

## Symptom, cause and what to do

| Symptom | Likely cause | DIY action | Technician job |
|---|---|---|---|
| Flame lights for 2–10 seconds, then goes out, repeatedly | Dirty flame sensor or weak ground | One reset only | Clean or replace the sensor, check microamps, tighten the ground |
| No orange glow before lockout | Failed igniter | One reset only | Test the igniter's resistance and replace it |
| Igniter glows but no flame | Gas supply off or low, or valve not opening | Check whether other gas appliances work and call the utility if they don't | Measure gas pressure, test the valve for 24 V, replace the valve |
| Lockout after a power outage or electrical work | Reversed polarity or lost ground | Confirm the breaker and switch are on | Verify polarity and grounding and correct the wiring |
| Occasional lockouts that clear on their own after an hour | Marginal sensor or igniter | Note when it happens and how often | Run full ignition tests and replace the weak part |
| Lockout during a storm on a 90%+ furnace | Blocked intake or exhaust (often a separate code) | Clear snow or ice from the exterior pipes | Inspect the venting and pressure switch |

## Repair costs

Typical US ranges, parts and labor:

| Repair | Typical cost |
|---|---|
| Service call and diagnosis | $90–$200 |
| Flame sensor cleaning | $90–$200 (often the diagnostic fee only) |
| Flame sensor replacement | $120–$275 |
| Hot surface igniter replacement | $150–$400 |
| Grounding or polarity wiring correction | $100–$300 |
| Burner cleaning and adjustment | $150–$350 |
| Gas valve replacement | $350–$800 |
| Integrated control board replacement | $400–$900+ |

Weekend and after-hours rates can add $100–$200. Many American Standard parts carry a 10-year registered limited warranty, so ask whether your part is covered and the visit is labor-only.

## Related codes

2 flashes — American Standard Furnace 2 Flashes: Causes & Fixes
3 flashes — American Standard Furnace 3 Flashes: Causes & Fixes
6 flashes — American Standard Furnace 6 Flashes: Reversed Polarity Fix
7 flashes — American Standard Furnace 7 Flashes: Gas Valve Circuit
8 flashes — American Standard Furnace 8 Flashes: Low Flame Sense
9 flashes — American Standard Furnace 9 Flashes: Igniter Circuit Fix
Won't ignite — American Standard Furnace Won't Ignite: Causes & Fixes
Keeps shutting off — American Standard Furnace Keeps Shutting Off: Causes & Fixes
Blowing cold air — American Standard Furnace Blowing Cold Air: Causes & Fixes
