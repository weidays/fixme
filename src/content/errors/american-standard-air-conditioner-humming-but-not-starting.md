---
title: "American Standard AC Humming but Not Starting: Fixes"
code: "Humming but not starting"
description: "American Standard AC humming but not starting? Learn the causes (capacitor, contactor, locked compressor), safe checks, and repair costs."
brand: american-standard
equipment: air-conditioner
severity: pro
costRange: "$0 DIY – $150–$400 for a capacitor or contactor; $1,800–$3,500+ if the compressor is replaced"
appliesTo: "American Standard split-system outdoor condensers, including the Silver, Gold and Platinum series with single-stage, two-stage and variable-speed (AccuComfort) compressors. Single- and two-stage units usually use a standard run capacitor and contactor. Variable-speed models use an inverter drive, so their failure modes and diagnostics differ, and they often report alerts through a communicating thermostat."
tags: ["american-standard", "air-conditioner", "humming", "capacitor", "contactor", "compressor", "outdoor-unit"]
parts:
  - name: "Air conditioner air filter (match your size)"
    search: "16x25x1 MERV 8 air filter"
  - name: "AA/AAA thermostat batteries"
    search: "AA alkaline batteries thermostat"
datePublished: 2026-11-29
dateModified: 2026-11-29
reviewedBy: ""
faq:
  - q: "Is it safe to leave my American Standard AC humming if it won't start?"
    a: "No. If the compressor or fan motor is humming without starting, it is drawing locked-rotor current and heating up. Turn the system off at the thermostat, then switch off the outdoor disconnect or breaker until a technician inspects it. Leaving it running can overheat the motor windings or trip the breaker."
  - q: "Can I push the fan blade with a stick to get it started?"
    a: "We don't recommend it. The cabinet holds high-voltage parts, and a capacitor can stay charged even after the power is off. A fan that needs a push almost always has a failed capacitor or motor, so it needs proper repair anyway."
  - q: "Will the unit reset itself after it hums and stops?"
    a: "Usually, yes. Once the compressor's internal overload cools down, which can take 30 to 60 minutes, the unit will try to start again. A hum-trip-retry cycle like this is not a fault code the unit stores, so the underlying problem stays until someone repairs it. Variable-speed models may also log an alert on the communicating thermostat."
  - q: "Is a humming AC usually just a bad capacitor?"
    a: "On single- and two-stage American Standard units, a weak or failed run capacitor is the most common cause, and it's an inexpensive repair. A technician should still measure it rather than guess, because a locked compressor can look the same."
---

## What this code means

"Humming but not starting" is a symptom, not a stored fault code. You hear a steady buzz or hum from the outdoor condenser, but the fan doesn't spin, the compressor doesn't start, or neither one does. The hum means the contactor has closed and line voltage is reaching a motor. The motor is just failing to turn.

In that stalled state, the motor draws high current. Within seconds to a few minutes, the compressor's internal overload usually trips. The unit then goes quiet and tries again once it cools. On standard single- and two-stage units, this cycle resets by itself, but nothing is fixed.

Variable-speed (inverter) models behave differently. They rarely hum this way, and when they fail to start they typically display an alert on a communicating thermostat instead.

This page covers the electrical start failure specifically. If the compressor is silent with no hum, see the related "Compressor not running" page.

## Common causes, ranked by probability

1. **Failed or weak run capacitor (dual capacitor).** This is the most common cause on single- and two-stage units. A single dual capacitor serves both the compressor and the fan, so a failure can stall either motor or both. Heat speeds up capacitor wear, and a bulged or leaking top is a common sign.
2. **Pitted or stuck contactor.** Burned contacts can pass enough voltage to make a motor hum but not enough current to start it. A contactor can also close on only one leg, which produces the same hum.
3. **Seized or failing outdoor fan motor.** You hear a hum, but the blade won't turn or only turns slowly. The compressor may then trip on high head pressure.
4. **Hard-starting or locked-rotor compressor.** Worn bearings or internal mechanical problems can make the compressor draw locked-rotor current and trip its overload repeatedly. Some units can be helped by adding a hard-start kit. Others need a new compressor.
5. **Low supply voltage or a loose or burned power connection.** Utility brownouts, a failing disconnect, or a loose lug can all leave too little voltage for the motor to start.
6. **Restarting against high pressure.** If power is restored too soon after a shutdown, the compressor may struggle until system pressures equalize. A time-delay control normally prevents this. It may also be a symptom of a refrigerant restriction, which only a licensed technician can diagnose.

