---
title: "Amana Furnace Flame Sensor Problems: Causes, Fixes & Costs"
code: "Flame sensor problems"
description: "Amana furnace flame sensor problems: causes like a dirty sensor or poor ground, safe homeowner checks, technician fixes, and typical repair costs."
brand: amana
equipment: furnace
severity: pro
costRange: "$0 DIY checks – $80-$250 for sensor cleaning or replacement; $400-$1,200 if the control board is at fault"
appliesTo: "Amana gas furnaces with hot surface ignition and flame rectification sensing (AMVC, AMVM, AMEC, AMES, AMH and similar series). The flash codes, the number of retries, and the lockout duration vary by control board. Check the diagnostic label for the exact codes on your model. It is normally on the outside or inside of the blower door. Read it without removing the burner compartment door, and reseat any panel fully afterward."
tags:
  - amana
  - furnace
  - flame-sensor
  - flame-rectification
  - low-flame-signal
  - ignition-lockout
parts:
  - name: "Furnace air filter"
    search: "furnace air filter 16x25x1 MERV 8"
  - name: "Thermostat batteries"
    search: "AA lithium batteries thermostat"
faq:
  - q: "Can I clean the flame sensor on my Amana furnace myself?"
    a: "We recommend leaving it to a technician. The sensor sits inside the burner compartment next to gas components and live wiring. A technician can also measure the flame signal before and after cleaning, which shows whether cleaning actually fixed the problem or whether a ground or board issue remains."
  - q: "Why does my Amana furnace light, then shut off after a few seconds?"
    a: "This is the classic flame-sensing failure. The burners light, but the control board cannot detect a strong enough flame signal through the sensor. As a safety measure it closes the gas valve within seconds. It then retries, and after several failed attempts it may lock out."
  - q: "Does a flame sensor lockout clear on its own?"
    a: "On most Amana boards, an ignition lockout clears automatically after about one hour. You can also clear it by cycling power or the thermostat once. Exact timing varies by board. If the furnace locks out again, stop resetting it and call a technician."
  - q: "Which flash code points to a flame sensor problem?"
    a: "Depending on the board, you may see 1 flash (ignition failure or lockout) or 7 flashes (low flame signal). Always confirm the meaning against the diagnostic label, which is normally on the outside or inside of the blower door, because assignments differ between models."
datePublished: 2026-11-29
dateModified: 2026-11-29
reviewedBy: ""
---

## What this code means

"Flame sensor problems" is not a single flash code. It describes a group of symptoms that all point to one thing: the furnace can no longer prove that its burner flame is present.

**How flame sensing works**

- Amana furnaces use a method called flame rectification.
- The control board sends a small AC voltage to a metal rod (the flame sensor) that sits in the burner flame.
- The flame conducts a tiny DC current, measured in microamps, from the rod back to the grounded burner.
- If that current is too weak or missing, the board assumes there is no flame and shuts the gas valve. This is a safety feature.

**What you'll typically notice**

- The burners light for 2–10 seconds, then go out.
- The inducer keeps running and the furnace retries.
- After several failed tries, the furnace locks out.

**What the status LED may show**

Depending on the board, you might see:

- **1 flash** (ignition failure or lockout)
- **7 flashes** (low flame signal), sometimes while the furnace still runs

**This page vs. the code-specific pages**

This page covers the sensor-circuit causes behind those symptoms. If your LED shows a specific code, see the dedicated page for that code as well.

**Reset behavior**

On most Amana boards, a lockout auto-resets after roughly one hour. You can also clear it once by cycling power. Retry counts and timing vary by board. Check the diagnostic label, which is normally on the outside or inside of the blower door. Read it without removing the burner compartment door, and reseat any panel fully afterward.

## Common causes, ranked by probability

1. **Dirty or oxidized flame sensor rod.** This is by far the most common cause. Combustion byproducts and silica from household air form a film on the rod, which weakens the microamp signal. It usually builds up gradually over a few heating seasons.
2. **Sensor out of position.** A rod bent away from the flame, or a flame that doesn't fully envelop it, produces a weak signal. This often happens after a previous service visit or because of burner misalignment.
3. **Poor ground or wiring fault.** Flame rectification depends on a solid ground path through the burner assembly back to the board. The usual culprits are:
   - a loose or corroded ground
   - a cracked sensor insulator
   - a damaged sensor wire
   - a loose connector at the board
4. **Polarity or supply-voltage issues.** Reversed line/neutral polarity, or a poor neutral, can stop the board from reading flame on many Amana controls. This is more likely after electrical work in the house.
5. **Weak or unstable flame.** If the flame lifts off or is lazy, it may not contact the sensor properly, even when the rod is clean.
6. **Failed flame sensor.** A cracked ceramic insulator or a deteriorated rod requires replacement. Cleaning won't help.
7. **Faulty control board.** This is a less common cause. A technician should only conclude it after confirming a clean sensor, good ground, correct polarity and a healthy flame.

## Safe checks before you call anyone

These steps won't fix a dirty sensor. They do rule out problems that mimic it, and they give your technician useful information.

