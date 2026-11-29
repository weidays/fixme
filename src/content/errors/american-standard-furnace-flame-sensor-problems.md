---
title: "American Standard Furnace Flame Sensor Problems: Fixes"
code: "Flame sensor problems"
description: "American Standard furnace flame sensor problems: causes like a fouled rod or poor ground, safe homeowner checks, what a tech does, and repair costs."
brand: american-standard
equipment: furnace
severity: pro
costRange: "$0 DIY checks – $100–$250 for sensor cleaning or replacement; $400–$1,200 if the control board is at fault"
appliesTo: "American Standard gas furnaces with hot surface ignition and flame rectification sensing, including single-stage, two-stage and modulating models. Flash codes, retry counts and lockout timing vary by control board generation, so check the label on your furnace's service panel."
tags: ["furnace", "flame-sensor", "flame-rectification", "ignition-lockout", "american-standard", "low-flame-sense"]
parts:
  - name: "Furnace air filter (match your size)"
    search: "furnace air filter MERV 8"
datePublished: 2026-11-29
dateModified: 2026-11-29
reviewedBy: ""
faq:
  - q: "Can I clean the flame sensor on my American Standard furnace myself?"
    a: "This guide treats it as technician work. The sensor sits inside the burner compartment next to gas components and the hot surface igniter, which is fragile and expensive. A technician can clean it, confirm the flame signal with a meter, and check the ground and burner flame in the same visit."
  - q: "Why does my furnace light and then shut off after a few seconds?"
    a: "This is the classic flame sensor symptom. The burners light, but the control board can't confirm the flame within its proving window, so it closes the gas valve and retries. After several failed tries, most American Standard boards lock out."
  - q: "Does the flame sensor fault reset by itself?"
    a: "On most American Standard boards, a lockout after repeated ignition failures clears on its own after about an hour, or right away if you cycle power or the thermostat. Exact timing varies by board. Reset it once. If it fails again, call a technician instead of resetting it repeatedly."
  - q: "How long does a flame sensor last?"
    a: "The rod often lasts the life of the furnace. Oxide buildup is usually what lowers the flame signal, so cleaning often restores normal operation. Replacement is needed if the ceramic insulator is cracked or the rod is badly corroded."
---

## What this code means

"Flame sensor problems" is not a single flash code. It's a group of symptoms where the burners light, but the furnace control board can't confirm that a flame is there.

American Standard furnaces prove flame by flame rectification:

- The board sends a small AC voltage to a metal rod sitting in the burner flame.
- The flame conducts a tiny DC current (measured in microamps) back to ground through the burner.
- If that signal is weak or missing, the board shuts off the gas within seconds as a safety measure.

The typical pattern looks like this:

1. The inducer starts.
2. The igniter glows.
3. The burners light.
4. The gas valve shuts off 2–10 seconds later.
5. The board retries several times, then locks out.

Depending on your board, this may show up as:

- **A low flame signal code:** only on boards that have one. The flash pattern varies by board generation, and some boards have no dedicated low-flame code. Check the legend on your furnace door.
- **Ignition lockout (commonly 2 flashes):** the board failed to light or prove flame after its retries. Confirm the pattern against your door legend.
- **No code at all:** short burner cycles followed by cold air.

The flash code legend on your furnace door is the authority for your model. Lockouts on most American Standard boards clear automatically after about an hour, or right away when power is cycled.

## Common causes, ranked by probability

1. **Oxidized or contaminated flame sensor rod.** This is by far the most common cause. A layer of oxide, silica, or soot insulates the rod and lowers the microamp signal. Silica comes from household air carrying things like drywall dust, sprays, and laundry or pool chemicals.
2. **Poor burner ground or loose or corroded sensor wire.** Rectification needs a solid return path through the burner assembly to the board ground. A loose terminal or corroded ground connection drops the signal even when the rod is clean.
3. **Sensor out of position or cracked ceramic insulator.** If the rod isn't sitting in the flame, the signal is weak. A cracked insulator can leak the signal to ground. Either one means repositioning or replacing the sensor.
4. **Weak or lifting burner flame.** Low manifold pressure, dirty burners, or flame lifting off the sensor can all lower the signal. A technician separates this from a pure sensor problem by looking at the flame and measuring gas pressure.
5. **Control board sensing circuit fault.** This is less common and only diagnosed after the sensor, ground, and flame all check out.

