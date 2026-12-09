# Field test, 2026-12-08: D1 with solar, and the solar loop

This run combined D1 testing with the first daylight test of the MPPT monitor
(CKOCI13/Victron-Cerbo-monitor-a-MPPT-without-DVCC, field test of the same date). It captured two things: normal
alternator boost charging with the engine running, and the solar loop with the engine off.

Times are the phone's local time (PST). The Cerbo's clock shows UTC (18:11 = 10:11 PST). Engine state was not
logged; it is inferred from the 12 V voltage and the owner's recollection.

## Setup

| Item | Detail |
| --- | --- |
| Vehicle | Grand Design LVT1 on Ford Transit, two 250 A alternators, 2/0 cable, 200 A breakers |
| Converter | Nomadic D1 on VE.Can 2, running its own built-in logic |
| Driver | D1 monitor (monitor only), shown as Alternator |
| 48 V battery | Lithionics |
| 12 V side | Two X2Power AGM chassis batteries, Egis relay to the rear bus bar |
| Solar | Victron SmartSolar 150/45 into the 12 V side, read by the MPPT monitor (shown as Generic source) |

## Test 1: engine off, D1 boosting on solar (09:43)

| Item | Reading |
| --- | --- |
| Alternator (D1) | 264 W; 52.70 V, 5.0 A |
| Lithionics | Charging 250 W, 52.70 V, 4.8 A, 51% |
| Generic source (MPPT) | 47 W, 12.61 V, 3.7 A |
| Firefly panel | Solar charging 4 A, 12.6 V; house battery +4 A, +242 W |

Solar made 47 W but the D1 moved about 264 W into the house battery. The other ~215 W (roughly 18 to 20 A at
12.6 V) came out of the chassis batteries. The Firefly panel lists this as solar charging, which is misleading.

![09:43 VRM](01-0943-vrm-boost-264w-solar-47w.png)
![09:43 tablet Overview](02-0943-tablet-overview-boost-264w.jpg)
![Firefly panel](03-firefly-solar-4a-house-plus-242w.jpg)

## Test 2: engine running, alternator boost (09:47)

| Item | Reading |
| --- | --- |
| D1 state | Boost 12 V to 48 V, 91 °F |
| D1 12 V side | −154 A, −2094 W, 13.6 V |
| D1 48 V side | 37 A, 1998 W, 54.0 V |
| Alternator tile | 1991 W, 53.80 V, 37.0 A |
| Lithionics | Charging 1980 W, 53.70 V, 36.9 A, 51% |
| Generic source (MPPT) | 60 W, 13.91 V, 4.3 A |

- 1998 W out for 2094 W in is about 95% conversion efficiency.
- 154 A is under the 175 to 180 A cable limit planned for the upgraded-wiring control version.
- Battery tile and Alternator tile agree within ~10 W.

![09:47 D1 12 V side](04-0947-d1-boost-12v-side-154a.png)
![09:47 D1 48 V side](05-0947-d1-48v-side-37a-1998w.png)
![09:47 VRM](06-0947-vrm-boost-1991w.png)

## Test 3: engine off, D1 idle, solar recovering (10:09 to 10:11)

| Item | Reading |
| --- | --- |
| Alternator (D1) | 0 W, idle |
| Lithionics | Idle, 53.20 V, 0 A, 53% |
| Generic source (MPPT) | 90 W, 13.48 V, 6.7 A |
| D1 temperature | 32.0 °C (24 h: 19.0 to 40.0 °C) |
| Cabinet temperature | 18.5 °C (24 h: 14.9 to 21.4 °C) |

With the D1 idle, solar brought the chassis batteries back to about 13.5 V, which sets up the next boost.

![10:09 temperatures](07-1009-temperatures.png)
![10:11 D1 idle](08-1011-vrm-d1-idle.png)
![10:11 solar 90 W](09-1011-vrm-solar-90w-13v48.png)

## The solar loop

1. Solar raises the chassis batteries to about 13.5 V.
2. The D1 reads that as a charging voltage and starts boosting. It cannot tell solar from the alternators.
3. The boost takes more power than the panel makes, so the AGMs make up the difference and their voltage drops
   (12.61 V at 09:43, 12.63 to 12.66 V at 09:52 to 09:53).
4. The D1 stops, solar brings the voltage back up (13.48 V at 10:11), and the cycle repeats.

This likely also explains the 20 to 30 A seen flowing to the rear on the hall meter while the Lithionics charges
after a drive.

## Findings and follow-ups

- Alternator boost charging works as designed: about 2 kW at about 95% efficiency, D1 at 91 °F.
- With the engine off, the D1's built-in logic drains the chassis batteries whenever solar lifts them to its
  start voltage.
- [ ] Repeat with the **engine off the whole time**, about an hour of good sun. For each D1 start and stop, note
  the time, chassis voltage and solar watts. Run driving tests separately.
- [ ] Use those numbers for the solar-surplus boost mode in CKOCI13/Cerbo-Gx-to-Nomadic-D1-LVT1-74: limit boost
  to the MPPT's measured watts minus a margin (for example 80%), only boost above a minimum (around 100 W), and
  stop below a set chassis voltage (around 13.0 V).