- **Thermostat:** Confirm it is set to HEAT with the setpoint above room temperature. Replace the batteries if the display is dim or blank.
- **Air filter:** Replace it if it is dirty. A clogged filter doesn't directly foul the sensor, but it causes other faults that can confuse the diagnosis.
- **Breaker and service switch:** Make sure both the furnace breaker and the switch near the furnace are ON.
- **Front panels:** Confirm the blower door is fully seated. A loose door opens a safety switch, and the furnace won't run at all.
- **Read and record the LED:** Look through the sight glass without removing any panels. Note the flash pattern before doing anything else.
  - Compare it with the diagnostic label, which is normally on the outside or inside of the blower door.
  - Read the label without removing the burner compartment door.
  - Reseat any panel fully afterward.
- **One reset only:** Turn power off for 30 seconds and back on, or turn the thermostat off and back on, *one time*.
  - If the furnace lights and stays lit, monitor it.
  - If it lights and drops out again, or locks out again, stop and call a technician. Repeated ignition attempts can hide a combustion or flame problem, and the lockout exists for safety. More resets won't fix the cause.
- **Vents:** On high-efficiency models, make sure the outdoor intake and exhaust pipes are clear of snow, ice and debris.
- **Condensate drain (90%+ models):** Check that the drain line isn't visibly blocked or disconnected.

**If you smell gas:** Leave the house immediately. Do not operate switches. Call your gas utility's emergency line or 911 from outside.

## How a technician will diagnose it

A competent tech should roughly follow this order:

1. **Read the fault history** on the board's LED or diagnostic memory. Watch a full ignition cycle.
2. **Measure the flame signal in microamps (µA DC)** with a meter placed in series with the sensor lead.
   - There is no single correct range for all Amana furnaces.
   - Goodman/Amana installation manuals list the minimum and normal flame current for each control board.
   - The tech should compare the reading against the spec for your specific board.
3. **Inspect and clean the sensor rod.**
   - The tech should follow the manufacturer's recommended cleaning method. Some manufacturers specify fine emery cloth or a non-metallic abrasive pad.
   - Steel wool is a debated choice.
   - Coarse sandpaper that leaves residue should be avoided.
   - The tech will also check the ceramic insulator for cracks and re-measure the signal afterward.
4. **Verify sensor position** in the flame, and check burner alignment.
5. **Check the ground path** from the burner assembly to the board, and the sensor wire and connector.
6. **Confirm line-voltage polarity** and a solid neutral and ground at the furnace.
7. **Evaluate the flame:**
   - flame appearance
   - gas manifold pressure
   - combustion air and venting
8. **Condemn the board** only after all of the above checks pass.

**Red flags in a quote:**

- recommending a new control board without a microamp reading
- recommending a board without having cleaned or tested the sensor first

## Symptom, cause and what to do

| Symptom | Likely cause | DIY action | Technician job |
|---|---|---|---|
| Burners light, then shut off within seconds, then retry | Dirty or oxidized flame sensor | Record LED code; one reset | Clean sensor, measure µA signal |
| Furnace locks out after several tries | Weak flame signal (dirty sensor, poor ground) | One reset; call if it repeats | Clean or replace sensor, check ground path |
| 7 flashes, furnace still heating | Marginal low flame signal | Note code, schedule service | Clean sensor, check position and flame |
| Problem began after electrical work | Reversed polarity or poor neutral | Check breaker; don't rewire | Verify and correct polarity at furnace |
| Sensor cleaned recently, problem returned fast | Cracked insulator, bad ground, or poor flame | None beyond recording code | Replace sensor, test ground, check combustion |
| Good µA reading but still drops out | Failing control board | None | Confirm with tests, replace board |
| No ignition at all, no flame seen | Not a sensor issue (igniter, gas, pressure switch) | Check thermostat, breaker, door | Diagnose ignition sequence |

## Repair costs

Typical US ranges, including labor:

| Repair | Typical cost |
|---|---|
| Service call and diagnosis | $75–$200 |
| Flame sensor cleaning | $80–$200 (often folded into a tune-up at $90–$180) |
| Flame sensor replacement | $100–$250 (the part itself is $10–$40) |
| Ground or wiring repair | $100–$250 |
| Polarity correction at the furnace | $100–$250 (more if an electrician must fix the house circuit) |
| Burner adjustment or cleaning | $150–$350 |
| Control board replacement | $400–$1,200 (OEM Amana boards sit toward the upper end; universal boards cost less) |

Annual maintenance that includes a sensor cleaning is the cheapest way to prevent this problem.

## Related codes

For more detail, see these related Amana furnace pages:

- Amana Furnace Code 1 Flashes: Ignition Lockout Fixes
- Amana Furnace 7 Flashes: Low Flame Signal Fix
- Amana Furnace Ignition Lockout: Causes, Fixes & Costs
- Amana Furnace Won't Ignite: Causes, Fixes & Costs
- Amana Furnace Keeps Shutting Off: Causes, Fixes & Costs
- Amana Furnace Short Cycling: Causes, Fixes & Costs
- Amana Furnace Blowing Cold Air: Causes, Fixes & Costs
- Amana Furnace 5 Flashes: Flame Sensed, No Call for Heat
