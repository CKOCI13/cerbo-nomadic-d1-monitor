# Field test, 2026-12-09: D1 solar loop on stock logic (about 1 minute per phase)

Follow-up to [2026-12-08](../2026-12-08/README.md). This time the engine was off and the loop was caught in both
phases, one minute apart. The stock D1 logic was running, and the Cerbo had the D1 monitor only, so the Cerbo was
not controlling the converter.

The owner's name for this is "supercharging from the battery". The Lithionics reports that it is charging, but
most of that energy comes out of the chassis AGMs, not from solar.

Times are the phone's local time (PST). The tablet's clock shows UTC (19:58 = 11:58 PST). The two DROK photos
have no timestamp. They are matched to the other photos by the order they were taken in.

## Setup

| Item | Detail |
| --- | --- |
| Vehicle | Grand Design LVT1 on Ford Transit, engine off |
| Converter | Nomadic D1, **stock built-in logic** (KL15 on constant power, so always awake) |
| Cerbo driver | D1 monitor (monitor only), shown as Alternator |
| 48 V battery | Lithionics (Li3-073125004), 51% |
| 12 V side | Two X2Power AGM chassis batteries, Egis relay to the rear bus bar |
| Solar | 300 W on the roof (2 × 150 W) through a Victron SmartSolar 150/45 MPPT onto the **rear 12 V bus bar**, on the rear side of the Egis (see sketch below) |
| Front meters | DROK hall meter on the positive cable from the chassis to the rear bus bar, a second DROK on the chassis battery negative; two temperature probes on the front breaker and its lug |

A negative DROK reading means current is leaving the chassis batteries toward the rear.

### Owner's wiring sketch (LVT1 #74)

The chassis batteries feed the rear cabinet through the Egis relay. The 12 V fuse panel, the solar MPPT and the
D1 all share the rear 12 V bus bar. The D1 links it to the 48 V bus bar, which carries the Lithionics, the IONGEN
inverter and the air conditioner. The 12 V negative bus bar is not shown.