## Safe checks before you call anyone

**If you smell gas at any point:** don't operate switches. Leave the house and call your gas utility's emergency line or 911 from outside.

These checks don't fix a dirty sensor, but they rule out related problems and give the technician useful information.

- **Note the flash code.** Look through the sight window in the blower door before cutting power, since cycling power clears the stored code. Write down the number of flashes and compare it to the legend on the door.
- **Check the thermostat.** Confirm it's set to Heat with a setpoint a few degrees above room temperature. Replace the batteries if the display is weak.
- **Check the air filter.** Replace it if it's dirty. A choked filter causes overheating faults that can be confused with this one.
- **Check the furnace switch and breaker.** Make sure the switch next to the furnace and the circuit breaker are both on.
- **Reset the furnace once.** Turn the furnace switch off for 30 seconds, then back on. If the furnace lights and drops out again, stop and call a technician. Repeated resets just send gas into repeated failed ignition attempts.
- **Check the panels.** Make sure the blower door is fully seated. A loose door opens the door switch.
- **Check vents and registers.** Make sure supply and return vents are open and unblocked.
- **Note your surroundings.** Tell the technician about recent drywall work or chemicals stored near the furnace. These point to contamination that can make the fault come back.

## How a technician will diagnose it

1. **Read the code and watch a cycle.** The technician confirms that the burners light and that the valve drops out within the flame-proving window.
2. **Measure the flame signal.** A meter set to DC microamps goes in series with the sensor lead. The board needs a few microamps; the minimum varies by board, so the technician checks the reading against the board's spec.
3. **Inspect and clean the sensor.** The technician removes the sensor, checks the ceramic insulator for cracks, and cleans the rod with a fine abrasive pad or emery cloth. This adds about 10–15 minutes. Then they re-measure the signal.
4. **Check the ground.** They verify continuity from the burner assembly to the board ground and tighten or clean the terminals.
5. **Check the flame.** They look at the flame's shape and contact with the rod, and they may check manifold gas pressure.
6. **Replace the board last.** Only if the signal is good and the board still drops the flame should the board be condemned.

Be skeptical of a quote to replace the board without a microamp reading.

## Symptom, cause and what to do

| Symptom | Likely cause | DIY action | Technician job |
|---|---|---|---|
| Burners light, shut off within seconds, then retry | Dirty or oxidized flame sensor | Note the code, reset once | Clean the sensor and verify microamps |
| Low flame signal code (on boards that have one; see door legend) | Low flame signal | Note the code, reset once | Clean the sensor, check the ground and flame |
| Lockout every few days, even after cleaning | Poor ground, cracked insulator, or contamination source | Remove chemicals from near the furnace, replace the filter | Repair the ground, replace the sensor |
| Weak, yellow, or lifting flame and dropouts | Burner or gas pressure problem | None. Call for service | Clean burners, adjust gas pressure |
| Good signal but still dropping out | Control board fault | None | Replace the control board |

## Repair costs

These are typical US price ranges:

| Repair | Typical cost |
|---|---|
| Service call and diagnosis | $80–$180 |
| Flame sensor cleaning (often done during the service call) | $90–$200 total |
| Flame sensor replacement | $100–$250 (part runs $15–$40) |
| Ground or wiring repair | $100–$200 |
| Burner cleaning and gas pressure adjustment | $150–$300 |
| Control board replacement | $400–$1,200 (higher end for two-stage and modulating models) |
| Annual tune-up (includes sensor cleaning) | $100–$200 |

An annual tune-up is the best way to prevent this fault from coming back.

## Related codes

- American Standard Furnace Ignition Lockout: Causes & Fixes
- American Standard Furnace Won't Ignite: Causes & Fixes
- American Standard Furnace Short Cycling: Causes & Fixes
- American Standard Furnace Keeps Shutting Off: Causes & Fixes
- American Standard Furnace 5 Flashes: Flame With Gas Off
- American Standard Furnace Blowing Cold Air: Causes & Fixes