## Safe checks before you call anyone

- **Turn the system off right away** at the thermostat. Don't let it keep humming.
- **Thermostat:** Confirm it's set to Cool, with the setpoint at least 3°F below room temperature. If the display is blank or dim, replace the batteries.
- **Air filter:** If the filter is dirty, replace it. A clogged filter won't cause the hum by itself, but it adds load and stress to the system.
- **Breaker and disconnect:** Check the AC breaker in your main panel and the disconnect switch outside near the unit. If the breaker tripped, reset it **once**. Wait at least 5 to 10 minutes before turning cooling back on.
- **One restart attempt:** If it still hums without starting, shut it off and leave it off. Repeated restarts can burn out the compressor.
- **Look from the outside only.** Check that nothing like sticks, leaves, or toys is blocking the fan grille and that 2 feet around the unit is clear. Make sure the service panels are fully seated. **Do not open the panel.** The capacitor can hold a dangerous charge even with the power off.
- **Condensate:** If the indoor drain safety switch has tripped because of a full pan, the outdoor unit won't run at all. That usually means silence, not humming, but it's still worth checking that the drain line is clear.

## How a technician will diagnose it

- Shuts off power, verifies with a meter that it's off, discharges the capacitor, and inspects it for bulging or oil leaks.
- Measures capacitance (µF) on the HERM and FAN terminals and compares the readings to the rated value. A reading outside roughly ±6% means replacement.
- Inspects the contactor for pitting, measures the voltage drop across closed contacts, and confirms 24V on the coil.
- Measures line voltage at the unit, ideally both at rest and during a start attempt.
- Checks the fan motor: spins it by hand with power off to feel the bearings, then measures amp draw.
- Checks the compressor: measures winding resistance (C-S, C-R, S-R) and looks for open or grounded windings. Measures locked-rotor amps during a start attempt and confirms the internal overload has reset.
- Tries a hard-start kit only if the compressor is electrically sound but struggles to start.
- Connects gauges only if a pressure problem is suspected after the electrical checks.

A good quote names the specific failed component and gives the measured reading. Be cautious about any compressor-replacement quote that doesn't include winding and amp-draw results.

## Symptom, cause and what to do

| Symptom | Likely cause | DIY action | Technician job |
|---|---|---|---|
| Hum, fan still, compressor silent | Failed dual run capacitor | Turn off the system and switch off the disconnect | Test and replace the capacitor |
| Hum, then a click, then silence for a long period | Compressor tripping on internal overload | Leave the system off and allow at most one restart | Check windings and amps; try a hard-start kit or replace the compressor |
| Loud buzz, nothing runs | Pitted or single-leg contactor | Turn off at the breaker | Replace the contactor |
| Compressor runs, fan hums and won't spin | Fan motor or fan capacitor | Clear any debris from outside the grille | Replace the capacitor or fan motor |
| Hums mostly at peak afternoon hours | Low voltage | Note when it happens and report it | Measure line voltage and tighten or replace connections |
| Hums right after a power blip | Restarting against high pressure | Wait 10 minutes, then try once | Check the time-delay control and pressures |

## Repair costs

These are typical US ranges, including parts and labor:

| Repair | Typical cost |
|---|---|
| Diagnostic or service call | $75–$200 |
| Run capacitor (dual) | $150–$400 |
| Contactor | $150–$350 |
| Hard-start kit | $200–$400 |
| Outdoor fan motor | $400–$800 |
| Electrical connection or disconnect repair | $150–$450 |
| Compressor replacement | $1,800–$3,500+ |
| Inverter drive (variable-speed models) | $800–$2,000+ |

The compressor and inverter-drive estimates include refrigerant recovery and recharge, where needed. Warranty coverage on the compressor can lower your cost considerably, so check your registration status.

## Related codes

- Compressor not running: American Standard AC Compressor Not Running: Causes & Fixes
- Outdoor fan not spinning: American Standard AC Outdoor Fan Not Spinning: Fixes
- Breaker keeps tripping: American Standard AC Breaker Keeps Tripping: Causes & Fixes
- Fan runs but no cold air: American Standard AC Fan Runs, No Cold Air: Causes & Fixes
- Loud noise: American Standard AC Loud Noise: Causes, Fixes & Costs
- Won't turn on: American Standard AC Won't Turn On: Causes & Fixes