![LVT1 #74 wiring sketch](07-lvt1-74-wiring-sketch.png)

When the Egis is closed, solar, the D1 and the AGMs act as one 12 V system. When it is open, the D1 and the solar
are on the rear bus without the AGMs.

## Phase A: D1 boosting, chassis batteries draining (11:58)

| Item | Reading |
| --- | --- |
| Lithionics | **+4.8 A, +254.9 W, 53.1 V**, 51%; battery 69 °F, BMS 73 °F |
| Cerbo sources (D1 as Alternator + MPPT) | **365 W**; DC loads 8 W |
| DROK, chassis positive to rear | **−16.2 A, 12.7 V, −205 W** |
| DROK, chassis negative | **−17.4 A, 12.7 V, −220 W** |
| Breaker / lug probes | 75.9 °F / 71.9 °F |

![11:58 Lithionics charging](01-1158-lithionics-charging-255w.png)
![11:58 tablet, sources 365 W](02-1158-tablet-sources-365w.jpg)
![11:58 DROK meters, chassis out](03-1158-drok-chassis-out-16a.jpg)

## Phase B: D1 stopped, solar recharging the chassis (11:59)

| Item | Reading |
| --- | --- |
| Lithionics | **0.0 A, 0.0 W, 53.0 V**, 51%; battery 69 °F, BMS 75 °F |
| Cerbo sources | **100 W**; DC loads 0 W |
| DROK, chassis positive to rear | **+6.2 A, 13.1 V, +81 W** |
| DROK, chassis negative | **+6.7 A, 13.1 V, +88 W** |
| Breaker / lug probes | about 76 °F / 71.4 °F |

![11:59 tablet, sources 100 W](04-1159-tablet-sources-100w.jpg)
![11:59 DROK meters, chassis in](05-1159-drok-chassis-in-6a.jpg)
![11:59 Lithionics idle](06-1159-lithionics-idle-0a.png)

## Reading the numbers

**Phase B** shows the solar alone. The Cerbo's 100 W is just the MPPT, the Lithionics is at 0 A, and about
85 W goes into the AGMs. The rest goes to 12 V loads and losses. The D1 is not moving power in either
direction. These numbers fit "D1 stopped" better than "D1 bucking 48 V to 12 V", which was the first guess on
the day.

**Phase A**: if solar is still about 100 W, the D1 accounts for about 265 W of the 365 W shown as sources. That
matches the 264 W boost logged on 2026-12-08. At about 95% conversion, the D1 draws about 280 W on the 12 V side:

| Source of the D1's 12 V input | Approx. watts | Share |
| --- | --- | --- |
| Chassis AGMs (DROK) | 205 to 220 W | about 75 to 80% |
| Solar | about 60 to 75 W | about 20 to 25% |

So roughly **three quarters of what the Lithionics app shows as charging comes from the chassis batteries**.

**Rough cost of one cycle** (one minute of each phase, from these readings only):

| | Energy |
| --- | --- |
| Out of the AGMs in Phase A | about 220 W × 60 s ≈ 3.7 Wh |
| Back into the AGMs in Phase B | about 85 W × 60 s ≈ 1.4 Wh |
| Net AGM loss per cycle | about 2.3 Wh |
| At about 30 cycles an hour | **about 70 Wh/h net drain from the chassis batteries** |

This is an estimate from a single cycle. A logged run is needed to confirm it.

## Why it loops

1. Solar raises the 12 V side (13.1 V here).
2. The stock D1 reads that as a charging voltage and boosts. It cannot tell solar from the alternators.
3. The boost takes more than the panel makes, so the AGMs make up the difference and drop to 12.7 V.
4. The D1 stops, solar brings the voltage back up, and the cycle repeats about once every 2 minutes.

Compared with 2026-12-08, today's swing was narrower (12.7 to 13.1 V rather than 12.6 to 13.5 V) and much faster.
The stock logic seems to have no minimum hold time or engine-running check.

Possible larger loop (not yet observed): if the net drain carries the AGMs down to about 12.5 V, the Egis
switches and the D1 bucks from the Lithionics back to the 12 V side. Energy would then go round
12 V → 48 V → 12 V, with conversion losses in both directions.

## Questions raised: could other settings cause or change this?

**1. Ford BMS changes made with FORScan (target 100% SOC instead of 90%): very unlikely.**
The Ford BMS controls alternator voltage only while the engine is running. With the engine off it only measures,
so it cannot start or stop the D1. Indirectly, the AGMs come home fuller, with more surface charge, so the first
boost after parking may start sooner. It does not create the loop; solar on the 12 V side does that. It is more
likely tied to the 20 to 30 A seen flowing to the rear after a drive, which is a separate issue. Check: was the
loop seen on any solar day before the FORScan change?

**2. Egis DIP voltage settings: won't stop the loop, but could limit the drain.**
The Egis stayed closed through both phases, so the loop runs entirely inside its connected state. Raising the
disconnect voltage (for example from 12.5 V to about 12.8 V) would isolate the AGMs sooner. Because the MPPT is on
the rear side, the D1 could then boost only what the panels make. Risks:

- **Relay chatter.** With the AGMs isolated, solar can lift the rear bus quickly. If the Egis senses both sides and
  reconnects on that rise, the AGMs pull the voltage down and it opens again. That swaps a D1 loop for an Egis loop,
  which does wear the relay. Check whether the Egis model senses one side or both before changing it.
- **Rear bus sag.** Without the AGMs, a D1 boost pulls the rear bus down fast. Loads on the 12 V fuse panel,
  including the Firefly and the Cerbo, could see dips.
- The Egis must still close on alternator voltage when driving.

Worth a test with both DROKs watched and an ear on the relay, but it is a workaround.

**3. Factory reprogramming of the Lithionics BMS: only matters near full.**
On this van the D1 is alone on VE.Can 2 and does not hear the Lithionics BMS. Its boost decision comes from 12 V
voltage only. The BMS can stop the loop only by refusing charge, at full SOC or with a lowered charge limit. At
51% it accepts whatever the D1 sends. The exception would be a BMS charge-enable signal wired to the D1. Ask
whether any LVT1s have that.

**Conclusion:** the root cause is the D1's own boost start and stop voltages and its lack of a hold time. A higher
boost start voltage plus a hold time would reduce the loop on every stock LVT1 without a Cerbo. Voltage alone may
not be enough, though: with the AGMs full, the MPPT can hold the 12 V side at its absorption voltage (around
14.4 V for AGM), which is above any start voltage the alternators would need. An engine-running signal is the
reliable gate.

## Findings

- The stock D1 logic flips between boost and stop about once a minute with the engine off and solar on the
  12 V side.
- The Lithionics app and the Cerbo's sources both overstate solar charging. Most of it is energy taken from the
  chassis batteries.
- The DROK on the positive cable reads current in both phases, so the Egis stayed closed throughout and did not
  cycle with the loop.
- The AGMs are shallow-cycled continuously instead of getting a steady charge. This is likely in every stock LVT1
  with 12 V solar, not just this van.

## Follow-ups

- [ ] Log 10 to 15 minutes with the engine off and the inverter off: D1 history page plus both DROKs. For each flip,
  note the time, chassis voltage, solar watts and D1 watts.
- [ ] Watch the AGM voltage over an hour or more to see whether the net drain reaches the Egis 12.5 V switch point
  (the larger loop above).
- [ ] Questions for Nomadic (Jonathan Marc): what are the D1's stock boost start and stop voltages and timers? Can
  hysteresis or a minimum hold time be set over CAN? Is there an engine-running or ignition input option, other
  than KL15?
- [ ] In CKOCI13/Cerbo-Gx-to-Nomadic-D1-LVT1-74 (control version, upgraded wiring only):
  - only boost with the engine running, preferably from an ignition-switched Cerbo digital input (a 12 V voltage test alone can be fooled when solar holds the AGMs at absorption)
  - when parked, buck only
  - limit the solar-surplus mode to the MPPT's measured watts minus a margin
  - set a minimum hold time of a few minutes before any change of direction
